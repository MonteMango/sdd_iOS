---
status: Draft
owner: "Vitalii Lytvynov"
reviewers: ["Fork maintainer"]
updated_at: "2026-08-26"
feature_size: "XS"
---

# Spec — review-findings-durable-handoff

> **Glossary:** [CONTEXT](../../../CONTEXT.md) — roles `Pipeline operator`, `Fork maintainer` already
> defined; no new terms needed.
> **Reference module / docs / channels used:** `bug-review-findings-lost-between-sessions.md` (bug
> report); `skills/review/SKILL.md` steps 4/5/6, `skills/implement/SKILL.md` Inputs + Protocol step
> 1, `skills/implement/references/inputs.md`, `skills/_shared/handoff.md`, `skills/tasks/SKILL.md`
> (the 7-field `tasks.json` contract this fix reuses — confirmed against two real `tasks.json`
> files), `skills/implement/references/tdd-loop.md` + `decision-tree.md`, `skills/ship/SKILL.md`,
> `README.md` (all read directly, byte-accurate); `docs/features/swift-consultants-rollout/_review/
> review-2026-07-22.md` + `-2.md` + `git log -- tasks.json` for that feature (repo-native
> corroborating evidence); `docs/features/artifact-language-ru/_review/review-2026-08-06.md` (the
> distinct, already-safe "fixed in-pass, verdict PASS" pattern, used to scope a non-goal); a
> repo-wide grep for `no \`/clear\`` / `stay in context` / `Fix now` across every `*.md` file, not
> only `skills/`.

## 1. Context

`review` step 4's **Fix now** resolution hands an actionable finding back to `implement` as a
spoken instruction inside the current conversation — never as a durable work-item. `implement`
reads exactly one source to decide what remains to be done (`tasks.json`) and never reads
`docs/features/<slug>/_review/` at all, so a finding resolved "Fix now" but never hand-translated
into `tasks.json` by the executing agent structurally does not exist for `implement`.
`handoff.md`'s Loop-back variant compounds this by saying "no `/clear` — you stay in context to
iterate," treating conversational continuity as the mechanism that carries a finding forward —
which fails the instant a session boundary intervenes. This is for the `Pipeline operator`, who
runs `/sdd:review` and then, possibly in a different session days later, `/sdd:implement`,
trusting its report.

This is not hypothetical. It reproduced twice, silently, on a sibling project (`elf`): a
`CHANGES REQUESTED` review's "Fix now" findings were manually turned into ad-hoc tasks by a human
noticing `_review/` by hand; a fresh-session `implement` run then read `tasks.json` as fully done
and reported "nothing to do," recommending a review that had already run. It also left a
non-silent but structurally identical trace inside this repo's own history:
`swift-consultants-rollout/_review/review-2026-07-22.md` resolved 7 findings, counted directly
from its findings tables (the record's own gate-result prose undercounts them as "4 stage-2
findings" when the tables show 5), as `Fix now → follow-up task for implement`, but `tasks.json`
for that feature was never touched
again after its original breakdown (confirmed by `git log`) — the fixes landed as ad-hoc commits,
checked by a second manual review instead of by `implement` reading a task list. It didn't fail
silently only because the same operator stayed in context. The same failure shape — a silent
false "done" state — was already fixed once for a different mechanism in
`bug-workflow-single-item-pipeline-unwrap.md`; this is that class recurring at the review→implement
seam, and it is confirmed present, unfixed, in upstream `genkovich/sdd` v2.1.0 too. Established
code-review/CI ecosystems (pull-request "request changes" gates, submit-blocking unresolved
comment threads, quality-gate PR decorations) all durably track findings at the level of a single
pass/fail gate — none of them individually re-cites *which* follow-up work-item a specific finding
became and then actively cross-checks that citation before the next stage proceeds; that per-finding
write-through-and-cross-check is the actual gap this fix closes.

The committed approach: `review` step 4 writes the follow-up task to `tasks.json` +
`tasks/tracker.md` *before* printing its handoff, reusing the field set `tasks` already documents
(`id, title, layer, deps, acs, dod, files_hint` — no schema change); the review record's own
findings table cites the created task with a fixed, literal marker (`Fix now → T<id>`) instead of
free prose, giving `implement`'s new precondition (step 1a) an exact string to check instead of a
title/dod similarity heuristic; and `implement` reads the single most recent `_review/` record and
warns — never silently proceeds either way — if any cited task is missing, scoped so a feature's
first-ever `implement` run and any feature whose citations are all already done are unaffected. The
"conversational continuity is what makes this handoff reliable" claim is corrected everywhere it
currently appears, not only where the bug report named it — a full-repo check found 6 sites across
3 files: `skills/_shared/handoff.md` (its Loop-back variant, its canonical sequence table, and its
own Discipline bullet), `skills/review/SKILL.md` step 6, and two mentions in `README.md`.

Traceability — refinements adopted during this spec's drafting (an adversarial failure-mode pass
surfaced each of these against the approach above) and residual risks accepted rather than folded
into an AC:
- **Refinement:** task-id continuation is defined as "the highest existing numeric suffix across
  all `T<n>` ids, plus one" — not a lexicographic string comparison, which would collide once a
  feature reaches ten tasks (`T9` reads as greater than `T10`).
