# INC-NNN: Short title in plain words, sentence case

<!--
How to use this template

- Copy this file to INC-NNN-short-slug/README.md. In the copy, change the severity scale link to ../README.md#severity-scale. Add a row to README.md in this folder and to the table in the root README.
- Build the timeline from records before writing any prose. Keep a private sources file (claim, source) outside this repository.
- Write the Summary last. It goes first and says what failed, the window, how much was affected, the cause, and the current status.
- Write in the past tense. Use roles ("the owner", "the control plane host"), never names, and never name a person as a cause.
- Give a number where an adjective would go, and say how each number was measured or estimated.
- Keep observed facts, inferences and unknowns apart. Label inferences. If an early theory turned out wrong, say so.
- Never invent a time, a number or a cause. Write "Not recorded" and add the gap to Open questions.
- All dates and times are US Eastern. Write dates as "3 Nov 2026" and times as 24 hour HH:MM. Mark reconstructed times. The Period, the Summary and the Timeline must give the same window.
- No dashes in prose. Use commas, colons, parentheses or two sentences.
- Leave out addresses, hostnames, ports, account names, key names and file paths.
- Action items start with a verb. Each needs a type (Prevent, Detect, Mitigate or Process), a status (Done, In place or Open, defined in README.md) and how completion was checked. Use Done only when a check is recorded; otherwise In place. Include at least one Prevent item. Islam Elsayed owns every item.
- Delete this comment block before publishing.
-->

| Field | Value |
|---|---|
| ID | INC-NNN |
| Status | Resolved, Mitigated or Open |
| Severity | SEV1, SEV2 or SEV3 (scale in [README.md](README.md#severity-scale)) |
| Period | 3 Nov 2026 12:00 to 3 Nov 2026 14:30 (US Eastern), or the dates known and "times not recorded" |
| Duration | Measured value, or Not recorded |
| Services affected | Generic names only |
| Author | Islam Elsayed |

## Summary

Two or three sentences: what failed, the window, how much was affected (as a number), the cause, and whether it is fixed.

## Impact

What was affected, for how long and how much, with the method behind each figure. Say whether any data was lost. Say what was not affected if a reader would wonder.

## Detection

How the problem was noticed (an alert, a person, or chance), by what signal, and how long after it began. If the first reading of the signal was wrong, say so.

## Timeline

All times US Eastern. Start before the trigger. Mark reconstructed times.

| Date and time | Event |
|---|---|
| | Last known good state |
| | Trigger |
| | Start of impact |
| | Detection |
| | Mitigation |
| | Resolution |

## Root cause

The trigger and the mechanism, stated as observed fact. Label anything inferred.

## Contributing factors

Numbered. Conditions that made the incident possible, larger or slower to detect. Conditions, not people.

## Resolution

What restored service, when, and how the fix was checked.

## What went well

## What went poorly

## Where we got lucky

Only when something outside anyone's control limited the damage. Otherwise delete this section.

## Action items

| Action | Type | Status | Verification |
|---|---|---|---|
| Verb first, with an end state someone can check | Prevent, Detect, Mitigate or Process | Done, In place or Open | How completion was checked, or None yet |

## Open questions

Every field above marked "Not recorded", and anything still unknown about the cause.

## Lessons

One or two, specific to this incident.
