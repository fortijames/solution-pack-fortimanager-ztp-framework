| [Home](../../../README.md) / [Usage](../../usage.md) / [Examples](../../usage.md#example-solutions-and-techniques) |
|----------------------------------------------------------------------------------------------------------------------|

# Example 5 — Create Test Loopback Interface with Inputs from a Static Data Source

This example builds on [Example 4](../example004/example004.md) — the records are tagged `SingleLo`. The flow is the same — pre report, auto-incrementing create, install, post report — but instead of the spreadsheet lookup step there is a **Static Data source** holding the values, linked straight to the action that needs the variable. The data is stored once and serves every device — nothing is written per device, and there are no metadata records and no lookup step.

Prerequisite: build the records from [Example 3](../example003/example003.md) first — the Data Sources, Report, and Install actions are reused unchanged.

## What You Will Build

| Module | Record | Purpose |
| ------ | ------ | ------- |
| [Data Sources](../../modules/data_sources.md) | Loopback Inputs - Static | Static Data holding `lo_name` and `lo_supernet` once, for all devices |
| [Templates](../../modules/templates.md) | Create Next Test Loopback Interface from Data Source | Same auto-increment as Example 3, reading the values from the data source |
| [Automation Actions](../../modules/automation_actions.md) | Create Test Loopback from Data Source with Template | DeviceDB Script linked to the static data source |
| Reused from Examples 2–3 | Allowaccess, Get Test Loopback Interfaces, Report Loopback Interfaces, Install Device Config | Unchanged |
| [Automation Profiles](../../modules/automation_profiles.md) | Create Loopback from Static Data | Orders the four steps and runs them per device |

![example 5 build overview](./example005.png)

*The build at a glance: one Static Data source feeds the create action directly — no lookup step, no per-device data — and the profile stays Example 3's four steps.*

## Step 1 — Create the Data Source

Create a record in the [Data Sources](../../modules/data_sources.md) module:

| Field | Value |
| ----- | ----- |
| Name | `Loopback Inputs - Static` |
| Type | Static Data |
| Data Key | `loopback_inputs` |

Script payload:

```yaml
lo_name: SingleLo
lo_supernet: 10.255.255.0/24
```

The rendered result is stored whole under the Data Key, so any script rendering for this device can read `data.loopback_inputs.lo_name` and `data.loopback_inputs.lo_supernet`. There is one record for the whole system — no rows per device, no attachments, no per-device copies. Editing the record changes the inputs for every device that runs the profile.

## Step 2 — Create the Template

Create a record in the [Templates](../../modules/templates.md) module. It is the template from [Example 3](../example003/example003.md) with one change: the values come from `data.loopback_inputs` instead of `input.*`, so the template needs no Input Parameters.

| Field | Value |
| ----- | ----- |
| Name | `Create Next Test Loopback Interface from Data Source` |
| Output Type | Text |
| Input Parameters | — none — the values come from the data source |
| Data Sources | link `Allowaccess for Loopbacks - JSON Input` and `Get Test Loopback Interfaces` (as in Example 3) |

Script payload:

```jinja
{%- set lo = data.loopback_inputs -%}
{%- set net = lo.lo_supernet -%}
{%- set max = {"id":0} -%}
{%- for i in data.testloints -%}
  {%- set c = i.name | regex_replace("\D", "") -%}
  {%- if c and c|int > max.id -%}
    {%- do max.update({"id":c|int}) -%}
  {%- endif -%}
{%- endfor -%}

config system interface
  edit {{lo.lo_name}}{{max.id+1}}
    set vdom root
    set type loopback
    {%- if net %}
    set ip {{net | ipaddr(max.id+1) | ipaddr('address') }}/32
    {%- endif %}
    set allowaccess {{data.allowaccess_loopbacks|join(" ")}}
    set description "Test Loopback {{lo.lo_name}} for {{record.device.name}}."
  next
end
```

Fill in the Example Jinja Vars and Example Output fields on the record so the render can be tested from the record itself. Notice there is no `input` section — the values arrive through `data`:

```json
{
  "data": {
    "testloints": [ { "ip": ["10.255.255.1", "255.255.255.255"], "oid": 170, "name": "SingleLo1", "vdom": [] } ],
    "allowaccess_loopbacks": ["ssh", "https"],
    "loopback_inputs": { "lo_name": "SingleLo", "lo_supernet": "10.255.255.0/24" }
  },
  "record": { "device": { "name": "FG1", "adom": "Demo76" } }
}
```

Example output:

```
config system interface
  edit SingleLo2
    set vdom root
    set type loopback
    set ip 10.255.255.2/32
    set allowaccess ssh https
    set description "Test Loopback SingleLo for FG1."
  next
end
```

## Step 3 — Create the Action

Create a record in the [Automation Actions](../../modules/automation_actions.md) module:

| Field | Value |
| ----- | ----- |
| Category | FortiManager |
| Type | DeviceDB Script |
| Script | `{{template}}` |
| Template | link `Create Next Test Loopback Interface from Data Source` |
| Metadata Sources | link `Loopback Inputs - Static` |

This is where the user of the variable assigns the data: the **Metadata Sources** field on the action links the static source, so `data.loopback_inputs` is available while the action renders its `{{template}}`. The template's own sources (`testloints`, `allowaccess_loopbacks`) stay linked to the template as in Example 3 — whether a source is linked to the action or the template, its data arrives in the render as `data.<datakey>`; link it where it reads best.

## Step 4 — Create the Automation Profile and Add the Steps

Create a record in the [Automation Profiles](../../modules/automation_profiles.md) module:

| Field | Value |
| ----- | ----- |
| Name | `Create Loopback from Static Data` |
| Description | 1. Report the loopback interfaces from the FortiManager config (pre) · 2. Create the next SingleLo interface via the DeviceDB from the static data source · 3. Install the Config to the remote device · 4. Report the loopback interfaces from the FortiManager config (post) |

Then add four steps with `Add Step`, in this order:

| Seq | Step Name | Action | Step Args |
| --- | --------- | ------ | --------- |
| 1 | Loopback Report (Pre) | Report Loopback Interfaces | — |
| 2 | Create Next SingleLo Interface | Create Test Loopback from Data Source with Template | — |
| 3 | Install DeviceDB | Install Device Config | — |
| 4 | Loopback Report (Post) | Report Loopback Interfaces | — |

No step needs arguments: the create step's values come from the static data source at render time, and the report steps read the device's loopbacks from the FortiManager config. One timing note worth keeping: step arguments are rendered before the action's Data Sources run, so `data.<datakey>` is not available in step args — values that come from a data source belong in the action or template render. (In [Example 4](../example004/example004.md) the create step's args could read `record.metadata.*` because Device Metadata is fetched fresh for every step — a data source is not.)

