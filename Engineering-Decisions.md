# Engineering Decisions

[Русская версия](Engineering-Decisions-RU) · [Home](Home)

This is the central ADR registry. It records the documents as they exist; it does not silently repair numbering or upgrade an experiment into an accepted decision.

| ADR | Topic | Recorded status | Registry note |
|---|---|---|---|
| 001 / 003 | Raw byte core | Accepted | The file is named `ADR-001`, while its heading says `ADR-003`; numbering needs an explicit future decision. |
| 002–004 | — | Missing | No ADR documents are present. Numbers are left untouched. |
| 005 | Basic Markov parser stabilization | Accepted baseline | Historical implementation baseline. |
| 006 | Wirth–Markov interface mismatch | Under consideration | Proposed contract from an older prototype. |
| 007 | Irreducible quote trap and return unification | Accepted for implementation | Historical interface decision. |
| 008 | First working Wirth–Markov approximation | Accepted and recorded | Session/result record; contains follow-up work. |
| 009 | Static cassette and aligned bounds | Accepted for implementation | Target design preceding ADR-010. |
| 010 | Heap allocation removal and stationary cassette | Accepted and implemented | Recorded as implemented in the Markov core. |
| [011](ADR-011-Readable-demand-and-cassette-ownership) | Readable demand and cassette ownership | Accepted | Two-phase `_read()` loop and combined `OWNED`/`BORROWED` publication verified experimentally. |
| [013](ADR-013-Avro-structural-recognition) | Avro structural recognition and deferred interpretation | Accepted for the current experimental stage | Primitive types and non-recursive records. |

The historical ADR files live in [`docs/adr`](https://github.com/kshakirov/MarkovWirth/tree/dev-1/docs/adr). Their language and format are inconsistent; the registry exposes that debt instead of rewriting history.

## ADR format for new decisions

```markdown
# ADR-NNN — Title

## Context
## Decision
## Rationale
## Consequences
## Status
```

New decisions are published in paired English and Russian versions with identical number, status, and technical meaning.
