# INC-007: Backups stopped for 13 days while alerts went unread

| Field | Value |
|---|---|
| ID | INC-007 |
| Status | Resolved |
| Severity | SEV2 |
| Period | 21 Sep to 4 Oct 2026 (US Eastern). Times of day not recorded |
| Duration | 13 days |
| Services affected | Both backup layers on the control plane host: the nightly restic backup of critical files and the hourly Time Machine backup of the whole machine |
| Author | Islam Elsayed |

## Summary

From 21 Sep to 4 Oct 2026 the control plane host took no backups, because the drive that holds both backup layers was disconnected. Restic logged the missing volume on the nights it ran, but its alerts went only to a chat channel that was not being read, and Time Machine failed silently. Since 4 Oct the drive is back, a restore test has passed and a daily watchdog texts the phone when the last good backup is over 30 hours old; no data loss is recorded.

## Impact

- Neither backup layer took a backup for 13 days. The window, 21 Sep to 4 Oct, is the one given in the backup notes.
- No data loss is recorded. Any file version that existed only inside the window has no backup.
- Five directories were not in the nightly restic set at all until 4 Oct, when they were added: the knowledge vault, the chat gateway's configuration and scheduled jobs, SSH keys, the setup documents and one app's database. Time Machine copies the whole machine, so it was most likely their only backup before then, and it was down in this window too.

## Detection

No alert reached anyone. Restic's failure alerts went only to a monitoring chat channel that was not being read. Time Machine could not mount its destination and raised nothing.

How the gap was found on 4 Oct is not recorded. It was found 13 days after the start of the window.

## Timeline

All dates 2026, US Eastern (EDT). Times of day were not recorded. Times shown are scheduled times.

| Date | Event |
|---|---|
| Before 21 Sep | Both backup layers write to one external drive next to the host. Restic runs nightly at 03:00. Time Machine runs hourly. |
| 21 Sep | Start of the window in the record. The drive is disconnected. How and when exactly is not recorded. |
| 21 Sep onward | On the nights it runs, restic logs that its repository volume is not mounted and sends a failure alert to the monitoring chat channel. Time Machine cannot mount its destination and raises no alert. |
| 22 Sep to 1 Oct | No backup logs exist. The backup notes infer that the job was not running either, with the host off or asleep. |
| 1 Oct | The host reboots. The heartbeat log shows name lookups failing before the network came up. |
| 4 Oct | The owner reconnects the drive. Restic and Time Machine catch up. A restore test passes. The missing directories are added to the restic set and the backup host name is pinned. A backup watchdog is created to run daily at 07:30. |

## Root cause

The external drive that holds both backup layers was disconnected. Restic and Time Machine both write to that one drive, so both stopped. How the drive came to be disconnected is not recorded.

## Contributing factors

1. Both backup layers are on the same drive.
2. Restic's failure alerts went only to a monitoring chat channel that was not being read.
3. Time Machine could not mount its destination and raised no alert.
4. No backup logs exist for 22 Sep to 1 Oct. If the job did not run on those nights, as the notes infer, it sent no failure alert either, not even to the unread channel.

## Resolution

On 4 Oct the drive was reconnected and catch up backups ran for both layers. A restore test then pulled one app's data directory and the chat gateway's scheduled jobs file from a restic snapshot. The restored database passed an SQLite integrity check, and the jobs file parsed. A `restic check` across all 28 snapshots found no errors.

The same work fixed two other problems in the restic job:

- The missing directories listed under Impact were added to the nightly set. Reinstallable directories were excluded.
- The backup was pinned to one host name, and retention now groups snapshots by host. In October the operating system had changed the host name, which split snapshots into two groups and would have kept the old ones from ever being pruned.

A new watchdog runs daily at 07:30. It texts the phone only when the last successful restic run is older than 30 hours or the last run failed, and stays silent otherwise.

## What went well

- Both layers caught up the same day, and `restic check` found no errors in any of the 28 snapshots.
- The same day's work closed two older gaps in the restic job: the five missing directories and the split snapshot groups.
- The new watchdog sends to the phone, not to the unread channel.

## What went poorly

- There were no backups for 13 days, and no alert reached anyone.
- The alerts that did go out went to a channel that was not being read.
- Time Machine failed silently.
- Five directories had no restic copy until 4 Oct.

## Action items

| Action | Type | Status | Verification |
|---|---|---|---|
| Reconnect the drive and run catch up backups for both layers | Mitigate | Done | Restic and Time Machine caught up on 4 Oct |
| Test a restore from restic | Process | Done | Two items restored on 4 Oct; SQLite integrity check ok; jobs file parsed; `restic check` clean on all 28 snapshots |
| Add the missing directories to the nightly restic set | Prevent | Done | The 4 Oct restore test pulled files from two of the added directories |
| Pin the backup host name and group retention by host | Prevent | In place | No later check is recorded |
| Text the phone daily at 07:30 when the last successful restic run is over 30 hours old or the last run failed | Detect | In place | Silent on 11 Dec 2026 after a successful 03:00 run. No deliberate failure test is recorded |
| Run a restore test every month | Process | Open | Done once, on 4 Oct 2026, per the open items list |
| Add a second physical backup medium and revive the off site copy with alerting (roadmap items 1 and 2) | Prevent | Open | The open items list still shows every backup on one drive next to the host |

## Open questions

- Is 21 Sep the date of the last good backup or of the first failed one? How was the drive disconnected?
- Was the host off or asleep from 22 Sep to 1 Oct? If it was off, did the outside heartbeat alert, and where did that alert go?
- How was the gap found on 4 Oct?
- Is the monitoring chat channel read now, or has it been retired?
- Has the watchdog been tested by forcing a failure?

## Lessons

- An alert route is only as good as the channel at the end of it. Restic did report the failure on the nights it ran, to a channel that was not being read, so for 13 days the alerts changed nothing.
- Both layers stopped together because both depend on one drive. That is why a second physical medium is first on the [roadmap](../../README.md#roadmap).
