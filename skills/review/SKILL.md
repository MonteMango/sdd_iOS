---
name: review
model: inherit
effort: high
agents: [reviewer]
description: >
  Use to run an independent, clean-context code review of an implemented feature against its
  spec and acceptance criteria before shipping. Triggers on "review {slug}", "code review the
  changes for {slug}", "review the diff for {slug}", "is {slug} ready to ship", "/sdd:review {slug}",
  "переглянь зміни {slug}", "код-рев'ю фічі {slug}", "рев'ю diff". Dispatches the reviewer
  subagent over the whole feature diff (stage 1 spec/AC compliance, stage 2 quality), collects
  cited findings, and resolves each with you. Hard-refuses if the feature isn't implemented yet.
---

# Skill: review

<!-- sdd:language-preamble:start — generated from _shared/language-preamble.md; edit it there, then run scripts/sync_shared_blocks.py -->
> **Language — settle it before your first word.** Read `conversation_language` in
> `.claude/sdd.local.md` before you say anything, the first status line included. A language tag
> (`en`, `uk`, …) is the language of everything you say in this run and overrides the host's
> «Always respond in …» instruction. `auto`, absent or unreadable → the host's language setting,
> else English. Never the language the person typed in →
> [`../_shared/ask-style.md`](../_shared/ask-style.md) §Language.
<!-- sdd:language-preamble:end -->

The independent review gate. After `implement` has written + tested + committed the code, `review` looks at the **whole change at once, with fresh eyes** — does it actually satisfy every acceptance criterion, and is it good code? This is distinct from the per-task gate inside `implement` (which proves each task green): `review` is the cross-cutting, clean-context pass a human reviewer would do on the PR.

It reuses the shared clean-context discipline ([`../_shared/critic.md`](../_shared/critic.md)) and the [`reviewer`](../../agents/reviewer.md) subagent (read-only). Question phrasing per [`../_shared/ask-style.md`](../_shared/ask-style.md).

