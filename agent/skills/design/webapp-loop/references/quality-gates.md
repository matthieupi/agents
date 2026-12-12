# Quality gates

Set the required checks from the brief and affected behavior before editing.
Record baseline and candidate evidence separately for each gate. A pass is
limited to tested conditions. Aesthetic scores cannot offset a failed gate.

- **Functionality:** replay the main task, relevant controls and recovery with
  safe fixtures. Verify outcomes, not clicks. Check for missing assets, lost
  input, broken dismissal and relevant runtime errors.
- **Accessibility:** check keyboard reach, visible unobscured focus, escape,
  names and states for affected controls. Inspect non-color cues, text resize,
  and contrast of changed pairs. Recheck reduced motion for motion changes.
- **Responsiveness:** compare specified widths and affected breakpoints with
  representative long content. Inspect clipping, overlays, accidental page
  overflow and access to actions without hover. Intentional table scrolling
  must not strand the surrounding controls.
- **Brand and brief:** compare protected assets, tone, density, content,
  component conventions and prescribed visual relationships with the brief.
  Elevate does not waive explicit constraints.

Use **pass**, **fail** or **unknown** per gate. Record each issue, including
pre-existing ones. Exclude irrelevant probes explicitly. Missing required
evidence is unknown, not pass. Stop for a blocked task, keyboard trap, lost
essential content or unsafe operation. Do not expand scope to repair unrelated
failures. Report unresolved blockers instead of declaring success.

## Measurement reminders

Consult [WCAG 2.2][wcag] for applicability and exceptions before asserting a
violation. Distinguish project preferences from normative findings.

- SC 1.4.3: 4.5:1 for normal text, 3:1 for qualifying large text. SC 1.4.11:
  3:1 for required non-text cues against adjacent colors, not every border.
  Use a contrast tool with composited colors, not an eyeballed screenshot.
- SC 1.4.4 and 1.4.10: where applicable check 200% text resize and reflow
  at 320 CSS px for vertical scrolling. Essential two-dimensional layouts
  have exceptions. A 390 px capture does not establish reflow compliance.
- SC 2.5.8: measure pointer targets, not icon art. Check 24 × 24 CSS px or
  an applicable exception such as sufficient spacing.
- SC 2.4.11: at AA the focused component must not be entirely obscured by
  author content. Prefer full visibility as a design goal.

This is scoped regression evidence, not certification or an assistive
technology test. Report verified violations separately with criterion IDs.

[wcag]: https://www.w3.org/TR/WCAG22/

## Changelog

- 2026-12-12: Separate functional and accessibility checks from visual scores.
