# Project Repository Structure

Standard directory layout for Claude Code projects. Adapt naming and depth to project scope—not every project needs every folder, but placement conventions are fixed.

---

## Root Layout

```
project-root/
├── .claude/
├── inputs/
├── docs/
├── plans/
├── session/
├── src/
├── tests/
├── scripts/
├── config/
└── README.md
```

---

## `.claude/` — Development Governance

```
.claude/
├── settings.json
├── commands/
├── project-structure.md   # This project's directory conventions (this file)
└── references/            # Cross-project standards (gitignored if sensitive)
    └── ...
```

`CLAUDE.md` lives at project root per convention. Two scopes of governance live here: project-specific files (at the `.claude/` root) and portable, project-agnostic standards (in `references/`).

---

## `inputs/` — Source Materials

User-supplied materials that predate the project: project briefs, domain knowledge, reference documents, and source data. Everything else in the repo flows from this folder. Once populated, it rarely changes.

---

## `docs/` — Project-Level Documentation

High-level, stable documents that define the project. Written during the planning phase before implementation begins.

```
docs/
├── overview.md
├── architecture.md
├── data-model.md
├── api-contracts.md
└── ...
```

---

## `plans/` — Feature/Component Plans

One file per component per phase. Design and implementation are separate concerns: design defines the technical approach, implementation defines how it gets built in code. Kept together so cross-component dependencies and contracts are immediately visible when working on any single plan.

```
plans/
├── design/
│   ├── 01-data-extraction.md
│   ├── 02-transformation-pipeline.md
│   └── ...
└── implementation/
    ├── 01-data-extraction.md
    ├── 02-transformation-pipeline.md
    └── ...
```

---

## `session/` — Active Session Tracking

Files here change with every working session. They are the project's running memory.

```
session/
├── STATUS.md              # What's done, in progress, and next
├── REPO_MAP.md            # File/folder index with brief descriptions; updated as repo grows
└── learnings/
    ├── dev-rules.md       # Discovered development behaviors, patterns, gotchas
    ├── domain-rules.md    # Discovered domain context, business logic, edge cases
    └── plan-changes.md    # Deviations from original plans with rationale
```

---

## `src/` — Implementation

Phase-numbered folders matching `plans/`. Each is a self-contained component.

```
src/
├── 01-data-extraction/
├── 02-transformation-pipeline/
├── 03-api-layer/
├── 04-frontend/
└── shared/                # Cross-component utilities, types, constants
```

Internal structure within each phase folder is unconstrained—let the component's domain dictate it.

`shared/` holds anything referenced by 2+ components. Move code here only when duplication is real.

---

## `tests/`

Mirror `src/` structure or colocate tests within component folders—pick one convention and hold it.

```
tests/
├── 01-data-extraction/
├── 02-transformation-pipeline/
├── ...
└── integration/           # Cross-component tests
```

---

## `scripts/` — Automation & Tooling

Shell scripts and CLI utilities that support development but aren't application code: setup, build, deploy, seed, migration scripts, etc.

---

## `config/` — Environment & Service Configuration

Environment files, Docker configs, CI/CD definitions, and similar. Keep secrets out of the repo.

---

## Conventions

1. **Phase numbering is sequential, not hierarchical.** It reflects planning order, not execution order. Dependency info lives in the plan files.
2. **One component ↔ one design plan ↔ one implementation plan ↔ one src folder.** If a component splits during implementation, split the plans too and assign a sub-number (e.g., `02a-`, `02b-`).
3. **`docs/` is stable, `plans/` evolve, `session/` is volatile.** This gradient reflects how often each layer changes.
4. **REPO_MAP.md is the source of truth** for "where is what." Update it whenever files are added, moved, or removed.