## Step 5 — Run It and Verify

Run the profile on a device. The framework creates a [Run Group](../../modules/run_groups.md) and materializes one [Device Automation Step](../../modules/device_automation_steps.md) per profile step.

What to check, step by step (report contents are representative — the exact rows depend on your device):

1. **Loopback Report (Pre)** — the report lists the loopbacks the device already has; a fresh device renders `(no loopback interfaces found)`.
2. **Create Next SingleLo Interface** — the DeviceDB script ran the rendered config with the next free ID, driven entirely by the static data source.
3. **Install DeviceDB** — the install task completes with no errors.
4. **Loopback Report (Post)** — the report now includes the new `SingleLo<n>` row with its address and description.

Run the profile on a different device and it behaves identically — same values, no per-device setup. Change the `Loopback Inputs - Static` record and every device picks up the new values on the next run.

## Takeaways

- A Static Data source is a shared constant: stored once, linked to the action that needs it, read by every device as `data.<datakey>`.
- No lookup step and no metadata writes — the profile is exactly Example 3's four steps, with a template variant that reads `data` instead of `input`.
- Data sources linked to the action or to the template both land in the render as `data.<datakey>`; step arguments, however, cannot read `data.*` — they render before the sources run.
- Choose per-device data ([Example 4](../example004/example004.md)) when devices differ; choose a shared source like this one when they do not.

## Examples in This Series

  * [Example 1 — Create Test Loopback Interface](../example001/example001.md)
  * [Example 2 — Create Test Loopback Interface with Diff Verification](../example002/example002.md)
  * [Example 3 — Create Test Loopback Interface with Auto Incrementing Number](../example003/example003.md)
  * [Example 4 — Create Test Loopback Interface with Inputs from a Spreadsheet](../example004/example004.md)
  * **Example 5 — Create Test Loopback Interface with Inputs from a Static Data Source**

See also: [Static Data](../../modules/data_sources/static_data.md) · [Templates](../../modules/templates.md) · [Automation Actions](../../modules/automation_actions.md) · [Automation Profiles](../../modules/automation_profiles.md)
