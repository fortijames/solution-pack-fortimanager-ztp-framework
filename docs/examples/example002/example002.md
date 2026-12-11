| [Home](../../../README.md) / [Usage](../../usage.md) / [Examples](../../usage.md#example-solutions-and-techniques) |
|----------------------------------------------------------------------------------------------------------------------|

# Example 2 — Create Test Loopback Interface with Diff Verification

This example builds on [Example 1](../example001/example001.md) — the records are tagged `TestLo`. It creates a loopback interface from step input and installs it exactly as Example 1 does, but adds a **pre show**, a **post show**, and a [Diff Step Output](../../modules/automation_actions/ztpf/diff_step_output.md) step that compares the two shows and proves the loopback landed on the device.

Prerequisite: build the records from [Example 1](../example001/example001.md) first — the Create and Install actions are reused unchanged.

## What You Will Build

| Module | Record | Purpose |
| ------ | ------ | ------- |
| [Automation Actions](../../modules/automation_actions.md) | Create Test Loopback from Input | Reused from Example 1 — DeviceDB Script that renders the CLI config from the step input |
| [Automation Actions](../../modules/automation_actions.md) | Install Device Config | Reused from Example 1 — installs the DeviceDB changes to the device |
| [Automation Actions](../../modules/automation_actions.md) | Show Interface Config | Remote CLI Script that shows the interface config on the device |
| [Automation Actions](../../modules/automation_actions.md) | Diff Loopback Config Change | ZTPF Diff Step Output that diffs the pre and post show outputs |
| [Automation Profiles](../../modules/automation_profiles.md) | Create Test Loopback with Diff | Orders the five steps and runs them per device |

![example 2 build overview](./example002.png)

*The build at a glance: the pre and post shows bracket the create and install, and the diff step compares the two show outputs to prove the loopback landed.*

## Step 1 — Create the Show Action

Create a record in the [Automation Actions](../../modules/automation_actions.md) module:

| Field | Value |
| ----- | ----- |
| Category | FortiManager |
| Type | Remote CLI Script |
| Input Parameters | `interface_name` |
| Script | below |

```jinja
show system interface | grep -f {{input.interface_name}}
```

The script runs on the device through the Manager and returns the interface configuration that matches the name.

Output Template (Text): `{{ output.log.content }}`

Output Template (Markdown):

````jinja
Script results for **{{record.device.name}}** from **Task ID {{output.log.log_id}}**:

```
{{output.log.content}}
```
````

Output Status Template — the simple case:

```jinja
exception: false
message: No exceptions found.
```

A pre show that finds nothing is not a failure — an empty result is exactly what you expect before the loopback exists, so the simple status template is correct here.

## Step 2 — Create the Diff Action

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
    path: output.text
  diffB:
    step_name: {{input.post_step_name}}
    path: output.text
```

What the payload does:

- `diffA` and `diffB` select two earlier steps in the run — here by `step_name`. Each entry must be named `diffA` (the original) and `diffB` (the new).
- `path: output.text` selects the step field to compare — the Output Text each show step produced.
- The payload is Jinja-rendered when the step is prepared, so the step names arrive from the step arguments. You could also hard-code the names in the script, or select steps by `step_number`, `action_name`, or `action_uuid` — see [Diff Step Output](../../modules/automation_actions/ztpf/diff_step_output.md) for every supported selector and the optional `include_regex` / `exclude_regex` line filters.

Output Template (Text): `{{ output.diff }}`

The diff result is JSON: a `lines` list plus a `summary` of the changes. In the line entries the symbol marks what happened — `<` the line was removed (pre show only), `>` the line was added (post show only), `|` the line was modified, and a blank symbol means the line is unchanged.

Output Status Template — the default is fine for an informational step:

```jinja
exception: false
message: No exceptions found.
```

## Step 3 — Create the Automation Profile and Add the Steps

Create a record in the [Automation Profiles](../../modules/automation_profiles.md) module:

| Field | Value |
| ----- | ----- |
| Name | `Create Test Loopback with Diff` |
| Description | 1. Show the interface config before · 2. Create the loopback from input via the DeviceDB · 3. Install the Config to the remote device · 4. Show the interface config after · 5. Diff the pre and post shows |

Then add five steps with `Add Step`, in this order:

| Seq | Step Name | Action | Step Args |
| --- | --------- | ------ | --------- |
| 1 | Show Loopback Config (Pre) | Show Interface Config | `input: interface_name: TestLo2` |
| 2 | Create Test Loopback | Create Test Loopback from Input | `input: lo_name: TestLo2, lo_ip: 10.255.254.2/32` |
| 3 | Install DeviceDB | Install Device Config | — |
| 4 | Show Loopback Config (Post) | Show Interface Config | `input: interface_name: TestLo2` |
| 5 | Diff Pre and Post Config | Diff Loopback Config Change | see below |

Step 5 supplies the two step names the diff action selects:

```yaml
input:
  pre_step_name: Show Loopback Config (Pre)
  post_step_name: Show Loopback Config (Post)
```

The names must match the profile's step names exactly — that is how the diff finds the steps. The `(Pre)` and `(Post)` suffixes are what keep the two show steps distinct even though they run the same action with the same arguments.

## Step 4 — Run It and Verify

Run the profile on a device. The framework creates a [Run Group](../../modules/run_groups.md) and materializes one [Device Automation Step](../../modules/device_automation_steps.md) per profile step.

What to check, step by step:

1. **Show Loopback Config (Pre)** — the output is empty: `TestLo2` does not exist yet.
2. **Create Test Loopback** — the DeviceDB script ran the rendered config; the status template reports the task ID.
3. **Install DeviceDB** — the install task completes with no errors.
4. **Show Loopback Config (Post)** — the output now shows the `TestLo2` interface block with its address and allowaccess settings.
5. **Diff Pre and Post Config** — the diff compares the two shows. With an empty pre show every line is an addition, so the summary reports the interface block as added lines:

```json
{
    "lines": [
        { "original": "", "symbol": ">", "modified": "config system interface" },
        { "original": "", "symbol": ">", "modified": "    edit \"TestLo2\"" },
        { "original": "", "symbol": ">", "modified": "        set vdom root" },
        { "original": "", "symbol": ">", "modified": "        set type loopback" },
        { "original": "", "symbol": ">", "modified": "        set ip 10.255.254.2 255.255.255.255" },
        { "original": "", "symbol": ">", "modified": "        set allowaccess ssh https" },
        { "original": "", "symbol": ">", "modified": "    next" },
        { "original": "", "symbol": ">", "modified": "end" }
    ],
    "summary": {
        "total_lines": 8,
        "total_changes": 8,
        "lines_added": 8,
        "lines_removed": 0,
        "lines_changed": 0
    }
}
```

If the diff shows lines removed or modified that you did not expect, something else changed the interface between the two shows — the diff step is what makes that visible.

## Takeaways

- A pre/post show pair around an operation plus one Diff Step Output step is the standard verification pattern — the same shape [Example 3](../example003/example003.md) uses around its create step.
- The diff selects earlier steps by `step_name`, `step_number`, `action_name`, or `action_uuid`, and `path` picks the step field to compare — `output.text` for CLI output.
- Step names in the profile are contract, not decoration: the diff step's arguments reference them exactly.
- The diff result is informational JSON (`lines` with `<`, `>`, `|` symbols, plus a `summary`) — the action's output templates decide how the user sees it.

## Examples in This Series

  * [Example 1 — Create Test Loopback Interface](../example001/example001.md)
  * **Example 2 — Create Test Loopback Interface with Diff Verification**
  * [Example 3 — Create Test Loopback Interface with Auto Incrementing Number](../example003/example003.md)
  * [Example 4 — Create Test Loopback Interface with Inputs from a Spreadsheet](../example004/example004.md)
  * [Example 5 — Create Test Loopback Interface with Inputs from a Static Data Source](../example005/example005.md)

See also: [Diff Step Output](../../modules/automation_actions/ztpf/diff_step_output.md) · [Automation Actions](../../modules/automation_actions.md) · [Device Automation Steps](../../modules/device_automation_steps.md)
