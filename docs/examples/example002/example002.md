| [Home](../../../README.md) / [Usage](../../usage.md) / [Examples](../../usage.md#example-solutions-and-techniques) |
|----------------------------------------------------------------------------------------------------------------------|

# Example 2 — Create Test Loopback Interface with Diff Verification

This example builds on [Example 1](../example001/example001.md) — the records are tagged `TestLo`. It creates a loopback interface from step input and installs it exactly as Example 1 does, but adds a **pre report**, a **post report**, and a [Diff Step Output](../../modules/automation_actions/ztpf/diff_step_output.md) step that compares the two reports and proves the loopback landed on the device.

The pre/post steps do not open a CLI session on the device. They render a report of the device's loopback interfaces from the FortiManager configuration through an FMG-API [Data Source](../../modules/data_sources.md) — which is why this example runs unchanged on **real FortiGates and device models** alike. A Remote CLI show would need a live FortiGate; device models can't run one.

Prerequisite: build the records from [Example 1](../example001/example001.md) first — the Create and Install actions are reused unchanged.

## What You Will Build

| Module | Record | Purpose |
| ------ | ------ | ------- |
| [Automation Actions](../../modules/automation_actions.md) | Create Test Loopback from Input | Reused from Example 1 — DeviceDB Script that renders the CLI config from the step input |
| [Automation Actions](../../modules/automation_actions.md) | Install Device Config | Reused from Example 1 — installs the DeviceDB changes to the device |
| [Data Sources](../../modules/data_sources.md) | Get Device Loopback Interfaces | FortiManager API query that lists the device's loopback interfaces |
| [Automation Actions](../../modules/automation_actions.md) | Report Loopback Interfaces | ZTPF Collect Artifacts that renders the loopback report |
| [Automation Actions](../../modules/automation_actions.md) | Diff Loopback Config Change | ZTPF Diff Step Output that diffs the pre and post report outputs |
| [Automation Profiles](../../modules/automation_profiles.md) | Create Test Loopback with Diff | Orders the five steps and runs them per device |

![example 2 build overview](./example002.png)

*The build at a glance: the pre and post reports bracket the create and install, and the diff step compares the two report outputs to prove the loopback landed.*

## Step 1 — Create the Data Source

Create a record in the [Data Sources](../../modules/data_sources.md) module:

| Field | Value |
| ----- | ----- |
| Name | `Get Device Loopback Interfaces` |
| Type | FortiManager API |
| Data Key | `loopback_interfaces` |
| Order Priority | `100` |

Script payload:

```json
{
  "url": "/pm/config/device/{{record.device.name}}/global/system/interface",
  "fields": ["name", "ip", "description"],
  "filter": [["type", "==", "loopback"]],
  "loadsub": 0
}
```

The query asks the FortiManager for every loopback interface on the device — name, address, and description. Jinja is rendered in the URL, so `record.device.name` selects the device the step runs on. No input parameters are needed.

This is the piece that makes the example device-model-friendly: the data comes from the FortiManager configuration, and a device model's config lives in the FortiManager Device DB just like a real device's does. Use the test wizard on the record — `Get Metadata Source Data on Device` — to confirm it returns the loopbacks you expect for a selected device (real or model).

## Step 2 — Create the Report Action

Create a record in the [Automation Actions](../../modules/automation_actions.md) module:

| Field | Value |
| ----- | ----- |
| Category | ZTPF |
| Type | Collect Artifacts |
| Metadata Sources | link `Get Device Loopback Interfaces` |
| Script | below |

```jinja
{%- set rows = [] -%}
{%- for i in data.loopback_interfaces | default([]) -%}
  {%- set ip = i.ip | default('') -%}
  {%- if ip is string -%}
    {%- set cidr = ip if '/' in ip else (ip ~ '/32' if ip else '-') -%}
  {%- elif ip is sequence and ip | length > 1 -%}
    {%- set masks = {'0':0,'128':1,'192':2,'224':3,'240':4,'248':5,'252':6,'254':7,'255':8} -%}
    {%- set ns = namespace(bits=0) -%}
    {%- for o in ip[1].split('.') -%}
      {%- set ns.bits = ns.bits + masks.get(o, 0) -%}
    {%- endfor -%}
    {%- set cidr = (ip[0] ~ '/' ~ ns.bits) if ip[0] else '-' -%}
  {%- elif ip -%}
    {%- set cidr = ip ~ '/32' -%}
  {%- else -%}
    {%- set cidr = '-' -%}
  {%- endif -%}
  {%- do rows.append({'name': i.name | default('?'), 'cidr': cidr,
                      'description': i.description | default('')}) -%}
{%- endfor -%}
Loopback interfaces on {{ record.device.name }} (from the FortiManager config):
{% for r in rows | sort(attribute='name') %}  {{ r.name }} | {{ r.cidr }} | {{ r.description if r.description else '-' }}
{% else %}  (no loopback interfaces found)
{% endfor %}
```

What the script does:

- Turns each interface row into `name | address/prefix | description`. FortiManager returns the address as an `[address, netmask]` pair, so the script converts the netmask octets to a prefix length in pure Jinja.
- Sorts the rows by name so pre and post reports line up line-for-line, which keeps the diff clean.
- Renders `(no loopback interfaces found)` when the device has none — a pre report on a fresh device is not an error.

Leave the Output Template fields empty: a Collect Artifacts step stores its rendered script as the step's **Output Source Data** (`output_source_data.script`), and that is where the report lives — the Output Text of a completed Collect Artifacts step stays empty. The [Output Status Template](../../modules/automation_actions.md#output-status-template) is informational only; it reports what was found and never raises an exception:

```jinja
{%- set ifs = data.loopback_interfaces | default([]) -%}
{%- set names = [] -%}
{%- for i in ifs -%}{%- do names.append(i.name | default('?')) -%}{%- endfor -%}
exception: false
message: Loopback report generated for {{ record.device.name }} - {{ names | length }} loopback interface(s){% if names %}: {{ names | join(', ') }}{% else %} (none found){% endif %}.
```

## Step 3 — Create the Diff Action

Create a second [Automation Action](../../modules/automation_actions.md) record:

| Field | Value |
| ----- | ----- |
| Category | ZTPF |
| Type | Diff Step Output |
| Input Parameters | `pre_step_name` and `post_step_name` (one per line) |
| Script | below |

```jinja
step_data:
  diffA:
    step_name: {{input.pre_step_name}}
    path: output_source_data.script
  diffB:
    step_name: {{input.post_step_name}}
    path: output_source_data.script
```

What the payload does:

- `diffA` and `diffB` select two earlier steps in the run — here by `step_name`. Each entry must be named `diffA` (the original) and `diffB` (the new).
- `path: output_source_data.script` selects the text to compare — the rendered report each Collect Artifacts step stored as its Output Source Data. This is the path for report-style steps; `output.text` is the equivalent for steps with rendered text output, such as a Remote CLI show.
- The payload is Jinja-rendered when the step is prepared, so the step names arrive from the step arguments. You could also hard-code the names in the script, or select steps by `step_number`, `action_name`, or `action_uuid` — see [Diff Step Output](../../modules/automation_actions/ztpf/diff_step_output.md) for every supported selector and the optional `include_regex` / `exclude_regex` line filters.

Output Template (Text): `{{ output.diff }}`

The diff result is JSON: a `lines` list plus a `summary` of the changes. In the line entries the symbol marks what happened — `<` the line was removed (pre report only), `>` the line was added (post report only), `|` the line was modified, and a blank symbol means the line is unchanged.

Output Status Template — the default is fine for an informational step:

```jinja
exception: false
message: No exceptions found.
```

## Step 4 — Create the Automation Profile and Add the Steps

Create a record in the [Automation Profiles](../../modules/automation_profiles.md) module:

| Field | Value |
| ----- | ----- |
| Name | `Create Test Loopback with Diff` |
| Description | 1. Report the loopback interfaces from the FortiManager config (pre) · 2. Create the loopback from input via the DeviceDB · 3. Install the Config to the remote device · 4. Report the loopback interfaces from the FortiManager config (post) · 5. Diff the pre and post reports |

Then add five steps with `Add Step`, in this order:

| Seq | Step Name | Action | Step Args |
| --- | --------- | ------ | --------- |
| 1 | Loopback Report (Pre) | Report Loopback Interfaces | — |
| 2 | Create Test Loopback | Create Test Loopback from Input | `input: lo_name: TestLo2, lo_ip: 10.255.254.2/32` |
| 3 | Install DeviceDB | Install Device Config | — |
| 4 | Loopback Report (Post) | Report Loopback Interfaces | — |
| 5 | Diff Pre and Post Config | Diff Loopback Config Change | see below |

Step 5 supplies the two step names the diff action selects:

```yaml
input:
  pre_step_name: Loopback Report (Pre)
  post_step_name: Loopback Report (Post)
```

The names must match the profile's step names exactly — that is how the diff finds the steps. The `(Pre)` and `(Post)` suffixes are what keep the two report steps distinct even though they run the same action with no arguments.

## Step 5 — Run It and Verify

Run the profile on a device — real or model. The framework creates a [Run Group](../../modules/run_groups.md) and materializes one [Device Automation Step](../../modules/device_automation_steps.md) per profile step.

What to check, step by step (outputs below are representative — the exact rows depend on your device):

1. **Loopback Report (Pre)** — the report lists every loopback on the device — not just the ones this example creates. On the device from Example 1 that is `TestLo1`:
2. **Create Test Loopback** — the DeviceDB script ran the rendered config; the status template reports the task ID.
3. **Install DeviceDB** — the install task completes with no errors.
4. **Loopback Report (Post)** — the report now includes the new `TestLo2` row.
5. **Diff Pre and Post Config** — the diff compares the two reports. The only change between them is the new loopback row, so the summary reports one added line:

The pre report:

```
Loopback interfaces on FG1 (from the FortiManager config):
  TestLo1 | 10.255.254.1/32 | Test loopback TestLo1 for FG1.
```

The post report:

```
Loopback interfaces on FG1 (from the FortiManager config):
  TestLo1 | 10.255.254.1/32 | Test loopback TestLo1 for FG1.
  TestLo2 | 10.255.254.2/32 | Test loopback TestLo2 for FG1.
```

The diff:

```json
{
    "lines": [
        { "original": "", "symbol": ">", "modified": "  TestLo2 | 10.255.254.2/32 | Test loopback TestLo2 for FG1." }
    ],
    "summary": {
        "total_lines": 1,
        "total_changes": 1,
        "lines_added": 1,
        "lines_removed": 0,
        "lines_changed": 0
    }
}
```

If the diff shows lines removed or modified that you did not expect, something else changed the device's loopbacks between the two reports — the diff step is what makes that visible.

## Takeaways

- A pre/post report pair around an operation plus one Diff Step Output step is the standard verification pattern — the same shape [Example 3](../example003/example003.md) uses around its create step.
- Reports through an FMG-API Data Source work on real devices **and device models**; a Remote CLI show needs a live FortiGate.
- The diff selects earlier steps by `step_name`, `step_number`, `action_name`, or `action_uuid`, and `path` picks the text to compare — `output_source_data.script` for Collect Artifacts steps, `output.text` for steps with rendered text output.
- Step names in the profile are contract, not decoration: the diff step's arguments reference them exactly.
- The diff result is informational JSON (`lines` with `<`, `>`, `|` symbols, plus a `summary`) — the action's output templates decide how the user sees it.

## Examples in This Series

  * [Example 1 — Create Test Loopback Interface](../example001/example001.md)
  * **Example 2 — Create Test Loopback Interface with Diff Verification**
  * [Example 3 — Create Test Loopback Interface with Auto Incrementing Number](../example003/example003.md)
  * [Example 4 — Create Test Loopback Interface with Inputs from a Spreadsheet](../example004/example004.md)
  * [Example 5 — Create Test Loopback Interface with Inputs from a Static Data Source](../example005/example005.md)

See also: [Diff Step Output](../../modules/automation_actions/ztpf/diff_step_output.md) · [Collect Artifacts](../../modules/automation_actions/ztpf/collect_artifacts.md) · [Automation Actions](../../modules/automation_actions.md) · [Device Automation Steps](../../modules/device_automation_steps.md)
