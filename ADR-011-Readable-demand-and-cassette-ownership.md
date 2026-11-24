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
- Keep demand that arrives during a live borrowed cassette pending until release and publication of the next cassette.
- Keep `BORROWED` and `OWNED` lifetime contracts explicit.
- Map natural `DESTROYED` to `push(null)` only after publishable data is handled; propagate failures as stream errors.

The invariant is accepted for the experiment. The exact pending-demand mechanism remains open.

## Rationale

Stream demand and shared-memory ownership are independent. Treating either one as a substitute for the other causes duplication, deadlock, or a busy loop.

## Consequences

- Re-entrant `_read()`, delayed release, duplicate prevention, EOF, early destroy, and worker failure need dedicated tests.
- The removed worker startup notification was invalid because it did not transfer ownership.
- The intermittent normalization failure remains a separate defect.

## Status

Proposed.
