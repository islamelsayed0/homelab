# INC-003: Unrotated metrics log grew to 26 GB

| Field | Value |
|---|---|
| ID | INC-003 |
| Severity | SEV3 ([scale](../README.md#severity-scale)) |
| Status | Mitigated |
| Period | Found and mitigated 1 Nov 2026 (US Eastern, EST). Start of the growth not recorded |
| Duration | Not recorded |
| Detection method | Manual inspection during a planned disk cleanup |
| Services affected | Control plane host storage. No service outage recorded |
| Root cause category | Capacity |
| Author | Islam Elsayed |

## Executive summary

On 1 Nov 2026 a planned disk cleanup on the control plane host found one Netdata log file at 26 GB. Its `apps.plugin` collector was logging a permission error about a thousand times a second into a log with no rotation and no size cap. The file was truncated and that log output turned off, with no outage recorded, and the weekly host health report now flags any log directory over 2 GB. Rotation and hard size caps are still open, so the status is Mitigated.

## Impact

- One log file held 26 GB of the host's disk.
- Free space had fallen by roughly half. The cleanup took free space from 49.5 GB to 112.4 GB, about 63 GB in total, of which the log was 26 GB. The rest was caches, local language models, old downloads and local Time Machine snapshots.
- The host runs the monitoring stack, the scheduled jobs and the backups, so a full disk would have affected all of them at once. It did not reach that point.
- No outage and no data loss are recorded.

## Detection

No alert on free space or on a fast growing file is recorded. The file was found by hand on 1 Nov, during a disk cleanup ahead of the hardware move in [INC-002](../INC-002-hardware-migration-lost-secrets-and-backups/). The metrics agent reported healthy, so caches and downloads were checked first.

## Timeline

All dates 2026, US Eastern. Times of day were not recorded.

| Date | Event |
|---|---|
| Not recorded | `apps.plugin` starts logging a permission error on every attempt |
| 1 Nov | Free space found down by roughly half. Caches and downloads checked first |
| 1 Nov | The 26 GB log found and truncated. Collector and access log output turned off, original configuration backed up. Agent restarted; dashboard confirmed working |
| 3 Nov | Host moves to new hardware ([INC-002](../INC-002-hardware-migration-lost-secrets-and-backups/)) |

## Root cause analysis

The metrics agent's `apps.plugin` collector hit a permission error and logged it about a thousand times a second. The log had no rotation and no size cap, so nothing bounded its growth.

1. Why had free space fallen by half? One log file held 26 GB.
2. Why did it reach 26 GB? It received an error about a thousand times a second and had no rotation or size cap.
3. Why was the plugin getting a permission error? Not recorded. The chain stops here, which is why the status is Mitigated.

The hardware move is ruled out as the cause. The change log records the file as found and truncated on 1 Nov, two days before the move on 3 Nov, so it grew on the old host.

## Contributing factors

1. That log had no rotation or size cap, and rotation and caps were missing across the host.
2. No alert on free space or on a single fast growing file is recorded.
3. The agent's healthy status pointed the search elsewhere first.

## Resolution and verification

The log was truncated, and the agent's configuration was changed to turn collector and access log output off, with a backup of the original file. The agent was restarted and its dashboard checked working. The change is one configuration setting and can be reversed.

## Corrective and preventive actions

| Action | Owner | Type | Status | Verification |
|---|---|---|---|---|
| Truncate the log and turn off its collector and access log output | Islam Elsayed | Mitigate | In place | Agent restarted and dashboard checked. No later size check recorded |
| Flag any log directory over 2 GB in the weekly host health report | Islam Elsayed | Detect | In place | No test recorded |
| Add log rotation and hard size caps across the host (roadmap item 4) | Islam Elsayed | Prevent | Open | Still listed as proposed on 28 Nov 2026 |
| Centralise log aggregation (roadmap item 8) | Islam Elsayed | Detect | Open | None yet |

## What I learned

- Every log needs rotation and a size cap from the day it is created. An uncapped log turns any error loop into a capacity incident; here one permission error became 26 GB.
- Silencing a log is mitigation, not a fix. Turning the output off stopped the growth, but the permission error is still unexplained, and a future error in that collector may now leave no record.
- A weekly size flag is detection after the fact. It finds the next runaway log once it has grown; rotation and caps are what stop the growth.
- A causal explanation has to agree with the dated change record. Here the dates ruled out the hardware move, because the file was truncated two days before it.

Skills shown: Netdata, log rotation and size caps, disk capacity troubleshooting, root cause verification against change records.
