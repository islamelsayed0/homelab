# INC-004: A service that crash looped for twelve days

| Field | Value |
|---|---|
| ID | INC-004 |
| Status | Resolved |
| Severity | SEV3 |
| Period | 3 to 15 Nov 2026 (US Eastern) |
| Duration | About 12 days |
| Services affected | The browser terminal service on the control plane host |
| Author | Islam Elsayed |

## Summary

After the control plane host moved to new hardware ([INC-002](INC-002-migration-moved-everything-except-secrets.md)), the browser terminal service refused connections. Its login secret was one more keychain item that did not migrate. The start script could not read it and exited, the service supervisor started it again, and that repeated 96,499 times over twelve days. A new secret was created on 15 Nov and the service was verified working.

## Impact

- The browser terminal was unavailable for about twelve days.
- The service was restarted 96,499 times. Each start exited with the same error code.
- Nothing else depended on the service, so no other service was affected.
- No data loss.

## Detection

The status dashboard listed the service as failing within days of the move, and it went on the open items list. It stayed there because nothing else depended on it. It was fixed on 15 Nov, after the owner reported that it was not working. No alert fired on the restart count, because nothing counted restarts.

## Timeline

All dates 2026, US Eastern. Times of day were not recorded.

| Date | Event |
|---|---|
| 3 Nov | Host moves to new hardware. The service starts failing on every start. |
| Within days | Status dashboard shows the service failing. It goes on the open items list. |
| 13 Nov | Open items list the secret as waiting for the owner to set it at the machine. |
| 15 Nov | Owner reports the service not working. Cause confirmed: secret missing, 96,499 restarts. New secret created, service restarted and verified. |

## Root cause

The start script read the service's login secret from the keychain. The migration did not carry that keychain item over, so the script exited before the service started. The supervisor treated each exit as a reason to start it again, so the failure became a permanent restart loop instead of a stopped service.

## Contributing factors

- The script exited quietly on a missing secret instead of reporting it loudly.
- Nothing counted restarts, so 96,499 failed starts looked the same as a managed service.
- The fix waited for the owner to choose and type a password at the machine, and the service had no dependents to raise its priority.

## Resolution

A new random secret was generated straight into the active keychain, so it never appeared in a file. The service was restarted. Checks afterwards: a request without a login was refused, a wrong password was refused, and the correct login was accepted, both on the host itself and over the overlay.

## What went well

- The dashboard did show the failure. The signal existed.
- The missing secret was already on the open items list, so the fix took one session.
- The fix was verified from both sides: refused without a login, accepted with one, locally and over the overlay.

## What went poorly

- A visible failure stayed open for twelve days.
- The restart loop made the service look managed when it was not working at all.
- This was the fourth incident with the same shape, a missing or wrong secret followed by a quiet exit, and the third caused by the same migration.

## Action items

| Action | Type | Status |
|---|---|---|
| Create a new secret and restart the service | Mitigate | Done |
| Add restart counts to the weekly host health report | Detect | Open |
| Fail loudly on missing secrets (roadmap item 4) | Detect | Open |
| Secrets vault instead of a single keychain (roadmap item 5) | Prevent | Open |

## Lessons

- A restart loop is not health. A supervisor that restarts a crashing service forever makes it look managed. Count the restarts and alert on them.
- A failure that is visible but not alerted on can wait as long as nobody needs the service.
- Nothing structural has changed yet as a result of this incident. The open items above are the honest status.
