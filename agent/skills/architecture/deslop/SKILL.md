---
name: deslop
description: >-
  Simplify tangled or overengineered code, especially after repeated AI edits
  or bug fixes. Use to deslop a diff or module, remove redundant guards,
  defensive fallbacks and abstractions, and improve human readability without
  losing behavior. Review only when the user asks for analysis.
---

# Deslop

> [!TIP]
> Make the normal path easy to read and the exceptional paths easy to justify.
> Question the need for the code before polishing how it is written. A shorter
> diff is useful; a shorter explanation of how the system works is better.

## 1. Recover the contract

Start with the requested diff, file or behavior. Inspect current edits and
nearby history where useful. Preserve unrelated work. Trace a real caller to
its result and a realistic failure through the same path. Check the public
entry points, tests, schemas, effects and consumers, including alternate
writers and persisted data where relevant.

Describe the required outcome without naming private helpers. Separate what
must happen from how the last patch made it happen. If a bug is suspected,
distinguish a behavior change from cleanup; do not silently fix it.

## 2. Find where complexity starts

Draw the direct path in a few words. Compare it with the actual control flow.
Look for the first place the code creates a problem the rest has to solve:
a nullable value introduced then repaired, a copied state kept in sync, or
the same rule implemented by three layers. Start there, not at the last guard.

Use [complexity patterns](references/complexity-patterns.md) to challenge
specific mechanisms and [worked examples](references/simplification-examples.md)
for tricky trade-offs. Load neighboring skills only for unresolved questions:

- `minimum-viable-design`: what is actually needed now?
- `reuse-before-build`: does a native or project primitive really match?
- `simplify-with-invariants`: which guarantees constrain removal or migration?

## 3. Subtract in order

1. Eliminate unnecessary work or intermediate representations.
2. Delete proven dead paths and speculative machinery within scope.
3. Reuse the authoritative owner of a rule instead of mirroring it.
4. Collapse pass-through layers and redundant state. Keep useful names for
   domain rules, ownership boundaries and non-obvious calculations.
5. Flatten the remaining flow. Put short exceptional exits before the normal
   path when that helps. Prefer a few direct statements to a clever expression.
6. Name values by their job. Remove stale narration; retain reasons, constraints
   and required documentation.

For **each guard or fallback** ask: what value triggers it, who can produce
that value, what enforces the guarantee, and can it change before use?
Remove it only with evidence that the case is impossible or already handled
equivalently. A type annotation or one happy-path test alone is not proof.
Keep meaningful checks near the point where their assumptions are valid.

Prefer a focused edit. Rewrite an isolated unit from the contract only when
that is clearer and safer than untangling it in place. Migrate affected
consumers within scope. Never force a rewrite, delete a test for convenience,
or inline by call count. For review-only requests, stop at ranked findings.

## 4. Verify and stop

Compare the same public behavior before and after. Run focused existing checks
and relevant type or build checks. Exercise the boundary case that justified
a removed branch, including failure effects where applicable. Preserve unique
test coverage. Add a focused check for a meaningful uncovered risk, not a
standing suite for a cosmetic cleanup. Report missing evidence honestly.

Read the result as a new maintainer. Can you follow the common path in order,
find the owner of each decision and see what happens on failure? If the new
version hides a rule or makes the reader simulate more state, revise it.
Stop when further removal costs clarity or a required guarantee.

Report the most important subtraction, what remains and why, and what was
verified. Use concrete comparisons when useful, such as two writers becoming
one, or three conversions disappearing. No line, symbol or nesting quotas.
If nothing can safely disappear, say so.

## Changelog

- 2026-12-12: Rename to deslop and replace rewrite quotas with targeted,
  evidence-based simplification and readability checks.
- 2026-11-28: Add the contract-first de-slop rewrite and verification protocol.