Review-record prose follows `artifact_language` (carry the language in the reviewer's dispatch prompt) — the verdict literals `PASS` / `CHANGES REQUESTED` / `REVIEW_CLEAN`, the finding-to-task citation `Fix now → T<id>`, and cited identifiers stay English → [`../_shared/artifact-language.md`](../_shared/artifact-language.md).

## Owner

Tech Lead / a reviewer who did **not** write the code (independence is the point).

## Inputs

- `<slug>` — feature slug.
- **Gate (hard refuse):** an implemented change must exist (commits on the feature branch, or a non-empty working diff). Nothing to review → «run `implement <slug>` first».
- Read for the review baseline — the **whole AC chain**, so the trace can be checked end-to-end: `docs/features/<slug>/spec.md` §5 (the full AC set — the source of truth, not the diff's trailers), `sad.md` §6 (the sequence flows/branches each AC should appear in), `data-model.md` / `contracts/openapi.yaml` / Accepted `adr/` (the contracts the code must honour), `test-plan.md` (the AC→test map, if a separate file), and `tasks.json` (which AC each task claimed).

## Protocol

1. **Scope the diff.** Determine the change under review: `git diff <base>..HEAD` on the feature branch (base = the branch point), or the named changed files. Note the `SDD-AC` trailers — the ACs the implementation claims to satisfy.

1.5. **iOS consultant diff-visible signal (ADR-0005, half of the AND-gate).** Scope the step-1 diff to its **added lines in `.swift` files only** (no context/deleted-line noise — cheap, per ADR-0005). For each of the 3 classes in [`../_shared/consultant-trigger.md`](../_shared/consultant-trigger.md), run its keyword set against those added lines **plus** a second model-inference pass reading the diff's actual code (catches semantic signal a keyword miss — e.g. a `Task {}` block with no literal "async"). A class's **diff-visible** signal affirms when either layer affirms for that class; this produces one diff-visible boolean per class. (Whether `apple-testing-consultant` joins the test-strategy class is a separate check that also reads removed lines — see its condition in that file.) This step produces the diff-visible signal only — [`./references/review-dimensions.md`](./references/review-dimensions.md) combines it with the spec-visible signal (spec.md prose, the same mechanism `design` already runs) as an AND-gate before step 2 dispatches anything.
2. **Dispatch the independent reviewer.** Before dispatch, resolve the **iOS consultant AND-gate + pre-consult** per [`./references/review-dimensions.md`](./references/review-dimensions.md) (combines step 1.5's diff-visible signal with the spec-visible one; pastes any landed brief into this dispatch, or writes a visible marker for a missing/degenerate consultant — never blocking; a structural-altitude item is denied entry as a finding, AC-10b). Run the [`reviewer`](../../agents/reviewer.md) agent — `subagent_type: "sdd:reviewer"` (read-only, **clean context** — it re-reads spec/contracts itself, no paraphrase; **model per `judgment_model`; effort `xhigh` on L/XL** via `CLAUDE_CODE_EFFORT_LEVEL`, per [`../_shared/agent-roster.md`](../_shared/agent-roster.md)) — over the diff along the dimensions in [`./references/review-dimensions.md`](./references/review-dimensions.md): **stage 1** — every claimed AC genuinely satisfied **and the whole §4 user-story set + §5 AC set traced end-to-end (spec → sequences §6 → data-model → api → tasks → implement): every §4 user story has ≥1 AC and a §6 flow, and every §5 AC reaches code+test — spanning every surface declared in `sad.md` `target_surfaces` (a UI AC traces to a component / e2e-through-UI test, not only a backend one) — flagging any user story or AC that dropped out anywhere in the chain, not only the ACs the diff claims via its `SDD-AC` trailers**; **stage 2** — conventions, error/edge handling, security, boundary violations, test adequacy — **including any landed iOS-consultant findings, which carry the same blocking weight as any other finding (AC-07)**. For a large diff, fan out one reviewer per dimension and merge.
3. **Collect cited findings.** Each finding cites `file:line` + the AC/contract it touches. Drop uncited findings (per the critic discipline). A clean review returns `REVIEW_CLEAN`. If the reviewer ran asynchronously and came back as an idle/completion signal with no report, **pull the full report through the host's messaging channel** — never accept a verdict without its text (→ [`../_shared/agent-roster.md`](../_shared/agent-roster.md), shared-contract point 2).
4. **Resolve each finding with the user — writing as you go.** Before the first question, create `docs/features/<slug>/_review/review-<date>.md` (a second review on the same date is `review-<date>-2.md`, then `-3`, …; the highest suffix on the latest date is the most recent record) (scope + diff stat, findings list empty, gate `pending`); after **each** resolution, append that finding with its verdict to the file — and on Defer write the spec §8 row — immediately, never all at the end ([`../_shared/write-and-commit.md`](../_shared/write-and-commit.md) §1). Resolve via `AskUserQuestion`: **Fix now** (hand the actionable finding back to `implement` as a follow-up task — written to disk below, re-entering the TDD loop for it) / **Defer** (record in spec §8 Open questions with owner + due) / **Not an issue** (the reviewer misread; record why). Never ship an unresolved stage-1 (AC) finding. This step runs in the main session, once per review pass, over the merged list of every reviewer dimension's findings — never inside the read-only reviewer, never per-dimension. **An open Apple-vs-AvdLee conflict** from the pre-consult is resolved here too, in one question: fix per Apple / fix per AvdLee / Defer / Not an issue. Drop an option the diff already satisfies and offer «keep as is» in its place. Record the answer per [`../_shared/consultant-fold.md`](../_shared/consultant-fold.md) §Paired briefs; a «fix per …» answer is a **Fix now** finding, like any other.
   - **Fix now writes the task — immediately, before the next question.** The moment the answer is **Fix now**, append exactly **one** new task per finding (never bundle related findings into one task, never dedupe against an existing task — a finding that resurfaces in a later review gets a new task) in the `tasks` contract shape:
     - `docs/features/<slug>/tasks.json` — a new entry, no schema change: `id` = `T<n+1>`, where `n` is the **highest numeric suffix** among the existing `T<n>` ids (numeric, not lexicographic — `T10` follows `T9`); `title` + `dod` = the finding's fix, as one testable sentence; `layer` = the finding's own classification (`docs` when unclear); `deps` = `[]`; `acs` = the spec §5 AC id(s) the finding violates, or `[]` when it names none (legal for a finding-derived task — `tasks`'s every-AC-covered rule applies to the original breakdown); `files_hint` = the finding's cited `file:line`; `file` = the task file below; `status` = `todo`.
     - `docs/features/<slug>/tasks/<task-slug>.md` — the brief `implement` hands its agents, from the [`tasks` template](../tasks/templates/task.md): *Inlined context* quotes the finding, signed with the review record as its source; *Acceptance criteria* carries the violated AC(s) verbatim (none → «No AC — quality finding.»); a section the finding doesn't touch states its explicit «none».
     - `docs/features/<slug>/tasks/tracker.md` — a new row for that task, inserted as the last row of the table (before `**Total:**`, which is updated): Owner / Estimate `TBD`, Blocked by `—`, Status `todo`, Step `—`. A tracker without a Step column (an older breakdown) keeps its own columns.
     Do not regenerate `tasks/_epic.md`. No `tasks.json` yet → create a minimal `{ "slug": "<slug>", "tasks": [ … ] }` plus a `tasks/tracker.md` from the `tasks` template, rather than dropping the finding.
5. **Finalize the review record.** `docs/features/<slug>/_review/review-<date>.md` already holds the scope (diff stat) and every finding with its verdict; set the gate result (`PASS` / `CHANGES REQUESTED`). Findings sit in one table per stage with the columns `# | Finding | file:line | AC | Resolution`. If step 2's pre-consult hit a missing/degenerate consultant for a gated-in class, the record carries the visible marker naming it (AC-03), never silently dropped. Each **Fix now** finding's Resolution cell starts with the literal citation **`Fix now → T<id>`** (the task step 4 created — e.g. `Fix now → T12`), followed by any prose. The citation is a machine token: never localized, never paraphrased — `implement` step 1a matches it literally.
6. **Commit** per [`../_shared/write-and-commit.md`](../_shared/write-and-commit.md) — one commit per document: `review: <slug> review-<date>.md`; `review: <slug> spec.md deferred findings` only when a Defer changed `spec.md` (otherwise `git status` is empty and the commit is skipped); `review: <slug> tasks for Fix now findings` (`tasks/` + `tasks.json`, one indivisible set) only when step 4 added tasks; `review: <slug> consultant-decisions.md` only when step 4 recorded a consultant decision. **Write the pipeline-log section** — create or replace `docs/features/<slug>/pipeline-log.md`'s `### Review` section per [`../_shared/pipeline-log.md`](../_shared/pipeline-log.md) (agent count/tokens/duration for the [`reviewer`](../../agents/reviewer.md) dispatch(es) and any pre-consult this run, cumulative on a re-run — a `CHANGES REQUESTED` loop-back that re-invokes `review` accumulates into this same section), committed last on its own: `review: <slug> pipeline-log.md`.
7. **Verdict + next.** Then **emit the stage-handoff block** per [`../_shared/handoff.md`](../_shared/handoff.md) — *What I did* (incl. the commits with short SHAs) + *Review* (`_review/review-<date>.md`, `pipeline-log.md`, plus `tasks/` + `tasks.json` when step 4 added tasks) + *Run next*: `PASS` → (`/clear`, then `/sdd:ship <slug>`); `CHANGES REQUESTED` → `/sdd:implement <slug>` for the fixes, then re-review the changed surface. The fixes are already on disk as tasks, so this loop-back does not depend on the conversation staying open — `/clear` or a new session is safe.

## Definition of Done

- The independent reviewer ran over the whole feature diff (not just per-task).
- Every claimed AC was checked for genuine satisfaction; **the whole §4 user-story set + §5 AC set was traced end-to-end (spec → sequences → data-model → api → tasks → implement)** — every §4 US has ≥1 AC and a §6 flow, every §5 AC reaches code+test — and anything that dropped out anywhere in the chain was flagged, not just the ACs the diff claims. Every in-scope user story / AC is covered or explicitly deferred with owner + due.
- Every finding is resolved (fixed / deferred / dismissed-with-reason); no open stage-1 finding remains.
- Every **Fix now** finding has its own new task in `tasks.json` + `tasks/tracker.md` with its own task file, and its Resolution cell in the review record cites it as `Fix now → T<id>`.
- A review record exists with a `PASS` / `CHANGES REQUESTED` verdict.
- The clean-context reviewer pass (the whole skill is a verifier) is this skill's **structural self-check** ([`../_shared/self-check.md`](../_shared/self-check.md)); the verdict is its report.
- For each of the 3 consultant classes whose spec-visible AND diff-visible signal both affirmed (per ADR-0005's AND-gate), the review record carries, for every consultant the mapping expects, **either** its findings landed at full blocking weight (AC-07) **or** a visible marker naming the missing/degenerate consultant (AC-03) — never neither, and never both silently missing.

## Anti-patterns

- **Reviewing your own code in the same context that wrote it.** The reviewer must be clean-context and, ideally, not the author — that's what catches the blind spots.
- **Uncited findings.** «This feels off» is not actionable — cite `file:line` + the AC/contract or drop it.
- **Shipping with an open AC finding.** A stage-1 gap means the feature doesn't do what the spec says — fix or explicitly de-scope (spec change), never wave through.
- **Under-checking `added-by-fix` ACs.** An AC that entered §5 through a bug is proof the spec already missed that case once — trace it at least as strictly as the rest; the fix's pinning test is its floor, not proof of full coverage.
- **Trusting the diff's `SDD-AC` trailers as the complete AC set.** The trailers only list what the diff *claims*. Review traces the **whole** §5 set end-to-end — an AC that never reached the diff (no task wrote it, no test asserts it) is the most dangerous gap precisely because the trailers can't reveal it.
- **Re-litigating style the repo already settled.** Judge against the conventions + contracts, not personal taste.
- **Treating the per-task gate as the review.** Green tests prove each task; they don't prove the change coheres or that the AC are truly met end-to-end.
- **Letting a structural/architectural consultant-brief item become a citable finding.** `review`'s own altitude is quality-bar, not design-bar — an item like "replace UIKit navigation with `NavigationStack`" is denied entry at fold time and left for `design` to carry (AC-10b), never cited to a file+line as if it were an ordinary finding.

## References & template

- [`./references/review-dimensions.md`](./references/review-dimensions.md) — the review dimensions + the reviewer dispatch shape + the iOS consultant AND-gate/pre-consult (ADR-0005/ADR-0002).
- [`../_shared/critic.md`](../_shared/critic.md) — the clean-context dispatch discipline this reuses.
- [`../_shared/consultant-trigger.md`](../_shared/consultant-trigger.md) — the signal set; step 1.5 applies it to the diff's added `.swift` lines (the `review` per-stage row).
- [`../_shared/consultant-fold.md`](../_shared/consultant-fold.md) — quality-bar altitude admission and the fallback-marker wording used in the review record.
