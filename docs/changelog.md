| [Home](../README.md) |
|--------------------------------------------|

# Change Log
 - 20261215 (2.0.66)
   - Add the step-skip feature: a step is skipped by `skip_action: true` in its stepARGS config, or dynamically by the action's new `Preparation Status Template` rendered by the step pre-run with the device's context; a skipped step records `Skip` / `Incomplete` with the skip reason and the run group continues with the next step. 
   - Treat `Skip` like `Fail` in the step post-run — the output templates of a skipped step are not rendered — and chain past skipped steps like completed ones. 
   - List every supported stepARGS config option in the `Configure stepARGS Helper` (7): `render_script_on_preparing`, `wait_check_time`, `sync_source_data_device`, `render_script_on_running`, `reporting_step`, `on_exception`, and `skip_action`. 
   - Add `rungroup_scope` to step-data lookups: set `rungroup_scope: false` on a `step_data` entry in `Diff Step Output` or `Validate Data` to resolve it across run groups, and honor a per-entry `rungroup_id`. 
   - Update the Automation Run Group Reporting dashboard to the `ztpRunReport` 1.0.60 widget and link the Template Map view beside the run reporting. 
   - Expose `output_source_data` in the `Build with Jinja Editor` test prompt instead of `output`. 
   - Rework the example docs for device models: the pre/post steps report loopback interfaces through the FortiManager API, so Examples 2–5 run unchanged on device models. 
   - Remove the `FMG System Action Options` button playbook and restore the `Add Steps to Device from Profile` button label on the Devices layout. 

 - 20261203 (2.0.65)
   - Add a `Reseting` device status and a `> reset ztpf status on a device` function: the function sets the devices to `Reseting`, clears `ztpfRunning`, resets `ztpfArtifacts`, and re-reviews the devices. 
   - Run the `Reset Device ZTPF and Review` button through the reset function, and wire the button onto the Device detail layout's Playbook Execution Wizard. 
   - Reset and re-review the device after the `Delete Device Automation Step Record` button deletes a step. 
   - Track device readiness with `ztpfArtifacts.TotalSteps`: adding steps from a profile raises the device's expected step count, and the `> device (Reviewing)` trigger holds the device in `Reviewing` until every current step is `Ready` and the step count reaches the expected total. 
   - Re-seed the playbook global variables (`ztpf_running_triggerkey_idx`, `ztpf_return_status_default`) with the solution pack. 
   - Add the C3 Charts Beta widget to the bundled widget list. 
   - Restore the FMG API Admin prerequisite instructions that were lost from the packaged prerequisite in 2.0.64. 

 - 20261202 (2.0.64)
   - Replace the `Reset Device ZTPF Status` button with `Reset Device ZTPF and Review`: the button clears `ztpfRunning` and `ztpfArtifacts` and sets the device status to `Reviewing` instead of `Ok`. 
   - Add an `Any Manager` checkbox (default checked) to the `Add Profile Steps to Devices from Profile Record` find-device prompt: checked, the entered device names are searched across every manager; unchecked, the Manager picker (now multi-select) scopes the search to the chosen managers. 
   - Rework the confirm prompt's device list on `Add Profile Steps to Devices from Profile Record`: list each input name with its matched device ID, Manager, ADOM, and serial, and flag input names that matched no device. 
   - Extend the `Get Metadata Source Data on Device` prompt timeout from 1 to 15 minutes and note the timeout in the prompt text. 
   - Set `ignore_errors` on the `> run metadata source with data` function's FortiManager Proxy API step so a proxy failure no longer aborts the source run; the error response flows to the source's processing. 
   - Update the Automation Action detail layout: the Action Settings tab no longer expands by default, and a conditional `DEBUG FIELDS` tab appears only when the action's name contains `DEBUGME`. 
   - Show `modifyDate` on the Run Group detail layout beside the run statistics. 
   - Rename the Jinja Editor prompt to `Test Data for your Jinja Editor` and describe the trigger on the button's playbook. 

 - 20261121-20261201 (2.0.63)
   - Replace the Add Steps to Device from Profile button with two buttons: Add Profile Steps to Device from Device Record selects a profile and run options from a Device record, and Add Profile Steps to Devices from Profile Record finds devices by Manager or by device names and applies the profile's steps to them. 
   - Add the optional Scheduled Time prompt to the Create RunGroup and Execute Steps button, holding the run in `Scheduled` until that time. 
   - Move the Rerun Running Step button on Device Automation Steps to a record action button. 
   - Return a status from the `> delete recursive records` function, resolved from the `ztpf_return_status_default` global variable. 

 - 20261113-20261120 (2.0.62)
   - Add scheduled automation runs: Run Groups gain a `Scheduled` status and a `Scheduled Time` field, the Add Steps to Device from Profile wizard accepts a scheduled time, and the create-run-group function holds the run in `Scheduled` until that time before running the queued steps. 
   - Add a `Refactor Output Script` field to Data Sources: the run-metadata-source function applies it to the collected data and returns the result under the source's data key. 
   - Expose the device `configStatus`, `configDBStatus`, and `connectionStatus` fields to step Jinja as `record_dev_*` variables, and rebuild the merged `data` context when collecting jinja_vars for a template. 
   - Save the data collected by the Get Metadata Source Data on Device button as the source's Example Output. 
   - Add a `> update global variable` function that resolves the framework global variables (`ztpf_running_triggerkey_idx`, `ztpf_return_status_default`) as groundwork for moving them into System Settings records. 
   - Tag the framework playbooks with `ztpfSystemSettings`. 

 - 20261112-20261112 (2.0.61)
   - Add FMG API admin support: the Create/Update FMG Connector Config from Manager Record button gains an `FMG API Admin` checkbox, and the `> update fortimanager-json-rpc connector config` function writes the connector with `API Key` authentication when the manager uses an API admin. 
   - Move the collapsible Quick Links section on every module list layout into a left column beside the module grid and its charts. 
   - Refresh the module field definitions with attribute ids, uuids, and order indexes from a fresh export. 
   - Reorder the QuickLinks seed record links to lead with Automation Profiles and Profile Steps. 
   - Remove the bundled playbook global variables seed file: `ztpf_return_status_default` and `ztpf_running_triggerkey_idx` are no longer seeded with the pack. 
   - Remove the environment-specific Code Snippet connector configuration from the bundled connector data. 

 - 20261111-20261112 (2.0.60)
   - Add the System Settings module (`ztpf_system_settings`): records hold a name, a type tag, a description, and a data payload in JSON, Text, Markdown, or HTML (`ztpfOutputType`); ship a QuickLinks seed record holding the framework's navigation links. 
   - Remove the `ztpf Quick Links` module and its seed record: the QuickLinks System Settings record carries the framework navigation links. 
   - Add a Delete Device Record button that finds the records related to a device with the recursive find playbooks, confirms with per-type counts, and deletes them with the recursive delete function. 
   - Add the `> delete orphan ztpf records` function: deletes devices without a manager, device automation steps without a device, device metadata without a device, and profile steps without a profile. 
   - Add the `> delete recursive records` function that deletes the records found by the find recursive playbooks across the ZTPF modules. 
   - Add a `> ztpf schedule` trigger that sets the `purge_orphans` variable, ready for scheduled maintenance tasks. 
   - Resolve the `ztpfStatus` picklist by name in the Synch FMG Devices (New) playbook instead of hard-coded picklist ids. 
   - Slim the role definitions: grant explicit permissions for the ZTPF modules (and deny the internal `ztpf_configs` module) instead of listing every FortiSOAR module. 
   - Adjust the Managers form layout: place the admin status and status fields in their own column. 
   - Rename the System Settings module to `ztpfSystemSettings` and keep the human readable "ZTPF System Settings" title on the list view. 
   - Mark the System Settings list, form, and detail layouts as system layouts. 
   - Refresh the System Settings seed records: clearer descriptions on the QuickLinks and `ztpf_running_triggerkey_idx` records. 
   - Update the role definitions: module permissions are stored as a list and the denied internal `ztpf_configs` permission is dropped, which is no longer needed. 
   - Reorder the bundled widgets to lead with the ZTP Automation Step Graph widget.
   - Add the collapsible Quick Links section from the System Settings list layout to the list layout of every module in the navigation bar, and use it to replace the leftover ZTPF Resources placeholder on the Managers list. 

 - 20261110-20261111 (2.0.59)
   - Add a ZTPF Templates group to the navigation bar with the Automation Profiles, Profile Steps, Automation Actions, Templates, and Data Sources lists, and register the group in the navigation replace options. 
   - Remove a leftover test widget tab from the Managers detail layout. 

 - 20261030-20261110 (2.0.57)
   - Refactor record lookups in playbooks from per-record dynamic `json_query` filters to dictionary indexes or `selectattr`, and fix a jmespath cache-eviction failure (`Population must be a sequence`) when synchronizing source data for many devices on Python 3.11. 
   - Rework step status handling: rename the failure status `Failed` to `Fail`, keep a step's existing status when it re-runs, write the status through the `status` field (was `queueStatus`), and initialize return statuses from the `ztpf_return_status_default` global variable. 
   - Report FortiManager Proxy API steps as `Fail` when the results look wrong, and separate proxy-call errors from device-call errors in the step message. 
   - Normalize rendered action payloads: objects are serialized to JSON before they are stored on a step, and empty payloads render as `# no action payload`. 
   - Enable YAML to JSON conversion in the FortiManager Device Script running step. 
   - Run the Add Steps to Device from Profile button asynchronously, extend its ready timeout from 15 to 60 minutes, gather run group tags in a dedicated step, and match records by uuid. 
   - Add playbooks: Randomly Create Model Devices by Manager Record (button), api freeform exec DEV, create model device by psk, get fmg adoms, and get fmg supported platforms; deprecate the freeform api proxy encapsulation to device. 
   - Add playbook tags (Subroutine, adom, connector_config, include and exclude patterns, json_rpc, os_type, output). 
   - Adjust module layouts: hide a column on Device Automation Steps details, remove the status column display from the Manager form, and make the Device Metadata list visible to all users. 
   - Re-draw all module diagrams as concise PNG summary visuals with family panels and data-flow arrows (`{{template}}`, `{{data.<data key>}}`), and simplify the Data Sources diagram. 
   - Add an all-modules navigation list, in modules reference order, to the bottom of every module page, and link the Modules reference from Contents and Usage. 
   - Replace the 1.x usage pages with the usage checklist and a worked example (Create Single Loopback). 

 - 20260320-20261030 (2.0.50)
   - Complete rebuild of the solution pack on the new ZTPF 2.0 module set: Managers, Devices, Device Metadata, Automation Profiles, Automation Profile Steps, Automation Actions, Templates, Data Sources, Device Automation Steps, Run Groups, Manager Automation Profile Rules, and Quick Links. 
   - Rename roles to `ztpfAdmin` and `ztpfPlaybookAppliance`. 
   - Buttons and triggers now set the status immediately; functions update the status when the work completes. 
   - Add new device fields, a parse source data playbook, and device to profile linking. 
   - Add manage tags for templates and extend it to run groups and devices. 
   - Update FMG get devices to handle multiple options. 
   - Add Code Snippet connector configuration handling and an export records by tag playbook. 
   - Add device status synch with run group and steps, and tagging on create run group. 
   - Add wait states for automation steps, cancel queued/pending steps on fail, a waiting timeout, and consolidated status logic in the post step. 
   - Rename the device step status `Cancelled` to `Cancel`. 
   - Add the ZTPF Validate Data, Diff Step Output, and Collect Artifacts actions; add running playbooks for scripts, install device, diff, and artifacts. 
   - Add a CSV handler. 
   - Add a step reporting flag and include step done in find next step number. 
   - Change the default config for script render on preparation and add a delete step from profile button. 
   - Add a new dashboard (ZTPF Dashboard - Automation Run Group Reporting), add serial to device, move the run group timer to all stages, add the run group timer widget, and include incomplete in output step status. 
   - Add global variables for mapping playbooks (`ztpf_running_triggerkey_idx`) and a default return status (`ztpf_return_status_default`). 
   - Add playbooks for FMG process list and FMG process kill. 
   - Add the ZTPF2 documentation set. 

 - 20260311-20260313 (1.2.0)
   - Update manager record priority fields. Add playbook buttons. Remove unused tabs.
   - Change random create playbook to prompt for ADOM. 
   - Remove Playground collection. 
   - Tweak manager connector playbook to delete/add configurations if changed. 
   - Add support for storing/changing the FMG TCP Port. 
   - Merge changes form 1.0.8 and 1.1.0. 
   - Migrate playbooks using `/dvmdb/script` to `/pm/config/adom/root/obj/fmg/script` for FMG 7.6.5+ versions. 
   - Add 7.6.2 compatibility with playbook origin and editable flag support
   - Add new playbook to unlock all playbooks in the ZTP solution pack
   - Enhance Jinja templates for monitoring task execution time and policy script execution
   - Add logic to handle Jinja template rendering errors with device comments
   - Improve ZTP profile lookup performance using 7.6.2 loop breaking feature
   - Enhance missing metadata prompts with direct device record linking
   - Fix processing issue with running linked scripts on devices
   - Add task parameters for device authorization
   - Improve device name changing to use global device level
   - Add 7.6.2 dashboard defaults and MMD changes
   - Enhance format return for easier device IRI linking in dialogs
   - Enhance comment creation for script results

 - 20250326 (1.0.7)
   - Correct error: 409 conflict from Playbook Collections(s) on install of 1.0.6. 
   - Cleanup `Randomly Create Model Devices` playbook to leverage `> get fmg supported firmware.json` removing old steps not in use.  
   - Fix language file syntax. 

 - 20250219-20250310 (1.0.6)
   - Update `Randomly Create Model Devices` playbook to leverage `> get fmg supported firmware.json` and only create models that should be supported by adom. 
   - Fix language file syntax. 
   - 
 - 20240913-20250129 (1.0.5)
   - Update device synch to include hostname. 
   - Update special fields in the ZTP steps for authorization to include ADOM. 
   - Update `> monitor task complete` to continue if it errors out but return an `error:True` so that a stuck task can show `Failed`. 
   - Modify `> synch record metadata to fmg adom variables - by device` to default to the Global context if not running in vdom mode. 
   - Modify `> fmg install config - on devices` to use `> monitor task complete`. 
   - Modify `> change ztp phase on device records` to transition actions to toggle to the phase pending and then set to properly re-trigger records. 
   - Modify all buttons that deal with transitions to use the subroutine. 
   - Create `> fmg exec task - return standard output of results.json` to consolidate exec handling. 
   - Modify `> fmg install config - on devices.json` and `> fmg install policy package - on devices.json` playbooks to leverage the new playbook. Remove use of task monitor as the enhanced track_task functions are being added to pyFMG. 
   - Modify Dashboards to collapse Quick Links and show pie charts where useful. 
   - Modify playbook `On ZTP Profile Assignment in Device Record` to clear all ZTP fields when a new profile is assigned.
   - Modify playbook `> fmg exec task - return standard output of results` to handle latest `task_track()` return from `pyfmg`. 
   - Create playbook button `ZTP Phase Retry Failed on Device from Device Record` for devices that have failed a phase. 
   - Add new fields for storing ZTP Start/Stop times per device and update playbooks to update these in the ZTP Flow. 
   - Enhance ZTP Phase comments on a device. 
   - Modify `On ZTP Phase (Action Step) in Device Record` to better handle error conditions and set the device to fail instead of failing the playbook on problems.
   - Modify `Randomly Create Model Devices - by Manager Record` to have a better list of supported products by FMG firmware (7.2 - 7.6) to prevent errors during testing. 
   - Add new playbook `> get fmg supported platforms` to get supported platforms from FMG and update `Randomly Create Model Devices - by Manager Record` to use it. 
   - Add new custom playbooks `> sys proxy json - per device record` and `Get Device Routing Table.json` for common report info. 
   - Update dashboards where fields that are not needed take up space. 
   - Correct device synch to assume "root" is the management vdom if the device does not have a `mgt_vdom` set from FMG. Often seen with model method processes. 
   - Update record views for devices, metafield templates, and script templates. 
   - Update `> fmg script - exec on devices` to support adom in the URL to fix workspace mode problems. 
   - Remove the `Tags` field from record views as FortiSOAR includes this as a default header of the record. 

