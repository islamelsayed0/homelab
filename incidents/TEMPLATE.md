# INC-NNN: Failure in plain words, with its scale

<!--
How to use this template

- Copy this file to INC-NNN-short-slug/README.md. The folder slug, the H1, the index row and any external link text must match. Add a row to the index table in README.md in this folder, which is the only incidents table, and update Program at a glance and Themes.
- Build the timeline from records before writing any prose. Keep a private sources file (claim, source) and the open questions list outside this repository.
- Write the Executive summary last. It names the failure, the scale as a sourced number, the cause and the durable fix.
- Write in the past tense. Use roles ("the owner", "the control plane host"), never names, and never name a person as a cause. State gaps as system conditions paired with the control that now covers them.
- Give a number where an adjective would go, and say how each number was measured or estimated.
- Keep observed facts, inferences and unknowns apart. Label inferences. If an early hypothesis turned out wrong, say how it was ruled out.
- Never invent a time, a number or a cause. Write "Not recorded".
- All dates and times are US Eastern. Write dates as "3 Nov 2026" and times as 24 hour HH:MM. Mark reconstructed times. The Period, the summary and the Timeline give the same window.
- No dashes in prose. Use commas, colons, parentheses or two sentences.
- Leave out addresses, hostnames, ports, account names, key names and file paths.
- Delete this comment block before publishing.
-->

| Field | Value |
|---|---|
| ID | INC-NNN |
| Severity | SEV1, SEV2 or SEV3, linked to the scale at `../README.md#severity-scale` |
| Status | Resolved, Mitigated or Open |
| Period | 3 Nov 2026 12:00 to 3 Nov 2026 14:30 (US Eastern, EST), or the dates known and "times not recorded" |
| Duration | Measured value, or Not recorded |
| Detection method | Alert, external monitor, user report, manual inspection, or Not recorded |
| Services affected | Generic names only |
| Root cause category | Configuration, Credential, Capacity, Dependency or Physical |
| Author | Islam Elsayed |

## Executive summary

Three to five sentences: what failed, the window, the scale as a number, the mechanism, the fix and how it was verified, and the control that now prevents or detects a repeat.

## Impact

What was affected, for how long and how much, with the method behind each figure. Say whether any data was lost.

## Detection

How the problem was noticed, by what signal, and how long after it began. If the first hypothesis was wrong, say how it was ruled out.

## Timeline

| Date and time | Event |
|---|---|
| | Last known good state |
| | Trigger |
| | Detection |
| | Diagnosis and proof of cause |
| | Resolution and verification |

## Root cause analysis

The trigger and the mechanism, stated as observed fact. Label anything inferred. Name the real mechanism (exit codes, scheduler environment, certificate expiry, and so on) and how the cause was proved.

A short five whys chain, only where each step is sourced. Stop the chain where the record stops and say so.

## Contributing factors

Numbered. Conditions that made the incident possible, larger or slower to detect. Conditions, not people.

## Resolution and verification

What restored service, when, and the test that proved it.

## Corrective and preventive actions

| Action | Owner | Type | Status | Verification |
|---|---|---|---|---|
| Verb first, with an end state someone can check | Islam Elsayed | Prevent, Detect, Mitigate or Process | Done, In place or Open | How completion was checked, or None yet |

Islam Elsayed owns every item. Include at least one Prevent item. Use Done only when a check is recorded.

## What I learned

Two to four first person takeaways, each tied to this incident and stated as a general engineering principle.

Skills shown: only the technologies and practices this report demonstrates.
