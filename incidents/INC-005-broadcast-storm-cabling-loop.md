# INC-005: Broadcast storm from a cabling loop

| Field | Value |
|---|---|
| ID | INC-005 |
| Status | Resolved |
| Severity | SEV3 |
| Period | Not recorded. Before 13 Aug 2026, the date this incident was first published |
| Duration | Not recorded |
| Services affected | The wired segment during the first cabling of the managed switch. One machine got no address lease |
| Author | Islam Elsayed |

## Summary

Before 13 Aug 2026 (exact date not recorded), during the first cabling of the managed switch, a machine came up with a self assigned link local address instead of a lease from the gateway. The investigation started on the gateway's DHCP configuration, which was the wrong place. There were two physical faults. An uplink cable was not fully seated, which explained the missing lease. A redundant cable run formed a loop between two switch ports, and it was found while tracing the first fault. The uplink was seated, the extra run removed and loop prevention enabled on the switch, so the incident is resolved. How much traffic the loop carried, and whether it affected other devices, was not recorded.

## Impact

- One machine had no working network address until the uplink was seated.
- The loop between two switch ports could circulate broadcast traffic across the wired segment. How much it carried and whether other devices were affected was not recorded.
- No data loss is recorded.

## Detection

The machine showed a self assigned link local address while physically connected, which meant its DHCP request got no answer. That was noticed during the cabling work itself. The loop was found by hand while tracing the uplink. No other detection is recorded.

## Timeline

No dates or times were recorded. The order of events is known.

| Step | Event |
|---|---|
| 1 | The managed switch is cabled for the first time. |
| 2 | A machine comes up with a self assigned link local address. |
| 3 | Investigation starts on the gateway and its lease configuration. Nothing is wrong there. |
| 4 | Tracing the physical path finds an uplink cable that is not fully seated. |
| 5 | The same tracing finds a redundant cable run forming a loop between two switch ports. |
| 6 | The uplink is seated, the redundant run removed and loop prevention enabled on the switch. |

## Root cause

Two independent physical faults:

1. The uplink toward the gateway was not fully seated, so the machine's DHCP request never reached the gateway.
2. A redundant run connected two ports on the same switch. A switch floods broadcast frames, and frames for unknown destinations, out of every port. In a loop those frames come back and are flooded again, multiplying until they saturate the segment. Loop prevention was not enabled yet, so nothing blocked the second path.

## Contributing factors

1. The switch went into service with loop prevention off.
2. Several cables were connected in one pass and sorted out afterwards, and cables were not labeled. Both are inferred from the practices adopted after the fix.
3. A self assigned address usually points at DHCP, so the first hypothesis was a configuration fault.

## Resolution

The uplink was seated fully and the redundant run removed. Loop prevention was enabled on the switch, so a future redundant path is detected and one side is blocked. Spanning Tree Protocol prevents this class of failure. It finds redundant paths and blocks one, which leaves a topology with no loop, and it unblocks the backup path if the active one fails.

## What went well

- Tracing the first fault by hand also found the second.
- The fix added a standing control, loop prevention, as well as removing both faults.

## What went poorly

- Time went to the gateway's DHCP configuration before the cable was checked.
- The switch carried traffic before its loop prevention was on.

## Action items

| Action | Type | Status | Verification |
|---|---|---|---|
| Seat the uplink and remove the redundant run | Mitigate | In place | Not recorded |
| Enable loop prevention on the switch | Prevent | In place | Recorded as on in the 28 Nov 2026 inventory, as reported by the owner |
| Label cables at both ends | Prevent | In place | Not recorded. A 28 Nov 2026 review still proposed labeling cables, so the current state is unclear |
| Seat and check one cable fully before handling the next | Prevent | In place | Not recorded |

## Open questions

- When did this happen? Only "before 13 Aug 2026" is recorded.
- Did the loop affect anything beyond the one machine, such as household internet? If it did, this is SEV1 under the scale in the [index](README.md#severity-scale).
- The devices on this switch moved to a different switch on 11 Dec 2026. Is loop prevention on there?
- Are the cables labeled? The README says yes; the 28 Nov 2026 review lists labeling as a task.

## Lessons

- A self assigned address shows that the DHCP request got no answer. It does not show where the request was lost, and here it was lost at a cable.
- Loop prevention belongs on before the switch carries traffic. Here it was turned on after the first loop.
