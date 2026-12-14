# INC-004: Service crash looped 96,499 times over twelve days

| Field | Value |
|---|---|
| ID | INC-004 |
| Status | Resolved |
| Severity | SEV3 |
| Period | 3 to 15 Nov 2026 (US Eastern). Times of day not recorded |
| Duration | About 12 days |
| Services affected | The browser terminal service on the control plane host |
| Author | Islam Elsayed |

## Summary

From 3 to 15 Nov 2026 the browser terminal on the control plane host refused connections, because its login secret did not survive the hardware move in [INC-002](../INC-002-hardware-migration-lost-secrets-and-backups/). The start script exited with code 44 on every start and the supervisor restarted it 96,499 times, with no alert on that count recorded; nothing else depended on the service. A new secret was created and the login tested on 15 Nov, so the incident is resolved.

## Impact

- The browser terminal was unavailable for about 12 days.
- The service was started and exited 96,499 times, each time with exit code 44. The count is the supervisor's restart counter at the time of the fix.
- No other service depended on it, so nothing else was affected.
- No data loss is recorded.

## Detection

The status dashboard listed the service as failing within days of the move, and it went on the open items list. It stayed there because nothing depended on it. On 13 Nov a migration status note listed setting the terminal's password as one of four tasks waiting for the owner at the machine. The fix came on 15 Nov, after the owner reported that the terminal was not working.

No alert is recorded. The supervisor counted the restarts, but nothing alerted on that count, so the loop raised no signal of its own.

## Timeline

All dates 2026, US Eastern. Times of day were not recorded.

| Date | Event |
|---|---|
| 3 Nov | Host moves to new hardware. The service exits on every start from then on. |
| Within days, date not recorded | Status dashboard shows the service failing. It goes on the open items list. |
| 13 Nov | Migration status note lists the terminal password among four tasks for the owner at the machine. |
| 15 Nov | Owner reports the terminal not working. Cause confirmed: secret missing, 96,499 restarts, exit code 44. New secret created, service restarted, login tested. |

## Root cause

The start script read the service's login secret from the keychain. The hardware move did not carry that keychain item over, so the script exited before the service started. The supervisor treated each exit as a reason to start the service again. The result was a restart loop that never ended.

## Contributing factors

1. The start script exited quietly on a missing secret.
2. The supervisor counted the restarts, but nothing alerted on the count, so 96,499 failed starts looked like a service under management.
3. The fix was queued for the owner to set a password at the machine. With no dependents, nothing raised its priority.

## Resolution

On 15 Nov a new random secret was created in the active keychain and the service was restarted. The login was then checked on the host itself and over the overlay. A request with no login got HTTP 401, a wrong password got 401, and the correct login got 200. Those checks covered the login. Opening a terminal session in a browser was left to the owner, and that result is not recorded.

## What went well

- The dashboard showed the failure, so the signal existed.
- The missing secret was already on the open items list, and the fix took one session.
- The fix was tested from both sides: refused without a valid login, accepted with one, locally and over the overlay.

## What went poorly

- The service was down for about 12 days. For how much of that the dashboard showed it failing is not recorded.
- The restart loop made the service look managed when it was not working.
- This was the fourth failure with the same shape: a missing or wrong secret, then a quiet exit. It was the third caused by the same hardware move.

## Action items

No structural change has been made yet. Only the direct fix is done.

| Action | Type | Status | Verification |
|---|---|---|---|
| Create a new secret and restart the service | Mitigate | Done | 401 with no login and with a wrong password; 200 with the correct login; on the host and over the overlay |
| Add restart counts to the weekly host health report | Detect | Open | Still listed as proposed in a 28 Nov 2026 review |
| Make jobs fail loudly on missing secrets (roadmap item 4) | Detect | Open | None yet |
| Replace the single keychain with a secrets vault (roadmap item 5) | Prevent | Open | None yet |

## Open questions

- On what date did the dashboard first show the service failing?
- Has restart counting been added to the weekly health report since 28 Nov 2026?

## Lessons

- A supervisor that restarts a crashing service forever made it look managed for 12 days. Restart counts need an alert.
- A failure that shows on a dashboard but raises no alert waits until someone needs the service.
