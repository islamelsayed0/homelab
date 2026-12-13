# INC-001: Monitoring that was silently dead

| Field | Value |
|---|---|
| ID | INC-001 |
| Status | Resolved |
| Severity | SEV2 |
| Period | Not recorded. Before 13 Aug 2026, the date this incident was first published |
| Duration | About 20 hours of missed check ins before the alert fired |
| Services affected | External dead man switch (the heartbeat from the control plane host) |
| Author | Islam Elsayed |

## Summary

For about 20 hours, the external dead man switch received no check ins from the control plane host (date not recorded, before 13 Aug 2026). It is the only monitor that keeps working if that host dies. A placeholder value sat in the credential store where the real check in identifier belonged. The heartbeat job posted to nothing and reported success on every run. The host stayed up, and no outage or data loss is recorded. The stored value was corrected and the alert path was tested by stopping the heartbeat on purpose, so the incident is resolved.

## Impact

- Monitoring: for about 20 hours there was no working outside monitor. Every other check runs on the control plane host, so if that host had failed in the window, no alert would have fired.
- Services: the host was up for the whole period. No outage is recorded.
- Data: no loss is recorded.

The 20 hour figure was worked out backwards from the time of the alert. The exact start and end times were not recorded.

## Detection

The dead man switch raised the alert itself, which is the path it was built for. It fired about 20 hours after the first missed check in. Why it took that long is not recorded; the grace period configured at the time would show whether 20 hours was expected.

From inside the host nothing looked wrong. The heartbeat job ran on schedule and logged success each time.

## Timeline

No dates or times were recorded. The order of events is known.

| Step | Event |
|---|---|
| 0 | The heartbeat is in place. The control plane host checks in with an outside service on a schedule, and that service alerts if check ins stop. |
| 1 | A placeholder value is in the credential store in place of the real check in identifier. When it was written is not recorded. |
| 2 | The heartbeat job runs on schedule, posts to nothing and reports success. This goes on for about 20 hours. |
| 3 | The dead man switch fires. |
| 4 | Investigation starts from the assumption that the host is down or has lost its network path. The host is healthy. |
| 5 | The placeholder is found and replaced with the real identifier. |
| 6 | The heartbeat is stopped on purpose. The outside service raises an alert and it arrives. |

## Root cause

The heartbeat job read its target identifier from the credential store. The stored value was a placeholder, so every check in went to a destination that did not exist. The outside service saw silence and, about 20 hours later, alerted. How the placeholder got into the credential store is not recorded.

## Contributing factors

1. The heartbeat job counted a sent request as success. It did not check whether the outside service accepted the check in.
2. The stored identifier was not checked against the live service after it was written.
3. The alert path had not been tested by triggering it on purpose.

Factors 2 and 3 are inferred from the practices adopted after the fix.

## Resolution

The stored value was replaced with the real check in identifier. The heartbeat was then stopped on purpose, and the outside service raised an alert that was delivered. That confirmed the path from the host to the alert.

## What went well

- The outside monitor fired. Every local signal said healthy, so nothing else would have shown the fault.
- The fix was confirmed by triggering a real alert.

## What went poorly

- About 20 hours passed between the first missed check in and the alert.
- This alert normally means a dead host, so the first effort went to a host that was healthy.

## Where we got lucky

The control plane host stayed up during those 20 hours. Had it failed, the one monitor built for that case was the one that was broken.

## Action items

| Action | Type | Status | Verification |
|---|---|---|---|
| Replace the placeholder with the real check in identifier | Mitigate | Done | Heartbeat stopped on purpose; the outside alert arrived |
| Test each monitor's alert path by triggering it before counting the monitor as working | Detect | In place | Applied to this heartbeat at the fix. No later test is recorded |
| Check any stored external identifier against the live service after writing it | Prevent | In place | Not recorded |
| Make jobs fail loudly when a secret is missing or wrong (roadmap item 4) | Detect | Open | None yet |
| Move secrets into a secrets vault (roadmap item 5) | Prevent | Open | None yet |

## Open questions

- When did this happen? Only "before 13 Aug 2026" is recorded.
- Why did the alert fire about 20 hours after the first missed check in: the configured grace period, or a delay in delivery?
- How did the placeholder get into the credential store?

## Lessons

- The check that lives outside the system it watches needs its own test. Here it was the only outside check, and it was broken while the job reported success.
- The same shape, a wrong or missing secret followed by a quiet exit, came back in [INC-002](INC-002-migration-moved-everything-except-secrets.md) and [INC-004](INC-004-service-crash-looped-twelve-days.md).
