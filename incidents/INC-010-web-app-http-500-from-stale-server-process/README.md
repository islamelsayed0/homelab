# INC-010: Web app page returned HTTP 500 from a stale server process

| Field | Value |
|---|---|
| ID | INC-010 |
| Status | Mitigated |
| Severity | SEV3 |
| Period | Found and fixed 10 Dec 2026 (US Eastern). Start not recorded |
| Duration | Not recorded |
| Services affected | The page of a personal web app on the control plane host. Its API kept working |
| Author | Islam Elsayed |

## Summary

On 10 Dec 2026 the page of a personal web app on the control plane host was found answering HTTP 500, while its API still worked. Its server process had run since 8 Nov, before the last frontend build, and got a permission error (EPERM) reading the built page. A restart fixed it, and the page, API and overlay link all answered 200; with no restart after builds recorded, the status is Mitigated.

## Impact

- The app's page answered HTTP 500. The API kept working.
- How long the page was down is not recorded. If the build was the trigger, as inferred under Root cause, the errors began after that build. Its date is not recorded beyond "after 8 Nov".
- No data loss is recorded.

## Detection

How the error was noticed is not recorded. No alert is recorded.

## Timeline

All dates 2026, US Eastern (EST). Times of day were not recorded.

| Date | Event |
|---|---|
| 8 Nov | The server process starts. |
| After 8 Nov, date not recorded | The frontend is rebuilt. The server process keeps running. |
| Not recorded | The page starts answering HTTP 500. |
| 10 Dec | The error is found: EPERM reading the built page file, with the API still working. The process wrapper is stopped and the supervisor starts it again. The page, the API and the overlay link all answer 200. |

## Root cause

Observed: the server process got EPERM when it read the built page file. It had been running since 8 Nov, and the last frontend build came after that. A restart cleared the error.

Inferred: the process that predated the build had lost read access to the rebuilt file, and a fresh process had it. The restart fixing the error supports this. How a rebuild took read access away from the older process is not recorded.

## Contributing factors

1. The server process kept running across a frontend build. No restart after the build is recorded.
2. The API kept working, so a check of the API alone would have passed. Whether any monitor checks this app is not recorded.

## Resolution

On 10 Dec the process wrapper started by the supervisor was stopped, and the supervisor started it again. The page, the API and the link over the overlay then all answered HTTP 200.

## What went well

- The fix was one restart, and it was checked on all three paths: the page, the API and the overlay link.

## What went poorly

- When the errors began and how long they lasted are not recorded.
- A healthy API said nothing about the page.

## Action items

| Action | Type | Status | Verification |
|---|---|---|---|
| Restart the server process | Mitigate | Done | Page, API and overlay link answered 200 |
| Restart the server as part of each frontend build | Prevent | Open | None yet. Proposed in this report, not yet on the roadmap |
| Check the page, not only the API, in uptime monitoring | Detect | Open | None yet. Proposed in this report. Whether a monitor covers this app is not recorded |

## Open questions

- When was the last frontend build, and when did the page start answering 500?
- How was the error noticed?
- What made the rebuilt file unreadable to the older process?
- Does any uptime monitor cover this app, and does it check the page or the API?

## Lessons

- A process that started before a build may not be able to read what the build produced. Restarting after each build would close that gap.
- The API answered while the page failed. A check of one says nothing about the other.
