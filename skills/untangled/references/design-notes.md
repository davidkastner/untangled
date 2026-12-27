# Design rationale

Read when maintaining this skill, not as required context for a cleanup task.

The skill addresses cumulative change friction: individually reasonable additions
can make later work require more reading, edits, setup and verification. Its aim
is a coherent codebase that agents can navigate and change with trustworthy
feedback. Local cleanup is useful when it serves that outcome and preserves the
project's capabilities, domain correctness and evidence.

## Decisions to preserve

- **Code is context.** Names, types, schemas, assertions, and tests are
  executable context enforced by verification; comments, docstrings, and repo
  instruction files are unverified prose that silently decays. Treat unverified
  authority claims (`"per user request"`, `"do not touch"`, `"required for
  compat"`) as hypotheses to check against real contracts and history, and prune
  prose that cannot earn its keep.
- **Harden boundaries over defensive slop.** Parse and validate once at entry
  into strict internal types; fail loudly inside instead of accumulating silent
  fallbacks, speculative multi-shape coercions, dead knobs, or hollow tests.
- Diagnose decisions that change together and make their ownership clear. File,
  line, comment or special-case counts do not measure successful simplification.
- Discover lifecycles from declared invariants and actual event sequences, even
  when nobody has reported a bug. Models also reveal correct behavior whose
  ownership is unnecessarily difficult to understand or extend.
- Reproduce reachable failures at their owning boundary. A useful diagram
  explains the model; an event-sequence regression protects the behavior.
- Establish the integration baseline early and check coherent milestones. Preserve
  domain-specific scientific, numerical, visual and hardware evidence where the
  ordinary suite cannot establish equivalence.
- Choose representative rehearsal tasks before redesign. Compare successes and
  failures on both sides, and judge behavior changes on inputs not used to tune
  the design. A fixed task set measures benefit; it does not establish campaign
  coverage or completion.
- Give each enduring rule one home. Retire superseded paths and explanations
  together, while preserving unresolved requirements and unique evidence.
- Scope controls the work: broad campaigns cover significant capabilities and
  their interactions; focused and read-only requests remain focused and read-only.
  Parallel work, external issue creation and deployments require their own actual
  authorization. No mandatory multi-agent chain or state-machine framework is
  part of this skill.
- Keep the skill self-contained. Load the target project's contracts and checks;
  do not depend on a maintainer's other checkouts, private notes or installed skills.

## Sources and attribution

The bundled [MIT notice](../LICENSE) retains the upstream copyright and license.

- [caldoai/skills: untangle-codebase](https://github.com/caldoai/skills/blob/main/skills/untangle-codebase/SKILL.md)
  informs change coupling, hidden and unnecessary dependencies, and surplus
  machinery. Referenced source blob: `102ff57803e504876f6eb9b412e4eb0f6c576350`.
- [pstack/no-comments](https://github.com/cursor/plugins/blob/main/pstack/skills/no-comments/SKILL.md)
  and its [comment review agent](https://github.com/cursor/plugins/blob/main/pstack/agents/comment-sicko.md)
  inform scoped comment review and investigating a workaround before retiring its
  explanation. Referenced source blobs: `a07ce9dfc657bdf1b2bdf3f7619225e7faac091b`
  and `209e3704dfa75022060c936bd3f3362fa3bbe254`.
- [TypeScript's expected-error directives](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-3-9.html#-ts-expect-error-comments)
  illustrate why a suppression can protect a real contract rather than represent
  unnecessary clutter.
- MechanismAtlas design work informs domain ownership, explicit artifact identity,
  preservation of scientific evidence, cheap feedback and proportionate tooling.
  The skill applies those principles without imposing one project's scientific
  model, file layout or compatibility policy on another.

## The intended balance

**Campaign depth needs an execution contract.** A collection of good design
principles can still produce a superficial run if "inspected" has no evidential
meaning and a few improved sample tasks permit stopping. The campaign reference
defines investigation depth, returns each completed batch to the remaining work,
and separates completed scope from an interrupted run. Keep those rules in one
home rather than adding repeated demands to "be thorough." Do not substitute a
minimum duration, edit quota, or mandatory delegation for evidence of depth.

**Instructions should expose the next decision.** The entrypoint selects scope
and owns the change loop; the campaign reference owns coverage and continuity;
specialized references own their procedures. Resolve conflicting stopping rules
and ambiguous verbs in place. A working checkpoint is allowed for continuity,
while a permanent reporting system must earn its cost separately.

**Comments must earn their keep without erasing real rationale.** Unverified
prose is a context-poisoning vector—especially comments and agent instructions
that assert false authority or bake in decaying assumptions. Moving enforceable
facts into code, types, and tests eliminates that rot, while genuinely
non-derivable context (scientific invariants, units, verified external quirks
with provenance, deliberate tradeoffs) remains essential.

**Agility has observable consequences.** A typical change should require less
context, fewer coordinated decisions, and faster useful feedback. Smaller source
and fewer files can accompany that improvement but cannot establish it.

**Explicit state earns its cost at a real boundary.** A lifecycle can become safer
with an operation identity or a single derived property. Formal state machines
help when they clarify coupled transitions; they can also become unnecessary
machinery. Reachable traces distinguish actual failures from imagined combinations.

**Retention and tidiness are different judgments.** Remove established debris;
preserve unique work and evidence. Do not turn uncertainty into permission to delete
or an obligation to archive everything. Fix recurring clutter at its producer when
that is within scope.

**Scope supplies the stopping condition.** A broad request covers the whole
codebase; a local success is a milestone rather than completion. Finish the
requested work and verify its integrated result, with explicit coverage and
representative agent tasks. Preserve one compact working checkpoint when continuity
requires it. Do not expand indefinitely, mistake a documented backlog for completed
work, or introduce permanent process merely to enforce these principles.