- **Refinement:** the `Fix now → T<id>` citation is a fixed machine token that stays literal
  regardless of `artifact_language`, joining the verdict literals `review/SKILL.md` already
  preserves — otherwise a localized resolution label would make step 1a's check silently find zero
  citations and pass clean on every run, the single worst failure mode found (a clean run
  indistinguishable from the original bug).
- **Refinement:** step 1a's trigger is "the latest review record cites a `Fix now` finding whose
  task is not yet done" — not "the latest verdict is `CHANGES REQUESTED`" — so a `PASS` verdict
  carrying unresolved stage-2 "Fix now" findings (a legal, observed pattern — the
  `swift-consultants-rollout` record itself is one) is still caught.
- **Refinement:** in a non-interactive run with no `Pipeline operator` able to answer step 1a's
  question, `implement` halts and surfaces the gap rather than letting either answer be assumed on
  the run's behalf.
- **Refinement:** if a feature has no `tasks.json` yet when a finding is resolved "Fix now," `review`
  creates a minimal one rather than dropping the finding.
- **Refinement:** a finding-derived task's `acs` field is the spec §5 AC id(s) the finding
  concretely violates when the finding names one (a stage-1 AC-compliance finding always does);
  when it doesn't (a stage-2 quality/convention finding with no AC tie — the real, observed case in
  this repo's own `swift-consultants-rollout` review, finding 8, AC column `n/a`), `acs` is an empty
  array rather than an invented AC — this is a legal, non-blocking value for a finding-derived task,
  distinct from `tasks`'s own DoD rule that every AC in the feature's **original** breakdown must be
  covered by some task's `acs`. `layer` is taken from the finding's own classification (`docs` when
  unclear); `deps` is `[]` (a follow-up task never blocks or is blocked by the feature's existing
  tasks); `files_hint` is the finding's cited `file:line`.
- **Refinement:** a same-day repeat review record is named with the numeric-suffix convention
  already observed in practice (`review-<date>-2.md`, as `swift-consultants-rollout` already
  shows), made an explicit rule rather than an ad-hoc pattern, so step 1a's "most recent by
  filename date" has a defined tie-break (the highest suffix on the latest date wins) — this rule
  is what AC-02 actually checks, not merely asserted in prose.
- **Refinement:** step 1a's check is not limited to the new citation format — a "Fix now"
  resolution in the latest review record that carries no parseable `T<id>` citation at all (e.g. a
  review record written before this fix shipped, still using free-text resolutions) is itself
  treated as unverifiable and triggers the same warn-and-ask. This keeps every already-shipped
  review record covered by the check, not silently waved through the moment this fix ships — it
  just can't be pre-populated with a task automatically (§3 non-goal).
