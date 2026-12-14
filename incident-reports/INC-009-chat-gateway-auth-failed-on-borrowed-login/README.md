# INC-009: Chat gateway authentication failed on a borrowed login stored in a 20 KB keychain item

| Field | Value |
|---|---|
| ID | INC-009 |
| Severity | SEV3 ([scale](../README.md#severity-scale)) |
| Status | Resolved |
| Period | 7 Dec 2026 from 22:58 (US Eastern, EST). Fix in the change log entry for 7 Dec; time not recorded |
| Duration | Not recorded |
| Detection method | Error reply to a user message |
| Services affected | The chat gateway, which answers messages from the phone |
| Root cause category | Credential |
| Author | Islam Elsayed |

## Executive summary

At 22:58 EST on 7 Dec 2026 a message to the chat gateway got an authentication error in reply. The gateway had been borrowing another command line tool's stored login from the macOS keychain, and it would not refresh that login. The keychain item was about 20 KB, against a 4,095 byte limit. Each time the borrowed token expired, the gateway had no credentials. The gateway now has its own OAuth login at priority 0, with the borrowed login as a fallback at priority 1, and a manual login refresh returned status ok. A successful message exchange after the fix is not recorded.

## Impact

- A message sent at 22:58 got an authentication error in place of an answer. How many other messages were affected is not recorded.
- The condition was older than that message: whenever the borrowed login expired, the gateway had no credentials. How often that happened before 7 Dec is not recorded.
- The gateway also runs the lab's scheduled jobs, including the backup watchdog from [INC-007](../INC-007-backups-stopped-13-days-unmonitored-alerts/). Whether any of them needed this login is not recorded.
- The phone messaging channel was healthy throughout. No data loss is recorded.

## Detection

The error reply on the phone at 22:58 was the signal. No alert on the refused refresh is recorded.

## Timeline

All times US Eastern (EST).

| Date and time | Event |
|---|---|
| Not recorded | The gateway is set up to use another command line tool's stored login |
| 7 Dec 22:58 | A message from the phone gets an authentication error as its reply |
| 7 Dec, time not recorded | Cause found: the keychain item is about 20 KB, over a 4,095 byte limit, so the gateway will not refresh it. Gateway given its own login at priority 0, borrowed login kept at priority 1. Manual login refresh returns status ok |

## Root cause analysis

The gateway read its provider login from a keychain item that belonged to another command line tool. That tool stores its connector tokens in the same item, which brings it to about 20 KB. The gateway would not refresh a login held in an item over 4,095 bytes, so the login was never refreshed, and each expiry left the gateway with no working credentials.

1. Why did the message get an authentication error? The gateway had no valid credentials.
2. Why not? The borrowed login had expired and had not been refreshed.
3. Why was it not refreshed? The keychain item was about 20 KB, over the 4,095 byte limit.
4. Why was the item that large? The other tool stores its connector tokens in the same item.
5. Why did the gateway depend on that item? It had no login of its own.

## Contributing factors

1. The gateway had no credential of its own and relied on another tool to keep a shared one fresh.
2. The other tool's extra tokens put the shared item far over the size limit.
3. No alert on a refused refresh is recorded.

## Resolution and verification

The gateway was given its own OAuth login at priority 0, and the borrowed login stays as a fallback at priority 1. A manual login refresh then returned status ok. A successful message exchange after the fix is not recorded. The phone messaging channel needed no change.

The fallback has the same size problem, so it can help only while the other tool keeps it fresh. This follows from the cause and has not been tested.

## Corrective and preventive actions

| Action | Owner | Type | Status | Verification |
|---|---|---|---|---|
| Give the gateway its own login, first in priority, with the borrowed login as fallback | Islam Elsayed | Prevent | Done | Manual login refresh returned status ok |
| Check the gateway's own login in the daily login self check | Islam Elsayed | Detect | Open | Proposed in this report. The self check covers the other tool's session today |

## What I learned

- Each service owns its credentials. A borrowed credential expires on the lender's schedule and is refreshed by the lender's code, and here the lender's extra tokens made it too large for the borrower to refresh.
- A credential fix is tested through refresh, not first login. The borrowed login worked until it expired, and the fault only appeared at refresh, so the fix was verified with a refresh.

Skills shown: OAuth credential management, token refresh, macOS keychain and per service credentials.
