# INC-003: A log file that ate half the disk

| Field | Value |
|---|---|
| ID | INC-003 |
| Status | Mitigated |
| Severity | SEV3 |
| Period | Found and mitigated 1 Nov 2026 (US Eastern). Start of the growth not recorded |
| Duration | Not recorded |
| Services affected | Control plane host storage. No outage is recorded |
| Author | Islam Elsayed |

## Summary

On 1 Nov 2026, during a disk cleanup before the hardware move, a 26 GB log file was found on the control plane host. It belonged to the metrics agent (Netdata). Free space had fallen by roughly half with no new workload. One of the agent's collector plugins was logging a permission error about a thousand times a second, and the log had no rotation and no size cap. The file was truncated and that log output turned off; no outage is recorded. Status is Mitigated: rotation and size caps are still missing, and the cause of the permission error is not recorded.

## Impact

- One log file held 26 GB of the control plane host's disk.
- Free space had fallen by roughly half. Before the cleanup the host had 49.5 GB free; after it, 112.4 GB. The log was 26 GB of the roughly 63 GB freed. The rest came from caches, local language models, old downloads and local Time Machine snapshots.
- No outage and no data loss are recorded.
- The host runs the monitoring stack, the agent runtime and the backups. A full disk there would have hit all of them at once; that did not happen.

## Detection

No alert is recorded, either for the file or for the fall in free space. The file was found by hand on 1 Nov, during a disk cleanup ahead of the hardware move in [INC-002](INC-002-migration-moved-everything-except-secrets.md). The metrics agent looked healthy, so the search started with caches and downloads.

## Timeline

All dates 2026, US Eastern. Times of day were not recorded.

| Date | Event |
|---|---|
| Not recorded | The `apps.plugin` collector starts logging a permission error on every attempt. |
| 1 Nov | Free space found down by roughly half. Caches and downloads checked first. |
| 1 Nov | The 26 GB metrics agent log found. File truncated. Collector and access log output turned off in the agent's configuration, with a backup of the original file kept. Agent restarted; dashboard confirmed working. |
| 3 Nov | Host moves to new hardware ([INC-002](INC-002-migration-moved-everything-except-secrets.md)). |

## Root cause

The metrics agent's `apps.plugin` collector hit a permission error and logged it about a thousand times a second. The log had no rotation and no size cap, so it grew until it reached 26 GB. Why the plugin lacked the permission is not recorded.

An earlier version of this write up said the permission error came from privacy permissions lost in the hardware move. The dates rule that out. The log was found and truncated on 1 Nov, two days before the move on 3 Nov, so it grew on the old host.

## Contributing factors

1. That log had no rotation or size cap. Rotation and caps were missing across the host.
2. No alert on falling free space or on a single file growing fast is recorded.
3. The metrics agent looked healthy, so it was not the first place searched.

## Resolution

The log file was truncated, and the agent's collector and access log output were turned off. The agent was restarted and its dashboard checked. The same cleanup cleared caches, local language models, old downloads and local Time Machine snapshots, and freed about 63 GB in total.

## What went well

- The file was found before the disk filled.
- The fix was a small configuration change, with a backup of the original file, so it can be reversed.

## What went poorly

- No alert is recorded. A person noticed the free space.
- The first search went to caches and downloads.
- The fix turns the log off instead of bounding it. If that plugin hits a new error, it will now leave no trace in the log.

## Where we got lucky

The disk was being cleaned for an unrelated reason, the hardware move, and that is when the file was found.

## Action items

| Action | Type | Status | Verification |
|---|---|---|---|
| Truncate the log and turn off its collector and access log output | Mitigate | Done | Agent restarted; dashboard checked |
| Flag any log directory over 2 GB in the weekly host health report | Detect | In place | Not recorded |
| Add log rotation and hard size caps (roadmap item 4) | Prevent | Open | Still listed as proposed in a 28 Nov 2026 review |
| Centralise log aggregation (roadmap item 8) | Detect | Open | None yet |

## Open questions

- When did the log start growing?
- What caused the permission error, and is the error fixed or only silenced?

## Lessons

- The service that looked healthy was the one filling the disk. Measuring what used the space found it; guessing at caches did not.
- A weekly report that flags a large log directory will catch the next one after it grows. Rotation and caps are what would stop it growing.
