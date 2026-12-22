---
name: frontend-design
description: >-
  Design and implement web interfaces, from focused component styling to
  product layouts and expressive landing pages. Use for visual direction,
  typography, composition, responsive behavior and interaction design.
  For a bounded before/after optimization loop, use webapp-loop.
license: See LICENSE.txt
---

# Frontend design

> [!IMPORTANT]
> Design for the person using the product. Make the most important relationship
> on the screen easy to see. Let the product supply the character; no particular
> palette, font, shape or layout is automatically distinctive or off limits.

## Match the effort to the request

- **Prescribed edit:** inspect nearby examples, make the requested change
  within the existing system and check the affected state. Skip proposals,
  alternative directions and unrelated cleanup.
- **Existing surface:** identify what already works. Preserve the established
  identity, interactions and component conventions unless asked to change them.
- **Open brief or authorized redesign:** explore genuinely different structures
  before selecting one. A request for advice or concepts alone is not approval
  to implement. Follow the project's approval process.

## Work from content to implementation

1. **Frame the job.** Inspect the brief, supplied references, actual content,
   neighboring screens, components, tokens and assets. Infer what is clear;
   ask only about decisions that materially change the result. For branding,
   follow the supplied identity and applicable `brand-guidelines`.
2. **Choose a direction.** Use [art direction](references/art-direction.md)
   for product archetypes and contrasting compositions. Name the lead, what
   supports it and what must remain visible. For substantial work, state the
   chosen layout and its trade-off in a sentence or a small wireframe.
3. **Set the visual language.** Use [visual craft](references/visual-craft.md)
   for typography, space, color, surfaces and imagery. Establish the relevant
   roles on one representative section before repeating them. Prefer existing
   tokens. Avoid creating a parallel theme for a local change.
4. **Build the task.** Use [interface design](references/interface-design.md)
   for flows, components, data, motion and reflow. Use meaningful content and
   labels that describe outcomes. Reuse project primitives and preserve
   validation, semantics and behavior. Scope styles to their actual owner.
5. **Inspect the rendered result.** Use `webapp-testing` for browser checks
   when implementing. Open the screenshots, compare intended and visible
   hierarchy, exercise changed states and check constrained widths where
   relevant. Correct visible issues within scope. If rendering is unavailable,
   say what remains unverified. Do not infer visual success from a build.

Read only the guides needed for the decision. In a `webapp-loop` round, use
its frozen brief, evidence and acceptance criteria. Do not start a second loop.

## Changelog

- 2026-12-12: Rewrite the adapted frontend skill around product decisions,
  three focused guides and rendered verification. Retain the bundled license.
