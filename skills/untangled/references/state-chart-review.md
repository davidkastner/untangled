# Visual lifecycle review and verified repair

Use for a requested state-chart audit or when cross-layer interactions are too
difficult to assess from a compact transition table. Apply the lifecycle analysis
in [state-machines.md](state-machines.md); the chart is an evidence-linked view of
the inspected code, not a specification invented from what the app should do.

## Select and bound the feature

Use the user's feature when one is specified. Otherwise, select an important
workflow with demonstrated branching, asynchronous work, retries, persistence, or
unclear ownership. In a broad campaign, draw from its lifecycle discovery. Explain
the choice briefly. State count alone measures neither risk nor maintenance cost,
and there is no need to enumerate the entire repository just to select a useful
feature.

Trace the relevant layers from initiating event to durable effect and recovery:
UI, client state, API, domain logic, workers, storage, or external services as
actually present. Include guards, errors, retries, cancellation, and restart paths.
Do not invent a server for a local application or omit persistence from a server
workflow merely because the UI diagram looks complete.

Record the inspected scope and source revision, including relevant working-tree
changes. Make omitted layers, unknown external behavior, and unresolved assumptions
visible. File/line locations should include the symbol and enough context to stay
useful when lines move. Do not include secrets or private payloads in the chart.

## Make the chart readable and evidential

Use meaningful states, hierarchy, and separate lanes for independent lifecycles
or actors. Do not expand every combination of independent flags into a giant
machine. Label transitions with the triggering event, relevant guard, and effect;
show which owner commits state and what request/version identity binds the work.

For a requested single HTML page, produce one self-contained artifact with a
readable overview, a legend, numbered findings, and source/evidence details below
or in expandable panels. A one-screen overview can link to detailed subflows;
do not shrink an exhaustive graph until its labels are unreadable or silently
discard states to meet the viewport constraint. Use textual labels as well as
color. Inspect the rendered artifact when a renderer is available and disclose
any missing visual verification. No deployment or new dashboard framework is needed.

Use a clear legend:

| Status | Meaning |
| --- | --- |
| Normal edge | Observed permitted transition, including legitimate failure or refusal |
| Red numbered finding | Reachable invariant violation supported by an exact source trace or reproduction; label which evidence exists |
| Amber question | Suspected violation whose reachability, requirement, or external behavior is unresolved |
| Unknown boundary | Uninspected or externally controlled behavior; no completeness claim |

Each finding needs a stable ID, affected owner and file/line, violated contract,
concrete event sequence, consequence, and evidence status. For concurrency, show
the competing actor/request versions and event order: individually valid arrows
can compose into an invalid execution. Also examine missing transitions, stuck
states, and lost recovery paths; not every lifecycle defect is an illegal edge.
Never color an expected error red merely because it is an unsuccessful outcome.

## Reproduce without changing the target

A read-only audit remains read-only. Put requested reproduction scripts, chart
files, and disposable data in temporary space or an explicitly requested output
location. Inspect commands before running them: a test can write into the repo,
touch live data, submit jobs, or send messages. Use isolated copies and controlled
fixtures for those cases; respect the project's execution limits. An audit is not
authorization to fix code or exercise live external effects.

Prefer deterministic events, deferred completions, test clocks, and isolated
storage to timing-dependent sleeps. Record the actual command, observed failure,
and environment/scope of the reproduction. A simulation of a provider establishes
the simulated contract, not that provider's production behavior. If execution is
unavailable, label the source-supported trace or hypothesis accordingly.

## Repair only when implementation is authorized

Keep the original chart and finding IDs before changing the code. Group findings
by common root cause, state owner, invariant, and shared interfaces. File overlap
is one conflict signal; separate files can still modify the same lifecycle,
database schema, event protocol, generated source, or fixture. Fix a common cause
once rather than assigning each red arrow a separate patch.

Parallel agents and separate worktrees are optional, only when authorized and
permitted by the project. A repository may require working alone or using its
primary checkout. For genuinely independent groups, establish a common baseline
and explicit ownership. Sequence groups that change shared contracts, or settle
the shared change before parallel work. Worktrees isolate files, not shared test
databases, caches, ports, external services, or running jobs.

For each group, establish a focused regression that fails for the identified
reason before the fix and passes afterward. Change the owning mechanism, preserve
the public/domain contract, and hand back the patch, test command and output,
and any remaining uncertainty. If a necessary execution cannot be performed,
report the fix as unverified; do not substitute an expected result for evidence.

Review each patch and its evidence before integration. Reconcile interactions and
run the relevant cross-group checks on the actual combined code, not only in
separate worktrees. Complete the user-requested and project-required broader suite
within authorized resource limits; report failures, timeouts, and unavailable
checks. Parallel green results do not establish integrated correctness. Commit,
push, merge a shared branch, or release only with the applicable authorization.

## Preserve the before/after account

Redraw from the resulting code using the same scope and stable finding IDs. When
requested, show before and after side by side with readable detail views. A finding
becomes verified fixed only when the behavior and required checks support that
status. Do not make the chart green by removing an edge, relabeling a requirement,
narrowing coverage, or dropping an unreproduced finding without new evidence.

Distinguish fixed, implemented but unverified, unresolved, and disproved findings.
Keep confirmed unresolved problems red; retain amber for open hypotheses. Give
each remaining item its actual blocker and next action, identifying user decisions
only when one is really needed. A chart with no confirmed red findings is not proof
that the application has no bugs.

Deliver the requested artifact and a concise account of changes, verification,
remaining findings, and coverage limits. The chart is a review aid for this
moment; each fixed finding's event-sequence test at its owner is what keeps it
fixed. Do not install a permanent state-chart reporting process unless requested.
