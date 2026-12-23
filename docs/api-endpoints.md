# ZTPF API Endpoints

The **10 - SP - ZTPF - Endpoints** playbook collection exposes ZTPF framework
operations as Custom API Endpoint triggers. Each playbook here is an HTTP
endpoint: a client POSTs to it, the run executes, and the run's final output is
the response.

- Collection: `10 - SP - ZTPF - Endpoints`
- Endpoint URL: `POST https://<fortisoar>/api/triggers/1/<route>`
  (`/api/triggers/1/deferred/<route>` for Basic / no-auth callers)
- The POST returns immediately (always asynchronous):

  ```json
  {"task_id": "237174d2-148d-41f6-a774-def9572ab09d"}
  ```

- To get the result, poll the run by task id, then read the run detail:

  ```
  GET /api/wf/api/workflows/?task_id=<task_id>      -> run row (take @id)
  GET /api/wf/api/workflows/<pk>/?format=json       -> run detail
  ```

  The detail's `result` is the **last playbook step's output**. Every endpoint
  in this collection makes its final step a `Build Response` step whose output
  is `{"response": { ...payload... }}`, so clients read `result.response`.

## Add Profile Steps to Devices for Profile Record

- Playbook: `Add Profile Steps to Devices for Profile Record`
  (`2ee50ac5-0d16-4639-93d8-3c51f33f32fe`)
- Route: `ztpfAddProfileStepsToDevices`
- Mirrors the **"Add Profile Steps to Devices from Profile Record"** button.
- Ships in solution pack **2.0.67** — this endpoint is new in 2.0.67; earlier releases do not expose it.

### Request body

```json
{
  "profile_id": "<profile uuid or numeric id>",
  "devices": [
    {
      "name": "<device name as shown in ZTPF Devices>",
      "metadata": [
        {"name": "hostname_suffix", "type": "Text",   "value": "lab-"},
        {"name": "config_override", "type": "JSON",   "value": {"key": "val"}},
        {"name": "api_secret",      "type": "Secret", "value": "s3cret"}
      ]
    }
  ],
  "createRunGroupAndExecuteSteps": {
    "tags": ["lab", "wave1"],
    "schedule": "2026-12-18T23:30:00Z",
    "managers": ["FMG-179"]
  }
}
```

| Field | Required | Notes |
|---|---|---|
| `profile_id` | yes | Automation profile uuid or numeric id. A wrong id yields `"error": "profile not found"` in the response. |
| `devices` | yes | One entry per target device, matched by exact `name`. |
| `devices[].metadata` | no | Created-or-updated per device; unique per (device, name). `type` is `Text` (default), `JSON` (value stored as an object in `dataJSON`), or `Secret` (stored encrypted in `dataSecret`). Changing the type of an existing metadata record clears the old value slot. |
| `createRunGroupAndExecuteSteps` | no | Omit or `null` to only add steps + metadata. When set: after the devices finish preparing the new steps (device status `Ready`), a run group is created and the steps execute. |
| `...tags` | no | Tag list (or comma-separated string) applied to the steps and run group. |
| `...schedule` | no | Run group schedule: epoch seconds (number or digit string) or ISO 8601 (parsed with `arrow`). Empty = run immediately. |
| `...managers` | no | Manager names, uuids or numeric ids. Scopes the device search. Default: all managers. |

### Behavior

1. Resolves the profile; unknown profile -> `result.response.error = "profile not found"`.
2. Finds each device by name (manager-scoped when `managers` is given).
   Unknown names are reported, not errors.
3. Devices currently running (`ztpfRunning`) are **skipped** (steps and
   metadata) and reported as `state: "busy"` — the button filters them
   silently, the endpoint surfaces them.
4. Metadata upsert on each found, non-busy device.
5. Adds the profile's steps to each found, non-busy device (same framework
   child the button uses, one async call per device).
6. With `createRunGroupAndExecuteSteps`: waits until **every** target device
   reaches status `Ready` (the same state the button waits for — all prepared
   steps queued, nothing running), then creates the run group (immediately or
   at `schedule`). The wait is the button's own event step: the run **pauses**
   (`awaiting`) and resumes on each device's update event when its status
   becomes `Ready`. If no device reaches `Ready` within **60 minutes**, the
   wait times out, no run group is created (`run_group` stays `null`), and the
   response carries a note saying so.
