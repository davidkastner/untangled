# untangled

An agent skill for keeping codebases tight, coherent, and hard to break.

Run it periodically as a whole-codebase maintenance campaign or point it at a
specific subsystem whenever incremental changes start compounding into hidden
coupling, implicit lifecycle bugs, surplus wrappers, competing docs, or slow
verification loops.

> **Guiding question:** *Which decisions must change together, and who owns them?*

Untangled treats codebase clarity as an engineering property measured by how
easily a fresh agent can locate an owner, reason about a change, implement it,
and get trustworthy feedback—not by line counts, file counts, or cosmetic churn.

## Modes

- **Campaign (whole-codebase):** Maps capabilities and shared concerns, takes an
  integration baseline and representative before/after tasks, investigates
  through architectural, lifecycle, navigation, cleanup, and verification
  lenses, and works through verified batches until the completion criteria hold.
- **Focused:** Targets a named subsystem, file, bug, or lifecycle; fixes what
  that work touches and reports wider issues without scope creep.
- **Read-only:** Audits architecture, lifecycles, or state charts and returns
  evidence-backed findings without editing the target repository.

## What it targets

- **Hidden & unnecessary coupling:** duplicated policies, ambient mutable state,
  scattered environment/clock/cwd reads, leaky pass-through layers, and manual
  coupling points.
- **Defensive slop & fragile boundaries:** broad `try/except` swallowing errors,
  silent fallback defaults, multi-shape internal coercions, and redundant checks
  replaced by parse-once boundaries and fail-fast contracts.
- **Implicit state machines & lifecycle bugs:** interdependent flags, stale
  async completions, broken retries, partial persistence, and recovery gaps—with
  event-sequence regression tests at the owning boundary.
- **Surplus machinery, split conventions & dead knobs:** stalled migrations,
  repair pipelines, multiple ways of doing the same job across modules,
  speculative feature flags/abstractions, and dead code verified safe to retire.
- **Poisoned context & stale instructions:** non-essential or decaying comments,
  authority-laundering traps (`"per user request"`, `"do not touch"`),
  workaround suppressions, and stale `AGENTS.md`/`CLAUDE.md` rules audited under
  the **code is context** principle.
- **Expensive feedback & hollow tests:** slow or detached checks and tautological
  mocked tests replaced with fast boundary checks alongside preserved integration
  coverage.

Refactors are verified output-identical and kept separate from measured behavior
changes.

## Install

### Universal (`npx skills`)

```bash
npx skills add davidkastner/untangled
```

### Codex

```bash
git clone git@github.com:davidkastner/untangled.git ~/Projects/untangled
mkdir -p ~/.codex/skills
ln -s ~/Projects/untangled/skills/untangled ~/.codex/skills/untangled
```

### Claude Code

```bash
git clone git@github.com:davidkastner/untangled.git ~/Projects/untangled
mkdir -p ~/.claude/skills
ln -s ~/Projects/untangled/skills/untangled ~/.claude/skills/untangled
```

### Antigravity

This repository includes a root [`plugin.json`](plugin.json) alongside
[`skills/untangled/`](skills/untangled/), so it can be installed directly as a
local plugin:

```bash
git clone git@github.com:davidkastner/untangled.git ~/.gemini/config/plugins/untangled
```

Or link the skill into an existing plugin directory from a shared checkout:

```bash
mkdir -p ~/.gemini/config/plugins/untangled/skills
cp ~/Projects/untangled/plugin.json ~/.gemini/config/plugins/untangled/plugin.json
ln -s ~/Projects/untangled/skills/untangled ~/.gemini/config/plugins/untangled/skills/untangled
```

## Example prompts

- **Whole-codebase campaign:**
  > Use `$untangled` for a deep improvement campaign across this codebase.
- **Focused untangling:**
  > Use `$untangled` to untangle coupling and hidden lifecycle state in `src/jobs/`.
- **Read-only audit:**
  > Use `$untangled` for a read-only audit of architecture, lifecycles, and change friction in this repo.
- **Visual lifecycle review:**
  > Use `$untangled` to run a state-chart review of the upload and retry flow.

## Repository layout

- [`skills/untangled/SKILL.md`](skills/untangled/SKILL.md) — core entrypoint, scope rules, investigate/change/verify loop, tangle taxonomy, and evidence discipline.
- [`skills/untangled/references/whole-codebase.md`](skills/untangled/references/whole-codebase.md) — campaign coverage map, complementary lenses, continuity checkpoints, and completion criteria.
- [`skills/untangled/references/state-machines.md`](skills/untangled/references/state-machines.md) — finding implicit lifecycles from declared invariants, proving reachability, and leaving event-sequence tests.
- [`skills/untangled/references/state-chart-review.md`](skills/untangled/references/state-chart-review.md) — visual lifecycle audits and coordinated before/after verification.
- [`skills/untangled/references/safe-cleanup.md`](skills/untangled/references/safe-cleanup.md) — evidence requirements before removing code, dependencies, docs, or local artifacts.
- [`skills/untangled/references/comments.md`](skills/untangled/references/comments.md) — context hygiene for comments, docstrings, and agent instructions: pruning poisoned context, verifying authority claims, and resolving underlying workarounds.
- [`skills/untangled/references/examples.md`](skills/untangled/references/examples.md) — concrete before/after illustrations of common tangles.
- [`skills/untangled/references/design-notes.md`](skills/untangled/references/design-notes.md) — design rationale, attribution, and maintenance notes for the skill itself.
- [`skills/untangled/agents/openai.yaml`](skills/untangled/agents/openai.yaml) — Codex/OpenAI agent interface metadata.
- [`plugin.json`](plugin.json) — Antigravity plugin manifest.

## Attribution & License

Released under the [MIT License](LICENSE).

Informed by [caldoai/skills (`untangle-codebase`)](https://github.com/caldoai/skills/blob/main/skills/untangle-codebase/SKILL.md)
and [pstack/no-comments](https://github.com/cursor/plugins/blob/main/pstack/skills/no-comments/SKILL.md);
see [`skills/untangled/references/design-notes.md`](skills/untangled/references/design-notes.md)
for full provenance and design notes.
