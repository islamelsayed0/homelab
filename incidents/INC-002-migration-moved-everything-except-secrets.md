# INC-002: A migration that moved everything except the secrets

| Field | Value |
|---|---|
| ID | INC-002 |
| Status | Resolved |
| Severity | SEV1 |
| Period | 3 to 15 Nov 2026 (US Eastern). Times of day not recorded except where shown |
| Duration | Vault backup down 3 to 7 Nov. Host backup down 4 to 9 Nov. Heartbeat restore date not recorded, no later than 13 Nov. Browser terminal down to 15 Nov |
| Services affected | External heartbeat, both restic backup jobs, services bound to the overlay address, remote access, overlay publishing, phone messaging channel, browser terminal, one chat integration |
| Author | Islam Elsayed |

## Summary

On 3 Nov 2026 the control plane host moved to new hardware, restored from a Time Machine backup with the operating system's migration tool. Every file came back, but the login keychain was restored as a renamed file locked with the old host's password, so services found none of their secrets. The heartbeat went silent, the vault backup failed from 3 to 7 Nov and the host backup from 4 to 9 Nov. Both restic repositories were recreated with new passwords, and their history from before the move can no longer be read. The heartbeat and both backups worked again by 13 Nov; the browser terminal stayed down until 15 Nov ([INC-004](INC-004-service-crash-looped-twelve-days.md)).

## Impact

| Area | Impact |
|---|---|
| Vault backup (restic, hourly) | Failed every hour from 3 Nov until a new repository took its first snapshot at 11:42 on 7 Nov. |
| Host backup (restic, nightly) | Failed every night from 4 to 9 Nov, six nights. A new repository was created on 9 Nov. |
| Backup history | The old passwords for both restic repositories are lost. The old vault repository was deleted. The old host repository is kept but cannot be read. |
| Remaining backup copy | Time Machine kept running throughout, so one copy existed. It is on the same physical drive as both restic repositories. |
| Monitoring | The dead man switch reported the host down while it was up. How long the heartbeat stayed silent is not recorded. |
| Overlay address | The host came back with a new overlay address. Services bound to the old address crashed on start. |
| Remote access | Remote login, screen sharing and overlay publishing were off after the move. |
| Messaging | The phone messaging channel rejected the owner's messages because its approved sender list did not migrate. Fixed on 3 Nov. |
| Browser terminal | Down until 15 Nov. See [INC-004](INC-004-service-crash-looped-twelve-days.md). |
| Chat integration | Lost its secret and was taken out of service. It was not repaired. |

Every file on the host came back. The data lost was backup history. The backup figures come from the job failures recorded in the change log and migration notes.

## Detection

The dead man switch fired, and the backup watchdog reported the failed nightly host backup. The time of the first alert is not recorded. The migration tool had reported success and every file was present. So the first alert was read as a network hiccup on the new machine. That reading was wrong.

No alert is recorded for the hourly vault backup. Its failure was found on 7 Nov during a manual check, about four days after it started. The other faults surfaced one at a time as each service was used.

## Timeline

All dates 2026, US Eastern (EST). Times of day were not recorded except where shown.

| Date | Event |
|---|---|
| 1 Nov | Vault restore rehearsed in a second user account; it passes. A 13 step migration checklist is written. |
| 3 Nov, 12:12 | Time Machine backup taken on the old host. |
| 3 Nov | New host restored from that backup with the migration tool. Old host kept untouched as rollback. The hourly vault backup starts failing. The messaging channel rejects the owner, and the sender is approved again the same day. |
| 3 Nov onward | Old overlay address replaced in launch configurations, dashboards, the metrics agent configuration and seven uptime monitors. Remote login and screen sharing turned on. Overlay publishing restored. |
| 4 Nov | First failed nightly host backup. |
| 7 Nov | Vault backup failure found during a manual check. New vault repository created; first snapshot at 11:42. A monitor push URL still on the old address is fixed. |
| 9 Nov | New host backup repository created. Two snapshots taken; integrity check clean. |
| By 13 Nov | Heartbeat check in URL and backup password restored in the active keychain. |
| 15 Nov | Browser terminal fixed ([INC-004](INC-004-service-crash-looped-twelve-days.md)). |
| 17 Nov | After the incident: old host wiped. |

