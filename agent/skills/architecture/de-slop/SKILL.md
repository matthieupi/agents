---
name: de-slop
description: >-
  Adversarial anti-bloat skill. Use after multi-turn agentic coding loops or
  iterative bug fixes to break context poisoning, delete patch-on-patch cruft,
  and rewrite bloated code from behavioral specs.
---

# Adversarial De-Slop Protocol

**Core Premise:** Iterative AI edits suffer from *context poisoning*: bloated
code makes unnecessary abstractions look intentional. Treat the current
implementation as **untrusted legacy code**. Replace it instead of polishing it.

Work only within the authorized rewrite scope. Preserve required behavior,
security, and data integrity. If a structural rule conflicts with the contract,
stop and report the blocker; do not weaken the contract to pass the gate.

## Phase 1: Quarantine the Implementation (Context Isolation)

Before rewriting, separate the behavioral specification from the implementation:

1. **Inspect the diff and history.** Run `git diff main...HEAD` for the branch
   scope and `git log --name-only --format= main..HEAD` for touch counts. If the
   branch uses another base, substitute it or check recent commits. Flag files
   touched in **3+ commits** and inspect uncommitted changes for iteration the
   history misses. Record the pre-rewrite baseline for the files in scope.
2. **Extract the behavioral contract.** List only observable inputs, outputs,
   side effects, and real edge cases from user requirements and existing tests.
   Ignore private helper names, intermediate models, and incidental diagnostics.
3. **Lock the contract with black-box tests.** Cover the public entry point and
   real edge cases with 1–3 high-level tests. Run them against the baseline.
   Delete tests that only pin private implementation details by mocking or
   importing internal helpers. Move any unique behavioral coverage to public
   entry-point tests before deleting the originals.

## Phase 2: The Blank-Slate Rewrite (Do Not Patch)

Do **not** incrementally edit the bloated file. Discard the existing body and
write a fresh, single-pass implementation from the behavioral contract.

### Hard Structural Constraints (Zero Exceptions)

- **Rule of Three (Strict Inlining):** Inline any helper function, private
  method, custom hook, or wrapper with fewer than **3 call sites**.
- **No Single-Implementation Interfaces:** Delete any interface, abstract class,
  type alias wrapper, or factory with only one concrete implementation in the
  codebase.
- **Boundary-Only Validation:** Validate untrusted data once where it enters
  (HTTP handler, CLI parser, form submit). Inside, rely on the validated types.
  Delete redundant guards, optional chains, fallbacks, and `try/catch` blocks.
- **Max Nesting Depth = 2:** Flatten nested control flow with guard clauses
  (early returns) or simple lookup tables or maps.
- **Zero Wrapper Tax:** Do not wrap standard primitives (`fetch`, `fs`, `JSON`,
  `Map`, `Set`, `console`) without substantive retry, auth, or serialization.

## Phase 3: Objective Verification Gate

Run these checks and report the results before calling the rewrite done:

1. **Behavior gate.** Run the test suite and typechecker. All black-box tests
   must pass. Report failures and any checks you could not run.
2. **Bloat audit.** Compare the same source scope against the pre-rewrite
   baseline with `git diff --shortstat`. If the baseline is dirty or the rewrite
   adds untracked files, use `--no-index` on before/after snapshots. Count
   symbols with `grep` or an AST check using the same method before and after.
   Report before/after line and symbol counts and the line reduction percentage.
   - **Line reduction:** Net source lines must drop. Aim for **30–60%** in
     heavily iterated files. Do not count deleted tests toward the reduction.
   - **Symbol reduction:** The total count of functions, classes, and interfaces
     must decrease.
3. **"Why does this exist?" check.** For each remaining helper or abstraction,
   state in one sentence which **3+ call sites** share it. If you can't, inline
   it before finishing.

## Changelog

- 2026-11-28: Add the contract-first de-slop rewrite and verification protocol.
