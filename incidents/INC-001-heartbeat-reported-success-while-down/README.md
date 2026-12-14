# INC-001: Heartbeat monitor reported success while sending nothing

| Field | Value |
|---|---|
| ID | INC-001 |
| Severity | SEV2 ([scale](../README.md#severity-scale)) |
| Status | Resolved |
| Period | Before 13 Aug 2026 (US Eastern). Exact dates and times not recorded |
| Duration | About 20 hours of missed check ins, reconstructed backwards from the alert |
| Detection method | Off site dead man switch alert |
| Services affected | Off site heartbeat monitoring of the control plane host |
| Root cause category | Credential |
| Author | Islam Elsayed |

## Executive summary

For about 20 hours the control plane host's heartbeat job posted to a placeholder identifier and logged success on every run. The credential store held a placeholder where the real check in identifier belonged. The off site dead man switch saw the silence and raised the alert it was built for. The host stayed up, and no outage or data loss is recorded. The identifier was replaced and the fix was proved by stopping the heartbeat on purpose and receiving the alert. A monitor now counts as working only after a deliberate failure has fired it.

## Impact

- Off site monitoring was blind for about 20 hours. Every other check runs on the control plane host, so a host failure in that window would have raised no alert.
- The host was up throughout. No outage and no data loss are recorded.
- The 20 hour figure is reconstructed backwards from the time of the alert.

## Detection

The dead man switch raised the alert from outside the host, which is the failure path it exists for. From inside the host nothing looked wrong: the scheduled job ran on time and logged success on each run. The alert came about 20 hours after the first missed check in. The grace period configured at the time is not recorded, so whether 20 hours was the expected delay is unknown.

## Timeline

No dates or times were recorded. The order of events is known.

| Step | Event |
|---|---|
| 1 | A placeholder sits in the credential store where the real check in identifier belongs. When it was written is not recorded. |
| 2 | The heartbeat job runs on schedule, posts to a destination that does not exist and logs success. This continues for about 20 hours. |
| 3 | The dead man switch fires. |
| 4 | First hypothesis: the host is down or has lost its network path. The host is healthy, so the hypothesis is ruled out. |
| 5 | The heartbeat job and its stored credential are checked. The placeholder is found and replaced with the real identifier. |
| 6 | The heartbeat is stopped on purpose. The outside service raises an alert and it is delivered. |

## Root cause analysis

The heartbeat job read its target identifier from the credential store. The stored value was a placeholder, so every check in went to a destination that did not exist. The job treated "request sent" as success and never checked whether the outside service accepted the check in.

1. Why did the dead man switch alert? It received no check ins for about 20 hours.
2. Why were there no check ins? The heartbeat job posted to a placeholder identifier.
3. Why did the job use a placeholder? The credential store held one. How it got there is not recorded.
4. Why did nothing on the host notice? The job's success signal was the request leaving the host, not the outside service accepting it.

## Contributing factors

1. The job measured success on the sending side only.
2. The stored identifier was not validated against the live service after it was written.
3. The alert path had not yet been exercised by a deliberate failure.

Factors 2 and 3 are inferred from the controls adopted after the fix.

## Resolution and verification

The placeholder was replaced with the real check in identifier. To verify the whole path, the heartbeat was stopped on purpose. The outside service raised an alert and it was delivered, which proved the chain from the host through the outside service to the alert.

## Corrective and preventive actions

| Action | Owner | Type | Status | Verification |
|---|---|---|---|---|
| Replace the placeholder with the real check in identifier | Islam Elsayed | Mitigate | Done | Heartbeat stopped on purpose; the alert arrived |
| Test each monitor's alert path with a deliberate failure before counting it as working | Islam Elsayed | Detect | In place | Applied to this heartbeat at the fix. No later test is recorded |
| Validate any stored external identifier against the live service after writing it | Islam Elsayed | Prevent | In place | No test recorded |
| Make jobs fail loudly when a secret is missing or wrong (roadmap item 4) | Islam Elsayed | Detect | Open | None yet |
| Move secrets into a secrets vault (roadmap item 5) | Islam Elsayed | Prevent | Open | None yet |

## What I learned

- A job that logs success has only proved that it ran. The heartbeat counted a sent request as success, and the only component that knew the truth was the receiving service. Success has to be measured where the work lands.
- A monitor is unproven until a deliberate failure fires it. I now stop a heartbeat on purpose and wait for the alert before I count the monitor as working.
- A dead man switch alert means the check ins stopped. It does not prove the host died, so I check the sender and its stored credential alongside the host.
- A stored value that points at an external service is checked against that service when it is written, not assumed correct. A placeholder and a real identifier look the same to the job that reads them.

Skills shown: dead man switch monitoring, alert path testing, credential validation, scheduled job verification.
