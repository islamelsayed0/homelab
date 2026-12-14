# INC-006: Device monitoring failed 21,676 times over three months with no alert

| Field | Value |
|---|---|
| ID | INC-006 |
| Status | Resolved |
| Severity | SEV2 |
| Period | 6 Jul to 4 Oct 2026 (US Eastern). Times of day not recorded |
| Duration | About three months (90 days, counted from the dates) |
| Services affected | The overlay device inventory in the monitoring collector, and the new device alert that depends on it |
| Author | Islam Elsayed |

## Summary

From 6 Jul to 4 Oct 2026 the monitoring collector's read of the overlay device list broke on every run, 21,676 times, and its device inventory stayed frozen. Without `PWD`, which the scheduler does not set, the overlay's command line tool printed an error and exited 0, and the collector parsed the error as JSON. The fix passes `PWD`; the first good run updated all six devices and raised a new device alert for a Windows machine on the overlay since July.

## Impact

- The overlay device inventory did not change for about three months. The failure was logged every 5 minutes, 21,676 times in all. The count comes from the collector's log.
- The new device alert works from the collected device list, so it did not fire for anything that joined in the window. When collection worked again, the first run raised it for a Windows machine that had been on the overlay since July. Collection had been broken the whole time it was there, so it was never recorded.
- The collector has no overlay device history for the window.
- The other collection steps are not recorded as failing.
- No outage and no data loss are recorded.

## Detection

How the failure was noticed is not recorded. The collector has seven alert rules, and going by their names none of them covers a failed collection step; no alert on the parse errors is recorded. The error sat in the collector's log every 5 minutes for about three months.

The backup copy of the edited collector file and the compressed old log are both dated 4 Oct. That is the day the backup drive was reconnected in [INC-007](../INC-007-backups-stopped-13-days-alerts-unread/). The change log and the security notes record the fix under 6 Oct, the day that notes folder was created. This report uses 4 Oct.

## Timeline

All dates 2026, US Eastern (EDT). Times of day were not recorded.

| Date | Event |
|---|---|
| 6 Jul | Last update of the overlay device inventory. From here on, the collection step logs `collect_tailnet failed: Expecting value` on every 5 minute run. |
| July, date not recorded | A Windows machine is on the overlay. The collector does not record it. |
| 4 Oct (date of the file backups) | Cause confirmed by running the same Python call under a test scheduler job, with and without `PWD`. The collector is changed to pass `PWD` and `SHLVL`, and to log the actual text when output is not JSON. A scheduled run updates all six devices. The first good run raises the new device alert for the Windows machine. The old log, holding the July to October failures, is compressed and kept. |
| 6 Oct | Fix recorded in the change log. Collector alerts start reaching the phone through a new job that runs every 15 minutes. |

## Root cause

The collector runs under the scheduler (launchd), which does not set the `PWD` environment variable. Without it, the macOS command line tool for the overlay (Tailscale) prints "The Tailscale GUI failed to start" to standard output and exits 0. The collector read exit code 0 as success and parsed that message as JSON. The parse failed with `Expecting value`, and the device inventory was never updated.

The cause was confirmed by test: the same Python call, run under a test scheduler job, failed without `PWD` and worked with it. What changed on 6 Jul to start the failure is not recorded.

## Contributing factors

1. The command line tool exited 0 after printing an error, so the exit code reported success.
2. The collector logged only the parse error, not the text it had received. The log never showed the tool's message.
3. None of the collector's alert rules covers a failed collection step, so 21,676 logged failures raised no recorded alert.

## Resolution

The collector's command helper now passes `PWD` and `SHLVL` to every command it runs. When a command's output is not JSON, the collector logs that output instead of a parse error. A scheduled run then updated all six devices. The original collector file was kept as a backup.

On 6 Oct a new job began forwarding new collector alerts to the phone every 15 minutes. It reads the alerts table read only. It drops new port alerts for short lived system ports and for listeners bound to the host alone. Those were 179 of the 184 alerts up to then.

## What went well

- The cause was proved with a test job before the fix went in.
- The first good run raised the alert the collector was built for, on a real device.

## What went poorly

- The device inventory was frozen for about three months.
- A Windows machine joined the overlay in that time and went unrecorded until the fix.
- The failure was logged every 5 minutes, and nothing turned those lines into an alert.

## Action items

| Action | Type | Status | Verification |
|---|---|---|---|
| Pass `PWD` and `SHLVL` to every command the collector runs | Prevent | Done | Fault reproduced and cleared with a test scheduler job; a scheduled run then updated all six devices |
| Log the actual output when a command returns something other than JSON | Detect | In place | No later failure is recorded to show it working |
| Forward new collector alerts to the phone every 15 minutes | Detect | In place | Running since 6 Oct; its first run set a baseline. No deliberate test alert is recorded |
| Alert when a collection step keeps failing | Detect | Open | None yet. Proposed in this report, not yet on the roadmap |

## Open questions

- What changed on 6 Jul to start the failure?
- Was the fix made on 4 Oct, as the file dates show, or on 6 Oct, where the change log records it?
- One run every 5 minutes for 90 days would be about 25,900 runs, and 21,676 failures were logged. Which runs are missing? The host may have been off or asleep for part of [INC-007](../INC-007-backups-stopped-13-days-alerts-unread/); that is not confirmed.
- Was the Windows machine expected, and was it reviewed after the alert?

## Lessons

- Exit code 0 proved nothing here. The tool printed an error and exited 0 for three months, and the collector took the exit code as success. The heartbeat in [INC-001](../INC-001-heartbeat-reported-success-while-down/) failed the same way, logging success while posting to nothing. The collector now logs the output it actually got.
- A log line is not an alert. The collector wrote the failure down 21,676 times, and none of its alert rules read those lines.
