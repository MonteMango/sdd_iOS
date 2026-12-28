---
status: Accepted
owner: "Vitalii Lytvynov"
updated_at: "2026-12-28"
ticket: "apple-consultants"
---

# 0001 — Pair AvdLee and Apple consultants on implement and review; the user settles conflicts

- **Status:** Accepted
- **Date:** 2026-12-28
- **Deciders:** Fork maintainer

## Context

The fork's three consultants each load one AvdLee skill. Xcode 27.3 exports 15 skills written by
Apple, two of which overlap that ground: `swiftui-specialist` (with `swiftui-whats-new-27` for the
new SDK) and `modernize-tests`. Apple's skills state that they supersede other guidance, and they
are installed by hand, so they may be absent.

## Considered options

1. **One consultant loads both sources** — cheaper, but the model blends the two and a disagreement
   is never seen.
2. **One consultant per source, both on every stage** — clean, but on `design`, `sequences` and
   `plan-tests` Apple's skills have nothing at the stage's altitude: no navigation or architecture,
   no concurrency skill, code-level test advice only.
3. **One consultant per source, paired only on `implement` and `review`.**

## Decision outcome

**Chosen:** Option 3.

- Consultants are named `<source>-<topic>-consultant`; the three existing ones become `avdlee-*`.
- `apple-swiftui-consultant` joins every UI-class consult. `apple-testing-consultant` joins only
  when existing tests are migrated or changed.
- Order of authority: project rules, then the user. Neither source outranks the other. A
  contradiction becomes a question, and the answer is kept in the feature's
  `consultant-decisions.md` so it is asked once.
- An unattended run never picks a side: it applies neither item and records the row as `undecided`.
- Apple's skills are referenced by name, never copied into this repo. Missing → marker, no block.

Supersedes the "three classes, one consultant each, ≤3 per run" cap in
[ADR-0004 of swift-consultants-rollout](../../swift-consultants-rollout/adr/0004-shared-consultant-trigger-fold.md);
the rest of that ADR stands.

## Consequences

- Up to 5 consultants per `implement` task or `review`, instead of 3.
- `implement` can now pause for a question before a task's code is written.
- Apple's skills must be exported again after an Xcode update.
- Not wired: `app-resizability` (a code-editing workflow, not advice), `foundation-models-specialist`
  and `app-intents-*` (no current use), `xctrace` and `audit-xcode-security-settings` (need commands
  a consultant does not have). The `fix` stage still consults no one.
