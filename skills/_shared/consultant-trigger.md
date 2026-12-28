# Consultant trigger — signal set, mapping, cap

> **TL;DR.** Three curated signal classes (UI, async, test-strategy) detected by keyword match **plus** model inference, over whatever text each calling stage runs detection against (see the per-stage table below). Each consultant reads exactly one source, AvdLee or Apple. Every class has an AvdLee consultant; on `implement` and `review`, UI also gets an Apple one, and so does test-strategy when existing tests are migrated or changed. No signal ⇒ no spawn, no consultant/bundle token cost.

This is the detection *rule* every calling stage's own spawn step reads (`design` step 3.5, and the analogous steps in `implement` / `plan-tests` / `review` / `sequences`). Spawn mechanics (how the consultant is actually invoked) live in each stage's own `SKILL.md`, not here.

## The curated signal set

| Class | Keywords (case-insensitive, whole-word match over the detection text) | Consultant |
|---|---|---|
| UI-class | `views`, `navigation`, `screens`, `SwiftUI`, `UI` | avdlee-swiftui-consultant |
| async-class | `async`, `await`, `background`, `concurrency`, `actors`, `tasks` | avdlee-concurrency-consultant |
| test-strategy-class | `test strategy`, `test design`, `coverage approach`, `Swift Testing`, `XCTest` | avdlee-testing-consultant |

Keyword match is the first detection layer — cheap and deterministic. Two refinements keep it from
over-firing: **(1) whole-word, not substring** — `UI` must appear as its own token, never matched
inside an unrelated word (`build`, `quick`, `require`, `guide`); **(2) negated mentions don't
count** — a keyword appearing only inside a negation of the feature's own surface ("no UI
dependency", "not adding a UI", "no async/concurrency surface") is not an affirmative signal, since
the spec is stating the surface is *absent*. Under negation, the keyword layer stays silent and the
call falls to the second layer.

It is deliberately **not the only** layer: keyword match alone false-negatives on detection text that describes a UI/async/test-strategy surface without using one of the curated words (e.g. "the profile screen refreshes itself" with no literal "view"/"UI"). The second layer is **model inference over the detection text** — the same reasoning pass the calling stage already runs over that text for its own purpose also classifies UI-/async-/test-strategy-class presence, catching signal the keyword pass misses (and correctly reads a negated keyword mention as no-signal, since it reasons over meaning rather than surface text). Either layer affirmatively firing is sufficient to trigger the class.

## Signal → consultant mapping

| Signal detected | AvdLee consultant — every stage that handles the class | Apple consultant — `implement` and `review` only |
|---|---|---|
| UI-class | `avdlee-swiftui-consultant` | `apple-swiftui-consultant` |
| async-class | `avdlee-concurrency-consultant` | none — Apple ships no concurrency skill |
| test-strategy-class | `avdlee-testing-consultant` | `apple-testing-consultant`, only under the condition below |
| Any combination of the above | Every affirmed class's consultant, one instance each | Same |
| None | None — no-op | None — no-op |

Dispatch each as `subagent_type: "sdd:<name>"`. When a class has two consultants, spawn both **in
parallel with the same scope and project rules, and never show one the other's brief** — two
independent opinions are the point. Their briefs are merged at fold time
([`./consultant-fold.md`](./consultant-fold.md) §Paired briefs).

**`apple-testing-consultant` condition.** Beyond the test-strategy signal, the work must touch
existing test code — its skill covers migrating and modernizing tests, not planning new ones:

- `implement` — the task migrates XCTest/XCUIAutomation tests to Swift Testing, or its `files_hint`
  names an existing test file that imports `Testing`.
- `review` — the diff replaces `import XCTest` with `import Testing`, or changes a test file that
  already imported `Testing`. Read removed lines too for this check.

**`apple-swiftui-consultant` inputs.** Also pass the deployment target, read from the Xcode project
or `Package.swift` (`unknown` if not found). It loads Apple's `swiftui-whats-new-27` skill only for a
target of 27 or later, or when the dispatch carries a compiler error.

**Apple skills are optional.** They ship with Xcode, not with this plugin, and are never copied into
it. If the needed skill is missing from the session's available skills, don't spawn that Apple
consultant: write the fallback marker once per run, not once per task, and continue with AvdLee
alone. To install: `xcrun agent skills export --output-dir <absolute path>`, copy
`swiftui-specialist`, `swiftui-whats-new-27` and `modernize-tests` into `~/.claude/skills/`, restart
Claude Code. Repeat after an Xcode update.

## The per-dispatch cap

At most one instance of each consultant per unit of work (one feature, task, AC, diff or flow). The
mapping above therefore bounds it structurally, with nothing to count at runtime: `design` ≤ 2,
`plan-tests` ≤ 1, `sequences` ≤ 1, `implement` ≤ 5 per task, `review` ≤ 5. A new consultant needs its
own mapping row here first. The one extra call allowed is `implement`'s compiler-error consult
([`../implement/references/tdd-loop.md`](../implement/references/tdd-loop.md) §GREEN).

## Per-stage detection text — what each stage runs this rule against

Every stage applies the same signal set + mapping above; only the **text the rule is applied to** changes:

| Stage | Detection text |
|---|---|
| `design` | `spec.md` prose (the whole spec, read at step 2/3.5) |
| `implement` | the task's own title + `acs` + `dod` (never the whole `tasks.json`, never another task's text) |
| `plan-tests` | the acceptance criterion currently being mapped (one AC's own text, not the whole `spec.md §5`) |
| `review` | `spec.md` prose **and** the diff (an AND-gate between the two — see ADR-0005; a diff-visible signal alone or a spec-visible signal alone does not fire) |
| `sequences` | the flow currently being drafted (one flow's own description, not the whole `sad.md §6`) |

## The pure-logic / signal-free no-op case

When none of the three classes is present in the stage's own detection text (a pure-logic feature/task/AC/diff/flow — no UI, no async, no test-strategy surface), the consultant spawn step is a **no-op**: no consultant spawns, no expert-bundle load happens, and no consultant token cost is incurred (`design`'s own instance of this is AC-06 in `design-swift-consultants`; the four other stages' instance is AC-09 in `swift-consultants-rollout`). This is not a fallback or degraded path — it is the expected, silent-by-design outcome for text this trigger rule was never meant to fire on. Contrast with the fallback-marker case (a signal *was* present but the consultant didn't fire or returned nothing usable) — that is a different, visible-by-design outcome documented in [`./consultant-fold.md`](./consultant-fold.md).

## References

- [`./consultant-fold.md`](./consultant-fold.md) — what happens to a fired consultant's brief (altitude filter, rules-win, fallback marker).
- [`../design/SKILL.md`](../design/SKILL.md) — step 3.5 applies this rule against `spec.md` prose.
- [`../implement/SKILL.md`](../implement/SKILL.md) · [`../plan-tests/SKILL.md`](../plan-tests/SKILL.md) · [`../review/SKILL.md`](../review/SKILL.md) · [`../sequences/SKILL.md`](../sequences/SKILL.md) — the four other stages' own spawn steps, each applying this rule against its own detection text per the table above.
