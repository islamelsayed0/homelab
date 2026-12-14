# INC-002: Hardware migration lost secrets and broke backups

| Field | Value |
|---|---|
| ID | INC-002 |
| Severity | SEV1 ([scale](../README.md#severity-scale)) |
| Status | Resolved |
| Period | 3 to 15 Nov 2026 (US Eastern, EST). Times of day not recorded except where shown |
| Duration | 12 days until the last affected service was restored. Vault backup down about 4 days; host backup down 6 nights |
| Detection method | Dead man switch alert and backup watchdog. Vault backup failure found by a manual check on 7 Nov |
| Services affected | Off site heartbeat, both restic backup jobs, services bound to the overlay address, remote access, overlay publishing, phone messaging channel, browser terminal, one chat integration |
| Root cause category | Credential |
| Author | Islam Elsayed |

## Executive summary

On 3 Nov 2026 the control plane host moved to new hardware through a full restore from Time Machine. Every file came back, but the login keychain was restored under a renamed file locked with the old host's password, so services started without their secrets. The heartbeat went silent, the hourly vault backup failed for about four days and the nightly host backup for six nights. The old vault backup history was lost with its password. By 15 Nov every affected service worked again except one chat integration, which was taken out of service. The old host stayed in place as rollback until the heartbeat and a backup were verified end to end on the new one.

## Impact

| Area | Impact |
|---|---|
| Vault backup (restic, hourly) | Failed every hour from 3 Nov until a new repository took its first snapshot at 11:42 on 7 Nov |
| Host backup (restic, nightly) | Failed every night from 4 to 9 Nov, six nights. New repository created on 9 Nov |
| Backup history | The old vault repository's password could not be confirmed, so its history could not be read, and the repository was later deleted. The old host repository is kept but cannot be read with the credentials available. Recovery through the renamed old keychain, last recorded unopened, has not been tried |
| Remaining copy | Time Machine kept running, so one full copy existed throughout. It sits on the same drive as both restic repositories |
| Monitoring | The dead man switch reported the host down while it was up. Silent period not recorded |
| Host identity | New overlay address, so services bound to the old one crashed on start. Remote access and overlay publishing off. Messaging sender list not migrated (fixed 3 Nov) |
| Browser terminal | Down until 15 Nov ([INC-004](../INC-004-crash-loop-96499-restarts/)) |

Backup figures come from the job failures in the change log and migration notes.

## Detection

The dead man switch fired and the backup watchdog reported the failed nightly host backup; the time of the first alert is not recorded. The migration tool had reported success and every file was present, so the first hypothesis was a transient network fault on the new host, which was ruled out. No alert route for the hourly vault backup is recorded, and its failure was found by a manual check on 7 Nov. Other faults surfaced as each service was used.

## Timeline

All dates 2026, US Eastern (EST).

| Date | Event |
|---|---|
| 1 Nov | Vault restore rehearsed in a second user account; it passes. A 13 step migration checklist is written |
| 3 Nov, 12:12 | Time Machine backup taken on the old host |
| 3 Nov | New host restored from that backup; old host kept as rollback. Vault backup starts failing. Overlay address replaced in launch configurations, dashboards, the metrics agent and seven uptime monitors. Remote access and publishing restored |
| 4 Nov | First failed nightly host backup |
| 7 Nov | Vault backup failure found. New vault repository; first snapshot at 11:42. One monitor push URL on the old address fixed. Chat integration taken out of service |
| 9 Nov | New host backup repository. Two snapshots taken; `restic check` clean |
| By 13 Nov | Heartbeat check in URL and backup password restored in the active keychain |
| 15 Nov | Browser terminal fixed ([INC-004](../INC-004-crash-loop-96499-restarts/)) |

Post incident follow up: the old host, kept as a rollback path until then, was recorded as wiped on 17 Nov.

## Root cause analysis

The migration tool restored the old login keychain under a renamed file, locked with the old host's password. The keychain that services read on the new host held none of their secrets, and each script that needed one exited quietly. Host identity was a second class of fault: the new overlay address, and permissions and remote access settings the restore did not carry over.

1. Why did the heartbeat and both backups stop? Their scripts could not read their secrets and exited.
2. Why could they not read them? The active keychain on the new host was missing every service secret.
3. Why was it missing them? The old keychain came back under a renamed file, locked with the old host's password.
4. Why did one restore problem stop monitoring and backup together? Both read their secrets from that one keychain.

## Contributing factors

1. One keychain held the secrets for monitoring and backup, which made it a single point of failure for both.
2. The migration checklist named one backup password and no other service secret.
3. The vault backup password was kept out of the transfer bundle by design, to travel by hand. On 7 Nov the old value could not be confirmed.
4. Scripts that read a secret exited quietly when it was missing.
5. Several services were bound to the overlay address, not to a name.

## Resolution and verification

Missing secrets were recreated in the active keychain, permissions granted again and services rebound to the new address. Both restic jobs got new repositories with new passwords. Verification: the new vault repository took its first snapshot on 7 Nov. The new host repository took two snapshots and passed `restic check` on 9 Nov. Before the old host was wiped (recorded on 17 Nov), the heartbeat was confirmed reaching the outside service and a backup was confirmed running to completion.

## Corrective and preventive actions

| Action | Owner | Type | Status | Verification |
|---|---|---|---|---|
| Restore the heartbeat URL and set new passwords for both backup jobs | Islam Elsayed | Mitigate | Done | Heartbeat reached the outside service; a backup ran to completion; `restic check` clean on 9 Nov |
| Keep the old host as rollback until heartbeat and backup pass on the new one | Islam Elsayed | Mitigate | Done | Old host recorded as wiped on 17 Nov, after both checks |
| Take the chat integration that lost its secret out of service | Islam Elsayed | Mitigate | In place | Recorded as removed on 7 Nov. No check recorded |
| Run a daily login self check before the morning scheduled jobs | Islam Elsayed | Detect | In place | Runs daily. No deliberate failure test recorded |
| Publish a post migration checklist covering keychain, permissions, overlay address, publishing and end to end checks | Islam Elsayed | Prevent | Done | Published in the [troubleshooting guide](../../architecture/troubleshooting.md#after-moving-a-host-to-new-hardware). Not yet used on a migration |
| Turn the checklist into a tested runbook with a restore test from both backup tools (roadmap item 3) | Islam Elsayed | Prevent | Open | None yet |
| Make jobs fail loudly on missing secrets, and replace the single keychain with a secrets vault (roadmap items 4 and 5) | Islam Elsayed | Prevent | Open | None yet |
| Add a second physical backup medium and an off site copy (roadmap items 1 and 2) | Islam Elsayed | Prevent | Open | Every backup is still on one drive |

## What I learned

- Secrets are state, and a file level restore does not migrate them. Every file came back and no usable secret did, so secrets need their own inventory, migration step and restore test.
- A backup is only as recoverable as the credential that opens it. The old vault history was lost with its password, so repository passwords need a copy that does not depend on the host being replaced.
- One credential store is one failure domain. A single locked keychain stopped the heartbeat and both backups within a day of the move, which is why a secrets vault is on the roadmap.
- A migration is finished when end to end checks pass, not when the tool reports success. The tool reported success on day one; keeping the old host as rollback until the heartbeat and a backup passed is what made the recovery safe.

Skills shown: hardware migration with rollback, macOS keychain secrets management, restic backup repositories and integrity checks, dead man switch monitoring, overlay networking.