7. Responds.

### Response (`result.response`)

```json
{
  "endpoint": "ztpfAddProfileStepsToDevices",
  "profile": {"id": 39, "uuid": "...", "name": "..."},
  "devices": [
    {
      "name": "FG00009", "device_id": 7,
      "device_uuid": "8b3905c1-...",
      "state": "found | not_found | busy",
      "manager": "FMG-179", "serial": "...", "match_count": 1,
      "metadata_applied": [{"name": "...", "type": "Text", "uuid": "..."}]
    }
  ],
  "run_group": {"id": 197, "uuid": "...", "name": "ztpf-1797613296",
                "iri": "...", "status_iri": "...", "scheduledTime": null,
                "ztpfRunning": true, "totalSteps": null},
  "createRunGroupAndExecuteSteps": {"tags": ["wright-test"]},
  "notes": ["...managers not recognized / busy devices / duplicates..."]
}
```

`run_group` is `null` unless `createRunGroupAndExecuteSteps` was set.

### Example

```bash
curl -k -X POST "https://<fortisoar>/api/triggers/1/ztpfAddProfileStepsToDevices" \
  -H "Content-Type: application/json" \
  -H "Authorization: <token auth>" \
  -d '{"profile_id":"733b2437-...","devices":[{"name":"FG00009","metadata":[{"name":"note","type":"Text","value":"hi"}]}]}'
```

### The dry-run switch (`dry_run` metadata)

The shipped firmware-upgrade profile supports a dry run: the collection and
validation steps execute, and the firmware steps skip. The switch is a Device
Metadata record named `dry_run` (type `Text`) on each target device, applied
through the request's `devices[].metadata` array:

```json
{"name": "FG00009", "metadata": [{"name": "dry_run", "type": "Text", "value": "true"}]}
```

**Semantics.** The switch is ON when the value is `true`, `1`, or `yes`
(case-insensitive). **Any other value — including `false` and an empty value —
means a real run.** The endpoint normalizes the stored value: a `true` request
value is stored as `1`, a `false` request value as an empty string — a metadata
record never carries a literal `false`. To turn the switch off, send any
non-true value (the metadata upsert overwrites the record) or delete the
`dry_run` record.

**It is a per-profile configuration, not a framework default.** The switch only
has an effect because the profile's steps are configured to read it. In the
shipped profile, the firmware steps carry this Step ARGS configuration:

```yaml
config:
  skip_action: {{ (record.metadata.dry_run | default('', true)) | string | lower in ('true','1','yes') }}
```

A profile whose steps do not carry a `skip_action` configuration ignores
`dry_run` entirely — sending it changes nothing, and that profile's steps run
for real. Treat "does this profile honor dry-run?" as part of the profile's
definition.

**Timing.** The value is read when the profile's steps are prepared (staged) on
the device. This endpoint applies your metadata before staging within the same
call, so a value sent here governs the run. A `dry_run` change made after a
device's steps are already staged takes effect only after the profile is
applied again (re-stage).

**Leftover metadata.** Runs never clean up metadata, and the endpoint creates
or updates only the metadata you send. If a device still carries a true
`dry_run` value from an earlier dry run, a later request that simply omits the
switch does **not** run for real — the leftover value keeps the firmware steps
skipping. Overwrite the record with a non-true value or delete it before
staging; the query patterns below show how to check what a device currently
carries.

In a finished dry run, the skipped firmware steps report **Skip** with the note
*"Action skipped by stepARGS config (skip_action: true)"* while the collection
and validation steps still execute — the run summary shows what *would* have
happened, and no firmware is changed.

### Querying ZTPF records over the standard data API

The modules behind this endpoint are readable over the standard FortiSOAR data
API with the same authorization header. Queries return the matching records in
the response's `hydra:member` array (`hydra:totalItems` holds the count).

