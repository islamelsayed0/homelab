# INC-005: Broadcast storm from a cabling loop

| Field | Value |
|---|---|
| ID | INC-005 |
| Status | Resolved |
| Severity | SEV3 |
| Date | Not recorded. Before 13 Aug 2026, when this incident was first published |
| Duration | Not recorded |
| Services affected | The wired segment during the first cabling of the managed switch. One machine got no address lease |
| Author | Islam Elsayed |

## Summary

While the managed switch was being cabled for the first time, a machine came up with a self assigned link local address instead of a lease from the gateway. The investigation started on the gateway's DHCP configuration, which was the wrong end. There were two physical faults: an uplink cable that was not fully seated, which explained the missing lease, and a redundant cable run that formed a loop between two switch ports, found while tracing the first. The uplink was seated, the extra run was removed, and loop prevention was enabled on the switch.

## Impact

- One machine had no working network address until the uplink was seated.
- The loop between two switch ports could circulate broadcast traffic on the wired segment. How much traffic it carried and whether other devices were affected was not recorded.
- No data loss.

## Detection

The machine showed a self assigned link local address while physically connected, meaning its DHCP request got no answer. That was noticed during the cabling work itself. The loop was not detected by any tool. It was found by hand while tracing the uplink fault.

## Timeline

No dates or times were recorded. The order of events is known.

1. The switch is cabled for the first time. Several cables are connected in one pass.
2. A machine comes up with a self assigned link local address.
3. Investigation starts on the gateway and its lease configuration. Nothing is wrong there.
4. Tracing the physical path finds an uplink cable that is not fully seated.
5. The same tracing finds a redundant cable run forming a loop between two switch ports.
6. The uplink is seated, the redundant run is removed, and loop prevention is enabled on the switch.

## Root cause

Two independent physical faults:

1. **Unseated uplink.** The cable carrying traffic toward the gateway was not fully seated, so the machine's DHCP request never reached the gateway.
2. **Cabling loop.** A redundant run connected two ports on the same switch. A switch floods broadcast frames, and frames for unknown destinations, out of every port. In a loop those frames come back and are flooded again, multiplying until they saturate the segment. Loop prevention was not yet enabled, so nothing blocked the second path.

## Contributing factors

- Several cables were connected in one pass and sorted out afterwards, so a bad seat and an extra run were both easy to miss.
- Cables were not labeled, which made tracing slower.
- The first hypothesis was configuration, not cabling, because a self assigned address usually points at DHCP.

## Resolution

The uplink was seated fully, the redundant run was removed, and loop prevention was enabled on the switch, so a future redundant path is detected and blocked instead of forming a loop.

## What went well

- Tracing the first fault by hand also found the second.
- The fix was a fault removal and a standing control, not only a cable reseat.

## What went poorly

- Time went to the gateway's DHCP configuration before anyone checked the cable.
- The switch was put into service with its loop protection off.

## Action items

| Action | Type | Status |
|---|---|---|
| Seat the uplink and remove the redundant run | Mitigate | Done |
| Enable loop prevention on the switch | Prevent | Done |
| Label cables at both ends | Prevent | Done |
| Seat and check one cable before handling the next, instead of connecting several at once | Prevent | Done |

## Lessons

- Check the physical topology before suspecting configuration. The cheapest explanation is usually a cable.
- A self assigned address says the DHCP request got no answer. It does not say where the request was lost.
- Spanning Tree Protocol and similar loop prevention exist because redundant paths are easy to create and expensive to debug. Turn the protection on before the switch carries traffic, not after the first loop.
