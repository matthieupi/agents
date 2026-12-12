# Comparison protocol

## Before implementation

The coordinator owns the incumbent: initially the original source and
captures, thereafter the last accepted version. Record existing edits and
retain a reversible, scoped patch for each candidate. If changes cannot be
isolated safely, stop before editing. Never reset a worktree or overwrite
concurrent edits. No automatic commit, deployment or live mutation.

Write one falsifiable prediction and a protected outcome. Example:
`The selected row should lead over routine status tags at both widths;
the same six complete records must remain visible at the wide width.`

## Compare without coaching

1. Confirm matching capture keys and actual served revisions using the
   [measurement protocol](measurement-protocol.md). Reject mismatched evidence
   as incomparable, not as a loss. Recapture if safe within the same round.
2. When possible, randomly map the two complete capture sets to neutral A/B
   paths outside the source tree. Keep a single private mapping across states.
   Remove revealing filenames and metadata, never UI content.
3. Give a fresh reviewer only the neutral pairs, brief, benchmark, frozen
   rubric and state keys. Withhold chronology, implementation, prediction,
   previous scores and mapping. Ask them to open both sets, record the focal
   order, score both independently, name the stronger version or a tie per
   state, then choose overall with visible reasons and drawbacks. Supply
   equivalent neutral measurements or recordings for non-static judgments.
4. Lock the verdict before revealing the mapping. Label any unblinded or
   self-review explicitly. If reviewers disagree or evidence is ambiguous,
   retain the incumbent. Do not reroll until a reviewer agrees.

## Decide and restore

Accept only if the candidate wins visually for the stated job, the prediction
holds, protected outcomes survive, no material visual regression appears and
all required [gates](quality-gates.md) pass. Unknown visual dimensions outside
the change prevent a total, not a documented local win. Missing evidence for
the change itself prevents acceptance. Explain any conflict with the scores.

On a tie, loss, failed check or unresolved comparison, retain the incumbent.
Undo only the isolated candidate edits, verify the restored source and reload
the affected state. If restoration conflicts, stop and report the exact files
and uncertain state. Do not call the incumbent restored without checking.

Example: B leads at desktop and gains three points, but hides the selected
row on mobile. Reject B even if it was the proposed redesign.

## Changelog

- 2026-12-12: Define independent comparison and safe candidate rejection.
