# Find and clarify lifecycle state

Read this when behavior depends on history, ordering, asynchronous work, retries,
or persistence. An implicit state machine exists when allowed actions and outcomes
depend on a lifecycle that the code represents indirectly: spread across booleans,
null fields, effect callbacks, files, queues, or conventions.

The goal is to make valid transitions and their ownership understandable. That
does not require a state-machine library, a universal reducer, or an enum for
every boolean. Pure transformations need no invented lifecycle.

## Start from the declared invariants

Most projects already state their lifecycle contracts in their instructions,
design pages, or tests, for example:
- "a failed open leaves the current workspace intact";
- "stale async work cannot overwrite newer input";
- "undo restores content, selection, and derived state";
- "save is explicit".

Each is a state machine that comes with its own oracle. Before searching for
flags, list these rules and turn each into an event-sequence probe:
- an open that fails partway through an edit;
- a slow completion that lands after a newer request;
- an undo issued while a save is in flight;
- a retry after a partial write.

A violation of the project's own written rule is an indisputable finding, and the
probe becomes its regression test. Then extend the search to lifecycles nobody
wrote down.

## Find the real boundaries

Search the owners of important workflows for:
- status flags, nullable payloads, request IDs, and dirty/saved markers;
- locks, retries, timeouts, and cancellation;
- subscriptions, undo stacks, cache validity, and file-exists checks.

Trace initialization and every writer, including the error and cleanup paths.
Search hits and theoretical flag combinations are candidates, not bugs. Follow
the work from the initiating event through asynchronous preparation, commit, and
cleanup. A freshness guard established after file reading, imports, or other
awaited work protects only the later part of the operation.

Identify what the state belongs to: a document, request, session, job attempt,
artifact, candidate, or provider. Keep independent dimensions separate: a
document can be dirty while a save is in progress, and flattening the two into
one enum creates a new tangle. A derived property should have one identifiable
source, never a second copy mutated independently.

For each relevant lifecycle, capture:
- its source of truth, owner, initial state, and terminal or recoverable states;
- the payload each state requires and the invariants it must hold;
- events and their producers, guards, and effects, including persistence;
- which actor may commit, and the request, attempt, or version identity that
  binds the work;
- reset, cancellation, failure, retry, reload, and interruption behavior.

A compact table is usually enough:

| Current state | Event | Guard | Next state and effects | Owner and evidence |
| --- | --- | --- | --- | --- |
| … | … | … | … | source location and symbol |

Record what happens on unexpected events, not only the happy path. The table
describes current code until a proposed correction is marked as such. It is a
thinking tool; the durable artifact is the test described below.

## Prove reachability and consequences

For a suspected violation, write a concrete trace: initial values, ordered
events, actor and request versions, guards taken, the resulting state, and the
broken invariant. Read through the actual guards and scheduling, because a
combination the code cannot reach is not a defect. Reproduce it with a small
test when feasible; otherwise label the trace as source-supported but unexecuted.

Probe the cases relevant to this owner:
- An older completion arrives after a newer request, edit, reset, or unmount.
- Cancellation is requested, but the work still completes or has already committed.
- A retry reuses partial state, duplicates a side effect, or carries a different identity.
- Two actors pass the same guard before either commits; a single-threaded event
  loop can still interleave asynchronous work.
- Failure lands between an external effect and the record that acknowledges it.
- A restart sees partial output, stale metadata, or state from another version.
- Undo or redo restores content but leaves selection, derived state, or pending
  work bound to a different revision.

An enum or in-memory guard cannot provide exactly-once effects. Persistent
concurrent workflows may need transactions, conditional writes, idempotency keys,
or reconciliation at the real commit boundary. Keep an existing working
mechanism, and add only what the demonstrated failure requires.

## Choose the smallest useful representation

Use the model to improve ownership even when it finds no bug. Repeated transition
guards, copies of state mutated independently, and callers reconstructing the
same event order make a safe system expensive to change. Put each transition
decision and its invariants at one owner, and give callers meaningful operations.

The smallest representation that works is often enough:
- a derived value, an explicit argument or a centralized guard;
- an operation token, an immutable snapshot or a narrow transition function.

Use tagged variants when they clarify payload invariants, a reducer or table for
coupled transitions, and an existing state-machine framework only when its
capabilities earn their cost. Keep effects and their failure semantics visible. A
state label cannot make a multi-step operation atomic or stop a stale writer.

Example: a document has `revision` and `savedRevision`, and dirty state is derived
from their inequality.
- Saving captures the document identity, revision, and immutable contents.
- If an edit lands mid-save, completion acknowledges the snapshot it saved
  without marking the newer revision clean.
- Completion for another document cannot touch the current one.
- If saves overlap, the acknowledgement must reflect the snapshot actually
  persisted: ignoring an old UI callback does not stop an old write from
  overwriting newer storage. Serialize writes, or use storage version checks, as
  the real contract requires.

For scientific pipelines, separate execution completion, assessment, acceptance,
and scientific outcome when the domain does. A valid negative can be accepted
without becoming a positive. An output file can exist without being complete or
restart-compatible. Bind acceptance to the actual artifact and its context.

## Leave a test, not a diagram

The lasting artifact is an executable check at the owner. It covers:
- the legal transitions;
- the invariant;
- the competing order, failure, or recovery path that broke it.

Diagrams go stale with the next commit; a test that enumerates transitions fails
when the code drifts. Prefer controllable promises and events and explicit
clocks over real sleeps. Use property-based or model-based exploration when the
state space warrants it, without adding a dependency just for this. Root the
expected outcomes in the contract, so the test does not just restate the
implementation.

Put any lasting written invariant next to its owner or in an existing design
page. For a human review of a complex lifecycle, or a requested chart, use
[state-chart-review.md](state-chart-review.md).
