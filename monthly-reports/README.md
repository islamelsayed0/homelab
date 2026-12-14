# Monthly reports

One review per month, published on the 1st for the month that ended. Each review names the incident of the month, linked to its full report in [incident reports](../incident-reports/README.md), and lists the operations work behind it: backups, monitoring, hardening, migration, automation and renewals, with what was planned for the next month. A month with no incident still gets a review. No incident is invented to fill one.

August to December 2026 were written in December 2026 from the change log and notes kept at the time. Later months are published as they close. The dated change log starts on 4 Oct 2026, so the August and September reviews rest on this repository's history and the lab notes, and they are shorter. December covers 1 to 13 Dec and is marked month to date.

## Index

| Month | Incident of the month | Highlights |
|---|---|---|
| [December 2026](2026-12.md) (month to date) | [INC-008](../incident-reports/INC-008-expired-tls-certificate-blocked-browsers-for-a-week/) | Certificate renewal automated with a check of the served certificate, chat gateway given its own login, devices moved to a second switch |
| [November 2026](2026-11.md) | [INC-002](../incident-reports/INC-002-hardware-migration-lost-secrets-and-backups/) | Control plane host moved to 32 GB hardware, both backup repositories rebuilt, new gateway and wireless |
| [October 2026](2026-10.md) | [INC-007](../incident-reports/INC-007-backups-stopped-13-days-unmonitored-alerts/) | Backups restored, restore test passed, freshness watchdog added, device monitoring fixed after 90 days |
| [September 2026](2026-09.md) | None | 5 Gbps fiber installed. Backups stopped on 21 Sep and were found in October |
| [August 2026](2026-08.md) | None | Public lab write up published with its first two incident write ups |

## How the incident of the month is chosen

- An incident is filed under the month it was found, which is when it could first be reviewed. INC-006 and INC-007 started earlier but were found on 4 Oct, so both sit in October.
- Highest severity first, then the larger impact: how long it lasted and how much it covered.
- Any other incidents found that month are listed under it.
- INC-001 and INC-005 are dated only "before 13 Aug 2026", so they are not placed in any month.

## What each review contains

Summary, incident of the month, operations work grouped by area, reliability (backups, restore tests, monitoring and alerts), controls added, the plan for next month, and the skills the month's work shows.

## Conventions

The conventions of the [incident index](../incident-reports/README.md#conventions) apply: US Eastern time, dates written as "3 Nov 2026", hostnames, addresses, ports and account names left out. Figures appear only as recorded. No uptime percentage appears because none was recorded. The day by day record behind these reviews is the [engineering journal](../journal/README.md).
