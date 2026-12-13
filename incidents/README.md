# Incidents

Incident reports for this home lab, one file per incident. They are drawn from real failures in this environment, and they keep the uninteresting details in. Each follows [TEMPLATE.md](TEMPLATE.md): impact first, a timeline with only the times that were actually recorded, root cause, contributing factors, and action items with honest status.

Reports are blameless. They describe what happened and how, not who is at fault. Where something was not recorded, the report says so instead of filling the gap.

## Index

| ID | Date or period | Title | Severity | Status | Summary |
|---|---|---|---|---|---|
| [INC-001](INC-001-monitoring-silently-dead.md) | Before 13 Aug 2026 | Monitoring that was silently dead | SEV2 | Resolved | A placeholder in the credential store sent the heartbeat nowhere for about 20 hours while the job reported success. |
| [INC-002](INC-002-migration-moved-everything-except-secrets.md) | 3 to 13 Nov 2026 | A migration that moved everything except the secrets | SEV1 | Resolved | A hardware move restored every file but no usable secrets, breaking the heartbeat and both restic backups and losing their earlier history. |
| [INC-003](INC-003-log-file-ate-half-the-disk.md) | Found 1 Nov 2026 | A log file that ate half the disk | SEV3 | Mitigated | A metrics plugin logged a permission error about a thousand times a second into an uncapped log that reached 26 GB. |
| [INC-004](INC-004-service-crash-looped-twelve-days.md) | 3 to 15 Nov 2026 | A service that crash looped for twelve days | SEV3 | Resolved | The browser terminal lost its login secret in the move and was restarted 96,499 times before it was fixed. |
| [INC-005](INC-005-broadcast-storm-cabling-loop.md) | Before 13 Aug 2026 | Broadcast storm from a cabling loop | SEV3 | Resolved | A missing address lease traced to an unseated uplink and, behind it, a cable loop between two switch ports. |

## Severity scale

The scale is sized for a home lab where the household is the customer.

| Severity | Meaning |
|---|---|
| SEV1 | A household service is down (internet, home automation, cameras), or data or backup history is lost. |
| SEV2 | Monitoring, alerting or backup coverage is lost or blind, with no household outage and no data loss. |
| SEV3 | A single lab service or component is degraded or down, nothing else depends on it, and no data is at risk. |

## Status

| Status | Meaning |
|---|---|
| Resolved | Impact has ended and the direct cause has been removed. Open action items may remain. |
| Mitigated | Impact has ended, but the condition that caused it can still recur. |

## Patterns across incidents

Four failures across three of these reports share one shape, a missing or wrong secret followed by a quiet exit: the placeholder in INC-001, the heartbeat and the backup jobs in INC-002, and the browser terminal in INC-004. That is why loud failure on missing secrets, and a secrets vault, sit near the top of the [roadmap](../README.md#roadmap).
