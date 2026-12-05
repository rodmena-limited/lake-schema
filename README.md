# lake-schema

**Lake Kernel MOD-08: field-ID schema evolution validator.** `lake-schema` decides whether a schema change is safe for every object already written, and builds the plan for reading an old object under a newer schema.

Status: specification version 1.0 (5 December 2026). Nothing is implemented yet; this repository is where the module gets built.

## Start here

Read these in order. Together they are everything needed to build this module without the other teams.

| Step | Document | What it gives you |
| --- | --- | --- |
| 1 | [spec/PROJECT.md](spec/PROJECT.md) | What the lake kernel is for and how the 13 modules fit together |
| 2 | [spec/COMMON-CONTRACT.md](spec/COMMON-CONTRACT.md) | Rules every module obeys: system requirements, shared definitions, registries, CI gates. Binding |
| 3 | [spec/MODULE-SPEC.md](spec/MODULE-SPEC.md) | This module's wire layout, Python API, requirements and golden vectors. Binding |

## What to build

- One C11 library exposed to CPython 3.13 or later as one extension module. Suggested names: distribution `lake-schema`, import package `lake_schema`.
- The public API exactly as listed under "Python API" in the module specification.
- No file, socket or HTTP access, no threads, and no import or link of any other `lake-*` module (REQ-SYS-001, REQ-SYS-012). Shared algorithms are vendored and pinned by the vectors in the Common contract, section 3.
- Identical bytes on x86_64 and aarch64, and identical behaviour on default and free-threaded CPython builds (REQ-SYS-009, REQ-SYS-010).

## Where it fits

Tier 2: compression, deletes, schema change and batched reads. Read path, step 4 (Project). It is also called on every schema change.

- Logical type codes come from the Common contract, section 4.
- `datashard` supplies the `field_id` and `last_assigned_field_id` values.

## Definition of done

The module is done when it passes the five CI gates in the Common contract, section 6:

1. **Golden vectors:** output matches the frozen hex fixtures byte for byte on x86_64 and aarch64.
2. **Differential property tests:** at least 10,000 randomised inputs agree with a pure-Python reference model.
3. **Fuzzing under sanitisers:** every decode or deserialise entry point, under ASAN and UBSAN, with no leak, out-of-bounds access or undefined behaviour.
4. **Concurrency stress:** sixteen threads for 10 seconds, on the default and the free-threaded build.
5. **Integration scenarios:** every cross-module scenario that names this module.

Scenarios that name this module (Common contract, section 7):

- **I-5** Evolve: widen INT32 to INT64 and add a column, then query old objects.

## Open decisions

These design choices are written into the specification but still await the owner's confirmation. Build to the specification as written, and do not freeze fixtures that depend on one of them until it is closed.

| ID | Choice in the specification | Alternative under consideration |
| --- | --- | --- |
| D3 | DECIMAL precision is capped at 18 and schemas are flat. | 128-bit decimals and nested types, which need new codec and zone-map types. |
| D4 | Logical types include UINT32, UINT64, DATE and TIMESTAMP_MICROS; UINT32 widens to UINT64; columns can be dropped. | A smaller type set, or no drop. |

## Reference model

No reference model exists for this module yet. The acceptance cases in the module specification are the starting point; writing the pure-Python model is the first task for gate 2.

## Working rules

- **What is binding.** Wire layouts, requirement text, status names and golden vectors are normative. Sections titled Notes or Guidance are advice.
- **Cite requirement IDs.** Tests, commits and reviews refer to them, for example `REQ-SCH-001`.
- **Gaps and contradictions.** Open an issue in this repository with the requirement ID in the title. Do not patch the documents under `spec` locally; they are replaced as a whole when a new version is issued.
- **Shared definitions.** Payload types, stream kinds, logical types, hash bytes and predicate semantics change only in the Common contract, for every team at once.

## Suggested layout

This layout is a suggestion, not a requirement.

```
src/             C11 sources and headers
lake_schema/     CPython extension glue and the importable package
tests/golden/    frozen hex fixtures from the specification
tests/property/  differential tests against the reference model
fuzz/            one harness per decode or deserialise entry point
spec/            the hand-over documents and reference model
```

## Sibling repositories

| Module | Repository |
| --- | --- |
| MOD-01 | [lake-frame](https://github.com/rodmena-limited/lake-frame) |
| MOD-02 | [lake-zonemap](https://github.com/rodmena-limited/lake-zonemap) |
| MOD-03 | [lake-roaring](https://github.com/rodmena-limited/lake-roaring) |
| MOD-04 | [lake-codec](https://github.com/rodmena-limited/lake-codec) |
| MOD-05 | [lake-sketch](https://github.com/rodmena-limited/lake-sketch) |
| MOD-06 | [lake-fst](https://github.com/rodmena-limited/lake-fst) |
| MOD-07 | [lake-kmerge](https://github.com/rodmena-limited/lake-kmerge) |
| MOD-08 | [lake-schema](https://github.com/rodmena-limited/lake-schema) (this repository) |
| MOD-09 | [lake-compact](https://github.com/rodmena-limited/lake-compact) |
| MOD-10 | [lake-s3coalesce](https://github.com/rodmena-limited/lake-s3coalesce) |
| MOD-11 | [lake-s3writer](https://github.com/rodmena-limited/lake-s3writer) |
| `datashard` | [DataShard](https://github.com/rodmena-limited/DataShard) |
