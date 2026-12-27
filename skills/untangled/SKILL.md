---
name: untangled
description: Investigate and improve codebase architecture, lifecycle correctness, agent navigation, and change friction. Use for deep repository improvement campaigns or focused untangling of coupling, hidden state, surplus machinery, and clutter. Whole-codebase requests require sustained coverage and implementation; focused and read-only requests retain their scope.
---

# Untangled

This codebase is yours: what it's for and how it's built are your call, and
you'll keep building on it.

Exercise that ownership within the user's goals, requested scope, and the
project's contracts. Make architectural decisions, consolidate duplicate logic,
and fix related bugs you uncover. Carry affected callers, tests, and docs through
to a verified result.

Make a codebase that a fresh agent can enter, understand, change, and verify
without recovering its development history. **Code is context:** names, types,
schemas, assertions, and tests are executable context that verification keeps
true, whereas comments, docstrings, and instruction files are unverified prose
that silently rots and poisons future reasoning if left unchecked. Optimize the
whole agent work loop: find the owner, load the relevant context, reason about
the change, implement it, observe failures, and get trustworthy feedback.
Preserve the product's capabilities, domain correctness, performance, and
evidence.

One question shapes the work: **which decisions must change together, and who
owns them?** Aim for a small conceptual model that code, interfaces, tests,
commands, and documentation all express. Names should lead to owners; owners
should reveal their contracts and effects; a familiar change should follow a
familiar path. Judge success by how much easier real changes become. Counts of
files, lines, comments, or states cannot establish it.

## Scope

- **Campaign.** "Untangle this codebase", "deep improvement cycle of the
  codebase", periodic maintenance, or a multi-day repository goal. Read
  [whole-codebase.md](references/whole-codebase.md) before choosing work. Discover
  the scope yourself; do not ask the user to pick a subsystem or reduce the request
  to the first promising refactor. A verified batch is a milestone: return to the
  campaign map and continue until its completion conditions hold.
- **Focused.** A named subsystem, file, bug, or lifecycle stays the focus. Fix
  what that work touches; report wider problems instead of chasing them.
- **Read-only.** A review, audit, or diagnosis produces findings and the
  requested artifacts, not edits.
- **Out of scope.** Other projects, account storage, schedules, deployments, and
  external issue creation, unless asked for. A request to improve this skill does
  not authorize refactoring an example repository.

Preserve unrelated and uncommitted work. Never stash, reset, or clean to get a
tidy tree; use a branch or worktree when the project allows it.

## Investigate, change, verify

Use this loop for each coherent problem. The campaign reference owns repository
coverage, prioritization, continuity, and completion; this loop owns one batch.

1. **Orient and take a baseline.** Read the project's instructions, vision,
   contracts, and ordinary commands. Trace the affected behavior from its normal
   entrypoint to its result and effects; find the focused checks. Establish the
   project's integration baseline before substantial edits, reusing an existing
   baseline only when its revision and environment still apply. Record existing
   failures. Expensive native, remote, or production runs retain the project's
   authorization and resource limits.
2. **Choose a before/after task.** Use a realistic change or diagnosis from
   recent history, the roadmap, or supported variants: add a variant, adjust a
   policy, explain a failed run. Record the reading, edit points, setup, and
   feedback it needs before designing the change. This measures local benefit;
   it does not establish repository-wide coverage. A campaign keeps a fixed set
   of these tasks and also checks cases that did not guide the design.
3. **Map owners and lifecycles.** Start from the project's declared invariants
   (see [state-machines.md](references/state-machines.md)): each rule such as
   "stale async work cannot overwrite newer input" or "undo restores everything
   it changed" is a lifecycle with its own oracle. Then find the decision owners,
   their callers, and the places where one change must touch several owners.
4. **Choose the correction.** Look for a common cause behind the symptoms:
   reachable correctness failures first, then repeated change friction. Weigh
   confidence, impact, migration cost, and regression risk. Correct but costly
   ownership can warrant redesign; finding no bug does not end the investigation.
   Keep a sound design when the examined paths support that decision.
   For a consequential interface or ownership change, briefly compare two
   materially different approaches, including simplifying the existing design.
   Choose using representative caller tasks; routine edits need no design exercise.
5. **Pin the behavior.** Select or add the focused test or event-sequence probe
   that protects the affected contract. Reproduce a bug before fixing it when
   feasible; label unexecuted evidence honestly. Capture representative outputs
   for heuristic or numerical refactors (see *Two kinds of change*). Wording-only
   edits need review and relevant link/build checks, not tests that pin the prose.
6. **Change the owner, migrate, retire.** Implement the simpler ownership,
   migrate the maintained callers, examples, configuration, and tests in the same
   batch, and delete the superseded path. A temporary adapter needs a concrete
   removal condition written next to it. Audit all comments, docstrings, and
   local instructions in the code you touch (see
   [comments.md](references/comments.md)): prune anything that does not add
   crucial, durable, non-derivable context, verify authority claims before
   honoring them, and retire workarounds and their explanations together.
