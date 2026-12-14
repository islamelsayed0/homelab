# Troubleshooting guide

Condensed from incidents in this lab. Part of the [architecture](README.md) documentation.

## Wired throughput drops on a single machine

1. Confirm the negotiated link speed at the operating system level before testing anything else. A port that negotiated at 100 Mbps looks exactly like a slow internet connection.
2. Pause background updaters and game launchers, then test three times against the same server. One test against one server is noise.
3. Move the machine to a different switch port. A faulty port, cable or duplex setting is common and cheap to rule out.
4. Test directly into the gateway. If direct is fast and switched is slow, the problem is the switch, its uplink or the cable to it.
5. Connected devices do not divide bandwidth equally. Only active traffic uses it.

## A machine feels sluggish during large downloads

1. Check disk active time before blaming the network or memory. Sustained 100 percent disk use is the usual cause during install and decompression.
2. Memory at 70 to 75 percent is not a problem by itself. Look for paging, not for a high percentage.

## A virtual machine will not start

1. Check host storage capacity first. Accumulated snapshots filling the volume is the most common cause on a single node.
2. Roll back to the last known good snapshot rather than debugging live, then investigate the failed state from a copy.
3. If the host filesystem is suspect after an unclean shutdown, stop writing to it and restore rather than repairing in place.

## Alerts have gone quiet

1. Silence is ambiguous. It means either nothing is wrong or the monitoring host is dead.
2. The external dead man switch settles it. If it has not fired, the host is alive and the silence is real.
3. Test the alert delivery path on a schedule. An alert path that has never fired is an assumption.
4. The inverse matters too: the dead man switch firing does not prove the host is dead. Twice the host was healthy and the check in itself was broken ([INC-001](../incidents/INC-001-heartbeat-reported-success-while-down/), [INC-002](../incidents/INC-002-hardware-migration-lost-secrets-and-backups/)). Check the heartbeat job and its stored credential before chasing the host.

## After moving a host to new hardware

This checklist came out of [INC-002](../incidents/INC-002-hardware-migration-lost-secrets-and-backups/). A migration tool restores files, not operational identity.

1. Confirm the keychain the services read is the active one, and that each service secret is present.
2. Grant the privacy permissions again: screen recording, accessibility, files and folders, full disk access.
3. Check the overlay address. Anything bound to the old one crashes on start.
4. Restore the overlay publishing rules and the remote access settings.
5. Sign in again with every scheduled tool and confirm each job's next run succeeds, not only that it is scheduled.
6. Confirm the external heartbeat arrives and a backup completes end to end before retiring the old host.

## Measurements

| Observation | Finding |
|---|---|
| Control plane host memory | The 16 GB host swapped constantly at about 14 GB in use. The 32 GB host runs the same workload with zero swap (November 2026) |
| Bottleneck during a large game install | System NVMe at 100 percent active time while the CPU sat near 18 percent. Storage was the constraint, not the network |
| Baseline wired throughput | Roughly 850 to 900 Mbps on a clean test |
| Repeated speed tests | Varied by server and concurrent load, from roughly 500 to 800 Mbps |
| Intermittent slowdown | Moving the machine to a different switch port restored expected throughput |

The network figures were taken on the earlier 1 Gbps service, before the 5 Gbps plan was installed in September 2026. They are kept for the method, not as current capacity. No measurement on the 5 Gbps service is recorded.
