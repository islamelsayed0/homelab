# INC-007: Backups stopped for 13 days while failure alerts went to an unmonitored channel

| Field | Value |
|---|---|
| ID | INC-007 |
| Severity | SEV2 ([scale](../README.md#severity-scale)) |
| Status | Resolved |
| Period | 21 Sep to 4 Oct 2026 (US Eastern, EDT). Times of day not recorded |
| Duration | 13 days |
| Detection method | Not recorded. Restic alerts were routed to a chat channel that was not monitored |
| Services affected | Both backup layers on the control plane host: nightly restic and hourly Time Machine |
| Root cause category | Physical |
| Author | Islam Elsayed |

## Executive summary

From 21 Sep to 4 Oct 2026 the control plane host took no backups, because the external drive holding both backup layers was disconnected. Restic logged the missing volume and sent failure alerts, but they were routed to a chat channel that was not monitored, and Time Machine raised no alert at all. On 4 Oct the drive was reconnected and both layers caught up. A restore test passed, and `restic check` found no errors in all 28 snapshots. A daily watchdog now texts the phone whenever the last successful restic backup is more than 30 hours old or the last run failed. No data loss is recorded.

## Impact

- Neither backup layer took a backup for 13 days, the window given in the backup notes.
- No data loss is recorded. A file version created and then changed or deleted inside the window would be in neither backup layer. Whether any such version existed was not examined.
- Five directories were outside the nightly restic set until 4 Oct, among them SSH keys, the chat gateway's scheduled jobs and one app's database. Time Machine copies the whole machine, so it was most likely their only backup (an inference from the backup configuration), and it was down too.

## Detection

Restic's failure alerts were routed only to a monitoring chat channel that was not being read. Time Machine could not mount its destination and raised no alert. How the gap was found on 4 Oct is not recorded; it was 13 days after the window began.

There was a second gap. No backup logs exist for 22 Sep to 1 Oct, and the backup notes infer the host was off or asleep. A job that does not run sends no failure alert, even to an unmonitored channel.

## Timeline

All dates 2026, US Eastern (EDT). Times shown are scheduled times.

| Date | Event |
|---|---|
| Before 21 Sep | Both layers write to one external drive next to the host. Restic runs nightly at 03:00, Time Machine hourly |
| 21 Sep | Start of the window. The drive is disconnected; how is not recorded |
| 21 Sep onward | On nights it runs, restic logs that its repository volume is not mounted and alerts the chat channel. Time Machine cannot mount its destination and raises nothing |
| 22 Sep to 1 Oct | No backup logs. The notes infer the host was off or asleep |
| 1 Oct | Host reboots |
| 4 Oct | Drive reconnected. Both layers catch up. Restore test passes. Five directories added to restic, host name pinned, daily watchdog created for 07:30 |

## Root cause analysis

Both backup layers write to one external drive, and that drive was disconnected, so both stopped together.

1. Why were there no backups? The destination drive for both layers was disconnected.
2. Why did both layers stop? Both write to that same drive.
3. Why did it last 13 days? Restic's alerts went to a channel that was not monitored, and Time Machine raised no alert.
4. Why was there no alert at all on some nights? No logs exist for 22 Sep to 1 Oct, so the job most likely did not run, and the alerting depended on the job running to report its own failure.

How the drive came to be disconnected is not recorded.

## Contributing factors

1. Both backup layers share one physical drive.
2. Restic's failure alerts were routed only to a chat channel that was not monitored.
3. Time Machine raised no alert for a missing destination.
4. Alerting was push on failure. Nothing checked the age of the last good backup.

## Resolution and verification

On 4 Oct the drive was reconnected and catch up backups ran for both layers. A restore test pulled one app's data directory and the scheduled jobs file from a restic snapshot. The restored SQLite database passed an integrity check, the jobs file parsed, and `restic check` across all 28 snapshots found no errors.

The same day closed two older gaps in the restic job. The five directories were added, with reinstallable directories excluded. The backup was pinned to one host name and retention now groups by host, because an operating system host name change in October had split snapshots into two groups and the old group would never have been pruned.

A new watchdog runs daily at 07:30. It texts the phone only when the last successful restic run is older than 30 hours or the last run failed, and stays silent otherwise. On 11 Dec 2026, after a successful 03:00 run, it was silent as designed.

## Corrective and preventive actions

| Action | Owner | Type | Status | Verification |
|---|---|---|---|---|
| Reconnect the drive and run catch up backups for both layers | Islam Elsayed | Mitigate | Done | Restic and Time Machine caught up on 4 Oct |
| Test a restore from restic | Islam Elsayed | Process | Done | Two items restored; SQLite integrity check ok; jobs file parsed; `restic check` clean on 28 snapshots |
| Add the five missing directories to the nightly restic set | Islam Elsayed | Prevent | Done | The restore test pulled files from two of them |
| Pin the backup host name and group retention by host | Islam Elsayed | Prevent | In place | No later check recorded |
| Text the phone when the last good backup is over 30 hours old or the last run failed | Islam Elsayed | Detect | In place | Silent on 11 Dec 2026 after a good run. No deliberate failure test recorded |
| Run a restore test every month | Islam Elsayed | Process | Open | Done once, on 4 Oct 2026 |
| Add a second physical backup medium and an off site copy with alerting (roadmap items 1 and 2) | Islam Elsayed | Prevent | Open | Every backup is still on one drive |

## What I learned

- Alert routes have to end at a channel someone watches. Restic did report the failure, to a channel that was not monitored, so the alerts changed nothing. The watchdog now texts the phone.
- Alert on the age of the last success as well as on failure. A job that never runs sends no failure alert. A 30 hour freshness check catches both a failed run and a missing one, which is the dead man switch idea applied to backups.
- A backup is proven by a restore. Recovery counted only after restored files passed an SQLite integrity check and `restic check` passed on all 28 snapshots.
- Two backup layers on one drive are one failure domain. Real independence needs a second physical medium and an off site copy, which is why those lead the roadmap.

Skills shown: restic backup and restore testing, Time Machine, backup freshness monitoring, alert routing, SQLite integrity checks, retention policy.
