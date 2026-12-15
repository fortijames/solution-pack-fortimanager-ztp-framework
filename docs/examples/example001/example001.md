| [Home](../../../README.md) / [Usage](../../usage.md) / [Examples](../../usage.md#example-solutions-and-techniques) |
|----------------------------------------------------------------------------------------------------------------------|

# Example 1 — Create Test Loopback Interface

This is the smallest complete automation the framework can run — the records are tagged `TestLo`. It creates one loopback interface on a FortiGate through FortiManager from a **name** and an **IP** supplied as step input, then installs the change to the device. There are no report steps, no diff, and no auto-increment: just create the loopback and run the install config.

Prerequisite: work through checklist steps 1 and 2 of the [Usage](../../usage.md) guide first — a connected Manager and at least one device you can experiment on (real or model).

## What You Will Build

| Module | Record | Purpose |
| ------ | ------ | ------- |
| [Automation Actions](../../modules/automation_actions.md) | Create Test Loopback from Input | DeviceDB Script that renders the CLI config from the step input and runs it on the device Device DB |
| [Automation Actions](../../modules/automation_actions.md) | Install Device Config | Installs the DeviceDB changes to the device |
| [Automation Profiles](../../modules/automation_profiles.md) | Create Test Loopback | Orders the two steps and runs them per device |

No [Data Sources](../../modules/data_sources.md) and no [Templates](../../modules/templates.md) are needed yet — the payload is small enough to live in the action itself. The later examples in this series add each building block on top of this one.

![example 1 build overview](./example001.png)

*The build at a glance: a two-step profile — the create step renders the CLI from its arguments, the install step pushes the DeviceDB change onto the device.*

## Step 1 — Create the Automation Actions

Each [Automation Action](../../modules/automation_actions.md) wraps a payload with the mechanics of running it, plus the output templates and the status template that decide whether the step worked.

### 1.1 DeviceDB Script action — `Create Test Loopback from Input`

| Field | Value |
| ----- | ----- |
| Category | FortiManager |
| Type | DeviceDB Script |
| Input Parameters | `lo_name` and `lo_ip` (one per line) |
| Script | below |

```jinja
config system interface
  edit {{input.lo_name}}
    set vdom root
    set type loopback
    set ip {{input.lo_ip}}
    set allowaccess ssh https
    set description "Test loopback {{input.lo_name}} for {{record.device.name}}."
  next
end
```

What the script does:

- Renders an `edit` block for the loopback using the two inputs — `input.lo_name` is the full interface name (there is no auto-increment in this example) and `input.lo_ip` is the complete address.
- Reads `record.device.name` from the device context, so the description names the device the step ran on.
- Hardcodes `set allowaccess ssh https` to keep the example small — [Example 3](../example003/example003.md) shows how to make that data-driven with a Data Source.

The payload is Jinja-rendered per device at run time; the values in `input.*` come from the step arguments.

Output Template (Text):

```
{{ output.log.content }}
```

Output Status Template:

```jinja
{% if output.task.error or 'fail' in output.log.content|lower or 'error' in output.log.content|lower %}
exception: true
message: "Script may have failed on {{ record.device.name }} (Task {{ output.task.task_id }}): {{ output.log.content | trim }}"
{% else %}
exception: false
message: "Script completed successfully on {{ record.device.name }} (Task {{ output.task.task_id }}): {{ output.task.msg }}"
{% endif %}
```

The status template is what turns raw output into a step result: `exception: true` flags the step as failed and stops the run unless the step is configured to continue with an exception.

### 1.2 Install Device Config action — `Install Device Config`

| Field | Value |
| ----- | ----- |
| Category | FortiManager |
| Type | Install Device Config |
| Script | `{{template}}` (no Template linked — this action drives the install itself) |

This action takes no inputs and no template: it installs the DeviceDB changes created by earlier steps in the run.

Output Template (Text): `{{ output.task.msg }}`

Output Status Template — checking the install task for errors and failed lines:

```jinja
{% set err_count = output.task.task_data.num_err | default(0) %}
{% set failed_lines = output.task.task_data.line | selectattr('state', 'ne', 'done') | list %}
{% if output.task.error or err_count > 0 or failed_lines %}
exception: true
message: "Install task {{ output.task.task_id }} reported problems for {{ record.device.name }}: {{ output.task.msg }}"
{% else %}
exception: false
message: No exceptions found. Task {{ output.task.task_id }} completed OK for {{ record.device.name }}.
{% endif %}
```

## Step 2 — Create the Automation Profile and Add the Steps

Create a record in the [Automation Profiles](../../modules/automation_profiles.md) module:

| Field | Value |
| ----- | ----- |
| Name | `Create Test Loopback` |
| Description | 1. Create the loopback interface from input via the DeviceDB · 2. Install the Config to the remote device |

Then add two steps with `Add Step`, in this order:

| Seq | Step Name | Action | Step Args |
| --- | --------- | ------ | --------- |
| 1 | Create Test Loopback | Create Test Loopback from Input | see below |
| 2 | Install DeviceDB | Install Device Config | — |

Step arguments are stored on the step as YAML with an `input` section and an optional `config` section. Step 1 (`Create Test Loopback`) supplies the action's two inputs:

```yaml
input:
  lo_name: TestLo1
  lo_ip: 10.255.254.1/32
```

The `input` section becomes `input.lo_name` and `input.lo_ip` inside the action script. Step 2 needs no arguments — the install action acts on the device directly.

## Step 3 — Run It and Verify

Run the profile on a device. The framework creates a [Run Group](../../modules/run_groups.md) and materializes one [Device Automation Step](../../modules/device_automation_steps.md) per profile step, each holding the final payload it ran and the output produced.

What to check, step by step:

1. **Create Test Loopback** — the DeviceDB script ran the rendered `config system interface` payload; the output text shows the script log and the status template reports success with the task ID.
2. **Install DeviceDB** — the install task completes with no errors, and the loopback is now on the device. Verify on the FortiGate (or the model device) with `show system interface TestLo1` if you want to see it.

Run the profile again with the same step args and you will try to create `TestLo1` a second time — the Manager rejects a duplicate interface name. That is exactly the problem [Example 3](../example003/example003.md) solves with auto-increment.

## Takeaways

- An action with an inline payload and two input parameters is a complete building block — no Data Sources, no Template, no data records.
- Step arguments carry `input:` values into the action script; `record.*` carries the device context.
- The profile is just the ordered list of steps; the run lives in Run Groups and Device Automation Steps.
- A DeviceDB Script step changes the device's configuration in the Manager's Device DB — an Install step is what pushes it onto the device.

## Examples in This Series

  * **Example 1 — Create Test Loopback Interface**
  * [Example 2 — Create Test Loopback Interface with Diff Verification](../example002/example002.md)
  * [Example 3 — Create Test Loopback Interface with Auto Incrementing Number](../example003/example003.md)
  * [Example 4 — Create Test Loopback Interface with Inputs from a Spreadsheet](../example004/example004.md)
  * [Example 5 — Create Test Loopback Interface with Inputs from a Static Data Source](../example005/example005.md)

See also: [Automation Actions](../../modules/automation_actions.md) · [Automation Profiles](../../modules/automation_profiles.md) · [Device Automation Steps](../../modules/device_automation_steps.md)
