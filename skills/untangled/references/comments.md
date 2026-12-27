# Context hygiene: audit comments, docstrings, and instructions

Read during every untangling batch that touches prose, during whole-codebase
campaigns, or for a dedicated comment and context sweep.

**Code is context.** Names, types, schemas, assertions, and tests are executable
context—compilers and tests keep them true. Comments, docstrings, and repo
instruction files (`AGENTS.md`, `CLAUDE.md`, rules files) are unverified prose:
they do not fail CI when code moves, they compete for an agent's attention, and
when they rot or assert false authority they actively **poison the context** of
every future session.

Default to pruning: **every comment must earn its keep.** Remove any comment
that is not essential, does not carry crucial non-derivable context, or is likely
to mislead as the codebase evolves. A comment can also teach the next agent to
copy a workaround instead of fixing its cause—always inspect the underlying
decision before deciding what survives.

Use the user's files, diff, or subsystem. Whole-codebase campaigns include
context hygiene across touched modules and repo-level instruction files; a
targeted edit audits the files it touches without triggering an unrelated global
sweep. Respect a read-only or comments-only request: report needed code changes
instead of making them. Existing user edits and generated/vendor code keep their
normal ownership protections.

## Decide what the comment is doing

Read the surrounding implementation, callers, tests, and—when a comment asserts
a mysterious requirement—git history. A search for `TODO`, `FIXME`, `HACK`,
`temporary`, `IMPORTANT`, `do not`, `user request`, `legacy`, `compat`, or
`intentional` finds leads, not verdicts. Use language-aware inspection; never
strip comment-like text from strings, templates, examples, or embedded source
with a blanket regex.

| Role | Treatment |
| --- | --- |
| **Unverified authority claim / deference trap** (`"per user request"`, `"do not touch"`, `"required for backwards compatibility"`, `"intentional"`, `"kept for safety"`, `"critical"`) | Treat as a **hypothesis, not an invariant**. Future agents blindly defer to authoritative prose and route around broken code forever. Check actual callers, public contracts, tests, and git history. If the constraint is real, anchor it in a test or replace the vague claim with the exact verifiable contract/provenance; if stale or unfounded, fix the underlying code and delete the trap. |
| **Decaying assumption or point-in-time claim** (`"only called by X"`, `"always sorted"`, `"currently supports only Y"`, `"for performance"`, `"thread-safe because..."`) | High poisoning risk: the moment a caller or layout changes, the prose becomes a silent lie. If the invariant matters, enforce it with a type, assertion, or test and delete the prose; otherwise remove it. |
| **Session-history residue, narration, or banners** (`"fixed bug where..."`, `"changed from A to B"`, `"updated per review"`, obvious syntax narration, section banners) | Remove. History belongs in git commits; readability belongs in clear names and control flow. |
| **Stale claim, completed TODO, or commented-out code** | Verify current behavior and relevance, then remove or correct. Unfinished obligations or still-valid constraints must not disappear with their label. |
| **Explains an awkward convention or workaround in owned code** | Find the requirement and its owner. Replace the underlying workaround when justified; retire the workaround and its comment together when verified. |
| **External platform, dependency, protocol, or compatibility constraint** | Verify against source, tests, history, or authoritative documentation. Keep concise and include concrete provenance (specific spec, upstream bug, or observable behavior) so future agents know when it expires. |
| **Crucial non-derivable domain rationale** (public contract, non-obvious algorithm, scientific/mathematical assumption, units, invariant, ordering, deliberate tradeoff) | Keep and sharpen. Internally owned code can still need essential rationale that names and types cannot express—make it factual, durable, and free of session assumptions. |
| **Functional directive** (compilation, typing, linting, formatting, coverage, packaging, execution) | Treat as executable configuration, not expendable prose. Understand its consumer and verify the effect of changing it. |
| **Legal/license/attribution notice or required generated-file marker** | Preserve and follow its owning process. |

