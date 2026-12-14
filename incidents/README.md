# Incidents

Five failures in this home lab, each with its own report. They are written from the change log, notes and alerts kept at the time. Where a time, a number or a cause was not recorded, the report says so and lists it under open questions.

## Index

| ID | Date or period | Title | Severity | Status | Summary |
|---|---|---|---|---|---|
| [INC-001](INC-001-monitoring-silently-dead.md) | Before 13 Aug 2026 | Monitoring that was silently dead | SEV2 | Resolved | A placeholder in the credential store sent the heartbeat nowhere for about 20 hours while the job reported success. |
| [INC-002](INC-002-migration-moved-everything-except-secrets.md) | 3 to 15 Nov 2026 | A migration that moved everything except the secrets | SEV1 | Resolved | A hardware move restored every file but no usable secrets. The heartbeat and both restic backups broke; the old vault repository was deleted and the old host repository cannot be read with the credentials available. |
| [INC-003](INC-003-log-file-ate-half-the-disk.md) | Found 1 Nov 2026 | An uncapped metrics log reached 26 GB | SEV3 | Mitigated | A metrics plugin logged a permission error about a thousand times a second into an uncapped log that reached 26 GB. |
| [INC-004](INC-004-service-crash-looped-twelve-days.md) | 3 to 15 Nov 2026 | A service that crash looped for twelve days | SEV3 | Resolved | The browser terminal lost its login secret in the hardware move and was restarted 96,499 times before it was fixed. |
| [INC-005](INC-005-broadcast-storm-cabling-loop.md) | Before 13 Aug 2026 | An unseated uplink and a cabling loop found during setup | SEV3 | Resolved | A missing address lease traced to an unseated uplink. Tracing it also found a cable loop between two switch ports; its effect was not recorded. |

## Conventions

- Dates and times are US Eastern. Daylight saving time ended on 1 Nov 2026, so November times are EST. Times use the 24 hour clock.
- Dates are written as "3 Nov 2026".
- Reports are blameless. They describe what happened and how, using roles such as "the owner" and "the control plane host", never who is at fault.
- Islam Elsayed owns every action item. The lab has no ticket system, so action items carry no ticket IDs.
- Hostnames, addresses, ports and account names are left out on purpose.

## Severity scale

The scale is sized for a home lab where the household is the customer.

| Severity | Meaning |
|---|---|
| SEV1 | A household service is down (internet, home automation, cameras), or data or backup history is lost. |
| SEV2 | Monitoring, alerting or backup coverage is lost or blind, with no household outage and no data loss. |
| SEV3 | A single lab service or component is degraded or down, nothing else depends on it, and no data is at risk. |

## Incident status

| Status | Meaning |
|---|---|
| Resolved | Impact has ended and the direct cause has been removed. Open action items may remain. |
| Mitigated | Impact has ended, but the condition that caused it can still recur. |
| Open | Impact has not ended. |

## Action item status

| Status | Meaning |
|---|---|
| Done | Completed and checked. The Verification column says how. |
| In place | Built or adopted as a practice, with no recorded test. |
| Open | Not done. Most open items are numbered entries on the [roadmap](../README.md#roadmap). |

## Patterns across incidents

Four failures across three reports share one shape: a missing or wrong secret, followed by a quiet exit. They are the placeholder in INC-001, the heartbeat and the backup jobs in INC-002, and the browser terminal in INC-004. Loud failure on missing secrets and a secrets vault are roadmap items 4 and 5 for that reason. Neither is done yet.
