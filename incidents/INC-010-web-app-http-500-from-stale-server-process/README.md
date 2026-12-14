# INC-010: Web app page returned HTTP 500 from a stale server process

| Field | Value |
|---|---|
| ID | INC-010 |
| Severity | SEV3 ([scale](../README.md#severity-scale)) |
| Status | Mitigated |
| Period | Found and fixed 10 Dec 2026 (US Eastern, EST). Start not recorded |
| Duration | Not recorded |
| Detection method | Not recorded |
| Services affected | The page of a personal web app on the control plane host. Its API kept working |
| Root cause category | Deployment |
| Author | Islam Elsayed |

## Executive summary

On 10 Dec 2026 the page of a personal web app on the control plane host was found returning HTTP 500 while its API kept working. The server process had been running since 8 Nov, before the last frontend build, and it got EPERM, a permission error, reading the built page. Restarting the process through launchd cleared the error, and the page, the API and the overlay link all returned 200. A restart after each build is not yet part of the deploy, so the status is Mitigated.

## Impact

- The app's page returned HTTP 500. The API kept working.
- How long the page was down is not recorded. If the build was the trigger, as inferred below, the errors began after that build, and the record places the build only after 8 Nov.
- No data loss is recorded.

## Detection

How the error was noticed is not recorded, and no alert is recorded.

## Timeline

All dates 2026, US Eastern (EST). Times of day were not recorded.

| Date | Event |
|---|---|
| 8 Nov | The server process starts |
| After 8 Nov, date not recorded | The frontend is rebuilt. The server process keeps running |
| Not recorded | The page starts returning HTTP 500 |
| 10 Dec | Error found: EPERM reading the built page, API still working. The process wrapper is stopped and launchd starts it again. Page, API and overlay link all return 200 |

## Root cause analysis

Observed: the server process got EPERM reading the built page file. It had been running since 8 Nov, and the last frontend build came after that. A fresh process read the same file without error.

Inferred: the process that predated the build had lost read access to the rebuilt file, and a new process had it. How the rebuild took read access away from the older process is not recorded, so a five whys chain stops at the first step.

## Contributing factors

1. The server process kept running across a frontend build, and no restart after the build is recorded.
2. The API kept working, so a check of the API alone would have passed. Whether any monitor covers this app is not recorded.

## Resolution and verification

On 10 Dec the process wrapper was stopped and launchd, which supervises it, started it again. The fix was then checked on every path a user takes: the page, the API and the link over the overlay all returned HTTP 200.

## Corrective and preventive actions

| Action | Type | Status | Verification |
|---|---|---|---|
| Restart the server process | Mitigate | Done | Page, API and overlay link returned 200 |
| Restart the server as part of each frontend build | Prevent | Open | Proposed in this report |
| Check the page, not only the API, in uptime monitoring | Detect | Open | Proposed in this report |

## What I learned

- A long running process carries state from before the last deploy. A deploy is finished when the serving process has restarted and a request to the changed path succeeds.
- Health checks have to exercise the user facing path. The API returned 200 while the page returned 500, so an API check alone would have reported healthy.
- A fix is verified on every path a user takes. Here that meant the page, the API and the overlay link.

Skills shown: macOS launchd service management, deployment verification, HTTP health checks, file permission diagnosis.
