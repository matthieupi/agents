# Complexity patterns

Use the section that matches the actual friction. These are investigation
prompts, not instructions to delete every occurrence.

## Defensive clutter

- **Repeated validation:** trace a suspect value from every entry point.
  If a parser guarantees a required field and the owned value cannot change,
  use it directly. Check old records, queues, plugins and internal callers
  before relying on a guarantee that only the HTTP path enforces.
- **Fallback chains:** list the meaning of missing, null, empty, zero and
  false. If absence is valid, handle it where its meaning is known. If not,
  find the actual guarantee. Do not turn an error into an empty success.
- **Exception scaffolding:** remove a catch that only rethrows unchanged when
  semantics match. Keep error translation, cleanup, cancellation, rollback,
  redaction and useful diagnostics. Do not swallow an error to flatten flow.
- **Repeated checks across time:** validation of shape is not authorization.
  A permission, version, resource or reservation can change after an await.
  Preserve checks at the operation that enforces the guarantee.

## Tangled decisions

- **Patch stacks:** follow one representative input through every override.
  Write down which rule wins and why. Replace successive repairs with one
  decision at the owner. Check overlapping cases and evaluation order.
- **Boolean soup:** name the positive domain fact. Remove double negatives.
  Use explicit branches when a compact expression hides precedence, short
  circuiting, side effects or different failure reasons.
- **Flag combinations:** list reachable combinations. Derive redundant flags.
  Use one existing status for mutually exclusive modes; keep independent
  concerns independent. Do not add a state machine just to avoid two flags.
- **Nested loops:** separate selection from the operation when it clarifies
  the path. Avoid trading a readable loop for a chain of allocations, lost
  early exits, changed ordering or a quadratic search.

## Too many owners

- **Mirrored state:** identify the source and writers. Derive pure projections
  on demand. Keep independent drafts, historical snapshots, subscriptions and
  measured performance caches when their lifetimes matter.
- **Repeated transformations:** trace one field across transport, model and
  display. Drop round trips that add no semantics. Retain precision, units,
  timezone, redaction and public serialization boundaries.
- **Duplicated policy:** move the decision to its existing authority. Clients
  may display policy but must not replace server enforcement. Preserve actor
  ownership, transaction boundaries and lifecycle ordering.

## Indirection and noise

- **Factories, wrappers and interfaces:** follow an actual call. If the layer
  only renames the next one, consider bypassing it. Check external exports,
  framework discovery, injected behavior and callers outside the repository.
  A single implementation can still define a real public boundary.
- **Speculative options:** identify who sets each option. Check config files,
  environment variables and persisted versions, not just code references.
  Retire unsupported internal switches, not contractual extension points.
- **Fragmentation:** keep related steps together. Extract a named calculation
  if it lets the reader understand the caller without decoding the formula.
  Do not merge lookalike code whose business rules change independently.
- **Naming and comments:** replace generic names like `data2` with the role
  the value plays. Remove obsolete patch stories. Preserve the reason for
  unusual ordering, compatibility constraints and known limits.

## Changelog

- 2026-12-12: Add targeted deletion questions and counterexamples.
