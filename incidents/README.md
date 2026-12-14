# Incidents

Ten failures in this home lab, each with its own report. They are written from the change log, notes and alerts kept at the time. Where a time, a number or a cause was not recorded, the report says so and lists it under open questions.

## Index

| ID | Date or period | Title | Severity | Status | Summary |
|---|---|---|---|---|---|
| [INC-001](INC-001-heartbeat-reported-success-while-down/) | Before 13 Aug 2026 | Heartbeat monitor reported success while sending nothing | SEV2 | Resolved | A placeholder in the credential store sent the heartbeat nowhere for about 20 hours while the job reported success. |
| [INC-002](INC-002-hardware-migration-lost-secrets-and-backups/) | 3 to 15 Nov 2026 | Hardware migration lost secrets and broke backups | SEV1 | Resolved | A hardware move restored every file but no usable secrets. The heartbeat and both restic backups broke; the old vault repository was deleted and the old host repository cannot be read with the credentials available. |
| [INC-003](INC-003-unrotated-log-grew-to-26gb/) | Found 1 Nov 2026 | Unrotated metrics log grew to 26 GB | SEV3 | Mitigated | A metrics plugin logged a permission error about a thousand times a second into an uncapped log that reached 26 GB. |
| [INC-004](INC-004-crash-loop-96499-restarts/) | 3 to 15 Nov 2026 | Service crash looped 96,499 times over twelve days | SEV3 | Resolved | The browser terminal lost its login secret in the hardware move and was restarted 96,499 times before it was fixed. |
| [INC-005](INC-005-network-loop-found-during-switch-install/) | Before 13 Aug 2026 | Network loop and loose uplink found during switch install | SEV3 | Resolved | A missing address lease traced to an unseated uplink. Tracing it also found a cable loop between two switch ports; its effect was not recorded. |
| [INC-006](INC-006-device-monitoring-failed-21676-times/) | 6 Jul to 4 Oct 2026 | Device monitoring failed 21,676 times over three months with no alert | SEV2 | Resolved | Under the scheduler the overlay's command line tool printed an error and exited 0, so the device inventory froze and a Windows machine on the overlay since July went unrecorded. |
| [INC-007](INC-007-backups-stopped-13-days-alerts-unread/) | 21 Sep to 4 Oct 2026 | Backups stopped for 13 days while alerts went unread | SEV2 | Resolved | The drive holding both backup layers was disconnected, and the failure alerts went to a chat channel that was not being read. A daily watchdog now texts the phone. |
| [INC-008](INC-008-expired-tls-certificate-blocked-browsers-for-a-week/) | 3 to 10 Dec 2026 | Expired TLS certificate blocked every browser from the web console for a week | SEV3 | Resolved | Renewal was a manual step with no alert. It is now a daily job that checks the key and the certificate the console serves. |
| [INC-009](INC-009-chat-gateway-auth-failed-on-borrowed-login/) | 7 Dec 2026 | Chat gateway authentication failed on a borrowed 20 KB login it could not refresh | SEV3 | Resolved | The gateway borrowed another tool's login, too large for it to refresh, and had no credentials when it expired. It now has its own. |
| [INC-010](INC-010-web-app-http-500-from-stale-server-process/) | Found 10 Dec 2026 | Web app page returned HTTP 500 from a stale server process | SEV3 | Mitigated | A server process running since 8 Nov, older than the last frontend build, got a permission error reading the built page. A restart fixed it. |

## Conventions

- Dates and times are US Eastern. Daylight saving time ended on 1 Nov 2026, so times before then are EDT and times from November on are EST. Times use the 24 hour clock.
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

Two reports share a second shape: a success signal the result did not back up. The heartbeat in INC-001 posted to nothing and logged success. In INC-006 a command printed an error and exited 0, and the collector took the exit code as success for three months.

Failures that reach no one recur too. INC-006 logged 21,676 failures, and none of the collector's alert rules covers a failed collection step; an alert on repeated collection failures is still open. In INC-007 restic did send failure alerts, to a channel that was not being read. A watchdog now texts the phone instead.

INC-008 and INC-009 are credentials that expired with nothing renewing them: a TLS certificate renewed by hand, and a login the chat gateway would not refresh.
