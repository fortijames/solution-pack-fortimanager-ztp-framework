| [Home](../../../README.md) / [Usage](../../usage.md) / [Examples](../../usage.md#example-solutions-and-techniques) |
|----------------------------------------------------------------------------------------------------------------------|

# Example 4 — Create Test Loopback Interface with Inputs from a Spreadsheet

This example builds on [Example 3](../example003/example003.md) — the records are tagged `SingleLo`. The flow is the same — pre report, auto-incrementing create, install, post report — but this time the **inputs come from a spreadsheet**: a first step looks up the device's row in a spreadsheet attachment and stores what it finds on the device as a [Device Metadata](../../modules/device_metadata.md) record. The remaining steps read the values from there, and the profile's step arguments no longer carry the inputs.

Prerequisite: build the records from [Example 3](../example003/example003.md) first — the Data Sources, Template, and Create/Report/Install actions are reused unchanged.

## What You Will Build

| Module | Record | Purpose |
| ------ | ------ | ------- |
| Attachment | `loopback_inputs.xlsx` | One row per device with the inputs for that device |
| [Data Sources](../../modules/data_sources.md) | Loopback Inputs from Spreadsheet | Spreadsheet Attachments source that finds the device's row |
| [Automation Actions](../../modules/automation_actions.md) | Find Loopback Inputs in Spreadsheet | Runs the lookup and writes the result into Device Metadata |
| Reused from Examples 2–3 | Allowaccess, Get Test Loopback Interfaces, Template, Create/Report/Install actions | Unchanged |
| [Automation Profiles](../../modules/automation_profiles.md) | Create Loopback from Spreadsheet Inputs | Orders the five steps and runs them per device |

![example 4 build overview](./example004.png)

*The build at a glance: the first step reads the device's row from the spreadsheet and stores it as a Device Metadata record; the create step reads its inputs from that record, and the pre and post reports need none.*

## Step 1 — Prepare the Spreadsheet

Build a workbook with four columns — the `key` and `value` pair, plus both of the inputs the previous examples supplied as step arguments — and one row per device:

| key | value | lo_name | lo_supernet |
| --- | ----- | ------- | ----------- |
| FG1 | Change 4711 | SingleLo | 10.255.255.0/24 |
| FG2 | Change 4712 | SingleLo | 10.255.255.0/24 |

- `key` — the FortiSOAR device name. The lookup filters on this column, so each device finds its own row.
- `value` — a free value carried along for the device; use it for whatever the row should remember, for example a change ticket.
- `lo_name` and `lo_supernet` — the same two inputs Example 3 passed as step args.

Upload the file as an attachment in FortiSOAR with the attachment type `Metadata`. The Spreadsheet Attachments runner searches Metadata attachments by file name.

## Step 2 — Create the Data Source

Create a record in the [Data Sources](../../modules/data_sources.md) module:

| Field | Value |
| ----- | ----- |
| Name | `Loopback Inputs from Spreadsheet` |
| Type | Spreadsheet Attachments |
| Data Key | `loopback_inputs` |

Script payload:

```yaml
filename: loopback_inputs.xlsx
filter:
  column: key
  value: "{{ record.device.name }}"
```

What the script does:

- `filename` selects the attachment — the runner finds it by name.
- `filter` keeps the rows where the `key` column equals this device's name. The matching rows are merged into one object.

The result is stored under the Data Key, so any script rendering for this device can read the row as `data.loopback_inputs`:

```json
{
  "key": "FG1",
  "value": "Change 4711",
  "lo_name": "SingleLo",
  "lo_supernet": "10.255.255.0/24"
}
```

Use the test wizard on the record — `Get Metadata Source Data on Device` — to confirm the source returns the expected row for a selected device before moving on.

## Step 3 — Create the Lookup Action

Create a record in the [Automation Actions](../../modules/automation_actions.md) module:

| Field | Value |
| ----- | ----- |
| Category | ZTPF |
| Type | Collect Artifacts |
| Metadata Sources | link `Loopback Inputs from Spreadsheet` |
| Script | below |

```jinja
Loopback inputs found for {{record.device.name}}:
- key: {{ data.loopback_inputs.key }}
- value: {{ data.loopback_inputs.value }}
- lo_name: {{ data.loopback_inputs.lo_name }}
- lo_supernet: {{ data.loopback_inputs.lo_supernet }}
```

The action runs the rendered script and stores it as the step's Output Source Data (`output_source_data.script`) — it never touches the device. The point of the step is the **Output to Metadata Record Template** field:

```jinja
loopback_inputs:
  key: {{ data.loopback_inputs.key }}
  value: {{ data.loopback_inputs.value }}
  lo_name: {{ data.loopback_inputs.lo_name }}
  lo_supernet: {{ data.loopback_inputs.lo_supernet }}
```

How the metadata write works:

- When the step finishes, the template is rendered with the same context the action had — including `data.loopback_inputs` — and read as YAML.
- Each top-level entry becomes a [Device Metadata](../../modules/device_metadata.md) record on the device: the entry key is the record's Name and the entry value is its value. A mapping value becomes a JSON-type record; a plain string becomes a Text-type record.
- Here that is exactly one JSON record per device named `loopback_inputs`, holding what was found in the spreadsheet.
- Re-running the step updates the same record — metadata records are matched by name on the device.

## Step 4 — Create the Automation Profile and Add the Steps

Create a record in the [Automation Profiles](../../modules/automation_profiles.md) module:

| Field | Value |
| ----- | ----- |
| Name | `Create Loopback from Spreadsheet Inputs` |
| Description | 1. Find the device's inputs in the spreadsheet and store them as Device Metadata · 2. Report the loopback interfaces from the FortiManager config (pre) · 3. Create the next SingleLo interface via the DeviceDB · 4. Install the Config to the remote device · 5. Report the loopback interfaces from the FortiManager config (post) |

Then add five steps with `Add Step`, in this order:

| Seq | Step Name | Action | Step Args |
| --- | --------- | ------ | --------- |
| 1 | Find Loopback Inputs | Find Loopback Inputs in Spreadsheet | — |
| 2 | Loopback Report (Pre) | Report Loopback Interfaces | — |
| 3 | Create Next SingleLo Interface | Create Test Loopback from Input with Template | see below |
| 4 | Install DeviceDB | Install Device Config | — |
| 5 | Loopback Report (Post) | Report Loopback Interfaces | — |

Step arguments are Jinja-rendered when the step is prepared, so they can pull the values straight from the metadata record the first step just wrote. The create step (3) uses the arguments below — the [Template](../../modules/templates.md) from Example 3 is reused unchanged, because `input.lo_name` and `input.lo_supernet` still exist; they are simply filled from `record.metadata.loopback_inputs` instead of typed text:

```yaml
input:
  lo_name: "{{ record.metadata.loopback_inputs.lo_name }}"
  lo_supernet: "{{ record.metadata.loopback_inputs.lo_supernet }}"
config:
  render_script_on_preparing: true
```

The report steps (2 and 5) need no arguments at all — they read the device's loopbacks from the FortiManager config, not from the step inputs. The create step's arguments are also a safety net: if the lookup step did not produce the metadata record, the rendered argument comes back empty and the framework holds the step at `Input Needed` instead of running with a broken payload.

## Step 5 — Run It and Verify

Run the profile on a device. The framework creates a [Run Group](../../modules/run_groups.md) and materializes one [Device Automation Step](../../modules/device_automation_steps.md) per profile step.

What to check, step by step (report contents are representative — the exact rows depend on your device):

1. **Find Loopback Inputs** — the step's Output Source Data holds the rendered lookup report, and the device now has a `loopback_inputs` JSON metadata record. Open the device record and check its Metadata: name `loopback_inputs`, type JSON, value `{"key": "FG1", "value": "Change 4711", "lo_name": "SingleLo", "lo_supernet": "10.255.255.0/24"}`.
2. **Loopback Report (Pre)** — the report lists every loopback on the device, including ones the example didn't create; a fresh device renders `(no loopback interfaces found)`.
3. **Create Next SingleLo Interface** — the DeviceDB script ran the rendered config with the next free ID, driven by the metadata values.
4. **Install DeviceDB** — the install task completes with no errors.
5. **Loopback Report (Post)** — the report now includes the new `SingleLo<n>` row with its address and description.

Every device reads its own row from the same workbook — the spreadsheet is the single place to edit per-device inputs, and the metadata record keeps the values with the device for any other template or action that reads `record.metadata.loopback_inputs`.

## Takeaways

- A spreadsheet is a bulk per-device input: one workbook, one row per device, found by filtering the `key` column on the device name.
- The lookup step turns the found row into one JSON Device Metadata record per device — persistent values that outlive the run and are visible as `record.metadata.<name>`.
- Step arguments are Jinja-rendered, so steps can read `record.metadata.<name>` — the rest of the profile stays exactly as Example 3 built it.
- The values now live per device. [Example 5](../example005/example005.md) shows the opposite trade: one shared data source, stored once.

## Examples in This Series

  * [Example 1 — Create Test Loopback Interface](../example001/example001.md)
  * [Example 2 — Create Test Loopback Interface with Diff Verification](../example002/example002.md)
  * [Example 3 — Create Test Loopback Interface with Auto Incrementing Number](../example003/example003.md)
  * **Example 4 — Create Test Loopback Interface with Inputs from a Spreadsheet**
  * [Example 5 — Create Test Loopback Interface with Inputs from a Static Data Source](../example005/example005.md)

See also: [Spreadsheet Attachments](../../modules/data_sources/spreadsheet_attachments.md) · [Device Metadata](../../modules/device_metadata.md) · [Collect Artifacts](../../modules/automation_actions/ztpf/collect_artifacts.md) · [Automation Profiles](../../modules/automation_profiles.md)
