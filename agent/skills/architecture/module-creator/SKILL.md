---
name: module-creator
description: >-
  Build a new Collagen module for a task or extract an existing subsystem into
  collagen/modules/. Use for module creation and subsystem moves that simplify
  code without changing required behavior, not for unrelated cleanup.
---

# Module Creator

Take a task or named subsystem and put its cohesive implementation under
`collagen/modules/<name>/`. Identify its caller, intended behavior, and owning
boundary. Ask for the task or subsystem if neither was supplied. A new module
should start small; moving a subsystem should remove complexity, not just
relocate it. Keep genuinely shared code with its current owner.

## Load the supporting skills

Start with `n3tx-init` and the repository and Collagen `AGENTS.md` guidance. Use
the consumed N3TX checkout and its relevant docs before planning Collagen work.
Load each skill below by exact ID with the native `skill` tool unless already in
context. Apply each to the work it governs; loading a skill does not authorize
an audit, rewrite, dependency install, data migration, or deployment. Report an
unavailable skill and stop if its guidance is needed to proceed safely.

- `simplification-flow`: Load **ALL child skills it references** in the order
  it specifies. Loading the coordinator alone is not sufficient. Use its
  stage list as the sole source of child IDs and follow its handoffs.
- `deslop`: Simplify tangled code while preserving the public contract.
- `ponytail`: Make the smallest complete change, including affected consumers.
- `show-model`: Diagram ownership and changed flows when boundaries matter.
- `actor-model`: Keep state and behavior at their owner. Use native
  Actor/ActorModel and Matrix/TX where applicable.
- `sdd-skill`: Keep model declarations authoritative for fields, validation,
  permissions, and derived API/UI/tool schemas.
- `webapp-testing`: Verify frontend behavior and asset paths in a real browser.
  Use the existing N3TX UI, not a separate React app or build pipeline.
- `distill`: For moves, challenge ownership and proposed removals with a
  read-only agent before settling on the design.
- `deep-audit`: Audit complex or unclear boundaries, security, lifecycle, or
  consumers when warranted. Confirm scope and use the narrowest depth.

## Module layout

This tree shows possible subfolders, not a scaffold. Create only the
subfolders the module needs. Under `tests/`, create only the categories with
actual tests. Do not create empty folders or placeholder files to match the
tree.

```text
collagen/modules/
└── <name>/
    ├── agents/
    ├── actors/
    ├── ttx/
    ├── models/
    ├── static/
    └── tests/
        ├── agents/
        ├── actors/
        ├── ttx/
        ├── models/
        └── static/
```

`static/` holds module-specific components instead of `collagen/static/`;
`tests/static/` owns their frontend and Playwright tests. Keep shared shell
and UI primitives in their existing locations. `ttx/` is for module-owned TTX
behavior, not a new history model or store.

## Seven-stage process

### 1. Move

Read nearby implementation, tests, and relevant `.project/` artifacts. For a
move, inspect the diff and history, trace all consumers, and freeze the
in-scope source snapshot, including uncommitted changes. Record the public
behavior and guarantees to preserve: schemas, routes, identity and references,
authorization and caller propagation, persistence, history, and lifecycle.
Present the method signature surface, ownership, integration points, and checks;
obtain required approvals before editing.

Move the code and its tests without refactoring. For a greenfield task, build
the smallest working module instead. Update affected imports, explicit app and
model registration, packaging, asset serving, and test discovery. Reuse native
N3TX contracts and the existing asset-serving path; never expose the entire
module directory to serve components. Keep the move separate from refactoring.

### 2. Test and validate the move

Delegate the moved module's checks to `test-runner`. Use `test-writer` only if
the public contract lacks useful coverage, and `verifier` for live acceptance
such as checking actual asset URLs and frontend interactions in Playwright.
For a move, establish 1–3 passing black-box cases on the relocated code before
refactoring and compare with pre-move results when available. Verify actual
entrypoints, registration, and test discovery with disposable data in the
real checkout. Resolve move regressions or report a blocking verification gap
before refactoring.

### 3. Refactor

Apply `deslop` within the approved scope. Remove duplication and unnecessary
layers at their source. Trace guard conditions to their producers before
removing checks. Preserve required guarantees and unique behavioral coverage.
Prefer focused edits; skip refactoring when nothing worthwhile can disappear.

### 4. Review

Delegate an independent, read-only review to `reviewer`. Ask it to load this
skill (`module-creator`), `n3tx-init`, and all supporting skills above,
including **ALL children referenced by `simplification-flow`**.
Have it use this process as a review
rubric, not re-run the workflow or spawn another reviewer. Supply the move
and refactor diffs, approved scope, contract, and verification evidence. Ask
for concrete findings with evidence, the affected caller or guarantee, and
the smallest viable fix. Ask it to distinguish required fixes from optional
suggestions.

### 5. Evaluate relevant and worthwhile changes

Treat review findings as proposals, not an edit queue. Independently check
each against the approved contract, actual callers, and evidence. Accept
fixes for real regressions, boundary violations, or material simplifications.
Reject or defer speculative guards, redundant validation, optional hardening
without a concrete risk, and abstractions that add more complexity than they
remove. Do not dismiss a demonstrated security or data-integrity problem.
Record accepted and declined findings with a short reason; escalate material
contract or scope changes rather than approving them yourself.

### 6. Apply

> [!IMPORTANT]
> Make only the accepted in-scope changes and keep them separate from the
> original move and refactor. If none are accepted, leave the code as reviewed.
> Do not turn review feedback into a second rewrite or expand scope without
> approval.

### 7. Test and validate the final result

- Use `test-writer` for coverage added or updated to protect a concrete
  changed contract or gap. If existing coverage suffices, say so.
- Have `test-runner` rerun the black-box and affected tests, plus relevant
  type and build checks. Have the validator
  (`verifier`) independently exercise relevant enabled entrypoints against
  disposable data, including denied, invalid, and persistence cases where
  applicable. For UI changes, verify real component loading and affected
  interactions in Playwright. Raw Python/TX calls and schema visibility do not
  prove HTTP authorization. Report unavailable specialists or checks as gaps.
- For refactors, report which decisions, layers, or state owners disappeared
  and how their guarantees were verified. Moving code alone is not a
  simplification. Do not impose line or symbol quotas.
- Report the module path, affected consumers, preserved guarantees, review
  decisions, and checks actually run. Flag failures, remaining risks, and
  verification gaps. Source verification does not activate or deploy a module.

<!-- Changelog
- 2026-12-12: Move the skill into the shared architecture group.
- 2026-12-12: Adopt deslop and its behavior-based verification guidance.
- 2026-12-12: Delegate child loading to the simplification flow and remove
  the standalone artifact dependency.
- 2026-12-05: Add the Collagen module creation and subsystem extraction
  workflow.
- 2026-12-05: Split the move, rewrite, independent review, and validation
  into seven stages.
- 2026-12-05: Use `static/` and `tests/static/` for module frontend files.
- 2026-12-05: Mark the layout as optional; omit unused folders and placeholders.
-->
