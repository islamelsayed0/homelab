# INC-001: Monitoring that was silently dead

| Field | Value |
|---|---|
| ID | INC-001 |
| Status | Resolved |
| Severity | SEV2 |
| Date | Not recorded. Before 13 Aug 2026, when this incident was first published |
| Duration | About 20 hours of missed check ins before the alert |
| Services affected | External dead man switch, the only monitor that survives a failure of the control plane host |
| Author | Islam Elsayed |

## Summary

The external dead man switch alerted that the control plane host had stopped checking in. The host was healthy. A placeholder value had been left in the credential store where the real check in identifier belonged, so the heartbeat was sent to nothing. The scheduled job ran on time and reported success on every run for about 20 hours. The stored value was corrected and the alert path was tested end to end.

## Impact

- For about 20 hours the environment had no working outside monitor. If the control plane host had failed in that window, nothing would have alerted, because every other check runs on that host.
- No service outage. The host and its services were up throughout.
- No data loss.

## Detection

The dead man switch itself raised the alert when check ins stopped arriving. That is the designed detection path, but it fired about 20 hours after the check ins first went missing. From inside the host nothing looked wrong: the job ran on schedule and reported success. Why the alert took that long is not recorded.

## Timeline

Times of day were not recorded. The order of events is known.

1. A placeholder value is in the credential store instead of the real check in identifier. When it was written is not recorded.
2. The heartbeat job runs on schedule, posts to nothing, and reports success. This continues for about 20 hours.
3. The dead man switch alert fires.
4. Investigation starts on the assumption that the host or its network path is down. The host is found healthy.
5. The placeholder is found and replaced with the real identifier.
6. The heartbeat is stopped on purpose to confirm that an alert arrives. It does.

## Root cause

The heartbeat read its target identifier from the credential store, and the stored value was a placeholder rather than the real identifier. Every check in went to a destination that did not exist.

## Contributing factors

- The heartbeat job treated "request sent" as success and did not check that the outside service accepted the check in.
- The stored value was assumed correct once written and was not checked against the live service.
- The alert path had not been tested by deliberately triggering it.

## Resolution

The stored value was corrected. The whole path was then verified by stopping the heartbeat and confirming that the outside service raised an alert and that it was delivered.

## What went well

- The outside monitor did eventually fire. Without it, the fault would have stayed invisible, since every local signal said healthy.
- The end to end test after the fix proved the alert path instead of assuming it.

## What went poorly

- About 20 hours passed between the first missed check in and the alert.
- The first line of investigation looked for a dead host, which is what the alert normally means, so time went to the wrong component.

## Where we got lucky

The host did not fail during those 20 hours. Had it failed, the one monitor built to catch that failure was the one that was broken.

## Action items

| Action | Type | Status |
|---|---|---|
| Correct the stored check in identifier | Mitigate | Done |
| Treat no monitor as working until its alert path has been tested by triggering it | Detect | Done |
| Verify configuration that names an external identifier against the live service, not against the note it was copied from | Prevent | Done |
| Make jobs fail loudly when a secret is missing or wrong (roadmap item 4) | Detect | Open |
| Move secrets into a proper secrets vault (roadmap item 5) | Prevent | Open |

## Lessons

- Monitoring can fail in a way that looks the same as everything being healthy. At least one check has to live outside the system it watches, and that check needs its own test.
- A job that reports success without checking the response is reporting that it ran, not that it worked.
- The same pattern, a wrong or missing secret followed by a quiet exit, came back in [INC-002](INC-002-migration-moved-everything-except-secrets.md) and [INC-004](INC-004-service-crash-looped-twelve-days.md).
