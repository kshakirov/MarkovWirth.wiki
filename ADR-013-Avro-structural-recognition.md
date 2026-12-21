# ADR-013 — Avro structural recognition and deferred interpretation

[Русская версия](ADR-013-Avro-structural-recognition-RU) · [Engineering Decisions](Engineering-Decisions)

## Context

The Avro experiment reuses the cassette model to index field boundaries and lets consumers decode only the fields they request.

## Decision

Split processing into structural recognition of the byte stream and semantic interpretation of selected values. Interpret a value during recognition only when its value is needed to locate an element boundary.

Before reading the stream, parse the JSON schema with `JSON.parse()`. Traverse the schema recursively in field order with one running atom counter. Produce a linear type array, a mapping from field paths to atom ordinals, and ordinal intervals for composite terms.

The execution automaton walks the type array and dispatches to primitive recognizers over the input stream. Each completed atom contributes a half-open byte range `[start, end)`. The first primitive is `INT`. Its boundary can be found from the continuation bits without decoding the Varint value or applying ZigZag.

The cassette contains a data area and a linear coordinate table. A single `-1` marks the end of each root record. For nested records in this stage, the schema determines nesting statically, so the table needs no nesting markers.

Resolve each requested field path to its atom ordinal before processing the cassette. Given a root record’s table position and the ordinal, the consumer can address the coordinate pair directly and decode the corresponding bytes.

## Rationale

Static schema preparation keeps name lookup, tree traversal, and nesting resolution out of the hot path. Structural recognition and value interpretation can evolve independently.

## Consequences

This stage covers primitive types and compositions of non-recursive records. Arrays, maps, unions, and recursive schemas remain research topics.

Implementation order:

1. Primitive `INT` recognizer.
2. Execution automaton with a manually specified type array.
3. JSON schema linearizer.
4. Static field path resolution to atom ordinals.
5. Independent value interpreter using the coordinate table.

## Status

Accepted for the current experimental stage.
