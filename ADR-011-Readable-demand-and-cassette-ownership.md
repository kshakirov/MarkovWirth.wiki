# ADR-011 — Readable demand and cassette ownership

[Русская версия](ADR-011-Readable-demand-and-cassette-ownership-RU) · [Decision registry](Engineering-Decisions)

## Context

The worker publishes borrowed views over shared bytes and a structural tape. Node.js may invoke `_read()` again from inside `push()`, before the consumer calls `releaseCassette()` for the cassette just published.

Experiments established that `MAIN_TURN` says who owns shared memory, but not whether the cassette was already pushed. A repeated `_read()` therefore duplicated the same cassette. Suppressing the duplicate and returning without arranging a future `push()` stalled the stream. Pushing a dummy chunk instead created a hot loop. A separate startup defect notified the reader without transferring ownership and produced an empty cassette.

## Decision

- Model the adapter as separate demand and ownership state machines.
- Notify only when ownership is transferred to the other side.
- Reload and validate cassette state after every `Atomics.waitAsync()` wake-up.
- Push each borrowed cassette at most once.
- Keep demand inside the same live `_read()` call: first wait for release (`MAIN_TURN` changes), continue the state loop, then wait for the next worker publication (`WORKER_TURN` changes).
- Keep `BORROWED` and `OWNED` lifetime contracts explicit.
- When one worker cassette produces both payloads, mark it claimed before the first `push()`, publish prepared `OWNED`, then `BORROWED`. Re-entrant `_read()` therefore waits instead of processing that cassette again.
- Map natural `DESTROYED` to `push(null)` only after publishable data is handled; propagate failures as stream errors.

The consumer releases shared memory only for `BORROWED`. A real `push()` or `push(null)` ends the current `_read()` state loop.

## Rationale

Stream demand and shared-memory ownership are independent. Treating either one as a substitute for the other causes duplication, deadlock, or a busy loop.

## Consequences

- Re-entrant `_read()`, delayed release, duplicate prevention, EOF, early destroy, and worker failure need dedicated tests.
- The removed worker startup notification was invalid because it did not transfer ownership.
- The intermittent normalization failure remains a separate defect.

## Status

Accepted and experimentally implemented. The full run published five `OWNED` rows and seven `BORROWED` cassettes, survived re-entrant `_read()`, reached `DESTROYED`, and exited normally. Handling the return value of multiple `push()` calls remains follow-up work.
