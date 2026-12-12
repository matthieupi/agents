# Skill Taxonomy

The project skills are grouped by **purpose**. The `anthropic/` group
contains locally maintained bundles adapted from Anthropic's examples;
it is a source grouping rather than a runtime dependency.

## OpenCode V2

OpenCode discovers nested `SKILL.md` bundles through the shared skills directory
already exposed by the workstation harness. The immediate skill-directory name
is its ID, irrespective of grouping: `anthropic/brand-guidelines/SKILL.md` loads
as `brand-guidelines`. Mention `@brand-guidelines` or ask for Neuralys branding;
the agent loads it with the native `skill` tool using
`{"id":"brand-guidelines"}`.

For standalone installations, copy a complete bundle into
`.opencode/skills/<id>/` (project) or `~/.config/opencode/skills/<id>/`
(global). Do not copy only `SKILL.md`: supporting scripts, references, assets,
and licenses belong to the bundle. A `.skill` archive is transport, not an
OpenCode installer.

See [the local bundle guide](anthropic/README.md) for scope and dependencies.

## Pi skill layout constraint

Pi discovers skills recursively, but a skill must still live in its own
folder with a `SKILL.md` file.

Valid:

```text
skills/dev/tdd/SKILL.md
skills/dev/build-feature/SKILL.md
```

Not valid as a skill:

```text
skills/dev/tdd.md
```

## Important behavior

Grouping by folder is purely for organization.

- `dev/tdd/SKILL.md` still loads as `/skill:tdd`
- `git/git-smart/SKILL.md` still loads as `/skill:git-smart`
- the folder path does **not** become part of the skill command name

## Groups

### Git

- `git-status`
- `git-smart`

### Development

- `bugfix`
- `build-feature`
- `n3tx-init`: read-only N3TX session orientation;
  `/n3tx-init [feature/system context and/or N3TX path]` invokes the skill
  through a thin command.
- `tdd`

### Architecture

- [actor-model](architecture/actor-model/SKILL.md): foundational Actor Model
  principles and their N3TX implementation mapping.
- `deep-audit`
- [deslop](architecture/deslop/SKILL.md): simplify tangled code and remove
  redundant safeguards without weakening required behavior.
- `distill`
- `improve-codebase-architecture`
- `interface-design`
- [module-creator](architecture/module-creator/SKILL.md): create Collagen
  modules or extract existing subsystems while preserving behavior.
- `refactor-plan`
- [sdd-skill](architecture/sdd-skill/SKILL.md): schema-first models and derived
  API, UI, and tool contracts without duplicated definitions.

### Design

- [frontend-design](design/frontend-design/SKILL.md): product-specific art
  direction, visual craft and interaction design.
- [webapp-loop](design/webapp-loop/SKILL.md): bounded visual improvement
  with matched screenshots, weighted design criteria and regression gates.

### Planning

- `grill-me`
- `prd-to-issue`

### Research

- `ideation-skill`

### Performance

- `perf-analysis-skill`

## Filesystem layout

```text
skills/
├── anthropic/
├── architecture/
├── design/
├── dev/
├── git/
├── performance/
├── planning/
└── research/
```

Skill discovery remains recursive, so this grouped layout preserves the same
underlying skill behavior while making the repository easier to navigate.

## Changelog

- 2026-12-12: Index module-creator under architecture.
- 2026-12-12: Remove retired skills and use an active development example.
- 2026-12-12: Rename `de-slop` to `deslop` without an alias. Update external
  invocations to use `deslop`. Index the frontend design guides.
- 2026-12-12: Update the visual improvement loop entry.