## Root cause

The migration tool restored the old login keychain under a renamed file, locked with the old host's password. The keychain the services read on the new host held none of their secrets. Each script that needed a secret exited quietly. The heartbeat could not read its check in URL, and neither backup job could read its repository password. One missing keychain became several separate failures.

## Contributing factors

1. The vault backup password was kept out of the transfer bundle on purpose, to travel by hand. The checklist's first step was to retrieve it from the old host and write it down. On 7 Nov the old password could not be confirmed. Whether that step was carried out is not recorded.
2. The checklist named that one backup password. It did not name the host backup password, the heartbeat URL or any other service secret.
3. Scripts that read a secret exited quietly when it was missing.
4. Several services were bound to the overlay address, not to a name.
5. Privacy permissions, remote login, screen sharing and the messaging sender list were not on the checklist.

## Resolution

Missing secrets were recreated in the active keychain and permissions were granted again. Services were rebound to the new address, and remote access and overlay publishing were restored. Both restic jobs got new repositories with new passwords. Before the old host was wiped on 17 Nov, the heartbeat was confirmed reaching the external service and a backup was confirmed running to completion. The chat integration is the exception: it was taken out of service, and its secret has not been added back.

## What went well

- The alerting did its job: the dead man switch fired and the watchdog caught the failed host backup.
- Time Machine kept running, so one copy existed throughout.
- The old host stayed untouched as rollback until the new one passed every check.
- The vault restore had been rehearsed two days before the move.

## What went poorly

- Each missing piece surfaced as a separate failure, over about a week.
- The restic history from before the move is lost.
- The host backup failed for six nights before it was fixed.
- The vault backup failure was found by hand, about four days in.
- The first alert was read as a network hiccup.
- This was the second time a heartbeat went quiet because of a credential store problem, after [INC-001](INC-001-monitoring-silently-dead.md).

## Action items

| Action | Type | Status | Verification |
|---|---|---|---|
| Recreate service secrets in the active keychain and restart affected services | Mitigate | Done | Heartbeat reached the external service; a backup ran to completion; the new host repository passed an integrity check on 9 Nov |
| Run a daily login self check before the morning scheduled jobs | Detect | In place | Runs daily. No deliberate failure test is recorded |
| Add a post migration checklist to the README troubleshooting playbook | Prevent | Done | Published in the README. Not yet used on a migration |
| Turn the checklist into a tested runbook, with a restore test from both backup tools (roadmap item 3) | Prevent | Open | None yet |
| Make jobs fail loudly on missing secrets (roadmap item 4) | Detect | Open | None yet |
| Replace the single keychain with a secrets vault (roadmap item 5) | Prevent | Open | None yet |
| Add a second physical backup medium and revive the off site copy with alerting (roadmap items 1 and 2) | Mitigate | Open | The 28 Nov 2026 inventory still shows Time Machine and both restic repositories on one drive |

## Open questions

- When did the dead man switch first fire, and on what date was the heartbeat restored? Only "by 13 Nov" is recorded.
- Did anything watch the hourly vault backup? Its failure was found by a manual check.
- Was the checklist's first step, writing down the vault backup password, carried out?
- Can the old host backup repository still be read? The renamed keychain from the old host was last recorded as unopened on the new host. If it holds the old password, opening it with the old host's login password would recover that history. This is an inference, not a tested path.

## Lessons

- Restoring a host from backup brought back every file and none of its operational identity. Keychain access, privacy permissions, the overlay address, overlay publishing and remote access were each rebuilt by hand, one failure at a time.
- One keychain held the secrets for both monitoring and backup, so one restore problem took out both. Services bound to an address broke the same day the address changed; binding them to a name would have avoided that.
