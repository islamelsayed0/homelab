# INC-003: A log file that ate half the disk

| Field | Value |
|---|---|
| ID | INC-003 |
| Status | Mitigated |
| Severity | SEV3 |
| Date | Found and fixed 1 Nov 2026 (US Eastern). When the growth began is not recorded |
| Duration | Not recorded |
| Services affected | Control plane host storage. No service went down |
| Author | Islam Elsayed |

## Summary

Free space on the control plane host dropped by roughly half with no new workload. The cause was a single log file from the metrics agent (Netdata). One of its collector plugins hit a permission error and logged it about a thousand times a second, into a log with no rotation and no size cap. The file reached 26 GB. It was truncated and that log output was turned off. Rotation and size caps are still missing, so the incident is mitigated, not resolved.

## Impact

- One log file took 26 GB of disk on the control plane host.
- Free space had fallen by roughly half.
- No service outage and no data loss is recorded.
- The host runs the monitoring stack, the agent runtime and the backups, so a full disk there would have affected all of them at once.

## Detection

The drop in free space was the signal. No alert fired for the log file itself. It was found during a disk cleanup on 1 Nov, ahead of the hardware move in [INC-002](INC-002-migration-moved-everything-except-secrets.md).

## Timeline

All dates 2026, US Eastern. Times of day were not recorded.

| Date | Event |
|---|---|
| Not recorded | The collector plugin starts logging a permission error on every attempt. |
| 1 Nov | Free space found reduced by roughly half. Caches and downloads checked first. |
| 1 Nov | The 26 GB metrics agent log found. File truncated, its log output turned off in the agent's configuration, agent restarted, dashboard confirmed working. |

## Root cause

A collector plugin in the metrics agent could not read what it needed and logged a permission error about a thousand times a second. The log had no rotation and no size cap, so it grew without limit. Why the plugin lacked the permission is not recorded.

## Contributing factors

- No log rotation or size cap on that log, or on the host in general.
- No alert on disk growth or on any single file growing quickly.
- The metrics agent looked healthy, so it was not suspected first.

## Resolution

The log file was truncated and the agent's collector and access log output were turned off. The agent was restarted and its dashboard was checked. The same cleanup cleared caches and old downloads, freeing about 63 GB in total, of which the log was 26 GB.

## What went well

- The file was found before the disk filled.
- The fix was small and reversible: a configuration change with a backup of the original file.

## What went poorly

- Nothing alerted. The problem was found by noticing free space, not by monitoring.
- The first search went to caches and downloads, because the metrics agent looked healthy.
- The fix turns the log off rather than bounding it, so a new error in that plugin would now be silent.

## Where we got lucky

The disk was being cleaned for an unrelated reason, the hardware move. That is when the file was found.

## Action items

| Action | Type | Status |
|---|---|---|
| Truncate the log and turn off that log output | Mitigate | Done |
| Weekly host health report flags any log directory over 2 GB | Detect | Done |
| Log rotation and hard size caps (roadmap item 4) | Prevent | Open |
| Centralised log aggregation (roadmap item 8) | Detect | Open |

## Lessons

- Every unbounded log is a storage failure waiting for a trigger. Here the trigger was one permission error.
- A healthy looking service can still be the one filling the disk. Measure what is using the space before guessing.
- A weekly flag is detection, not prevention. Rotation and caps are what stop the next one.