Neither length nor the word "why" makes a comment useful. A concise formula or
unit assumption can be indispensable; a confident `"per user request"` or
`"browser quirk"` may be an obsolete guess that locks in slop for years. Do not
delete crucial scientific, mathematical, or external-boundary rationale merely
to lower comment counts—and never preserve bad code or misleading prose merely
because a comment sounds authoritative.

## Audit repo-level agent instructions

Apply the exact same context-poisoning test to `AGENTS.md`, `CLAUDE.md`, rules
files, and developer docs during campaigns or when touched work contradicts
them. Repo instructions sit at the top of every future session's context window,
so a single stale rule does far more damage than a bad inline comment:

- Verify `"never modify X"`, `"always do Y"`, and architecture maps against the
  actual codebase, callers, and tests.
- Retire rules that were added as band-aids for bugs that have since been fixed,
  or replace prose reminders with an enforceable boundary check or test at the
  owner.
- Remove task-specific history, obsolete migration notes, and duplicated rules
  that compete with the code or README.
- Keep only current, repo-wide contracts and non-obvious operational commands
  that a fresh agent genuinely cannot infer from the repository itself.

## Resolve an owned workaround at its source

Establish what fails without the workaround and why the ordinary path cannot
meet the actual requirement. Follow the relevant data/control flow rather than
accepting the comment's diagnosis. Existing tests, git history, or a small
reproduction usually settle this; do not turn every comment into an expensive
investigation.

Prefer correcting the owning interface, representation, lifecycle, or dependency
use. Examples: replace a guessed readiness delay with the actual completion
signal; name a domain decision instead of passing an unexplained boolean; make
callers use the real supported API instead of repeating local bypasses. Search
the authorized scope for copies of the same workaround, including copies without
the comment. Migrate those callers as one coherent change when justified. A new
wrapper, retry, suppression, or guard that conceals the same failure is not a
root-cause fix.

Remove the obsolete comment and workaround together after behavior is protected.
If a meaningful invariant can be expressed more reliably with a type, boundary
check, or focused behavioral test, use the cheapest effective existing mechanism.
Do not add a custom lint rule, global gate, or framework for a single comment.
An executable check may enforce a constraint while a short comment still explains
its external or scientific origin; do not force genuinely non-derivable
rationale out of the code.

If the cause lies outside the authorized scope, evidence is insufficient, or the
workaround remains necessary, leave a factual, provenance-backed explanation at
its owner and report the concrete remaining issue. Remove redundant copies only
after the surviving owner is discoverable. Never imply a problem is fixed
because its warning, TODO, or suppression disappeared. Do not move every deleted
comment into a new debt document; preserve only obligations or reasoning with
continuing value in their existing home.

## Check directives and suppressions separately

Understand the exact diagnostic or tool behavior before changing `eslint-disable`,
`@ts-ignore`, `@ts-expect-error`, `type: ignore`, `noqa`, or similar directives.
Correct the underlying typing, API use, or behavior where possible, then remove
the obsolete suppression. Do not hide the diagnostic using `any`, unsafe casts,
weakened configuration, disabled tests, or a broader suppression elsewhere.

An expected type error can be an assertion in a negative type test. A narrow
suppression may document a verified upstream typing/tool defect or intentional
unsupported-input test. Assess these uses against the actual contract and run
the relevant checker; do not delete them merely because they silence an error.
Likewise preserve meaningful docstring/JSDoc contracts, generated documentation,
type annotations in comments, shebangs, encoding declarations, optimizer hints,
and other consumed metadata unless their role has been accounted for.

## Verify the change, not the deletion total

For prose cleanup, review the diff and every surviving comment to confirm it is
accurate, essential, and non-poisoning; do not add tests that assert comment
absence. For directive changes, run the affected tool. For root-cause fixes,
demonstrate the relevant behavior and regression protection through the normal
application path. Check that callers no longer depend on retired workarounds and
that surviving docs and instructions match the live code.

Report which poisoned assumptions, false authority claims, or workarounds were
eliminated, what real constraints remain, checks performed, and any specific
unresolved issue. Avoid per-comment paperwork or a deletion quota.
