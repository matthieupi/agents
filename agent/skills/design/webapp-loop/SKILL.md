---
name: webapp-loop
description: >-
  Iteratively improve the visual design of an existing web component, page
  or flow using browser captures, measured critique and before/after review.
  Use for visual polish loops and design elevation. Default to Elevate,
  or use Refine when the user requests it or asks to preserve the design.
  Exclude routine browser tests, single prescribed edits and greenfield designs.
---

# Webapp loop

Keep the best demonstrated version, not the last edit. The coordinator
owns the brief, evidence, round count, comparison key and acceptance decision.
Reviewers inspect actual images; builders change only the authorized slice.

## 1. Set the brief once

Infer the audience, task, product type, lead and supporting elements, design
ambition and protected constraints from the request and product. Ask only for
material blockers. Use [visual quality](references/visual-quality.md) to name
a benchmark and state the intended visual relationships.

- **Elevate** by default: challenge the layout and visual language within
  the brief and its explicit constraints.
- **Refine** when requested or when the brief explicitly calls for preserving
  the design: retain identity, structure and familiar patterns.
- Neither mode permits unrelated changes.
- Honor the requested positive round cap; default to two. Baseline is free.
  Count every attempted round, including rejections. Never reset the counter.
  For critique-only requests stop after diagnosis without edits.

Freeze the [scorecard](references/scoring-and-calibration.md), required
[quality gates](references/quality-gates.md) and capture set. The scorecard
links each dimension to its guide. Use those anchors, not a generic rating.
Follow project permissions and approvals. Never operate on real customer data
or perform consequential actions without explicit authorization.

## 2. Establish the incumbent

Use a capture-only `build` session with `webapp-testing` and the
[measurement protocol](references/measurement-protocol.md). Record the served
revision, screenshots, targeted measurements and baseline gate evidence.
Inspect the images. If the target cannot be rendered or inspected, report
the gap; do not substitute source inspection for a visual result.

## 3. Run bounded rounds

Use fresh sessions for each role when available. Pass the exact skill and
reference paths, brief and relevant evidence to each. Do not recursively
launch the loop. If delegation is unavailable, separate the passes yourself
and disclose the lack of independence.

1. **Diagnose — `reviewer`, read only.** Inspect the incumbent at three scales.
   Return the visual profile, strongest quality to preserve and up to three
   ranked defects. For each: location, observation, likely cause, correction
   and predicted visible outcome. Prioritize task impact and recurrence over
   easy numerical gains. No meaningful defect is a valid stopping point.
2. **Select — `plan-inline`, read only.** Check source and existing design
   primitives. Choose one coherent intervention with the best expected visible
   gain for its risk. State files, signature changes if any, prediction,
   protected outcome and checks inline. Use `frontend-design` within the brief.
   Skip speculative polish. Respect approval boundaries before implementation.
3. **Improve — new `build`.** Follow the preparation and isolation rules in
   [comparison](references/comparison-protocol.md) before editing. Apply only
   the selected change. Use `webapp-testing` to replay the frozen states,
   verify the served candidate and record gate results. Keep both sets.
4. **Compare — fresh `reviewer`, read only.** Use the comparison protocol's
   restricted evidence packet instead of the implementation handoff. Get an
   independent A/B verdict before revealing chronology.
5. **Decide — coordinator.** Apply the comparison rules. Promote the winner
   or have the builder restore and verify the incumbent. Record the decision
   and remaining budget. Stop on a blocker, unresolved evidence, exhausted
   budget or no distinct worthwhile hypothesis. Never repeat a rejected idea
   without new evidence.

## 4. Report the retained result

Lead with the visible difference or why the original won. Include:

```text
Target / mode / benchmark / rounds used and stop reason
Original → retained: matched screenshot paths and served revisions
Dimension | weight | original → retained | evidence or gap
Visual total or coverage | gate results and outstanding issues
Round | prediction | A/B verdict and independence | decision and reason
Files changed | checks performed | unresolved risks
```

> [!IMPORTANT]
> Separate measured changes from reviewer impressions. Never present a rejected
> candidate's score as the delivered result.

## Changelog

- 2026-12-12: Introduce bounded visual optimization with matched comparisons.
- 2026-12-14: Default to Elevate unless refinement or preservation is requested.
