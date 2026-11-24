# Architecture

[Русская версия](Architecture-RU) · [Home](Home)

## Current direction

```text
Source → Cassette → Wirth/Markov FSM → Structural Tape → Consumer
```

- **Source** supplies bytes independently of parsing. File is live; TCP, HTTP, and memory sources are planned composition points.
- **Cassette** owns shared memory, synchronization, lifetime, and backpressure.
- **Wirth/Markov FSM** performs format-specific structural parsing.
- **Structural Tape** stores coordinates and row boundaries instead of materialized objects.
- **Consumer** adapts structural output to an async generator, Node.js `Readable`, Avro, or another downstream pipeline.

## Live experiment

The current experiment uses a worker that reads a file synchronously into shared memory and publishes a byte cassette plus an index tape. The main-thread reader exposes borrowed shared-memory batches and, where cassette boundaries split a record, materialized owned data.

The `Readable` adapter is not finished. Demand, cassette ownership, release, EOF, cancellation, and worker errors are being separated into an explicit protocol. See [ADR-011](ADR-011-Readable-demand-and-cassette-ownership).

## Contract boundary

Architecture pages describe what is live or intentionally being built. Unaccepted mechanisms belong to [Research](Research); reasons and consequences of accepted or proposed choices belong to [Engineering Decisions](Engineering-Decisions).
