# Home lab

A two host home lab run like a small production environment. A Proxmox VE node runs a Rocky Linux administration practice environment, Home Assistant OS and a Docker host. A separate control plane host runs metrics, uptime checks, a custom security collector, restic and Time Machine backups, scheduled automation and a knowledge vault. The network is UniFi on a 5 Gbps fiber plan, and remote access goes over a private overlay network with no inbound port forwarding. Anything the household depends on is treated as production. This repository records how the lab is built and how it is run: the architecture, every incident with its root cause, a monthly operations review and a dated engineering log.

![Home lab architecture in four layers](diagrams/architecture_layers.svg)

## Start here

| Section | What it holds |
|---|---|
| [architecture/](architecture/README.md) | Current architecture as of December 2026: network, compute, observability, automation, security model, design decisions, roadmap and change history. Also a [troubleshooting guide](architecture/troubleshooting.md) |
| [incidents/](incidents/README.md) | Ten incident reports in one format, with a severity scale, the index table and recurring themes |
| [monthly/](monthly/README.md) | One operations review per month, from August 2026, each naming its incident of the month |
| [journal/](journal/README.md) | The dated engineering log behind the reports and reviews, one line per change |

## What this demonstrates

- Linux administration: a Rocky Linux practice environment on Proxmox, snapshotted so destructive exercises roll back in seconds.
- Virtualization: a Proxmox VE node with three guests, kept separate from the host that monitors it.
- Monitoring and alerting design: an external dead man switch, a backup watchdog that checks freshness rather than exit codes, and backup, security and login alerts routed to the phone.
- Backup and recovery: restic with explicit retention plus Time Machine, a passed restore test, and repositories rebuilt and verified after a hardware move.
- Incident management: ten blameless reports with root cause analysis and tracked corrective actions, and a monthly review cycle.
- Change and migration management: a control plane hardware move with a rollback host kept until end to end checks passed.
- Networking: a UniFi gateway, switching and wireless, a Tailscale overlay, and loop and bottleneck diagnosis.
- Security controls: overlay only remote access, secrets in the operating system keychain, a host firewall, and automated TLS certificate renewal that verifies the served certificate.
- Automation with guardrails: scheduled jobs on one runtime, and a nightly build loop where one agent builds, a separate model reviews in a read only sandbox, and a human merges.
- Technical writing: architecture decision records, incident reports and runbooks written from the records kept at the time.

The lab covers Linux, virtualization, networking and operations. It does not cover Windows fleet management, mobile device management, identity administration or enterprise compliance tooling, which come from professional work rather than from this environment.

## License

This work, meaning the written documentation and the diagrams, is licensed under the [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0). The full legal text is in [LICENSE](LICENSE).

Suggested attribution:

> "Home Lab" by Islam Elsayed, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