- **Accepted residual risk (not this fix's scope):** `review` writing `tasks.json`/`tracker.md` and
  `_review/review-<date>.md` is not one atomic operation; an interrupted run could leave an orphan
  task citing a review record not yet on disk. This is a pre-existing characteristic of every
  multi-file-writing SDD skill, not something this fix introduces — §8 OQ notes it is not addressed
  here.
- **Accepted residual risk (not this fix's scope):** a task id that later changes (e.g.
  `implement`'s own escalation path splitting a task, or a hand-edit) could make step 1a warn on
  work that was actually done under a different id — an operator seeing this repeatedly could grow
  used to answering "proceed anyway" reflexively. No auto-sync mechanism is introduced here.

## 2. Goals

- A "Fix now" review finding is durably represented in the feature's task list the moment it's
  resolved, independent of whether the same conversation, a different session, or a different
  operator later runs `implement`.
- A fresh-session `implement` run can never mistake "no findings were hand-translated" for
  "there's nothing to do" — it either finds the matching work or loudly asks a human, never guesses
  either way.
- The pipeline's own documentation stops asserting, anywhere, that conversational continuity is
  what makes the review→implement handoff reliable.

## 3. Non-goals

- Redesigning the `tasks.json` schema (a new provenance field) or building fuzzy/NLP matching
  between a finding's text and a task's title/dod — the review record's own literal
  `Fix now → T<id>` citation is the single link; both are explicitly rejected in favor of it.
- Backfilling already-shipped review records with retroactive tasks (this repo's own
  `swift-consultants-rollout` 7 findings; the `elf`-project incidents) — both are already closed by
  other means, and step 1a's broadened check (an uncited "Fix now" resolution warns too) still
  surfaces them if `implement` ever runs against those features again; this fix does not
  proactively create tasks for them.
- Escalating `implement`'s new precondition from warn-and-ask to a hard refuse — stays
  warn-and-ask whenever a Pipeline operator is present to answer, so a legitimate manual override
  always has an escape hatch in the interactive case; tracked as §8 OQ. (An unattended run with no
  operator present is a different case — AC-03 — where the run halts rather than guessing either
  answer; that is not the same as a hard refuse of the feature.)
- Closing the confirmed gap where `ship` can proceed via its own gate's fallback clause ("or, at
  minimum, an implemented + gate-green change" — `ship/SKILL.md:30`) without ever inspecting a
  review record's "Fix now" citations, even when a `PASS` record with unresolved citations exists —
  real, but a fourth file's worth of scope beyond this XS fix; tracked as §8 OQ for a dedicated
  follow-up.
- Protecting against a review finding resolved by a human entirely outside `review`'s own protocol,
  with no review record ever written at all — unlike the pre-fix-record case above, there is no
  artifact on disk for `implement`'s step 1a to check against, so this case cannot be covered by
  any documentation-only fix.
- Filtering `implement`'s DAG-building/mode-selection metrics (`task_count`, `parallel_width` in
  `decision-tree.md`) to exclude already-done tasks — a pre-existing characteristic of `implement`'s
  mode-selection arithmetic, not introduced by this fix, though this fix makes "append one task to
  a mostly-done `tasks.json`" a routine occurrence rather than a rare manual one; tracked as §8 OQ.
- Formalizing the distinct "findings fixed during the review pass itself, verdict `PASS`, nothing
  handed back to `implement`" pattern (safe today — `artifact-language-ru/review-2026-08-06.md` is
  an example) as a fourth named resolution option — it already produces a durable outcome and isn't
  the failure this bug addresses.
- Proposing this fix upstream to `genkovich/sdd` (confirmed to carry the identical gap) — out of
  scope for this spec, which covers only this fork's local copy; tracked as §8 OQ.

## 4. User stories

### US-01: Durably close the loop at review time

**As a** Pipeline operator
**I want** every "Fix now" finding I resolve during `/sdd:review` to be written into the feature's
task list immediately, with the review record itself citing which task each finding became
**So that** the finding survives past this conversation regardless of who or what runs
`/sdd:implement` next

