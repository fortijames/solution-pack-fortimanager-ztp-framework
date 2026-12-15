| [Home](../../README.md) / [Usage](../usage.md) / [Modules](../modules.md) |
|-----------------------------------------------------------------------------|


# Automation Profile Steps

Record module: `ztpf_automation_profile_steps`

![automation_profile_steps module diagram](../res/diagrams/automation_profile_steps.png)

*The highlighted box marks the module documented on this page.*

## Summary

Automation Profile Steps are the ordered steps inside an [Automation Profile](./automation_profiles.md). Each step binds a step number to an [Automation Action](./automation_actions.md) and provides Step ARGS — the YAML input and config values the action needs. Steps are design-time records; nothing executes from a profile step directly.

When a profile is applied to a device, each profile step is copied onto the device as a [Device Automation Step](./device_automation_steps.md), carrying the step name, the linked action, and the Step ARGS. The device step then renders the Step ARGS — including any Jinja inside them — with that device's data and executes through the normal step queue. Because rendering happens per device, one profile can serve any number of devices.

Steps run in Step Number order, and the `Move Step Number on Automation Profile` button keeps the numbering gapless when steps are reordered.

## Fields

| Field | Type | Required | How it is used |
| ----- | ---- | -------- | -------------- |
| Step Number | Integer | Yes | Position of the step within the profile. Steps execute in Step Number order. |
| Name | Text | No | Name of the step. Copied to the Device Automation Step when the profile is applied. |
| Automation Profile | Lookup (`ztpf_automation_profiles`) | No | The profile this step belongs to. |
| Automation Action | Lookup (`ztpf_automation_actions`) | No | The action this step performs. |
| Step ARGS | Text Area | No | YAML that provides the `input:` values and `config:` options for this step. See [Step ARGS](#step-args) below. |
| id, createDate, createUser, modifyDate, modifyUser | System | — | System-managed record details shown on the record's Details tab. |

## Step ARGS

Step ARGS is YAML with two sections. `input:` values are passed to the action's Jinja script as `input.<field>`, and `config:` options change how the step runs:

```yaml
input:
  firmware: 7.6.6
  diff_steps: 1,4
config:
  render_script_on_preparing: true
```

 * `input:` — the values this step supplies to the action. Which input fields are needed depends on what the Automation Action requires: each action declares the fields it expects in its Input Parameters, and the step provides a value for each. Values support Jinja and are rendered for each device.
 * `config:` — options that apply to any step, no matter which Automation Action is selected. These control how the framework runs the step:

| Config option | Values | Default | Description |
| ------------- | ------ | ------- | ----------- |
| render_script_on_preparing | true / false | false | Render the script payload during the Preparing phase instead of when the step runs. Speeds up step running by moving the render earlier, and lets the operator review the payload before it runs. |
| wait_check_time | seconds | 60 | When the step triggers a Wait status, the seconds between each Wait Check before the step is set back to Running. |
| sync_source_data_device | true / false | false | Synchronize the device Source Data from the Manager before the step runs, in case it has changed. |
| render_script_on_running | true / false | false | A script rendered during preparation is reused as-is when the step runs. Set to true to force the script to be rendered again at run time instead of reusing the staged one. |
| reporting_step | true / false | false | Flag the step as the run group's reporting step — sets the step's Reporting Step flag, visible on the step and run group records. |
| on_exception | fail / abort / continue | continue | How an exception reported by the action is handled: fail ends the step as Fail, abort ends it as Abort, continue (the default) leaves the step Complete with Exception Status Exceptions Found. |
| skip_action | true / false | false | Skip this step: it records Skip / Incomplete with the message `Action skipped by stepARGS config (skip_action: true).` and the run group continues with the next step. A step can also be skipped dynamically without stepARGS — see [Skipping a Step](#skipping-a-step). |

The `Configure stepARGs Help` button on a step lists these options and updates the Step ARGS field for you.

## Skipping a Step

A step can be skipped two ways, and both land the same way in the run: the step records `Skip` with Exception Status `Incomplete`, the skip reason becomes the Output Status Message, and the run group continues with the next step. A skipped step chains like a completed one, and its output templates are not rendered.

**Static, through Step ARGS** — set `skip_action: true` under `config:`:

```yaml
config:
  skip_action: true
```

The step records the fixed message `Action skipped by stepARGS config (skip_action: true).`

**Dynamic, through the action** — the action's [Preparation Status Template](./automation_actions.md#preparation-status-template) is rendered by the step pre-run with the device's context; when it renders `skip: true`, the step is skipped and the template's `message` becomes the skip reason. Use it when the decision depends on the device — for example, skip validation steps on devices that carry a `skip_step:true` metadata record.

## Working with Profile Steps

 * `Add Step from Action` — on the Automation Profile, adds a new step bound to a selected Automation Action.
 * `Configure stepARGs Help` — prompts with the available config options and updates the step's Step ARGS field.
 * `Move Step Number on Automation Profile` — moves a step to a new position and re-sequences the remaining step numbers.
 * `Delete Automation Profile Step Record` — deletes one or more profile step records.

## Modules

**ZTPF Automation Templates**

 * [Automation Profiles](./automation_profiles.md)
 * **Automation Profile Steps**
 * [Automation Actions](./automation_actions.md)
 * [Templates](./templates.md)
 * [Data Sources](./data_sources.md)

**ZTPF Assets**

 * [Managers](./managers.md)
 * [Devices](./devices.md)
 * [Device Metadata](./device_metadata.md)

**ZTP Automations**

 * [Run Groups](./run_groups.md)
 * [Device Automation Steps](./device_automation_steps.md)