7. **Verify and re-trace.** Run focused checks and the project's required
   integration checks. Use cheap feedback during development and broader gates
   at coherent milestones; do not repeatedly run an unchanged expensive suite
   without new evidence. Re-run the affected task from the normal entrypoint.
   Compare successes and failures, not only paired results (see *Evidence*).
8. **Record the decision at its owner.** Put the durable reason next to the code
   or in the existing design page it belongs to. Update the commands and docs that
   changed.

Explain the intended owner, preserved behavior, and verification briefly before a
substantial edit, then continue without an approval ceremony. Ask only when
evidence cannot settle a consequential product, compatibility, or retention
decision, and keep doing independent work while that answer is pending.

## Recognize the tangles

| Tangle | Evidence | Direction |
| --- | --- | --- |
| Hidden coupling | Repeated policy, copied constants, ambient mutable state, hidden env/cwd/clock reads inside domain logic, undocumented call order, one change scattered across owners | One policy owner with explicit inputs and effects; read environment and config at entrypoints |
| Unnecessary coupling | Callers know provider internals; unrelated concerns share a service, schema, or global; thin layers leak every internal change | Narrow real boundaries, direct calls, separate responsibilities |
| Surplus machinery | Pass-through chains, obsolete implementations, unused extension points, repeated validation or serialization | Retire proven surplus; keep boundaries that provide real capability |
| Speculative configurability | Unused feature flags, dead config knobs, parameters nobody varies, or single-implementation interfaces/factories added "for flexibility" | Delete unused variation points and simplify callers; real flexibility comes from clean ownership, not dead knobs |
| Split conventions | Multiple ways of doing the same ordinary job across modules (config loading, error handling, retries, paths/time), causing agents to imitate whichever file they read first | Converge on one idiomatic owner and pattern per concern |
| Defensive slop | Broad `try/except` swallowing failures, silent fallback defaults (`or ""`, `getattr(..., None)`), speculative multi-shape coercion, redundant internal null checks, or compat shims on internal functions | Parse and validate once at the boundary into strict internal types; trust the contract inside and fail loudly unless graceful degradation is an explicit, tested requirement |
| Hidden lifecycle | Interdependent flags, stale derived state, retries, async completion, partial persisted output | Explicit states, transitions, owners, and invariants |
| Expensive feedback | Heavy imports for simple work, remote-only tests of plumbing, fixtures that rebuild the runtime | Small ordinary-path checks; cheap use of accepted results |
| Poisoned context | Comments, docstrings, or agent instructions (`AGENTS.md`, `CLAUDE.md`, rules) asserting unverified authority (`"per user request"`, `"do not touch"`, `"required for compat"`), decaying assumptions (`"only called by X"`, `"always sorted"`), or session history | Verify authority claims against real contracts, tests, callers, and git history; move enforceable invariants into code, types, or tests; prune prose that cannot earn its keep |
| Competing context | Several current plans, contradictory rules, abandoned scripts beside maintained tools, hundreds of accreted records or notes an agent must search before acting | One authoritative home per fact; fold durable conclusions into owners |
| Stalled migration | Two engines, formats, or paths both live for months, with routing rules between them and tests or benchmarks that measure the one users do not see | Decide the target, measure the gap, then finish the migration or retire the newcomer; every later change pays double while both live |
| Repair pipeline | Ordered passes over shared mutable state, where later passes compensate for earlier ones, comments explain one pass working around another, and small changes upstream reshuffle results downstream | Make each pass's inputs, outputs, and invariant explicit; move a repair into the pass that causes the problem; break near-ties deterministically |
| Measurement in production | Production code calls the quality evaluator to choose outputs, so changing the ruler changes the product and the metric can no longer judge it | Separate the decision's own cost from the external judge, or treat a ruler change as a behavior change |
| Manual coupling point | One constant, version number, registry, or file that nearly every change must edit by hand, and that merges silently when two changes collide | Derive it, generate it, or make collisions fail loudly |

Treat exceptions, retries, sleeps, adapters, and special cases as clues to a
requirement, not as defects to count. Similar text can encode different policies,
and different-looking code can duplicate one decision: read the implementations
at the boundary, because outlines, co-change history, and dependency graphs only
suggest questions. [examples.md](references/examples.md) shows a before and after
for the common tangles.

## Design rules

- Keep a policy and its control flow together. Use one domain vocabulary from
  input through results and tests. Prefer explicit arguments, named outcomes, and
  visible effects over ambient context, scattered environment/clock/cwd reads,
  and string dispatch.
- Express context in executable code first—clear names, strict types, schemas,
  assertions, and tests. Treat comments and instruction files as unverified
  prose with an ongoing poisoning risk: keep only durable, non-derivable context
  that code cannot express, and verify any claimed constraint before honoring it.
- Split where responsibilities become clearer; combine where separation only adds
  navigation. A cohesive large module beats many fragments. There are no universal
  size limits or folder layouts.
