# Interface design: preserve the task through change

## Organize around decisions

Walk a realistic task from entry to outcome. Put evidence near the decision
it supports. Keep routine actions predictable and rare controls discoverable.
For repeated comparison, prefer aligned rows; for independent objects with
different content, a collection of cards may work better. If every field
needs its own heading, reconsider the grouping.

Use the existing component for the job. Work from its label, value, action
and feedback outward. Keep labels visible when values are entered. Use a
button for an action, a link for navigation and native controls where they
express the behavior. Preserve accessible names and semantic reading order.

## Design the state change

Trace only applicable states. For a save action, for example:

```text
Editing → Saving → Saved
             └──→ Error → Correct and retry
```

- Keep the trigger anchored as its label changes. Reflect actual completion;
  do not imply success while a request is pending.
- Preserve input on failure. Put a specific correction beside the field and
  make status changes available to assistive technology.
- Distinguish no records yet, no filter matches and a failed load. Offer the
  relevant next step instead of a common empty panel.
- Keep focus visible alongside selection. Check keyboard traversal, dismissal
  and focus return. Do not rely on hover for necessary information.
- Animate when the path explains what moved, expanded or changed ownership.
  Test quick reversals and reduced motion. Keep the result understandable
  without movement. Immediate feedback may be preferable for repetitive work.

## Recompose at the point of failure

Narrow the view until something meaningful fails: values lose their labels,
controls collide or context scrolls away. Change structure there rather than
targeting a device name. Preserve reading order, action access and context.

Example: a split inbox can become a list and a detail view. Retain selection,
filters and scroll on return. Do not simply stack a long list above the open
message. For inherently wide tables, keep scrolling local and preserve row
identifiers. Check zoom, long strings, touch and the on-screen keyboard.

## Make data comparisons honest

Choose the question before the chart. Use shared-position bars for magnitude,
lines for ordered trends and a table for exact lookup. Use a meaningful zero
baseline for magnitude bars. Label units, time range and comparison basis.
Keep scales comparable across panels or signal differences explicitly.

Show missing observations differently from zero. Use labels, shape or line
styles in addition to hue. Provide a readable summary or equivalent data
access. Check a crowded legend and an extreme value at the smallest width.
Do not smooth away a spike that changes a decision.

## Inspect the result

Open the actual screen at task size. Follow the primary path and one likely
stress case. Look for unstable layout, clipped content, obscured focus,
lost context and inaccessible controls. Inspect motion in playback, not a
still screenshot. Check the changed behavior, not every unrelated feature.

For custom widgets consult the [WAI patterns][patterns] for interaction
guidance. A matching appearance does not establish keyboard behavior.

[patterns]: https://www.w3.org/WAI/ARIA/apg/patterns/

## Changelog

- 2026-12-12: Add task, state, responsive and data design guidance.