### US-02: Trust a fresh-session `/sdd:implement` run

**As a** Pipeline operator
**I want** `/sdd:implement`, run in a brand-new session against a feature with unresolved "Fix now"
findings, to check whether they actually reached the task list and warn me — never silently report
"nothing to do" — if any didn't
**So that** I can trust its completion report without having to remember or manually reconstruct
what a prior review session found

### US-03: Keep the pipeline's own documentation honest

**As a** Fork maintainer
**I want** the pipeline's documentation to never claim a handoff depends on conversational
continuity when it no longer does, and every finding-to-task link to stay a stable, unambiguous
marker regardless of a feature's size or document language
**So that** anyone reading or modifying the pipeline can trust what it says about its own
reliability guarantees

## 5. Acceptance criteria

### AC-01 (US-01) — happy path

**Given** a Pipeline operator resolves a review finding as "Fix now" during `/sdd:review`
**When** that resolution is recorded — by `review`'s own step 4, in the main session, the moment
its `AskUserQuestion` returns "Fix now" (never by the read-only reviewer sub-agent; for a diff
fanned out across multiple reviewer dimensions, every dimension's findings are merged into one
list first, so step 4 runs — and tasks get created — exactly once per review pass, never
per-dimension)
**Then** a new task exists in the feature's task list before the run's handoff is printed — exactly
one new task per "Fix now" finding, always, even when two findings resolved in the same pass are
related, or the same underlying issue resurfaces in a later review session (no bundling multiple
findings into one task, no deduping against an existing `T<id>`) — and the review record's own
findings table cites which task the finding became — durably, on disk, not only in the
conversation. The write touches exactly two files: a new entry appended to `tasks.json` and a new
row appended to `tasks/tracker.md`; `tasks/_epic.md`'s dependency diagram and any per-task
`tasks/<task-slug>.md` file are not regenerated by this write (if the feature had no task list yet,
a minimal `tasks.json` + `tasks/tracker.md` pair is created rather than the finding being dropped)

### AC-02 (US-02) — error / failure handling

**Given** `implement` is invoked in a brand-new session for a feature whose most recent review
record (same-day repeats are numbered, and the highest number on the latest date is the one that
counts as "most recent") shows one or more findings resolved "Fix now"
**When** its precondition check finds such a finding whose task is either not present in the
feature's task list at all, or whose resolution carries no citation `implement` can verify (for
example a review record written before this fix shipped, using free-text resolutions)
**Then** `implement` does not report "nothing to do" or otherwise proceed silently — it surfaces
the gap to the Pipeline operator

### AC-03 (US-02) — authorization (which outcome may proceed)

**Given** a "Fix now" finding with no matching task was surfaced by the precondition check
**When** the Pipeline operator is asked to decide
**Then** only their explicit answer — never an automatic default inside `implement` — may
authorize proceeding with the gap unresolved; and when no Pipeline operator is available to answer
(an unattended run), `implement` halts and surfaces the gap rather than assuming either answer on
their behalf

### AC-03b (US-02) — negative-but-resolved edge case

**Given** a "Fix now" finding's cited task does exist in the feature's task list but is not yet
finished
**When** `implement`'s precondition check runs
**Then** this is treated as the normal, expected state — the task is queued for this very run —
and does not trigger the missing-task warning; only a citation with no matching task at all
triggers it

### AC-04 (US-03) — domain invariant

**Given** the invariant that every "Fix now" finding must produce a uniquely and unambiguously
identified task, independent of how many tasks the feature already has and independent of which
language the pipeline's documents are written in
**When** a Fork maintainer inspects how a finding's task is created and cited
**Then** the created task's identifier never collides with an existing one, and the finding-to-task
citation stays a fixed, literal marker that is never localized or paraphrased away — so both agents
and humans can rely on it as a stable link

### AC-05 (US-03) — cross-context

