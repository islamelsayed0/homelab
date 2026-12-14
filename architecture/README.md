# Architecture

| Field | Value |
|---|---|
| State as of | 13 Dec 2026 |
| Scope | Network, compute, observability, automation and security controls of the home lab |
| Owner | Islam Elsayed |
| Related | [Incident reports](../incident-reports/README.md), [monthly reports](../monthly-reports/README.md), [engineering journal](../journal/README.md) |

## Contents

- [Overview](#overview)
- [Physical and network](#physical-and-network)
- [Compute and virtualization](#compute-and-virtualization)
- [Observability and operations](#observability-and-operations)
- [Automation and agent layer](#automation-and-agent-layer)
- [Security model](#security-model)
- [Design decisions](#design-decisions)
- [Roadmap](#roadmap)
- [Change history](#change-history)
- [Troubleshooting guide](#troubleshooting-guide)
- [Scope of this document](#scope-of-this-document)

## Overview

The lab runs on two hosts behind a UniFi network on 5 Gbps symmetric fiber. A Proxmox VE node runs three guests: a Rocky Linux administration practice environment, Home Assistant OS for the house, and a Docker host. A Mac mini with 32 GB of memory is the control plane host: it runs metrics, uptime checks, a custom security collector, backups, a scheduled automation runtime and a knowledge vault. The design is four layers ordered by blast radius, and anything the household depends on (internet, wireless, home automation, cameras) is treated as production with planned changes and a rollback path. Remote administration and dashboards use a private overlay network, and the only monitor that watches the control plane host from outside is an external dead man switch.

![Home lab architecture in four layers](diagrams/architecture_layers.svg)

| Layer | Contents | If it fails |
|---|---|---|
| L0 Physical and network | Fiber service, gateway, switching, wireless, cameras, overlay network | The whole household is offline |
| L1 Compute and virtualization | Proxmox VE node and its guests, the control plane host | Lab services and home automation stop |
| L2 Observability and operations | Metrics, uptime checks, collector, dead man switch, backups, alert routing | Everything keeps running, but failures go unseen |
| L3 Automation and agent layer | Scheduled automation runtime, builder and reviewer agents, knowledge vault | Automation and documentation stop. No household impact |

## Physical and network

![Network and service topology](diagrams/network_topology.svg)

| Component | Current state |
|---|---|
| Internet service | 5 Gbps symmetric fiber, installed 23 to 25 Sep 2026 in place of the earlier 1 Gbps service. The ISP's optical terminal is the handoff |
| Gateway | A UniFi cloud gateway does routing, DHCP and NAT and runs the network controller. It entered service in November 2026. The exact cutover date is not recorded |
| Switching | Two UniFi switches, one of them with 2.5 GbE ports. On 11 Dec 2026 every device on the earlier 16 port managed gigabit switch moved to the second UniFi switch, so the earlier switch no longer carries any device |
| Wireless | Two UniFi access points managed by the same controller: a wired primary, and a mesh unit on a wireless uplink added 22 Nov 2026 to reach the doorbell. The primary entered service in November 2026 |
| Cameras | Reolink: a wired Reolink home hub, a battery doorbell and an indoor camera. They are a separate camera system, not part of the UniFi platform |
| Storage | A UGREEN two bay NAS was bought on 28 Nov 2026 with no drives. It is acquired, not deployed |
| Rack | A 12U rack |
| Remote administration | A Tailscale overlay network. No ports are forwarded at the gateway |

The gateway, switches and access points are one vendor's platform, managed from the controller on the gateway. The managed access points can map a wireless network to a VLAN, so segmentation is possible from the access point to the gateway. It is [roadmap](#roadmap) item 9.

## Compute and virtualization

| Host | Role | Workloads |
|---|---|---|
| Proxmox VE node | Hypervisor. A used small form factor PC with an 8th generation Intel Core i5, 16 GB of memory and one 256 GB SSD | Three guests, below |
| Control plane host | A Mac mini with 32 GB of memory | Monitoring stack, security collector, status dashboard, backups, scheduled automation runtime, knowledge vault, web console |

| Guest | Purpose | Notes |
|---|---|---|
| Rocky Linux | Linux administration practice | Lab guest, free to break ([ADR-001](#adr-001-treat-household-services-as-production)) |
| Home Assistant OS | Smart home control | Household service, so it gets planned changes |
| Docker host | Container workloads | Runs containers that do not belong on the control plane host |

Proxmox snapshots protect against a bad change, not against a failed disk, so they are not counted as backups.

The control plane host moved from 16 GB to 32 GB hardware on 3 Nov 2026 through a Time Machine migration with the operating system's migration tool. The old host was kept as a rollback path until it was recorded as wiped on 17 Nov. What the move did not carry over (secrets, permissions, publishing rules) is written up in [INC-002](../incident-reports/INC-002-hardware-migration-lost-secrets-and-backups/), and the checklist it produced is in the [troubleshooting guide](#after-moving-a-host-to-new-hardware).

## Observability and operations

### Monitoring

| Component | What it does |
|---|---|
| Netdata | Per second host and service metrics on the control plane host |
| Uptime Kuma | Uptime checks on internal services, plus push monitors. The nightly vault compile has a push monitor with a 36 hour window |
| Security collector | A Python collector, written rather than installed, runs every 5 minutes. It records sign in events, listening ports and the devices on the overlay network, and raises alerts on authentication failures, a sign in from a new address, a new overlay device, a new listening port, an agent error rate, a missed agent heartbeat and memory pressure. Port snapshots are kept 30 days, everything else 90 |
| Status dashboard | A custom web dashboard that reads host hardware live instead of carrying a hardcoded inventory |
| Daily login self check | Runs before the morning scheduled jobs. Silent when every login works, and sends the repair step when one has expired |
| Weekly host health report | Backups, free disk, crashed services, memory pressure and any log directory over 2 GB |

### Dead man switch

Monitoring that runs on the host it monitors cannot report that host's death. The control plane host checks in with a hosted dead man switch every 5 minutes, and when the check ins stop, the service alerts by email from outside the lab. It is the only monitor that survives the control plane host failing. The reverse case is covered in [INC-001](../incident-reports/INC-001-heartbeat-reported-success-while-down/): a monitor is counted as working only after a deliberate failure has fired its alert.

### Backups

| Layer | Scope | Schedule | Retention |
|---|---|---|---|
| Time Machine | The whole control plane host, to an encrypted volume on an external SSD. About 22 GB of caches, models and dependency folders excluded | Hourly | Not recorded |
| restic, host | Services, configuration, the collector database, automation config and memory, SSH keys, setup docs and every scheduled job definition | Nightly at 03:00 | 14 daily, 8 weekly, 6 monthly, pruned nightly, grouped by a pinned host name |
| restic, vault | The knowledge vault and the automation state | Hourly | 30 daily, 12 weekly, 12 monthly |
| Backup watchdog | Checks the age of the last successful restic run, so a job that never starts is caught as well as one that fails | Daily at 07:30 | Texts the phone only when the last good backup is over 30 hours old or the last run failed |

A restore test on 4 Oct 2026 restored a database and a job file from a snapshot. SQLite `integrity_check` returned ok, and `restic check` passed on all 28 snapshots. Both restic repositories were rebuilt after the hardware move, and the new host repository passed `restic check` on 9 Nov 2026.

### Alert routing

Backup, security and login alerts go to the phone, a routing rule that came out of [INC-007](../incident-reports/INC-007-backups-stopped-13-days-unmonitored-alerts/), where backup failure alerts went only to a chat channel that was not monitored.

| Condition | Detected by | Delivered to | Timing |
|---|---|---|---|
| Control plane host down | External dead man switch | Email, sent from outside the lab | When check ins stop |
| Backup stale or failed | Backup watchdog | Text message to the phone. restic failures also post to a chat channel | Daily 07:30, only when broken |
| Security collector alert | Security watch job | Text message to the phone, noise filtered. Every alert also posts to a chat channel | Within 15 minutes |
| Login expired | Daily login self check | Text message to the phone with the repair step | Daily, silent when healthy |
| Nightly vault compile missing | Uptime push monitor | Chat channel | After 36 hours |
| Service down | Uptime checks | Chat channel | On failure |

A noise filter keeps routine operating system port activity off the phone. That activity was 179 of the first 184 alerts. Every alert is still recorded and posted to the chat channel.

### Certificate auto renewal

The web console's TLS certificate renews on its own. A daily job at 04:15 renews it when 21 days or fewer remain, checks that the key matches the certificate, keeps the previous pair, restarts the console and confirms the console serves the new certificate. It is silent unless it needs attention. It replaced a manual step after [INC-008](../incident-reports/INC-008-expired-tls-certificate-blocked-browsers-for-a-week/). The current certificate runs to 2 Feb 2027.

## Automation and agent layer

### Scheduled automation runtime

One runtime on the control plane host owns all scheduled and unattended work: morning briefings, an inbox watch, the daily login self check, the backup watchdog, the security watch, certificate renewal and the weekly host health report. It delivers to the phone by text message. Since 7 Dec 2026 it signs in with its own login, with a borrowed login kept only as an ordered fallback ([INC-009](../incident-reports/INC-009-chat-gateway-auth-failed-on-borrowed-login/)). Since 10 Dec 2026 it fails over to a second model provider when the first provider's usage limit runs out.

A private web console in front of the runtime shows what the scheduled jobs did, what failed, and what an agent is asking permission to do. It has no agent of its own, so there is still one scheduler and one set of credentials.

### Nightly build loop

Agents work on the lab's own repositories overnight, split by role so that no single agent can carry a change from idea to the main branch.

| Role | What it may do |
|---|---|
| Builder agent | Writes code on its own branch in its own worktree |
| Reviewer model | A separate model from a different vendor. Reads the diff in a read only sandbox and returns a verdict in a fixed schema |
| Operator | The scheduled automation runtime. Schedules, reports and keeps the backlog. Never writes code |
| Merger | A human. The only one who merges to the main branch |

Each repository keeps a progress log, a feature list in which every item stays unverified until its tests pass and the reviewer approves, and one gate script that compiles, lints and runs the tests offline. The runner records the full commit SHA the reviewer read and stops an item if the builder edits files the runner owns (22 tests). It retries transient reviewer errors after 60 and 180 seconds and reports the real error line. The loop runs nightly at 02:00 as a dry run, and its branches wait for a human to read and merge them. The standing rules live in the knowledge vault, where the loop cannot write.

### Knowledge vault

The knowledge vault is a git repository of markdown notes that every agent reads before working on a topic. Notes and session summaries land in an inbox, and a smaller model compiles them nightly into linked wiki pages. One commit job, running every 2 minutes, is the only process that writes git history, and a pre commit check blocks secrets. The vault has its own restic backup.

## Security model

| Control | How it is applied |
|---|---|
| Private administration path | Remote administration goes over a private Tailscale overlay. No ports are forwarded at the gateway, and dashboards and the web console are published to the overlay only |
| Least exposure | Services bind to loopback where they can. The control plane host runs its firewall with stealth mode on. Security alerts fire on a new listening port, a new overlay device and a sign in from a new address |
| Secrets handling | Secret bearing files are excluded from version control: service and setup code sits in private repositories with those files ignored by git, and vault commits run a secret check. A service uses its own login rather than borrowing another tool's |
| Certificate lifecycle | TLS renewal is automated and verified against the certificate actually served |
| Read only by default | Agents query infrastructure and report what they find |
| Propose and approve | A change an agent proposes to the hypervisor, the network or home automation runs only after a human approves it |
| Review before merge | A second model reviews every loop change cold, and only a human merges to main |
| Publish without specifics | Public documents leave out addresses, hostnames, ports, account names, device models and serial numbers |

## Design decisions

Each entry records the decision, the context it was made in, and its consequence.

### ADR-001: Treat household services as production

- Decision: internet, wireless, home automation and cameras get planned changes and a rollback path. Experiments happen on the lab guests.
- Context: people who did not build the lab depend on these services.
- Consequence: the Rocky Linux guest is free to break, while a change to a household service needs a way back first. The 3 Nov host move kept the old host as a rollback path until it was recorded as wiped on 17 Nov.

### ADR-002: Remote administration over an overlay network

- Decision: remote administration and dashboards go over a Tailscale overlay, and no ports are forwarded at the gateway.
- Context: forwarded ports put services on the public internet, and the overlay costs nothing in usability.
- Consequence: no service is reachable through a forwarded gateway port. Switch level segmentation does not isolate devices that share the overlay, so access rules at the overlay are needed alongside VLANs.

### ADR-003: Watch the monitor from outside

- Decision: an external dead man switch watches the control plane host.
- Context: if the monitoring host fails, every check on it fails silently, and silence looks like health.
- Consequence: host loss alerts from outside the lab. A failed heartbeat job looks the same as a dead host, so the heartbeat itself is tested by deliberate failure.

### ADR-004: Separate the hypervisor from the control plane

- Decision: the Proxmox node runs the lab guests and home automation. Monitoring, backups and automation run on a separate host.
- Context: practice guests are meant to be broken, and monitoring must outlive them.
- Consequence: a broken guest never takes monitoring with it. The hypervisor is one node, and a second node is roadmap item 10.

### ADR-005: Two backup tools, judged by freshness

- Decision: Time Machine covers the whole host hourly, and restic covers critical files with explicit retention. A watchdog alerts on the age of the last good backup, not on the exit code of the last run.
- Context: backups stopped for 13 days in [INC-007](../incident-reports/INC-007-backups-stopped-13-days-unmonitored-alerts/) while their failure alerts went to a chat channel that was not monitored.
- Consequence: a job that never runs is caught at the first daily check after the last good backup passes 30 hours. The restore test on 4 Oct 2026 showed the restic backups can be read back.

### ADR-006: Each service owns its credentials

- Decision: each service holds its own login instead of borrowing another tool's, and the operating system keychain is the target store for service secrets.
- Context: a borrowed login stored in a 20 KB keychain item could not be refreshed ([INC-009](../incident-reports/INC-009-chat-gateway-auth-failed-on-borrowed-login/)), and a hardware move restored files without usable secrets ([INC-002](../incident-reports/INC-002-hardware-migration-lost-secrets-and-backups/)).
- Consequence: one expiring credential no longer stops an unrelated service. Secrets now have their own migration step in the checklist. A secrets vault is roadmap item 5.

### ADR-007: Builder and reviewer are different models, and a human merges

- Decision: the agent that writes a change never approves it. A separate model from a different vendor reviews the diff in a read only sandbox, and only a human merges.
- Context: an earlier loop merged and pushed its own work unattended. It was paused on 15 Nov 2026 and retired on 16 Nov.
- Consequence: every change has an independent cold read and a human gate. The no merge rule needs branch protection behind it, which is roadmap item 6.

### ADR-008: One network controller for gateway, switching and wireless

- Decision: standardize gateway, switching and wireless management on UniFi.
- Context: a separate wireless network name is not a separate network. Isolation needs VLAN tagging, and consumer mesh access points cannot map a wireless network to a VLAN even when the switch behind them can tag it.
- Consequence: one controller manages the network, and VLANs are possible from the access point to the gateway. With fiber, the optical terminal is a separate device, so the new gateway needed no modem change.

### ADR-009: Automate certificate renewal and verify the served certificate

- Decision: renew the web console certificate daily when 21 days or fewer remain, and confirm the console serves the new one.
- Context: a manual renewal step with no expiry alert let the certificate lapse for a week ([INC-008](../incident-reports/INC-008-expired-tls-certificate-blocked-browsers-for-a-week/)).
- Consequence: renewal no longer depends on memory. An expiry check that does not depend on the renewal job is still open in the incident report.

## Roadmap

Ordered by value delivered. The numbers are stable: incident reports and monthly reviews refer to items by number.

| # | Item | Why |
|---|---|---|
| 1 | Second physical backup medium | Independent copies need independent hardware |
| 2 | Off site backup copy with alerting | Protects against fire, theft or loss of the whole site |
| 3 | Tested restore from both backup tools, and the migration checklist as a tested runbook | The hardware move showed what a restore does not bring back |
| 4 | Loud failure on missing secrets, plus log rotation and size caps | Several incidents shared a quiet exit pattern, and one log reached 26 GB |
| 5 | Secrets vault | Moves service secrets off a single keychain |
| 6 | Nightly loop under its own operating system user, with resource caps, branch protection and pull requests | Enforces the role split in the platform as well as in the rules |
| 7 | Power protection with graceful shutdown | Protects the hypervisor filesystem from unclean shutdown |
| 8 | Centralised logging and DNS filtering | Metrics say how much. Logs say why |
| 9 | Network segmentation with VLANs and matching overlay access rules | Separates cameras, client devices and lab management. The switches and access points support it |
| 10 | Second Proxmox node, then multigigabit internal networking | Quorum, live migration and failover are the next skills to build |
| 11 | NAS deployment: drives, configuration and its place in the backup and segmentation plan | Adds a storage tier separate from both hosts |

## Change history

| Date | Change |
|---|---|
| 13 Aug 2026 | Four layer architecture published, with the overlay administration model, the external dead man switch and a 16 port managed gigabit switch with loop prevention on |
| 8 to 9 Sep 2026 | 5 Gbps symmetric fiber plan chosen (owner reported) |
| 23 to 25 Sep 2026 | 5 Gbps symmetric fiber installed, replacing the 1 Gbps service (owner reported) |
| 4 Oct 2026 | Daily backup freshness watchdog added. Five directories added to the nightly restic set, host name pinned, retention grouped by host. Restore test passed. An older automation runtime's briefings and failing nightly upload retired |
| 4 to 6 Oct 2026 | Overlay device collection fixed in the security collector. Port snapshot retention cut to 30 days. About 22 GB excluded from Time Machine |
| 6 Oct 2026 | Collector alerts forwarded to the phone every 15 minutes with a noise filter. Operations docs started |
| 18 Oct 2026 | Knowledge vault rebuilt as a git repository with a single commit job, a pre commit secret check, its own restic backup and a 36 hour push monitor on the nightly compile |
| 1 Nov 2026 | Disk cleanup freed about 63 GB. Metrics agent collector and access logging turned off after a 26 GB log |
| 3 Nov 2026 | Control plane host moved from 16 GB to 32 GB hardware. Firewall with stealth mode turned on. Status dashboard reads host hardware live |
| 7 and 9 Nov 2026 | New restic repositories for the vault (7 Nov) and the host (9 Nov) |
| 9 Nov 2026 | Older automation runtime's gateway stopped |
| November 2026, day not recorded | UniFi gateway and managed access points entered service |
| 15 Nov 2026 | Nightly build loop phase 1: builder, reviewer, operator and human merger roles, gate script, 12 test baseline. Self merging loop paused |
| 16 Nov 2026 | Self merging loop retired |
| 17 Nov 2026 | Old control plane host recorded as wiped |
| 22 Nov 2026 | Mesh access point added on a wireless uplink to reach the doorbell |
| 23 Nov 2026 | Loop reviewer step retries transient errors |
| 28 Nov 2026 | Two bay NAS bought without drives, not deployed. Graded inventory of hardware, services and scheduled jobs compiled |
| 7 Dec 2026 | Automation runtime given its own login, with the borrowed login as fallback |
| 10 Dec 2026 | Certificate renewal automated with a check of the served certificate. Fallback model provider added. Loop runner records the reviewed commit and guards its own files |
| 11 Dec 2026 | All devices moved from the 16 port managed switch to a second UniFi switch |

Dates are US Eastern. The day by day record is the [engineering journal](../journal/2026.md).

## Troubleshooting guide

Condensed from incidents in this lab.

### Wired throughput drops on a single machine

1. Confirm the negotiated link speed at the operating system level before testing anything else. A port that negotiated at 100 Mbps looks exactly like a slow internet connection.
2. Pause background updaters and game launchers, then test three times against the same server. One test against one server is noise.
3. Move the machine to a different switch port. A faulty port, cable or duplex setting is common and cheap to rule out.
4. Test directly into the gateway. If direct is fast and switched is slow, the problem is the switch, its uplink or the cable to it.
5. Connected devices do not divide bandwidth equally. Only active traffic uses it.

### A machine feels sluggish during large downloads

1. Check disk active time before blaming the network or memory. Sustained 100 percent disk use is the usual cause during install and decompression.
2. Memory at 70 to 75 percent is not a problem by itself. Look for paging, not for a high percentage.

### A virtual machine will not start

1. Check host storage capacity first. Accumulated snapshots filling the volume is the most common cause on a single node.
2. Roll back to the last known good snapshot rather than debugging live, then investigate the failed state from a copy.
3. If the host filesystem is suspect after an unclean shutdown, stop writing to it and restore rather than repairing in place.

### Alerts have gone quiet

1. Silence is ambiguous. It means either nothing is wrong or the monitoring host is dead.
2. The external dead man switch settles it. If it has not fired, the host is alive and the silence is real.
3. Test the alert delivery path on a schedule. An alert path that has never fired is an assumption.
4. The inverse matters too: the dead man switch firing does not prove the host is dead. Twice the host was healthy and the check in itself was broken ([INC-001](../incident-reports/INC-001-heartbeat-reported-success-while-down/), [INC-002](../incident-reports/INC-002-hardware-migration-lost-secrets-and-backups/)). Check the heartbeat job and its stored credential before chasing the host.

### After moving a host to new hardware

This checklist came out of [INC-002](../incident-reports/INC-002-hardware-migration-lost-secrets-and-backups/). A migration tool restores files, not operational identity.

1. Confirm the keychain the services read is the active one, and that each service secret is present.
2. Grant the privacy permissions again: screen recording, accessibility, files and folders, full disk access.
3. Check the overlay address. Anything bound to the old one crashes on start.
4. Restore the overlay publishing rules and the remote access settings.
5. Sign in again with every scheduled tool, then verify its next run succeeds. A scheduled entry alone is not proof.
6. Confirm the external heartbeat arrives and a backup completes end to end before retiring the old host.

## Scope of this document

This document covers architecture and the controls around it. It leaves out internal addressing, hostnames, ports, account names, exact device models, serial numbers, switch port assignments, physical security details and credentials of any kind. Facts the lab records do not confirm, such as the exact model of the second switch, are left out rather than guessed.