```bash
# Find a device by name; take the record's "uuid" from hydra:member
curl -k -X POST "https://<fortisoar>/api/query/ztpf_devices" \
  -H "Content-Type: application/json" \
  -H "Authorization: <token auth>" \
  -d '{"logic": "AND", "filters": [{"field": "name", "operator": "eq", "value": "FG00009"}]}'

# List a device's metadata records - the lookup filter takes the DEVICE's uuid
curl -k -X POST "https://<fortisoar>/api/query/ztpf_metadata_devices" \
  -H "Content-Type: application/json" \
  -H "Authorization: <token auth>" \
  -d '{"logic": "AND", "filters": [{"field": "ztpfDevices", "operator": "eq", "value": "<device uuid>"}]}'

# List a run group's steps - the lookup filter takes the RUN GROUP's uuid
curl -k -X POST "https://<fortisoar>/api/query/ztpf_device_automation_steps" \
  -H "Content-Type: application/json" \
  -H "Authorization: <token auth>" \
  -d '{"logic": "AND", "filters": [{"field": "ztpfRunGroups", "operator": "eq", "value": "<run-group uuid>"}]}'
```

Single records are read directly by uuid: `GET /api/3/<module>/<uuid>`. Run
groups are found by name the same way as devices above (`ztpf_run_groups`,
field `name`).

> Related-record filters (`ztpfDevices`, `ztpfRunGroups`, and similar) take the
> related record's **uuid**; numeric-id and IRI-style values do not match.

Each metadata record carries `name`, `type` (`Text` / `JSON` / `Secret`), and
its value in the field matching the type — `dataText`, `dataJSON`, or
`dataSecret` (secrets are stored encrypted and are not returned readable). The
device record also shows an aggregated `Metadata` field — that view is what
Jinja expressions such as `record.metadata.dry_run` read.

## Implementation notes (for maintainers)

- The metadata upsert is built **inline** (find-once, split create/update per
  type, six write loops) rather than calling the framework helper
  `> create or update metadata device records from json per device`: that
  helper infers the type from the value shape and cannot take an explicit
  `Secret` or a forced `JSON` type, which the API contract requires.
- The wait-for-Ready is the **button's own event-wait step**, not a poll: a
  Delay step (`6832e556-b9c7-497a-babe-feda3bd27dbf`) in `ConditionBased`
  mode with the button's rule (update events on `ztpf_devices`, status filter
  = the `Ready` picklist, uuid filter = the for-each item's device), a
  60-minute `timeout` whose `step_iri` points at the `Set Wait Timeout` step,
  and two unlabeled exits (resume → Create Run Group; timeout → Set Wait
  Timeout → Build Response with a timeout note — an API must always answer,
  unlike the button's dead-end timeout leaf). Live-proved: the run holds at
  `awaiting` for as long as the device is not `Ready` and resumes the moment
  the device update event fires; `Set Wait Timeout` stays `skipped` on the
  happy path.
- **Publish caveat (critical):** the YAML compiler cannot emit the wait
  step's top-level `type: "ConditionBased"` argument (it collides with the
  step-type key), and without it the platform runs the step as a plain
  zero-second delay — both exits fire immediately and the wait never waits.
  Every publish of this playbook must patch the compiled JSON before deploy:
  compile, set `arguments.type = "ConditionBased"` on the `Wait For Devices
  Ready` step (and drop the mis-nested copy from `arguments.rule`), then
  `client.workflow_collections.deploy(fsr, overwrite_changed=False)`.
- Observation from the proof: a device whose new steps have not been prepared
  yet sits in `Pending` and the wait holds (the framework has no auto-prepare
  sweep); the resume fires on whatever update event reports the device
  `Ready` — the same dependency the button has.
- Device status `Ready` means "all prepared steps queued, none running" (see
  the `> device (Reviewing)` trigger) — it is the state the button waits on
  before creating the run group.
- `ztpf_run_groups` records carry no device link; the created group is
  recovered from the devices' `ztpfRunGroups` links (newest after run start).
- Picklist IRIs (Text / JSON / Secret metadata types, statuses) are hardcoded
  the same way the framework's own playbooks hardcode them; they are seeded by
  the solution pack and stable across installs.
- Platform gotcha worth remembering: inside one `set_variable` step, a var
  **cannot reliably reference a sibling var defined in the same step** — split
  such steps (this bit us once; cross-step references are safe).