**Given** the claim that this loop-back needs no fresh conversation, because the review record
already carries everything forward, was confirmed present in 6 places across 3 of the pipeline's
own documents before this fix — not only the one place originally reported
**When** a Fork maintainer checks the pipeline's documentation after this fix ships
**Then** every one of those 6 confirmed places now reflects that conversational continuity is no
longer required for the handoff to work

## 6. Non-functional requirements

<!-- N/A rationale: this is a documentation/protocol fix to the SDD pipeline's own skills, not a
runtime service — there is no request path. Rows below are the closest measurable equivalents. -->

| Aspect | Target | Measurement |
|---|---|---|
| "Fix now" findings represented in the task list before handoff completes | 100% across the next 3 `CHANGES REQUESTED`-or-Fix-now-bearing reviews after this fix ships (post-ship monitoring — not a ship gate; the ship gate is code-review reasoning over the corrected protocol) | manual diff of each run's task list + the review record's Resolution column |
| Fresh-session `implement` runs that silently report "nothing to do" against unresolved findings | 0 across the same 3 monitored runs | manual review of each run's precondition-check output |

## 6.1 Security / privacy

- **Data classification:** N/A — internal engineering protocol documentation; no data stored or
  transmitted by this artifact.
- **Personal data touched:** none.
- **AuthZ/AuthN impact:** N/A — no runtime authorization boundary is touched; write access to these
  skill files is governed by normal repository permissions, unchanged by this fix.
- **Abuse cases:** N/A — no externally reachable surface; tampering with these files is an existing
  repository-integrity concern this fix neither introduces nor changes.
- **Security review:** N/A — XS documentation/protocol fix, no new authorization boundary, no
  personal data, per classify-size XS + `quick` route.

## 7. Metrics / KPIs

- **Silent false-"done" occurrences of this bug class** — baseline: 2/2 confirmed occurrences on
  the `elf` project, plus 1 non-silent corroborating trace in this repo's own history
  (`swift-consultants-rollout`, 7 findings never reached `tasks.json`, recovered only because the
  operator stayed in context); target: 0 recurrences within 90 days / the next 3 review→implement
  cycles after ship.
- **"Fix now" findings with a durable task-list entry at handoff time** — baseline: 0% (neither
  this repo's own history nor `elf`'s ever wrote one at review time); target: 100% starting with the
  first review run after this fix ships.
- **Stale "conversational continuity required" claims remaining in the pipeline's own
  documentation** — baseline: 6 confirmed occurrences across 3 files (`skills/_shared/handoff.md`
  ×3, `skills/review/SKILL.md` ×1, `README.md` ×2); target: 0, verified by the AC-05 check at ship
  time.

## 8. Open questions

- [ ] Should `implement`'s new precondition (step 1a) escalate from warn-and-ask to a hard refuse
  when a "Fix now" finding has no matching task? Default now: warn-and-ask — a hard refuse risks
  blocking a legitimate manual override with no escape hatch. — owner: Fork maintainer, due: before
  the next revision of `implement/references/inputs.md`'s precondition section.
- [ ] Should `ship`'s own gate also verify that the latest review record's "Fix now" citations are
  all done before proceeding, closing the confirmed gap where its fallback clause ("or, at minimum,
  an implemented + gate-green change" — `ship/SKILL.md:30`) lets a change through without ever
  inspecting a review record's citations? Default now: out of scope for this XS fix. — owner: Fork
  maintainer, due: before this fix's next revision, as a dedicated follow-up.
- [ ] Should `implement`'s DAG-building/mode-selection metrics (`task_count`, `parallel_width` in
  `decision-tree.md`) be scoped to exclude already-done tasks, now that appending one task to a
  mostly-done `tasks.json` becomes this fix's routine case rather than a rare manual one? Default
  now: no change in this fix. — owner: Fork maintainer, due: before the next
  `implement/references/decision-tree.md` revision.
- [ ] Should this fix be proposed upstream to `genkovich/sdd`, confirmed to carry the identical
  gap? Default now: fork-local fix only; not proposed upstream by this spec. — owner: Fork
  maintainer, due: before the next upstream SDD release is merged into this fork.
