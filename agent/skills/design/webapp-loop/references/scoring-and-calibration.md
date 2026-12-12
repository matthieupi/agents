# Scoring and calibration

These weights and anchors are local review policy, not validated predictors
of taste or conversion. Report the profile before the summary number.

| Dimension | Weight | Guide |
| --- | ---: | --- |
| Visual hierarchy | 12 | [Attention][layout] |
| Composition | 12 | [Balance][layout] |
| Spacing and rhythm | 10 | [Groups][space] |
| Typography | 10 | [Type](typography.md) |
| Color and contrast | 10 | [Palette][color] |
| Alignment and geometry | 8 | [Rails][space] |
| Information density | 8 | [Density][layout] |
| Visual consistency | 7 | [Peers][craft] |
| Depth and surfaces | 6 | [Planes][color] |
| Iconography and imagery | 5 | [Assets][craft] |
| Distinctiveness | 7 | [Identity][craft] |
| Interaction aesthetics | 5 | [States](interaction-design.md) |

[layout]: composition-and-hierarchy.md
[space]: spacing-and-geometry.md
[color]: color-and-surfaces.md
[craft]: visual-craft.md

## Freeze before editing

Use the defaults unless the brief changes priorities. For example, for a
trading grid transfer 4 points from imagery to density; for an art catalog
reverse that transfer. Record any change and why, keep positive weights
totaling 100, and freeze weights, benchmark, scope and anchors for the run.
Never move weight to a dimension because it improved.

## Assign a profile

Read the linked guide for each applicable dimension. Rate once across the
agreed states. Cite the decisive image/region or replay and the weakest
material exception. Use whole numbers:

- **0:** the intended relationship is absent or inverted throughout.
- **2, 6, 9:** use the specific examples in each guide as anchors.
- **10:** meets the named high bar even in the agreed stress states; explain
  what makes it exemplary. Absence of bugs is not evidence of excellence.
- Interpolate by visible impact and recurrence. Explain borderline calls.
  Do not deduct twice for one cause without two distinct visible effects.

Mark **N/A** only for truly absent roles, with reason. Mark missing or partial
evidence **unknown** and describe what is missing. Never assign either a zero.
Keep the applicable set fixed. Removing an awkward feature is not an exclusion.

## Summarize

For complete applicable coverage, calculate
`10 × sum(weight × rating) / sum(applicable weights)`, rounded once to the
nearest whole point out of 100. Show the denominator. Example: only imagery
is N/A; 95 weight remains. All 7s yield 70. Raising hierarchy from 7 to 9
gives `10 × (665 + 24) / 95 = 72.53…`, reported as 73.

If any applicable rating is unknown, report observed/applicable weight and
the profile only. Compare like-for-like evidence, not totals with different
coverage. A numeric increase alone never warrants acceptance.

## Changelog

- 2026-12-12: Establish weighted visual profiles and coverage rules.
