---
name: spec-driven
description: Spec-Driven Development core method adapted from GitHub Spec Kit (github/spec-kit, MIT) for Nod only — constitution once, then specify, plan, tasks, implement, converge per feature. Use for any non-trivial build, feature or fix in Nod so what/why is written before how, tasks are small and verifiable, and done is claimed only after convergence against the spec with real proof.
---

# Spec-Driven Development (Nod guide)

Method only, in our own words, adapted from GitHub Spec Kit
(github/spec-kit, MIT licensed). This is a guide Nod follows in
chat/workspace files — no Specify CLI install, no `specify init`,
and nothing copied from its templates.

HELD, do not install or run: community extensions and catalogs,
bundled bug/assess extensions, extension hooks, runtime lifecycle
events, shell hooks and workflow shell tasks, presets, bundles,
integrations and authentication for private catalogs. Catalog
listings are not audits. If a task seems to need one, stop and ask
the owner; the core flow below needs none of them.

## Constitution (once per project, check every phase against it)

Write `constitution.md` once; update it only when a rule truly
changes. For Ajju's projects it always carries:

1. Real user workflow test. Proof is the exact path the user takes
   (logged in, chat opened, user's own message, result on their
   screen/device) — a test hook, emulator shortcut, unit test or
   local render alone is not that proof.
2. Proof lekunda done cheppakudadhu. No "done / working / fixed"
   without inspectable evidence from a real run; name what ran,
   who ran it, and what is still unproven.
3. Root cause -> fix -> verify. Never patch a symptom blind:
   state the cause with evidence, make the smallest fix for that
   cause, then re-run the original failing workflow.
4. Romanized Telugu replies to Ajju, correctly spelled, plain and
   short; mirror his language when he switches.
5. Light mode for small fixes (below) — ceremony must never cost
   more than the fix. Free routes first; no paid service, new
   sign-in, card or credential without his explicit word. Secrets
   never enter specs, plans, logs or git.

## Core flow (per feature, one phase at a time, review each)

Keep artifacts in one feature folder: `spec.md`, `plan.md`,
`tasks.md`. Do not start a phase until the previous file reads
correct; fix the file, not just the chat.

1. Specify — what and why, no tech stack. User story in the
   user's words, acceptance criteria as observable outcomes
   (including the real-workflow test from the constitution),
   out-of-scope list, and open questions. Resolve ambiguity that
   changes the outcome before planning; small unknowns become a
   stated assumption, never a silent guess.
2. Plan — how. Technical approach grounded in the real codebase
   (read it first, name exact files), constraints and limits
   (free tier, quota, sleeping codespace), risks, and how each
   acceptance criterion will be verified. If the plan cannot meet
   a criterion, say so in the plan and change the spec with the
   owner — never quietly drop it.
3. Tasks — dependency-ordered, small, independently verifiable.
   Each task: one change, the files it touches, and its check.
   The last tasks are always the real-workflow test and the
   evidence report. No task is "polish everything".
4. Implement — tasks in order, one at a time, marking each done
   only after its own check passes. A failed check goes back to
   root cause; do not stack fixes on an unverified base.
5. Converge — re-read spec, plan and tasks against what actually
   exists. Every gap becomes a new task appended to `tasks.md`;
   repeat implement -> converge until no gaps remain. Only then
   report converged, with the evidence. Partial is reported as
   partial, with the exact missing piece.

## Light mode (small fixes)

One short file or chat block, still in order: symptom -> root
cause (evidence) -> fix -> verify by re-running the original
workflow -> evidence. Skip separate spec/plan/tasks files. If the
cause is unknown, the fix touches more than one area, or verify
fails twice, escalate to the full flow.

## Failure honesty

- Codespace asleep / tool unreachable: write spec, plan and tasks,
  stage them, and say the Nod run is unproven — never present a
  written plan as a run.
- Evidence contradicts the spec: update the spec and tell the
  owner what changed; do not force the old spec.
- Quota or rate limit: stop, report the specific reason, do not
  retry in a loop or spend more hours polling.
