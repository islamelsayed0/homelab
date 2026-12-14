# Incident reports

Ten failures in this home lab, found up to 10 Dec 2026, led to 15 preventive or detective controls that are done or in place. Each has its own report in one format: header table, executive summary, impact, detection, timeline, root cause analysis, contributing factors, resolution and verification, corrective and preventive actions, and what I learned. The reports are written from the change log, backup notes, security notes and alerts kept at the time. They keep observed facts, calculated figures, inferences and unknowns apart, and a time, number or cause that was not recorded is marked "Not recorded".

Each [monthly operations review](../monthly-reports/README.md) names one of these as its incident of the month, and the [engineering journal](../journal/README.md) holds the dated log of changes and findings around them.

## Index

| ID | Period | Title | Severity | Status | Root cause | Control added |
|---|---|---|---|---|---|---|
| [INC-001](INC-001-heartbeat-reported-success-while-down/) | Before 13 Aug 2026 | Heartbeat monitor reported success while sending nothing | SEV2 | Resolved | Credential | A monitor counts as working only after a deliberate failure fires its alert |
| [INC-002](INC-002-hardware-migration-lost-secrets-and-backups/) | 3 to 15 Nov 2026 | Hardware migration lost secrets and broke backups | SEV1 | Resolved | Credential | Post migration checklist, daily login self check, rollback host kept until end to end checks passed |
| [INC-003](INC-003-unrotated-log-grew-to-26gb/) | Found 1 Nov 2026 | Unrotated metrics log grew to 26 GB | SEV3 | Mitigated | Capacity | Weekly flag on any log directory over 2 GB. Rotation and caps open |
| [INC-004](INC-004-crash-loop-96499-restarts/) | 3 to 15 Nov 2026 | Service crash looped 96,499 times over twelve days | SEV3 | Resolved | Credential | Direct fix only. Restart count alerting open |
| [INC-005](INC-005-network-loop-found-during-switch-install/) | Before 13 Aug 2026 | Network loop and loose uplink found during switch install | SEV3 | Resolved | Physical | Loop prevention enabled on the switch |
| [INC-006](INC-006-device-monitoring-failed-21676-times/) | 6 Jul to 4 Oct 2026 | Device monitoring failed 21,676 times over 90 days with no alert | SEV2 | Resolved | Configuration | Scheduler environment fixed, raw output logged, collector alerts forwarded to the phone |
| [INC-007](INC-007-backups-stopped-13-days-unmonitored-alerts/) | 21 Sep to 4 Oct 2026 | Backups stopped for 13 days while failure alerts went to an unmonitored channel | SEV2 | Resolved | Physical | Daily backup freshness watchdog that texts the phone; restore test |
| [INC-008](INC-008-expired-tls-certificate-blocked-browsers-for-a-week/) | 3 to 10 Dec 2026 | Expired TLS certificate blocked every browser from the web console for a week | SEV3 | Resolved | Credential | Daily automated renewal that verifies the served certificate |
| [INC-009](INC-009-chat-gateway-auth-failed-on-borrowed-login/) | 7 Dec 2026 | Chat gateway authentication failed on a borrowed login stored in a 20 KB keychain item | SEV3 | Resolved | Credential | Gateway's own login with an ordered fallback |
| [INC-010](INC-010-web-app-http-500-until-server-restart/) | Found 10 Dec 2026 | Web app page returned HTTP 500 until the server process restarted | SEV3 | Mitigated | Configuration | Direct fix only. Restart after each build open |

## Program at a glance

- Incidents: 10, from before 13 Aug 2026 to 10 Dec 2026.
- Severity: 1 SEV1, 3 SEV2, 6 SEV3.
- Status: 8 Resolved, 2 Mitigated.
- Root cause categories: 5 Credential, 2 Physical, 2 Configuration, 1 Capacity.
- Controls added: 15 preventive or detective actions are Done or In place across the reports, plus a restic restore test that passed on 4 Oct 2026.
- Open on the roadmap: a second backup medium and an off site copy (items 1 and 2), a tested migration runbook (item 3), loud failure on missing secrets with log rotation and size caps (item 4), a secrets vault (item 5) and centralised logging (item 8).
- Open in the reports only: restart count alerting, loop prevention on the replacement switch, cable labels, an alert on failed collection, a monthly restore test, an expiry check independent of the renewal job, a self check of the gateway's own login, a restart after each build and a page check in uptime monitoring.

## Themes

### Silent failures that reported success

The heartbeat in INC-001 logged success while posting to nothing. In INC-006 a command printed an error and exited 0, and the collector took the exit code as success for about 90 days. In INC-004 a start script exited quietly on a missing secret, and launchd restarted it 96,499 times in 12 days with nothing reading the count. Controls now in place: a deliberate failure test before a monitor counts as working, and a collector that logs the raw output whenever a command returns something other than JSON.

### Secrets and state lost in migration

INC-002 restored every file and no usable secret, and the browser terminal in INC-004 lost its secret in the same move. INC-001, INC-008 and INC-009 are credentials of other kinds: a placeholder, a certificate renewed by hand, and a login borrowed from another tool. Controls now in place: a post migration checklist, a daily login self check, automated certificate renewal and a login the gateway owns. A secrets vault and loud failure on missing secrets are roadmap items 4 and 5.

### Alert routing

In INC-007 restic sent its failure alerts to a chat channel that was not monitored. In INC-006 none of the collector's alert rules covered a failed collection step. In INC-004 the failure showed on a dashboard with no alert behind it. Controls now in place: the backup watchdog texts the phone and checks the age of the last good backup, so a job that never runs is caught too. Collector alerts now reach the phone as well, but an alert for a failed collection step or stale source data is still open.

### Single failure domains

One keychain held the secrets for monitoring and backup (INC-002). One drive holds both backup layers (INC-007). A second physical medium and an off site copy are roadmap items 1 and 2.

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
| Open | Not done. Most open items are numbered entries on the [roadmap](../architecture/README.md#roadmap). |
