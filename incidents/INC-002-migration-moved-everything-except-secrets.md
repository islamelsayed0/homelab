# INC-002: A migration that moved everything except the secrets

| Field | Value |
|---|---|
| ID | INC-002 |
| Status | Resolved |
| Severity | SEV1 |
| Period | 3 to 13 Nov 2026 (US Eastern) |
| Duration | Backups failing 3 to 9 Nov. Other faults fixed one at a time over the following days |
| Services affected | External heartbeat, both restic backup jobs, services bound to the overlay address, remote access, overlay publishing, phone messaging channel, browser terminal |
| Author | Islam Elsayed |

## Summary

On 3 Nov 2026 the control plane host moved to new hardware with the operating system's migration tool, restoring from a Time Machine backup. Every file came back, but the login keychain was restored under a renamed file locked with the old host's password, so every service secret was effectively missing. Scripts that needed a secret exited quietly: the heartbeat went silent and both restic backup jobs failed. Their earlier history became unreadable. The move also dropped permissions and remote access settings, and the host got a new overlay address.

## Impact

- **Backups.** The vault backup failed every hour from 3 to 7 Nov and the host's nightly backup failed every night from 4 to 9 Nov. Time Machine kept running, so one copy existed, on the same physical drive as the restic data.
- **Backup history lost.** Both restic repositories were restarted with new passwords because the old ones could not be recovered. The vault's old repository was deleted. The host's old repository is kept but cannot be read.
- **Monitoring.** The dead man switch reported the host down while it was up.
- **Services and access.** Services bound to the old overlay address crashed on start. Remote login, screen sharing and overlay publishing were off. The phone messaging channel rejected the owner because its approved sender list did not migrate. The browser terminal stayed down for twelve days ([INC-004](INC-004-service-crash-looped-twelve-days.md)). One chat integration lost its secret and was taken out of service rather than repaired.

## Detection

The dead man switch fired and the backup watchdog reported the failed nightly backup. The failing hourly vault backup was found on 7 Nov during a manual check. The other faults surfaced one at a time as each service was used. The time of the first alert is not recorded.

## Timeline

All dates 2026, US Eastern. Times of day were not recorded except where shown.

| Date | Event |
|---|---|
| 1 Nov | Vault restore rehearsed in a second user account and passed. Migration checklist written. |
| 3 Nov | Host restored on new hardware from the Time Machine backup taken at 12:12 EST. Old host kept untouched as rollback. Vault backup starts failing. Messaging sender approved again. |
| 3 Nov onward | Old overlay address replaced in launch configurations, dashboards and seven uptime monitors. Remote login, screen sharing and overlay publishing restored. |
| 4 Nov | First failed nightly host backup. |
| 7 Nov | Vault backup moved to a new repository. A monitor push URL still on the old address fixed. |
| 9 Nov | Host backup moved to a new repository. Two snapshots, integrity check clean. |
| By 13 Nov | Heartbeat check in URL and backup password restored in the active keychain. |
| 17 Nov | Old host wiped. |

## Root cause

The migration tool restored the login keychain under a renamed file locked with the old host's password. The keychain the services read on the new host held none of their secrets, and each script that read one exited quietly. One missing keychain became several independent failures.

## Contributing factors

- Secrets were kept out of the migration on purpose and carried by hand. The checklist named one backup password and no other secret.
- That backup password was not written down before the move, so it could not be recovered.
- Scripts exited quietly on a missing secret instead of failing loudly.
- Several services were bound to the overlay address rather than a name.
- Privacy permissions, remote access settings, overlay publishing and approved sender lists were not on the checklist.

## Resolution

Missing secrets were recreated in the active keychain, permissions granted again, services rebound, and remote access and overlay publishing restored. Both restic jobs got new repositories. The heartbeat was confirmed reaching the external service and a backup confirmed running to completion before the old host was wiped.

## What went well

- The alerting worked as designed: the dead man switch fired and the watchdog caught the backup failure.
- Time Machine kept running, so one copy existed throughout.
- The old host stayed untouched as rollback until the new one passed every check.
- The vault restore had been rehearsed two days earlier and worked on the day.

## What went poorly

- Each missing piece of identity surfaced as a separate failure over about a week.
- The restic history from before the move is lost.
- The host backup failed for six nights before it was fixed.
- This was the second time a heartbeat went quiet because of a credential store problem, after [INC-001](INC-001-monitoring-silently-dead.md).

## Action items

| Action | Type | Status |
|---|---|---|
| Recreate service secrets and restart affected services | Mitigate | Done |
| Daily login self check before the morning scheduled jobs | Detect | Done |
| Post migration checklist in the README troubleshooting playbook | Prevent | Done |
| Turn the checklist into a tested runbook, with a restore test from both backup tools (roadmap item 3) | Prevent | Open |
| Fail loudly on missing secrets (roadmap item 4) | Detect | Open |
| Secrets vault instead of a single keychain (roadmap item 5) | Prevent | Open |
| Second physical backup medium and a working off site copy (roadmap items 1 and 2) | Mitigate | Open |

## Lessons

- A migration tool moves files, not trust. Keychain access, permissions, the overlay address, publishing rules and remote access all had to be rebuilt by hand.
- Bind services to names, not addresses.
- A secret that exists in one keychain is a single point of failure for every job that reads it, here monitoring and backup at once.
- A password that travels by hand needs a safe written copy before the move.
