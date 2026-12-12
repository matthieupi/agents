# Color and surfaces

## Color and contrast

Map actual foreground/background pairs to roles: canvas, content, secondary,
action, selection and status. Count unrelated uses of the strongest accent.
Inspect large areas as well as swatches: equal saturation over a much larger
area can overpower the intended lead. Check grayscale as a secondary probe for
lost priority, not a color-vision simulation or accessibility test.

- **2:** competing accents drown out the lead or status looks like selection.
- **6:** roles read, but one decorative area rivals the main decision.
- **9:** tonal order and hue reinforce meaning across themes and states.

Try reducing the area of a routine fill before changing the brand color.
Compare rendered contrast separately under [quality gates](quality-gates.md).
Never reward fading essential text. Multiseries charts need distinctions that
a restrained marketing palette may not provide.

## Depth and surfaces

Trace canvas → section → control → overlay. For each boundary note the cues
used: gap, fill, stroke, shadow, blur or occlusion. Count boxes nested around
one unit and identify what each boundary separates. Open the overlay; check
clipped shadows, merging planes and whether the background still competes.

- **2:** every layer appears raised or the active plane merges into the page.
- **6:** structure reads but redundant contours fragment one continuous task.
- **9:** each boundary explains ownership or elevation without excess noise.

Temporarily remove one repeated contour. If ownership survives, prefer the
quieter version. If rows merge, restore separation. Flat interfaces need no
shadow budget; a clear tonal step can carry the entire relationship.

[USWDS color guidance][color] separates hue family from lightness grade.
[Figure–ground research][figure] informs separation, not a shadow formula.

[color]: https://designsystem.digital.gov/design-tokens/color/overview/
[figure]: https://pmc.ncbi.nlm.nih.gov/articles/PMC3482144/

## Changelog

- 2026-12-12: Add palette role and surface separation checks.
