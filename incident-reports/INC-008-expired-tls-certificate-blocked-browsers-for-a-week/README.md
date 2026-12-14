# INC-008: Expired TLS certificate blocked every browser from the web console for a week

| Field | Value |
|---|---|
| ID | INC-008 |
| Severity | SEV3 ([scale](../README.md#severity-scale)) |
| Status | Resolved |
| Period | 3 to 10 Dec 2026 (US Eastern, EST). Times of day not recorded |
| Duration | About a week |
| Detection method | Not recorded. No expiry alert is recorded |
| Services affected | The private web console on the control plane host |
| Root cause category | Credential |
| Author | Islam Elsayed |

## Executive summary

The TLS certificate for the private web console on the control plane host expired on 3 Dec 2026, and no browser could open the console for about a week. Renewal was a manual step, and no expiry alert is recorded. On 10 Dec the certificate was reissued, valid to 2 Feb 2027. The same day renewal became a daily automated job. It renews at 21 days left, checks that the key matches, restarts the console and confirms the console serves the new certificate. A browser check after the manual renewal is not recorded, and the job has not run a renewal yet.

## Impact

- No browser could open the web console from 3 to 10 Dec, about a week. The dates come from the change log.
- Whether other services used the same certificate is not recorded.
- No data loss is recorded.

## Detection

How the expiry was noticed is not recorded, and no alert on the approaching or past expiry is recorded. The change log dates the outage from the expiry on 3 Dec to the renewal on 10 Dec.

## Timeline

All dates 2026, US Eastern (EST). Times shown are scheduled times.

| Date | Event |
|---|---|
| 3 Dec | The certificate expires. Browsers refuse the console from here on |
| 10 Dec | New certificate issued with the overlay's certificate command. Expired files kept under a new name. Console restarted. New certificate valid to 2 Feb 2027 |
| 10 Dec | Renewal automated as a daily job at 04:15 |

## Root cause analysis

The certificate reached the end of its validity period and nothing renewed it. Renewal was a manual step with no recorded reminder or alert. Why the manual renewal did not happen before 3 Dec is not recorded, and a five whys chain stops there.

## Contributing factors

1. Renewal depended on a manual step.
2. No monitoring of certificate expiry is recorded.

## Resolution and verification

On 10 Dec the certificate was renewed by hand, the expired pair was kept, and the console was restarted. The record gives the new expiry date, 2 Feb 2027. A browser check after the restart is not recorded.

The same day a daily renewal job went in at 04:15. When 21 days or fewer remain, it renews the certificate, checks that the new key matches it, keeps the previous pair, restarts the console and confirms that the console serves the new certificate. It stays silent unless something needs attention. It has not run a renewal yet; with the 21 day threshold, the first one falls around 12 Jan 2027.

## Corrective and preventive actions

| Action | Owner | Type | Status | Verification |
|---|---|---|---|---|
| Renew the certificate by hand and restart the console | Islam Elsayed | Mitigate | Done | New certificate valid to 2 Feb 2027. No browser check recorded |
| Renew daily at 21 days or fewer, check the key, keep the previous pair, restart and confirm the served certificate | Islam Elsayed | Prevent | In place | No renewal run recorded yet. The first is expected around 12 Jan 2027 |
| Alert on certificate expiry from a check that does not depend on the renewal job | Islam Elsayed | Detect | Open | Proposed in this report |

## What I learned

- Certificates need automated renewal and expiry monitoring. A manual renewal with no alert is an outage with a date already on it.
- A renewal is verified by what the endpoint serves. A new file on disk proves nothing until the restarted service presents it, so the job checks the served certificate.
- A job that is silent when healthy needs an independent check. If the renewal job stops running it looks the same as a healthy one, so an expiry check outside the job is the next control.

Skills shown: TLS certificate lifecycle, automated renewal, endpoint verification, scheduled job design.
