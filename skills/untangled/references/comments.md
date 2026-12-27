# Remove useless comments and fix underlying workarounds

Read for a dedicated comment sweep or when comments explain patches, suppressions,
ordering requirements, or other surprises in code being untangled. A comment can
teach the next agent to copy a workaround instead of fixing its cause. Inspect the
decision it normalizes; deleting its prose alone does not improve that decision.

Use the user's files, diff, or subsystem. An overall untangling task includes
comment review in its selected batches; a targeted edit does not justify a global
sweep. Respect a comments-only request: report needed implementation changes instead
of making them. Existing user edits and generated/vendor code keep their normal
ownership protections.

## Decide what the comment is doing

Read the surrounding implementation, callers, and relevant tests. A search for
`TODO`, `FIXME`, `HACK`, `temporary`, `IMPORTANT`, or `do not remove` finds leads,
not verdicts. Use language-aware inspection; do not remove comment-like text from
strings, templates, examples, or embedded source with a blanket regex.

| Role | Treatment |
| --- | --- |
| Narrates obvious syntax, repeats a name, banners a trivial block, or recounts a past editing session | Remove. If the code is hard to follow, improve names or local control flow rather than narrating each line. |
| Stale claim, completed TODO, or abandoned commented-out implementation | Verify current behavior and relevance, then remove or correct. Unfinished work or a still-valid constraint must not disappear with its label. |
| Explains an awkward convention or workaround in owned code | Find the requirement and its owner. Replace the underlying workaround when justified; remove its comment when the replacement is verified. |
| Explains an external platform, dependency, protocol, or compatibility constraint | Check the claim against relevant source, tests, history, or authoritative documentation. Retain a concise, specific explanation while the constraint applies. |
| Defines a public contract, non-obvious algorithm, scientific assumption, units, invariant, ordering, or deliberate tradeoff | Keep the information needed to change the code safely. Improve clarity if useful; internally owned code can still need rationale that names and types cannot express. |
| Changes compilation, typing, linting, formatting, coverage, packaging, or execution | Treat as a functional directive, not expendable prose. Understand the consumer and verify the effect of changing it. |
| Legal/license/attribution notice or required generated-file marker | Preserve and follow its owning process. |

Neither length nor the word "why" makes a comment useful. A long explanation may
contain essential mathematical or scientific reasoning; a short "browser quirk"
may be an unsupported excuse. Avoid deleting useful internal rationale merely
because we could change the implementation. Also avoid preserving a workaround
merely because its comment sounds authoritative.

## Resolve an owned workaround at its source

Establish what fails without it and why the ordinary path cannot meet the actual
requirement. Follow the relevant data/control flow rather than accepting the
comment's diagnosis. Existing tests, history, or a small reproduction may settle
this; do not turn every comment into an expensive investigation.

Prefer correcting the owning interface, representation, lifecycle, or dependency
use. Examples: replace a guessed readiness delay with the actual completion signal;
name a domain decision instead of passing an unexplained boolean; make callers use
the real supported API instead of repeating local bypasses. Search the authorized
scope for copies of the same workaround, including copies without the comment.
Migrate those callers as one coherent change when justified. A new wrapper, retry,
suppression, or guard that conceals the same failure is not a root-cause fix.

Remove the obsolete comment and workaround together after behavior is protected.
If a meaningful invariant can be expressed more reliably with a type, boundary
check, or focused behavioral test, use the cheapest effective existing mechanism.
Do not add a custom lint rule, global gate, or framework for a single comment. An
executable check may enforce a constraint while a short comment still explains its
origin; do not force that rationale out of the code.

If the cause lies outside the authorized scope, evidence is insufficient, or the
workaround remains necessary, leave a factual explanation at its owner and report
the concrete remaining issue. Remove redundant copies only after the surviving
owner is discoverable. Never imply the problem is fixed because its warning,
TODO, or suppression disappeared. Do not move every deleted comment into a new
debt document; preserve only obligations or reasoning with continuing value in
their existing home.

## Check directives and suppressions separately

Understand the exact diagnostic or tool behavior before changing `eslint-disable`,
`@ts-ignore`, `@ts-expect-error`, `type: ignore`, `noqa`, or similar directives.
Correct the underlying typing, API use, or behavior where possible, then remove the
obsolete suppression. Do not hide the diagnostic using `any`, unsafe casts,
weakened configuration, disabled tests, or a broader suppression elsewhere.

An expected type error can be an assertion in a negative type test. A narrow
suppression may document a verified upstream typing/tool defect or intentional
unsupported-input test. Assess these uses against the actual contract and run the
relevant checker; do not delete them merely because they silence an error.
Likewise preserve meaningful docstring/JSDoc contracts, generated documentation,
type annotations in comments, shebangs, encoding declarations, optimizer hints,
and other consumed metadata unless their role has been accounted for.

## Verify the change, not the deletion total

For ordinary prose removal, review the diff and remaining explanation; do not add
tests that assert comment absence. For directive changes, run the affected tool.
For root-cause fixes, demonstrate the relevant behavior and regression protection
through the normal application path. Check that useful comments still describe the
actual code and that callers no longer depend on the retired workaround.

Report which recurring confusion or workaround was eliminated, what important
constraints remain, checks performed, and any specific unresolved issue. Avoid
per-comment paperwork or a deletion quota.
