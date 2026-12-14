# INC-008: Expired TLS certificate blocked every browser from the web console for a week

| Field | Value |
|---|---|
| ID | INC-008 |
| Status | Resolved |
| Severity | SEV3 |
| Period | 3 to 10 Dec 2026 (US Eastern). Times of day not recorded |
| Duration | About a week |
| Services affected | The private web console on the control plane host |
| Author | Islam Elsayed |

## Summary

On 3 Dec 2026 the TLS certificate for the private web console on the control plane host expired, and the console refused every browser until 10 Dec. Renewal was a manual step, and no expiry alert is recorded. It was renewed by hand on 10 Dec, and a daily job now renews it at 21 days left and checks both the key and the certificate the console serves.

## Impact

- The web console refused every browser for about a week, from 3 to 10 Dec. The dates come from the change log; the times were not recorded.
- Whether other services used the same certificate is not recorded.
- No data loss is recorded.

## Detection

How the expiry was noticed is not recorded. No alert on the approaching or past expiry is recorded. The fix came about a week after the certificate expired.

## Timeline

All dates 2026, US Eastern (EST). Times of day were not recorded. Times shown are scheduled times.

| Date | Event |
|---|---|
| 3 Dec | The certificate expires. From here on the console refuses every browser. |
| 10 Dec | A new certificate is issued with the overlay's certificate command. The expired files are kept beside it under a new name. The console service is restarted. The new certificate runs to 2 Feb 2027. Renewal is still manual. |
| 10 Dec | Renewal is automated: a daily job at 04:15 now handles it. |

## Root cause

The certificate reached its expiry date and nothing renewed it. Renewal was a manual step, and no reminder or alert for it is recorded. Why the manual renewal did not happen before 3 Dec is not recorded.

## Contributing factors

1. Renewal was manual.
2. No alert on certificate expiry is recorded.

## Resolution

On 10 Dec the certificate was renewed by hand and the console service was restarted. The record gives the new expiry date, 2 Feb 2027. A browser check after the restart is not recorded.

The same day a daily renewal job went in, at 04:15. When 21 days or fewer are left, it renews the certificate and checks that the new key matches. It keeps the previous pair, restarts the console and confirms the console serves the new certificate. It stays silent unless something needs attention.

## What went well

- Renewal was automated the same day as the hand fix.
- The automated job checks its own work twice: the key before switching, and the served certificate after the restart.

## What went poorly

- The console was unusable from any browser for about a week.
- No alert before or after the expiry is recorded.

## Action items

| Action | Type | Status | Verification |
|---|---|---|---|
| Renew the certificate by hand and restart the console | Mitigate | Done | New certificate runs to 2 Feb 2027. No browser check is recorded |
| Renew daily when 21 days or fewer are left, check the key matches, keep the previous pair, restart the console and confirm it serves the new certificate | Prevent | In place | Not yet exercised. With the 21 day threshold, the first renewal falls around 12 Jan 2027 |
| Alert on certificate expiry from a check that does not depend on the renewal job | Detect | Open | None yet. Proposed in this report, not yet on the roadmap |

## Open questions

- At what time on 3 Dec did the certificate expire, and when on 10 Dec was it replaced?
- How was the expiry noticed?
- Did any other service use the same certificate?
- Did the first automatic renewal, due around 12 Jan 2027, run and pass its checks?

## Lessons

- A manual renewal with no alert is an outage with a date already on it. This one came due on 3 Dec.
- The renewal job is silent when healthy, like the backup watchdog in [INC-007](../INC-007-backups-stopped-13-days-alerts-unread/). A silent job that stops running looks the same as a healthy one, which is why an expiry check outside the job is listed as open.
