# INC-004: Service crash looped 96,499 times over twelve days

| Field | Value |
|---|---|
| ID | INC-004 |
| Severity | SEV3 ([scale](../README.md#severity-scale)) |
| Status | Resolved |
| Period | 3 to 15 Nov 2026 (US Eastern, EST). Times of day not recorded |
| Duration | About 12 days |
| Detection method | Status dashboard showed the service failing. No alert on the restart count |
| Services affected | The browser terminal on the control plane host |
| Root cause category | Credential |
| Author | Islam Elsayed |

## Executive summary

After the hardware move in [INC-002](../INC-002-hardware-migration-lost-secrets-and-backups/), the browser terminal on the control plane host exited with code 44 on every start for about 12 days. launchd, the macOS service supervisor, restarted it 96,499 times. The keychain item holding its login secret had not migrated. Nothing depended on the service, and no data was at risk. On 15 Nov a new secret was created, and authentication was checked on the host and over the overlay with correct, wrong and absent credentials. A full terminal session in a browser was not recorded. Restart count monitoring and loud failure on missing secrets are the open controls.

## Impact

- The browser terminal was unavailable for about 12 days.
- The service was started and exited 96,499 times, each time with exit code 44. The count is launchd's restart counter at the time of the fix.
- No other service depended on it, and no data loss is recorded.

## Detection

The status dashboard listed the service as failing within days of the move, and it went on the open items list. It was triaged as low priority because nothing depended on it. On 13 Nov a migration status note listed setting the terminal's password among four tasks that needed the owner at the machine. The fix came on 15 Nov, after the owner reported the terminal not working. launchd counted every restart, but no alert read that count, so the loop raised no signal of its own.

## Timeline

All dates 2026, US Eastern. Times of day were not recorded.

| Date | Event |
|---|---|
| 3 Nov | Host moves to new hardware. The service exits with code 44 on every start from here on |
| Within days, date not recorded | Status dashboard shows the service failing. It goes on the open items list |
| 13 Nov | Migration status note lists the terminal password among four tasks for the owner at the machine |
| 15 Nov | Terminal reported not working. Cause confirmed: keychain item missing, 96,499 restarts, exit code 44. New secret created, service restarted, authentication tested |

## Root cause analysis

The start script read the service's login secret from a keychain item. The hardware move did not carry that item over, so the script exited with code 44 before the service started. launchd treated each exit as a reason to start the job again, which produced a restart loop with no end.

1. Why was the terminal unavailable? Its start script exited with code 44 on every start.
2. Why did the script exit? The keychain item holding the login secret was missing.
3. Why was it missing? It did not migrate in the hardware move ([INC-002](../INC-002-hardware-migration-lost-secrets-and-backups/)).
4. Why did 96,499 restarts raise no alert? launchd counted them, and nothing alerted on the count.

## Contributing factors

1. The start script exited on a missing secret with nothing that could raise an alert.
2. Restart counts were not monitored, so 96,499 restarts produced no signal.
3. Triage by dependency kept the item low on the list, because no other service needed it.

## Resolution and verification

On 15 Nov a new random 24 character secret was created in the active keychain and the service was restarted through launchd. Authentication was then checked on the host itself and over the overlay, with correct, wrong and absent credentials:

| Request | Expected | Result |
|---|---|---|
| No credentials | 401 | 401 |
| Wrong password | 401 | 401 |
| Correct login | 200 | 200 |

Opening a full terminal session in a browser was left to the owner, and that result is not recorded.

## Corrective and preventive actions

| Action | Owner | Type | Status | Verification |
|---|---|---|---|---|
| Create a new secret and restart the service | Islam Elsayed | Mitigate | Done | 401 with no login and with a wrong password, 200 with the correct login, on the host and over the overlay |
| Add restart counts to the weekly host health report | Islam Elsayed | Detect | Open | Still listed as proposed on 28 Nov 2026 |
| Make jobs fail loudly on missing secrets (roadmap item 4) | Islam Elsayed | Detect | Open | None yet |
| Replace the single keychain with a secrets vault (roadmap item 5) | Islam Elsayed | Prevent | Open | None yet |

## What I learned

- A restart loop is not health. launchd restarted the terminal 96,499 times and nothing read the count, so the restart count and a repeated exit code need an alert of their own.
- A dashboard is for diagnosis and an alert is for detection. A failure that only shows on a dashboard waits until someone needs the service.
- An authentication fix is verified with bad credentials as well as good ones. A 200 with the right login proves little until no login and a wrong login both get 401.

Skills shown: macOS launchd service supervision, exit code analysis, keychain secrets management, HTTP authentication testing.
