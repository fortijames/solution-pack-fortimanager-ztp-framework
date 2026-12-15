| [Home](../../../README.md) / [Usage](../../usage.md) / [Examples](../../usage.md#example-solutions-and-techniques) |
|----------------------------------------------------------------------------------------------------------------------|

# Example 5 — Create Test Loopback Interface with Inputs from a Static Data Source

This example builds on [Example 4](../example004/example004.md) — the records are tagged `SingleLo`. The flow is the same — pre report, auto-incrementing create, install, post report — but instead of the spreadsheet lookup step there is a **Static Data source** holding the values, linked on the template the create action renders. The data is stored once and serves every device — nothing is written per device, and there are no metadata records and no lookup step.

Prerequisite: build the records from [Example 3](../example003/example003.md) first — the Data Sources, Report, and Install actions are reused unchanged.

## What You Will Build

| Module | Record | Purpose |
| ------ | ------ | ------- |
| [Data Sources](../../modules/data_sources.md) | Loopback Inputs - Static | Static Data holding `lo_name` and `lo_supernet` once, for all devices |
| [Templates](../../modules/templates.md) | Create Next Test Loopback Interface from Data Source | Same auto-increment as Example 3, reading the values from the data source |
| [Automation Actions](../../modules/automation_actions.md) | Create Test Loopback from Data Source with Template | DeviceDB Script that renders the template carrying the static data source |
| Reused from Examples 2–3 | Allowaccess, Get Test Loopback Interfaces, Report Loopback Interfaces, Install Device Config | Unchanged |
| [Automation Profiles](../../modules/automation_profiles.md) | Create Loopback from Static Data | Orders the four steps and runs them per device |

![example 5 build overview](./example005.png)

*The build at a glance: one Static Data source feeds the template the create action renders — no lookup step, no per-device data — and the profile stays Example 3's four steps.*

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
| Data Sources | link `Allowaccess for Loopbacks - JSON Input`, `Get Test Loopback Interfaces` (as in Example 3), and `Loopback Inputs - Static` |

Link all three sources on the **template** — including `Loopback Inputs - Static`. A template-bearing action renders with the template's linked Data Sources at run time; a source linked only on the action is visible while the step prepares but absent when the script renders. The first build of this example linked the static source on the action only — `data.loopback_inputs` came back empty at render and the run created an interface named `1` with no address.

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
| Metadata Sources | leave empty — the Data Sources belong on the template |

The action itself carries no Data Sources: its `{{template}}` script renders from the template's linked sources, and the three sources linked there (`allowaccess_loopbacks`, `testloints`, `loopback_inputs`) all arrive in the render as `data.<datakey>`. The action's own Metadata Sources are only collected into the prepare-time snapshot of the render context — the run-time render reads the template's links.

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
| 2 | Create Next SingleLo Interface | Create Test Loopback from Data Source with Template | see below |
| 3 | Install DeviceDB | Install Device Config | — |
| 4 | Loopback Report (Post) | Report Loopback Interfaces | — |

The create step carries one cosmetic argument:

```yaml
input:
  lo_name: SingleLo
```

The template reads its values from the data source, not from step args — `lo_name` is there purely to satisfy the auto-args generator: the `Get Test Loopback Interfaces` source declares `lo_name` as an Input Parameter, and a step whose declared input has no value is held at `Input Needed` and passed over by the run queue. Supplying the value keeps the create step out of that path. (Step arguments are rendered before any Data Source runs, so `data.<datakey>` is never available in step args — values from a data source belong in the action or template render. In [Example 4](../example004/example004.md) the create step could read `record.metadata.*` because Device Metadata is fetched fresh for every step — a data source is not.)

## Step 5 — Run It and Verify

Run the profile on a device. The framework creates a [Run Group](../../modules/run_groups.md) and materializes one [Device Automation Step](../../modules/device_automation_steps.md) per profile step.

What to check, step by step (report contents are representative — the exact rows depend on your device):

1. **Loopback Report (Pre)** — the report lists every loopback on the device, including ones the example didn't create; a fresh device renders `(no loopback interfaces found)`.
2. **Create Next SingleLo Interface** — the DeviceDB script ran the rendered config with the next free ID, driven entirely by the static data source.
3. **Install DeviceDB** — the install task completes with no errors.
4. **Loopback Report (Post)** — the report now includes the new `SingleLo<n>` row with its address and description.

Run the profile on a different device and it behaves identically — same values, no per-device setup. Change the `Loopback Inputs - Static` record and every device picks up the new values on the next run.

## Takeaways

- A Static Data source is a shared constant: stored once, linked on the template that needs it, read by every device as `data.<datakey>`.
- No lookup step and no metadata writes — the profile is exactly Example 3's four steps, with a template variant that reads `data` instead of `input`.
- A template-bearing action renders at run time with the **template's** linked Data Sources as `data.<datakey>` — a source linked only on the action is missing from that render. Step arguments cannot read `data.*` either way — they render before the sources run.
- Choose per-device data ([Example 4](../example004/example004.md)) when devices differ; choose a shared source like this one when they do not.

## Examples in This Series

  * [Example 1 — Create Test Loopback Interface](../example001/example001.md)
  * [Example 2 — Create Test Loopback Interface with Diff Verification](../example002/example002.md)
  * [Example 3 — Create Test Loopback Interface with Auto Incrementing Number](../example003/example003.md)
  * [Example 4 — Create Test Loopback Interface with Inputs from a Spreadsheet](../example004/example004.md)
  * **Example 5 — Create Test Loopback Interface with Inputs from a Static Data Source**

See also: [Static Data](../../modules/data_sources/static_data.md) · [Templates](../../modules/templates.md) · [Automation Actions](../../modules/automation_actions.md) · [Automation Profiles](../../modules/automation_profiles.md)