- 20240701 (1.0.4)
  - Update json-rpc Connector to 1.0.4. 
  - Modify ZTP Profile Views. 
  - Modify URLs to use ADOM on API calls to better support locking ADOMs. 
  - Add support for installing Policy Packages to a group within the playbook. 
  - Add get task and wait for task playbooks. 

- 20240308 (1.0.3)
 - Aggregate changelog into monthly changes instead of daily changes. 
 - Add support for Custom Script Types. 
 - Modified Device field `deviceName` to be writeable by playbooks for Custom Scripts to change. 
 - Update Docs to show Custom Script information. 
 - Alow system export rename of playbook files that had a `-` instead of `>`. 
 - Update playbooks associated with the **Create New Device** trigger and automatic assignment of ZTP Profiles for better performance. 

- 20231228 (1.0.2)
 - Add jinja vars support to ztp profile assignments and update docs to reflect this change.

- 20230822
  - Fixed playbooks that reference the connector fortinet-fortimanager-json-rpc. It was incorrectly referencing fortinet_fortimanager_json_rpc.

- 20230724
  - Migrate FortiManager microservices playbooks connector usage from the custom 3.0.0 version to the json_rpc 1.0.0 version. 
  - Add comment when assigning ZTP Profile. 
  - Update device record comments with status/details from retrieve device config.
  - Update device record comments with status/details from install config and policy package. 
  - Fix bug related to a null monitor regex field in ztp profiles.

