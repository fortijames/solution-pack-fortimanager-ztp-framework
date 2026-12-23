| [Home](../README.md) |
|----------------------|

# Ways to Kick Off a Profile

An [Automation Profile](./modules/automation_profiles.md) defines the work; it does
not run by itself. The framework gives you five ways to start a profile on devices —
the first four from the FortiSOAR UI, the last one from outside FortiSOAR.

| # | Method | Where | Runs immediately? | Schedulable? |
| - | ------ | ----- | ----------------- | ------------ |
| 1 | `Add Profile Steps to Device from Device Record` button | A [Device](./modules/devices.md) record | Yes (after the device is ready) | Yes — optional scheduled time |
| 2 | `Add Profile Steps to Devices from Profile Record` button | A [Profile](./modules/automation_profiles.md) record | Yes (after the devices are ready) | Yes — optional scheduled time |
| 3 | Manager Automation Profile Rule | A [Manager](./modules/managers.md) record | When a matching device appears | Rule-driven |
| 4 | Run Group (queue and execute) | [Run Groups](./modules/run_groups.md) | Yes, or at its Scheduled Time | Yes — Scheduled Time |
| 5 | Custom API Endpoint | Any HTTP client outside FortiSOAR | Yes (after the devices are ready) | Yes — `schedule` option |

All five paths do the same thing under the hood: the profile's steps are copied onto
each device as [Device Automation Steps](./modules/device_automation_steps.md), which
then execute through the normal step queue. This keeps the profile reusable across any
number of devices.

## 1. From the Device record

From a Device record, the `Add Profile Steps to Device from Device Record` button
prompts for a profile and run options — including an optional scheduled time — waits
for the device to be ready, copies the profile's steps onto the device, and can create
a [Run Group](./modules/run_groups.md) to execute them.

## 2. From the Profile record

From a Profile record, the `Add Profile Steps to Devices from Profile Record` button
finds the target devices by entering device names, searched across every manager by
default (`Any Manager`) or, when that is unchecked, across one or more picked Managers.
It confirms the device list — each requested name is listed with its matched device's
ID, Manager, ADOM, and serial, and names that matched no device are flagged — then
applies the profile's steps to them with the same run options, including the optional
scheduled time.

## 3. Automatically, by rule

A [Manager Automation Profile Rule](./modules/manager_automation_profile_rules.md)
watches the devices on a Manager and assigns the profile when a device matches its
search criteria — for example, to onboard new devices as they appear.

## 4. Through a Run Group

A Run Group batches the pending Device Automation Steps of one or more devices into a
single named execution. Run groups are created automatically when steps are queued —
for example by the `Create Run Group and Queue Steps` action on a device — and the
group name is generated at run time. A run can also be scheduled: the group is created
in the `Scheduled` state with a Scheduled Time, and its queued steps start when that
time arrives. While steps execute, `ztpfRunning` is true on the group and on each
involved device; when the queue drains, the group moves to `Reviewing` and then
completes (or reports `Fail Detected` / `Abort Detected`).

## 5. From outside FortiSOAR — the Custom API Endpoint

The `10 - SP - ZTPF - Endpoints` playbook collection exposes framework operations as
HTTP endpoints for external systems such as orchestration tools. Its first endpoint,
`ztpfAddProfileStepsToDevices`, mirrors the Profile-record button (method 2) for API
callers: it takes a profile id, a device list with optional per-device metadata, and
an optional `createRunGroupAndExecuteSteps` block (`tags`, `schedule`, `managers`),
then waits for every device to be ready and creates — and optionally schedules — the
run group. The call is asynchronous: it returns a `task_id` immediately, and the run's
summary is read back through the workflow API.

Full request/response reference: [ZTPF API Endpoints](./api-endpoints.md).

## Monitoring a run

Watch progress on the Run Group and its Device Automation Steps — the **ZTPF
Dashboard - Automation Run Group Reporting** dashboard, with the **ZTP Run Report**,
**ZTP Group Timer**, and **ZTP Automation Step Graph** widgets, renders the run's
status, timing, and per-step results.
