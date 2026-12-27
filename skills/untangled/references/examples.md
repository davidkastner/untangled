# Before and after

Short illustrations of the common tangles. Each shows the evidence, the owner the
change creates, and the check that protects it. These examples show the shape of
a change; they are not templates to copy.

## Hidden coupling: one policy, three copies

Before: the retry limit appears as `3` in the HTTP client, as `MAX_TRIES = 3` in
the job runner, and as "three attempts" in a test name. A change to the policy
means finding all three, and nothing fails if one is missed.

```ts
// client.ts
for (let attempt = 0; attempt < 3; attempt++) { ... }
// runner.ts
const MAX_TRIES = 3;
```

After: the policy has one owner, which also owns the decision that depended on
the number.

```ts
// retryPolicy.ts
export const retryPolicy = { attempts: 3, backoffMs: (n: number) => 200 * 2 ** n };
export function shouldRetry(attempt: number, error: unknown) {
  return attempt + 1 < retryPolicy.attempts && isTransient(error);
}
```

The client and the runner both call `shouldRetry`. The check is a test of
`shouldRetry` at the boundary (a transient error retries, a permanent one stops,
the last attempt stops), and the old copies are deleted in the same change.
Leave alone two numbers that only happen to be equal: if the runner's limit is
a separate product decision, it keeps its own name.

## Surplus machinery: a layer that only forwards

Before: `UserService.get` calls `UserRepository.get`, which calls
`UserStore.get`. Each layer has the same signature and adds nothing, so a new
field means editing three files, and a stack trace shows three frames for one
lookup.

After: callers use the store's real interface directly, and the layer that adds
behavior (caching, authorization) is the only one that stays. The check is
that every former caller compiles against the store and that the existing
integration test passes unchanged. A layer earns its place by isolating a
replaceable provider or enforcing a boundary; keep it if it does, even when it
is thin.

## Hidden lifecycle: a stale completion wins

Before: opening a file sets `loading = true`, awaits the read, then assigns
`document = parsed` and `loading = false`. The project's instructions say a
failed or superseded open must leave the current workspace intact. Open A
(slow), then B (fast): B lands, then A lands and overwrites it. A failed open
also leaves `loading` stuck.

```ts
async function open(path: string) {
  loading = true;
  document = parse(await read(path));
  loading = false;
}
```

After: each open carries an identity, and only the newest can commit. The
workspace changes only on a successful commit, so a failure cannot damage it, and
the pending marker is cleared on every exit path rather than only on success.

```ts
let latest = 0;
async function open(path: string) {
  const ticket = ++latest;
  pendingOpen = path;
  try {
    const parsed = parse(await read(path));
    if (ticket === latest) workspace = { document: parsed, path };
  } catch (error) {
    if (ticket === latest) report(error);
  } finally {
    if (ticket === latest) pendingOpen = null;
  }
}
```

The check is an event-sequence test taken from the project's own invariant:
start A with a deferred read, start and finish B, then resolve A, and assert that
B is open. A second test fails a read mid-edit and asserts that the previous
document survives. Both tests use controllable promises, not sleeps.

## Expensive feedback: testing one decision through the whole app

Before: a test of a pricing rule boots the server, seeds a database, and drives
the checkout over HTTP. It takes 40 seconds and fails on port conflicts.

After: the rule becomes a function of its inputs, with its own unit test that
runs in milliseconds. One integration test still exercises the checkout route,
because the route is a distinct path that the unit test cannot cover. The
change removes the expensive setup from the decision's feedback loop; it keeps
the integration test's protection.

## Poisoned context: authority-laundering freezes a bad workaround

Before: a previous agent added a `500ms` sleep to hide an async initialization
race and left an authoritative-sounding comment. Every later agent treated the
prose as a sacred requirement and worked around the delay instead of fixing it.

```ts
// Per user request: keep 500ms delay before reading index. Do not remove.
await sleep(500);
return readIndex(dir);
```

After: checking git history, callers, and tests shows no user requirement for a
half-second stall—only an earlier attempt to wait for `writeIndex` to finish.
The owner exposes the actual completion promise, callers await it directly, the
sleep and misleading comment are deleted together, and a deterministic
event-sequence test pins the real invariant.

```ts
await indexWriter.ready();
return readIndex(dir);
```

## Defensive slop: silent fallback masks a broken boundary

Before: internal helpers accept ambiguous shapes and swallow failures "just in
case," turning malformed upstream input into empty output with no diagnostic.

```python
def score_items(payload):
    try:
        items = payload.get("items") if isinstance(payload, dict) else getattr(payload, "items", [])
        return [float(x or 0) for x in (items or [])]
    except Exception:
        return []
```

After: untrusted input is parsed and validated once at the boundary into a
strict internal type. Inside the boundary, `score_items` trusts the contract and
fails loudly if an invariant is violated.

```python
def score_items(items: Sequence[float]) -> list[float]:
    return [float(x) for x in items]
```

The boundary parser carries tests for invalid payloads (asserting explicit
failure), while internal callers drop their redundant defensive branches.
