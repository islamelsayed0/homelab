# INC-006: Device monitoring failed 21,676 times over 90 days with no alert

| Field | Value |
|---|---|
| ID | INC-006 |
| Severity | SEV2 ([scale](../README.md#severity-scale)) |
| Status | Resolved |
| Period | 6 Jul to 4 Oct 2026 (US Eastern, EDT). Times of day not recorded |
| Duration | About 90 days, counted from the dates |
| Detection method | Not recorded. No alert rule covered the failure |
| Services affected | The overlay device inventory in the security collector, and the new device alert that depends on it |
| Root cause category | Configuration |
| Author | Islam Elsayed |

## Executive summary

From 6 Jul to 4 Oct 2026 the lab's Python security collector could not read the overlay device list on any of its 5 minute runs. It logged 21,676 failures, and the device inventory stayed frozen. Under launchd, which does not set `PWD`, the Tailscale command line tool printed an error to standard output and exited 0, and the collector parsed that text as JSON. The cause was proved by reproducing it under a test launchd job. The fix passes `PWD` and logs the raw output whenever it is not JSON. Its first good run updated all six devices and raised a new device alert for a Windows machine that had been on the overlay since July.

## Impact

- The overlay device inventory did not change for about three months. The collector's log holds 21,676 failures from its 5 minute runs.
- The new device alert reads the collected device list, so it could not fire for anything that joined in the window. The first good run raised it for a Windows machine on the overlay since July.
- The collector has no overlay device history for the window.

## Detection

How the failure was noticed is not recorded. The collector has seven alert rules, and none covers a failed collection step, so the failure existed only as a log line every 5 minutes.

## Timeline

All dates 2026, US Eastern (EDT). Times of day were not recorded. The 4 Oct date comes from the edited collector's backup copy and the archived log; the change log records the fix under 6 Oct, the day its notes folder was created.

| Date | Event |
|---|---|
| 6 Jul | Last update of the overlay device inventory. From here on every 5 minute run logs `collect_tailnet failed: Expecting value` |
| July, date not recorded | A Windows machine joins the overlay. The collector does not record it |
| 4 Oct | Cause reproduced with the same Python call under a test launchd job, with and without `PWD`. Collector changed to pass `PWD` and `SHLVL` and to log raw output on a parse failure. A scheduled run updates all six devices and raises the new device alert. Old log compressed and kept |
| 6 Oct | Fix recorded in the change log. Collector alerts start reaching the phone through a new job every 15 minutes |

## Root cause analysis

launchd starts jobs with a minimal environment that does not include `PWD`. An interactive shell sets it, which is why a command can behave one way at a terminal and another way under the scheduler. Without `PWD`, the macOS Tailscale command line tool prints "The Tailscale GUI failed to start" to standard output and exits 0. The collector's command helper took exit code 0 as success and passed the text to the JSON parser, which raised `Expecting value`. The step logged only the parse error, never the text it had received.

1. Why did the inventory freeze? Every collection run raised a JSON parse error.
2. Why? The collector parsed an error message as JSON.
3. Why did it receive an error message? Without `PWD`, the tool printed an error and exited 0.
4. Why was `PWD` missing? launchd does not set it.
5. Why did 21,676 failures raise no alert? None of the seven alert rules covers a failed collection step.

What changed on 6 Jul to start the failure is not recorded.

## Contributing factors

1. The command line tool exited 0 after printing an error, so the exit code reported success.
2. The collector logged the parse error but not the received text, so the log never showed the tool's message.
3. No alert rule covers a failed collection step or a data source that stops changing.

## Resolution and verification

The collector's command helper now passes `PWD` and `SHLVL` to every command it runs. When a command returns something other than JSON, the collector logs that output instead of a bare parse error.

Verification: the test launchd job failed without `PWD` and worked with it, and a scheduled run then updated all six devices. That run also raised the new device alert on a real device, which showed the rule fires again once it has fresh data.

On 6 Oct a new job began forwarding collector alerts to the phone every 15 minutes, read only and from a baseline. Its noise filter drops new port alerts for short lived system ports and for listeners bound to the host alone, 179 of the 184 alerts up to then.

## Corrective and preventive actions

| Action | Owner | Type | Status | Verification |
|---|---|---|---|---|
| Pass `PWD` and `SHLVL` to every command the collector runs | Islam Elsayed | Prevent | Done | Fault reproduced and cleared with a test launchd job; a scheduled run updated all six devices |
| Log the raw output when a command returns something other than JSON | Islam Elsayed | Detect | In place | No later failure has exercised it |
| Forward collector alerts to the phone every 15 minutes, with a noise filter | Islam Elsayed | Detect | In place | Running since 6 Oct. No deliberate test alert recorded |
| Alert when a collection step keeps failing or its data stops changing | Islam Elsayed | Detect | Open | Proposed in this report |

## What I learned

- An exit code of 0 is not proof of success. The tool printed an error and exited 0 for about 90 days, so health checks have to validate the output itself and log the raw text when validation fails.
- A scheduler is a different runtime from a terminal. launchd starts jobs with a minimal environment, so I reproduce scheduler bugs under a test scheduler job. That is how this cause was proved.
- A failure that is only logged stays invisible. 21,676 log lines raised nothing, so collection failures need an alert of their own.
- A frozen data source makes a detection rule go quiet without failing. The new device rule looked healthy for about 90 days because it had no new data to judge.

Skills shown: macOS launchd environment, Python, Tailscale, output validation, root cause reproduction under a test scheduler job, alert routing.
