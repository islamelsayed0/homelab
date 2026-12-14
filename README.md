# Home lab

A two host home lab run like a small production environment. A Proxmox VE node runs a Rocky Linux administration practice environment, Home Assistant OS and a Docker host. A separate control plane host runs metrics, uptime checks, a custom security collector, restic and Time Machine backups, scheduled automation and a knowledge vault. The network is UniFi on 5 Gbps symmetric fiber, remote administration goes over a private overlay network, and no gateway ports are forwarded. Anything the household depends on is treated as production.

## Start here

| Section | What it holds |
|---|---|
| [Architecture](architecture/README.md) | Current design as of December 2026, with diagrams, design decisions, roadmap and troubleshooting guide |
| [Incident reports](incident-reports/README.md) | Ten blameless reports in one format, with the index, severity scale and recurring themes |
| [Monthly reports](monthly-reports/README.md) | One operations review per month since August 2026, each naming its incident of the month |
| [Journal](journal/README.md) | The dated engineering log behind the reports, one line per change |

## About

Built and run by Islam Elsayed, an IT specialist who manages more than 1,000 endpoints in his day job.

## What this demonstrates

- Linux administration: a Rocky Linux practice environment on Proxmox.
- Virtualization: a Proxmox VE node with three guests, kept separate from the host that monitors it.
- Monitoring and alerting design: an external dead man switch, a backup watchdog that checks freshness rather than exit codes, and backup, security and login alerts routed to the phone.
- Backup and recovery: restic with explicit retention plus Time Machine, a passed restore test, and repositories rebuilt and verified after a hardware move.
- Incident management: ten blameless reports with root cause analysis and tracked corrective actions, and a monthly review cycle.
- Change and migration management: a control plane hardware move with a rollback host kept until end to end checks passed.
- Networking: a UniFi gateway, switching and wireless, a Tailscale overlay, and loop and bottleneck diagnosis.
- Security controls: administration over a private overlay with no forwarded ports, secret bearing files kept out of version control with a commit time secret check, a host firewall, and automated TLS certificate renewal that verifies the served certificate.
- Automation with guardrails: scheduled jobs on one runtime, and a nightly build loop in dry run mode where one agent builds, a separate model reviews in a read only sandbox, and a human merges.
- Technical writing: architecture decision records, incident reports and runbooks written from the records kept at the time.

## License

The documentation and diagrams are licensed under [CC BY 4.0](LICENSE).
