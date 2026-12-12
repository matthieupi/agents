# Measurement protocol

## Freeze a small capture set

Use `webapp-testing` with an authorized target and synthetic data. Default to
the task viewport and a contrasting narrow or wide one for responsive work
(e.g. 1440 × 900 and 390 × 844 CSS px). Honor explicit scope. Capture the base
view and use up to five purposeful interactions per replay by default. Include
the most revealing stress case, such as a long title or selected row. Expand
only for required checks or a serious finding. Avoid irreversible actions.

Record route, served build identifier or verified source marker, browser,
viewport, device scale, zoom, theme, locale, motion preference, data fixture,
scroll, focus, pointer and action sequence. Reuse these for every contender.
Keep evidence private and out of commits. Example capture key:

```text
queue / 390x844 / light / long-names / selected-3 / viewport.png
```

Wait for the intended data, fonts and visible assets. Confirm the expected
revision is actually served. Capture a viewport for hierarchy and matching
crops for details. Full-page captures alone hide fold and sticky behavior.
Stabilize clocks and rotating content with existing fixtures where possible.
Do not mask a changed region. Capture motion separately at normal speed.
If state or build cannot be matched, recapture or mark incomparable.

## Measure the suspected cause

Open the screenshots first. Choose a probe that could disprove the diagnosis.
Use current DOM selectors, not guessed class names. Example for a Playwright
Python `page` and a `selector` for visible peer labels:

```python
peers = page.locator(selector).evaluate_all("""nodes => nodes.map(el => {
  const r = el.getBoundingClientRect();
  const s = getComputedStyle(el);
  return {
    x: r.x, y: r.y, right: r.right, bottom: r.bottom,
    size: s.fontSize, weight: s.fontWeight, leading: s.lineHeight,
    color: s.color, fill: s.backgroundColor
  };
})""")
```

For vertically adjacent boxes in visual order, gap = next.y − prior.bottom.
Use CSS px, not raw device pixels. Rectangles include transforms and borders,
not shadows or ink. Check actual siblings, scroll containers and writing mode.
Transparent fills need underlying layers; these values alone do not give
contrast. Recheck unstable measurements before attributing small differences.

Record **state → region → observation → measurement → interpretation**.
For example: `narrow / totals / jagged ends / right edges 353, 341, 353 px /
middle amount looks subordinate`. Verify the cause in source before editing.
Never infer attention, task time or user preference from geometry alone.

## Changelog

- 2026-12-12: Specify repeatable screenshots and targeted DOM probes.