- 20230630
  - Add custom playbook for reading spreadsheet files attached as metadata types.
  - Add Retrieve Device Config Phase and Tested.
  - Add monitor metadata support.
  - Add support for custom playbook metadata sources. 
  - Add metadata monitor regex fields and logic. Fixed device in device group bug. 
  - Add script error handling. ZTP Phases now go to "Fail" if a joining step has errors. 

- 20230531
  - Add error passing on script run to implement error handling. 
  - Add support for Report Script Templates. 
  - Create Packages if not defined and packages will be named by the device if not defined. 
  - First addition to prompting user for metafield on create.
  - Updated the auto assign profile. 
  - Add toggle for profile removals.
  - Add new playbooks for metafield handling and for auto assign options.
  - Add logic to allow for chaining ZTP Profiles together. 
  - Tweak ZTP Auto Assignment and add Step Configuration. 
  - Added ZTP Trigger master playbook and implemented first assumed update path. 
  - Add new ZTP Phases and begin the ZTP Phase trigger system. 

- 20230428
  - Add ZTP Assignment and Mode pick lists.
  - Rename lots of buttons.
  - Added ZTP Phase data fields. 
  - Running Provisioning Templates now assigns devices to groups and uses the ZTP Profile Template Group Name if set...otherwise use the devname. 
  - Added lots of provision template playbooks. 
  - ZTP Profiles run a link and metadata merge on change. 
  - Metdata templates now also support rendering per device.
  - Add Metafield Templates and ZTP Profiles.
  - Add RPC Set to Connector.
  - Add playbooks for managing variables. 
  - Add record link from managers to devices. 
  - Synch Managers now...also now can communicated with FortiCloud. 
  - Can manage metadata keys using records.
  - Support import and export of metafields
  - Added metadata key add and delete functions. 
  - Add device fields for provisioning and pkg.
  - Add script to run on device option. 
  - Add script to do dynamic var lookups.
  - Tweak the create and execute script to function as desired. 
  - Export wizard always leaves off new fields.
  - Missing some script module fields now added.
  - Create new Script Module and Handle Create/Exec Script
  - Add run script button. 
  - Migrate install and run script to handle one or more devices.

- 20230331
  - Post upgrade 7.4.0.
  - Add spinner to install too.
  - Cleanup of some playbook views.
  - Add status spinner.
  - 2x ways to API to FOS.
  - Set devices to delete if no longer found. 
  - FOS Helper playbooks now use the util http instead of the http connector. 
  - Add config management dashboard. 
  - Add connection status as html.
  - Repair missing fields from Export wizard. 
  - Add new button to FMG devices that have been deleted.
  - Add new playbook, FOS Helpers, for bootstrapping the FMG config on the FG. 
  - Move status fields to an html and text version. 
  - Add source data field to devices. 
  - Change button logic to match status fields. 
  - Support comma separated configs on db synch.
  - Delete now also clears status fields. 
  - Add synch with status in the playbook.
  - Multitenant support. 
  - Device Records with comments.
  - Playbooks include synch, auth, and delete.

| [Home](../README.md) |
|--------------------------------------------|