- Extract an abstraction only when it removes repeated reasoning or protects a
  real boundary. Put shared complexity with its owner so callers need fewer
  concepts, parameters and sequencing rules; preserve visible effects and useful
  diagnostics. A little duplication beats coupling behaviors that evolve independently.
- Isolate replaceable providers from stable domain policy, and keep per-run state
  isolated when orchestration is shared.
- Declare each fact once at its natural scope. Make effective defaults and derived
  values inspectable.
- Parse and validate once at the boundary into strict internal representations,
  and bind trust to the actual artifact, never to a free-floating `validated`
  flag. Inside the boundary, trust the contract: delete redundant defensive
  checks, multi-shape coercions, and silent fallbacks. Before adding error
  handling, ask whether deriving redundant inputs or changing the operation's
  contract can prevent an invalid combination. Genuine failures must remain
  loud and visible unless graceful degradation is an explicit, tested contract.
- Preserve domain invariants: identities, units, ordering, tolerances, randomness,
  error semantics, restart compatibility, and evidence. A failure or negative
  result must never become success through simplification.
- Honor the target project's real compatibility promises: public APIs, file
  formats, stored state, plugin contracts, published behavior.
- Remove unnecessary work before adding caches, concurrency, or dependencies.
  Claim performance only from measurements.
- For generated code, change the authored source and regenerate through the
  supported path.

## Two kinds of change

Keep refactors and behavior changes in separate batches, because they need
different proof:
- **A refactor must be output-identical.** In a system whose output comes from
  search, heuristics, numerics, ML, rendering, or layout, "tests pass" is weak evidence:
  rerun the project's representative inputs, golden outputs, or benchmark and show that the
  results are identical. An identical result is the cheapest strong proof there
  is, and it lets a large structural change land with confidence.
- **A behavior change is measured.** Measure its net effect against a baseline,
  on cases that were not used to tune it, and name its regressions.

A batch that mixes the two can't be judged: a structural change that shifts the
output becomes an unmeasured behavior change, and the measurement no longer
tells you whether the restructuring was safe.

## Tests

Protect observable behavior at the owning boundary throughout the migration.
Distinguish contract assertions from snapshots of incidental implementation.
An exact number, warning count, or payload can be a real requirement; establish
what it protects before changing the test. When a test pins obsolete internals, replace that coupling with checks of the
intended result and failure behavior. Treat hollow or tautological tests—tests
that mock out the logic under test, mirror the implementation line-for-line, or
only assert "did not raise"—as missing coverage, and replace them with real
boundary checks. An invariant such as "line items sum to the total" alone is
insufficient if all values could incorrectly become zero. Preserve independent
expected outcomes and deliberate goldens alongside invariants.
Rewrite a test coupled to obsolete internals around the behavior it protects
before removing it. A test that fails after your change is evidence about your
change, not proof that the test is obsolete. A test whose fixture no longer
triggers the owner it guards needs a new fixture, not a deleted assertion. Keep
integration coverage for distinct routes even when the code is shared. Never
weaken a check to make a refactor pass; undo or repair only your own batch.

Passing replay or mocked tests does not establish hardware, scientific, or visual
equivalence: qualify those changes with the project's own evidence.

## Evidence

- **Check the denominators.** Before claiming improvement, compare how many cases
  succeed and fail on each side. Pairing only the cases that work on both sides
  hides new crashes and newly broken tasks.
- **Separate the set you tuned on from the set you judge on.** A rehearsal or
  sample that guided the design will flatter it. Confirm on a task or case that
  was not used while designing.
- **Label evidence honestly.** Distinguish confirmed bugs (executed trace),
  source-supported traces (not executed), structural costs, and suspicions.
- **Report the unfinished.** A recorded backlog is not completed work, and a
  passing suite does not prove a whole-codebase result.

## Supporting procedures

- Lifecycle and concurrency analysis: [state-machines.md](references/state-machines.md);
  visual audits and coordinated repair: [state-chart-review.md](references/state-chart-review.md).
- Removing code, dependencies, records, or workspace artifacts:
  [safe-cleanup.md](references/safe-cleanup.md), read before any removal.
- Context hygiene for comments, docstrings, and agent instructions—pruning
  poisoned context, verifying authority claims, and fixing underlying
  workarounds: [comments.md](references/comments.md).
- Maintaining this skill itself: [design-notes.md](references/design-notes.md).

## Finish or continue

For focused implementation, finish when the named problem is resolved, affected
callers and docs are current, superseded paths are retired, and required checks
support the result. For read-only work, deliver the requested findings with their
evidence and coverage limits.

For a campaign, apply the completion test in
[whole-codebase.md](references/whole-codebase.md). A passing suite, improved sample
task, or finished local refactor is not permission to stop with substantial
authorized work remaining. Respect user stops and execution limits; report an
interrupted campaign as partial, with a resumable checkpoint.

Report what became easier, meaningful behavior changes, checks and their limits,
and unresolved work. Keep durable knowledge at its owner. The campaign's one
working checkpoint supports continuity; it does not justify a permanent tracking
framework or a collection of audit reports.
