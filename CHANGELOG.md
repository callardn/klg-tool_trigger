# Changelog

Knowfully changes to the Event Trigger (tool_trigger) plugin, on top of the Catalyst IT vendor release. All notable changes are documented here. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [2026120800+knowfully.3] - 2026-12-31

### Added
- User lookup step outputs the user's Moodle Workplace tenant as tenant_id and tenant_name, and tenant_admin as 1 or 0 (all prefixed with the step's output prefix), and lists them in the workflow editor. Sites without the Workplace tenant tables are unaffected.

### Changed
- HTTP POST action stops waiting after 30 seconds, or after 10 seconds if it cannot connect. The workflow is then retried like any other error. Previously there was no limit, so a slow endpoint could hold up a page load or the scheduled task.

### Fixed
- Course custom fields with no value are output as blank. Previously their placeholders were sent as literal text, such as {course_capce_activity_num}.
- Course lookup step outputs all course custom fields, whoever triggered the event. Previously a field hidden from that user was left out.
- Workflow list shows active workflows first, then inactive ones, alphabetically within each group, across all pages. The vendor's comparison scrambled the order.

## [2026120800+knowfully.2] - 2026-12-22

First release published to GitHub, as a fork of catalyst/moodle-tool_trigger. No functional changes from 2026120800+knowfully.1.

### Changed
- README opens with a Knowfully fork notice: what the fork changes, how versions are numbered, and the license and original copyright.

## [2026120800+knowfully.1] - 2026-12-17

Rebased all Knowfully changes onto vendor release 2026120800 (previously 2024111900). This brings in the vendor's own fixes, including Moodle 5.2 support for the moodlenetprofile user field in the user lookup step, and the vendor's supported range of Moodle 4.4 to 5.3.

### Fixed
- "Add workflow step" on the workflow edit page and "Import workflow" on the Manage page did nothing on Moodle 5.2. Both modals used core/modal_factory, which Moodle 5.2 removed. They now use core/modal_save_cancel, available from Moodle 4.3 onward. The vendor release still has this bug.
- Loading spinner in both modals now carries the Bootstrap 5 visually-hidden class alongside sr-only.

### Changed
- Carried forward from 2024111900+knowfully.2: workflow history dropdowns include Bootstrap 5 attributes and classes alongside the Bootstrap 4 ones. The vendor release still has this bug.
- Carried forward from 2024111900+knowfully.1: course custom fields, todaysdate and m/d/Y dates in the course lookup step; m/d/Y dates (including the EMS expiry profile fields) and email decoding in the user lookup step; no URL-encoding of substituted values in the HTTP POST action.
- Version number is now the vendor's 2026120800. This upgrades cleanly over the 2024111901 test build.

## [2024111900+knowfully.2] - 2026-07-01

Originally released as 2024111901-customfields.

### Fixed
- Workflow history "View run details" and "View step information" dropdowns did not open on Bootstrap 5 Moodle (5.x). Added Bootstrap 5 attributes and classes alongside the Bootstrap 4 ones.

## [2024111900+knowfully.1] - 2026-07-01

Originally released as 2024111900-customfields.

### Added
- Course lookup step outputs course custom fields (prefixed with the step's output prefix), a todaysdate field, and lists custom fields in the workflow editor.
- Course and user lookup steps format date fields as m/d/Y, including the EMS profile fields user_sta_lic_exp, user_nr_cert_exp, nr_cert_exp and sta_lic_exp.
- User lookup step decodes HTML-encoded "@" in email values.

### Changed
- HTTP POST action no longer URL-encodes values substituted into the URL or POST parameters.
