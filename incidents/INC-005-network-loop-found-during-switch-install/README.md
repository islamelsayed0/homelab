# INC-005: Network loop and loose uplink found during switch install

| Field | Value |
|---|---|
| ID | INC-005 |
| Severity | SEV3 ([scale](../README.md#severity-scale)) |
| Status | Resolved |
| Period | Before 13 Aug 2026 (US Eastern). Exact date not recorded |
| Duration | Not recorded |
| Detection method | Observed during installation: a client came up with a self assigned address |
| Services affected | One wired machine had no address lease. Broader impact not recorded |
| Root cause category | Physical |
| Author | Islam Elsayed |

## Executive summary

While a new managed switch was being cabled, one machine came up with a self assigned link local address, which meant its DHCP request got no answer. Tracing the physical path found the cause, an uplink that was not fully seated. The same tracing found a second, independent fault: a redundant cable run that formed a layer 2 loop between two switch ports, on a switch whose loop prevention was not yet enabled. The uplink was seated, the redundant run removed and loop prevention turned on, so the switch now blocks a redundant path instead of forwarding traffic around it.

## Impact

- One machine had no working network address until the uplink was seated.
- The loop could circulate broadcast traffic across the wired segment. How much it carried, and whether other devices were affected, was not measured.
- No data loss is recorded.

## Detection

The machine showed a self assigned link local address while physically connected. That address appears when a client sends a DHCP request and gets no answer. It was noticed during the cabling work. The loop was found by hand while tracing the uplink.

## Timeline

No dates or times were recorded. The order of events is known.

| Step | Event |
|---|---|
| 1 | The managed switch is cabled for the first time |
| 2 | A machine comes up with a self assigned link local address |
| 3 | The gateway's lease configuration is checked and ruled out |
| 4 | Tracing the physical path finds an uplink cable that is not fully seated |
| 5 | The same tracing finds a redundant run forming a loop between two switch ports |
| 6 | The uplink is seated, the redundant run removed and loop prevention enabled on the switch |

## Root cause analysis

Two separate physical faults.

The observed failure came from the uplink toward the gateway. It was not fully seated, so the machine's DHCP request never reached the DHCP server.

1. Why did the machine have no lease? Its DHCP request got no answer.
2. Why no answer? The request never reached the gateway.
3. Why not? The uplink cable was not fully seated.

The loop was a latent fault. A redundant run connected two ports on the same switch, and loop prevention was not yet on, so nothing blocked the second path. A switch floods broadcast frames, and frames for unknown destinations, out of every port. In a loop those frames return and are flooded again, multiplying until they can saturate the segment, which is a broadcast storm. Whether that happened here was not measured.

## Contributing factors

1. The switch carried traffic before loop prevention was enabled.
2. Cable runs were not labeled at install, which made a redundant run hard to see. This is inferred from labeling being adopted afterwards.
3. The symptom pointed at DHCP configuration, so the gateway was checked before the physical path.

## Resolution and verification

The uplink was seated fully and the redundant run removed. Loop prevention was enabled on the switch. Spanning Tree Protocol is the standard control for this failure class: it detects redundant paths, blocks one to leave a loop free topology, and unblocks the backup path if the active one fails. The 28 Nov 2026 network inventory records loop prevention as on for that switch. Its devices moved to a different switch on 11 Dec 2026, which is covered by an open action below.

## Corrective and preventive actions

| Action | Type | Status | Verification |
|---|---|---|---|
| Seat the uplink and remove the redundant run | Mitigate | In place | No test recorded |
| Enable loop prevention on the switch | Prevent | In place | Recorded as on in the 28 Nov 2026 inventory |
| Confirm loop prevention on the switch that took over its devices on 11 Dec 2026 | Prevent | Open | None yet |
| Label every cable at both ends | Prevent | Open | Completion not yet confirmed |
| Seat and check one cable before connecting the next | Prevent | In place | No test recorded |

## What I learned

- A self assigned address proves the DHCP request got no answer. It does not say where the request was lost, so I check link state and the physical path before the server's configuration.
- Loop prevention is a day zero setting. Spanning tree belongs on before a switch carries traffic, because one redundant cable is enough to start a broadcast storm.
- Spanning tree is graph theory running on hardware. It computes a loop free tree over the switch topology and keeps the blocked link as a standby path, so redundancy and loop safety can coexist.

Skills shown: layer 2 switching, Spanning Tree Protocol and loop prevention, DHCP troubleshooting, physical layer diagnosis.
