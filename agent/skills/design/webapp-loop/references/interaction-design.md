# Interaction aesthetics

Choose the transition that matters most to the task, not the most animated
widget. Compare resting, active and settled states with the same input path.

1. Name the object that should remain visually anchored. Measure its position
   and that of a stable neighbor before and after. Note unexplained shifts,
   such as a button widening when its label becomes a spinner.
2. Inspect focus, selection and feedback in context. Does the result still
   appear connected to the trigger? Can selection and focus coexist visibly?
3. For timing claims inspect playback, a trace or sampled frames. Look for
   delayed response, interrupted reversals and successive effects fighting
   for attention. CSS duration is not measured response time.
4. If motion changes, replay with reduced motion. Retain the outcome cue
   without unnecessary travel. Check a quick reversal when safe.

- **2:** feedback jumps away from its source or motion hides the outcome.
- **6:** the outcome reads, but a layout jump or trailing effect distracts.
- **9:** the transition explains cause and effect while preserving orientation.

Reserve label space or change a local state cue before adding motion.
An instant update can score as highly as an animation. A static capture alone
cannot establish transition quality. Decorative animation is not evidence of
responsive feedback.

[W3C guidance on interaction animation][motion] explains the accessibility
motivation. SC 2.3.3 is AAA; the aesthetic anchors are local judgments.

[motion]:
  https://www.w3.org/WAI/WCAG22/Understanding/animation-from-interactions.html

## Changelog

- 2026-12-12: Add state continuity and motion evidence checks.
