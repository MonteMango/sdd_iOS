---
status: current
mode: current
updated_at: "2026-12-28"
reflects_commit: "705214e"   # upstream v2.5.6 merged into the fork
# machine-readable keys — filled by survey from the explorer's findings; "" = unknown, NEVER guessed.
# implement's command-detection cascade reads test_cmd/lint_cmd right after the settings override.
language: "markdown skill definitions + python/bash scripts"
build_cmd: ""                                         # pure markdown — nothing to compile
test_cmd: "python3 scripts/validate_plugin.py"
lint_cmd: "python3 scripts/validate_plugin.py"         # the only static gate
migration_tool: ""                                    # no datastore, no migrations
frontend: ""                                          # none — the dashboard was removed in upstream v2.0.0
---

# Architecture map — sdd (spec-driven-development plugin)

> The **current** architecture (what exists today), produced by `survey` and read by
> specify / design / data-model / implement. Refresh with `survey` when the repo drifts past
> `reflects_commit`. This is generated; a hand-maintained `docs/architecture.md`, if present, is
> authoritative and reconciled below — not replaced.

This repo is **not a conventional application** — it is the SDD toolkit itself: a **markdown-driven
pipeline** (23 skills + 10 upstream subagents + this fork's 5 iOS consultants). "Modules" here are pipeline stages (markdown protocols), not code packages.

## Stack

- **Language / runtime:** markdown (`skills/*/SKILL.md` + `templates/` + `references/`); Python 3 + bash for tooling only.
- **Frameworks / libs:** none.
- **Build / test / lint:** `python3 scripts/validate_plugin.py` is the single gate; `scripts/sync_shared_blocks.py` stamps the shared language preamble into every `SKILL.md`; `evals/run.sh` runs behavioural scenarios.

## C4 — system as it is

```mermaid
C4Container
    title Current containers — sdd
    Person(dev, "Architect / Engineer", "Runs the SDD pipeline in Claude Code")
    Container(skills, "Skills pipeline", "23 markdown protocols", "Gated stages: survey→specify→design→…→ship; each reads the prior artifact")
    Container(agents, "Subagents", "13 markdown agents", "explorer / critic / reviewer / implementer / … dispatched clean-isolated")
    ContainerDb(artifacts, "docs/ artifacts", "Filesystem (md + json + yaml)", "architecture-map, per-feature spec/sad/adr/tasks, roadmap — the only state")
    Rel(dev, skills, "Invokes /sdd:<skill>")
    Rel(skills, artifacts, "Reads prior stage, writes its output")
    Rel(skills, agents, "Dispatches for scan / critique / TDD")
```

## Module inventory

| Module | Path | Layers | Wired at | Responsibility |
|---|---|---|---|---|
| Skills pipeline | `skills/` | SKILL.md / templates/ / references/ (flat) | `.claude-plugin/plugin.json` | 23 pipeline skills (one folder each) |
| Shared protocols | `skills/_shared/` | markdown includes | referenced from each `SKILL.md` | cross-cutting rules (handoff, write-and-commit, settings-file, consultant-trigger/-fold, socratic-loop, size-matrix, self-check, mermaid-check, pipeline-log, …) |
| Subagents | `agents/` | markdown dispatch contracts | `subagent_type: "sdd:<name>"` | 10 clean-context agents (explorer, critic, reviewer, implementer, pen-keeper, …) + 5 disposable iOS consultants (3 AvdLee, 2 Apple) |
| Plugin manifests | `.claude-plugin/` `.codex-plugin/` `.cursor-plugin/` | plugin.json + marketplace.json | host loaders | Multi-host registration (Claude / Codex / Cursor) |
| Scripts | `scripts/` | `validate_plugin.py` / `sync_shared_blocks.py` | manual / CI | Contract linting; shared-block stamping |
| Evals | `evals/` | `run.sh` + `scenarios/` | manual | Pipeline scenario harness |

## Conventions (cited — the rules a new feature must match)

- **Module wiring / registration:** plugin declared once in `.claude-plugin/plugin.json`. Multi-host manifests mirror each other (`.codex-plugin/`, `.cursor-plugin/`); `install.sh` serves Codex / Cursor / Copilot.
- **Skill structure:** YAML frontmatter (name/model/effort/agents/description) + numbered markdown protocol + `templates/` + `references/` — e.g. `skills/survey/SKILL.md`.
- **Stage gating:** each skill reads the prior artifact from `docs/features/<slug>/` and hard-refuses if missing (e.g. `design` requires `spec.md`) — the pipeline's core invariant.
- **Handoff:** every stage ends with a 3-part block (What I did / Review / Run next with `/clear` + next command) — `skills/_shared/handoff.md`.
- **IDs / slugs:** kebab-case.
- **Persistence / DB access:** none — all state is files under `docs/`, written section by section and committed one document per commit (`skills/_shared/write-and-commit.md`).
- **Migrations:** N/A — no datastore; `migration_tool` frontmatter stays `""`.
- **Tests:** `scripts/validate_plugin.py` (static contracts) + `evals/scenarios/` (behavioural, manual).
- **Inter-module communication:** file-based handoff between skills.

## Datastores

| Store | Engine | Accessed via | Notes |
|---|---|---|---|
| `docs/` artifact tree | Filesystem (md / json / yaml) | Skills read + write | The only persistence. Per-feature: `docs/features/<slug>/{spec,sad,data-model,tasks.json,.size,.route,adr/,contracts/,pipeline-log.md}`; repo-wide: `architecture-map.md`, `roadmap.md`, `CONTEXT.md` |
| Git metadata | `.git/` | read-only for `reflects_commit` staleness | — |

## Frontend / UI foundation

<!-- N/A: the repo has no UI -->

## Where things live / closest precedents

- A new **pipeline stage** → a new `skills/<name>/` folder (SKILL.md + templates/ + references/), registered implicitly by the plugin; modelled on `skills/survey/SKILL.md` (repo-wide utility) or `skills/specify/SKILL.md` (per-feature, gated).
- A new **subagent** → `agents/<name>.md` with a dispatch contract, dispatched as `subagent_type: "sdd:<name>"`; modelled on `agents/explorer.md`.

## Constraints & known tech-debt

- **No linter/formatter** — `scripts/validate_plugin.py` is the only static gate; style is manual.
- **No datastore / migrations** — anything implying a DB is out of this repo's shape; `data-model`/`migration_tool` stay empty here.
- **Version pin:** the version is repeated across all four manifests; keep them in lockstep (`scripts/validate_plugin.py` checks).

## Reconciliation with the authored architecture doc

No authored `docs/architecture.md` / `ARCHITECTURE.md` / root `CLAUDE.md` exists; this map is the current reference. (`README.md` and `CONTRIBUTING.md` describe the product/pipeline narratively but are not an architecture doc — not overwritten.)
