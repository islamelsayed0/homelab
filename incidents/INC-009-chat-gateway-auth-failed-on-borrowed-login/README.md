# INC-009: Chat gateway authentication failed on a borrowed 20 KB login it could not refresh

| Field | Value |
|---|---|
| ID | INC-009 |
| Status | Resolved |
| Severity | SEV3 |
| Period | 7 Dec 2026 from 22:58 (US Eastern, EST). End time not recorded; the fix is in the change log entry for 7 Dec |
| Duration | Not recorded |
| Services affected | The chat gateway, which answers messages from the phone |
| Author | Islam Elsayed |

## Summary

At 22:58 EST on 7 Dec 2026 a message to the chat gateway got an authentication error as its reply. The gateway borrowed another command line tool's stored login and would not refresh it, because the item was about 20 KB against a 4,095 byte limit. It now has a login of its own with the borrowed one as fallback, a login refresh returned ok, and the incident is resolved.

## Impact

- A message sent at 22:58 got an authentication error in place of an answer. How many other messages were affected is not recorded.
- The fault was older than that message. Whenever the borrowed login expired, the gateway had no credentials. How often that happened before 7 Dec is not recorded.
- The gateway also runs the lab's scheduled jobs, including the backup watchdog from [INC-007](../INC-007-backups-stopped-13-days-alerts-unread/), the alert forwarding from [INC-006](../INC-006-device-monitoring-failed-21676-times/) and the certificate renewal from [INC-008](../INC-008-expired-tls-certificate-blocked-browsers-for-a-week/). Whether any of them needed this login, or failed with it, is not recorded.
- The phone messaging channel itself was healthy throughout.
- No data loss is recorded.

## Detection

The error reply was the signal. It came back to the phone at 22:58. No alert is recorded.

## Timeline

All times US Eastern (EST).

| Date and time | Event |
|---|---|
| Not recorded | The gateway is set up to use another command line tool's stored login. |
| 7 Dec 22:58 | A message from the phone gets an authentication error as its reply. |
| 7 Dec, time not recorded | Cause found: the stored login item is about 20 KB, over a 4,095 byte limit, so the gateway would not refresh it. The gateway is given its own login at priority 0. The borrowed login stays as a fallback at priority 1. A login refresh returns status ok. |

## Root cause

The gateway read its provider login from an item that belonged to another command line tool. That tool keeps its connector tokens in the same item, which makes it about 20 KB. The limit is 4,095 bytes, so the gateway would not refresh the login. Each time the borrowed login expired, the gateway was left with no working credentials. On 7 Dec that showed as an authentication error in reply to a message.

## Contributing factors

1. The gateway had no login of its own. It depended on another tool to keep the borrowed login fresh.
2. The other tool stores extra tokens in the same item, which put it far over the size limit.
3. No alert on the refused refresh is recorded.

## Resolution

The gateway was given its own login, first in priority. The borrowed login stays as a fallback at priority 1. A login refresh then returned status ok. The phone messaging channel needed no change.

The fallback has the same size problem, so it can only help while the other tool keeps it fresh. This follows from the cause and has not been tested.

## What went well

- The failure showed up on the phone as an error reply, and the fix is in the same day's change log entry.
- The fix kept the borrowed login as a fallback instead of removing it.

## What went poorly

- The gateway depended on a login it could not refresh, so it failed each time that login expired. How long that had been true is not recorded.

## Action items

| Action | Type | Status | Verification |
|---|---|---|---|
| Give the gateway its own login, first in priority, with the borrowed login as fallback | Prevent | Done | A login refresh returned status ok |
| Check the gateway's own login in the daily login self check | Detect | Open | None yet. Proposed in this report. Whether the self check covers it is not recorded; since 19 Nov 2026 it checks the other tool's web session |

## Open questions

- When did the gateway start borrowing the other tool's login, and how many earlier failures did that cause?
- Where does the 4,095 byte limit come from: the gateway's refresh code or the credential store?
- Which of the two logins did the refresh test cover?
- At what time was the fix made?
- Were the gateway's scheduled jobs affected as well as replies? If the backup watchdog or the alert forwarding depended on this login, this is SEV2 under the scale in the [index](../README.md#severity-scale).

## Lessons

- A borrowed credential expires on the lender's schedule. The gateway now holds a login of its own.
- The index lists four earlier failures caused by a missing or wrong secret, in [INC-001](../INC-001-heartbeat-reported-success-while-down/), [INC-002](../INC-002-hardware-migration-lost-secrets-and-backups/) and [INC-004](../INC-004-crash-loop-96499-restarts/). This one differs: the secret existed but belonged to another tool, and the failure was loud.
