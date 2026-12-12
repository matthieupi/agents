# Spacing and geometry

## Spacing and rhythm

Sample at least three repeated groups if available. Measure edge-to-edge gaps
on the reading axis, not just declared margins. List the range within groups,
between groups and any exceptions. Compare padding at equivalent boundaries.

Example: labels sit 12 px above their own fields but 8 px below the previous
field. Proximity suggests the wrong owner. Try the existing tight gap inside
each pair and the section gap between pairs. Check wrapped errors too.

- **2:** repeated proximity reversals make ownership ambiguous.
- **6:** groups read correctly except at a wrap or section boundary.
- **9:** cadence reinforces ownership through varied content and state changes.

Do not snap everything to a grid. A divider, common background or deliberate
pause can outweigh proximity. Check the effect with and without that cue.

## Alignment and geometry

Identify the intended rail: text start, numeric end, baseline, icon center or
surface edge. Compare peer coordinates relative to their own containers.
Report the signed offsets from the intended rail and largest deviation in CSS
px. Use the repeated edge as a hypothesis if there is no design specification.

- **2:** staggered columns make adjacent values look unrelated.
- **6:** boxes align but a glyph or inset makes one row visibly drift.
- **9:** optical edges, baselines and corner relationships hold across variants.

Check visible ink as well as boxes. A triangle centered in a square can look
off-center; a DOM rectangle is not its visual centroid. Fix shared wrappers
before adding local offsets. Respect writing direction and hanging punctuation.

[USWDS spacing units][units] illustrate a scale with exceptions, not a
mandatory grid. [Grouping research][groups] informs the proximity test.

[units]: https://designsystem.digital.gov/design-tokens/spacing-units/
[groups]: https://pmc.ncbi.nlm.nih.gov/articles/PMC3482144/

## Changelog

- 2026-12-12: Add peer-gap, grouping and optical rail checks.
