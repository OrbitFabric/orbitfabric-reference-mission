# Engineering Stories

OrbitFabric Engineering Stories are reproducible technical investigations built around real engineering questions.

They complement the Reference Mission tutorial rather than replace it. The Reference Mission provides a shared canonical mission model; each Engineering Story exercises a bounded mission model or mission slice against a concrete engineering problem, toolchain, runtime, or integration boundary.

Every Engineering Story has two required layers:

```text
Front Story
    Why does this matter?
    What problem did we explore?
    What did we learn?

Reference Project
    Can I inspect it?
    Can I run it?
    Can I reproduce the result?
```

A **Technical Deep Dive is optional**. It is added when the mechanics, ownership boundaries and retained evidence need a separate technical document rather than more weight in the narrative.

R1 uses Story + Technical Deep Dive + Reference Project. R2 intentionally uses Story + Reference Project: its exact schemas, source baselines, projection artifacts, runtime harness and evidence machinery already live in the executable package.

Most Stories use the canonical OrbitFabric Reference Mission as their upstream mission context. This keeps the examples connected to one coherent mission model instead of turning the repository into a collection of unrelated demos.

## R1 — One Mission Contract Across Flight and Ground

The first Engineering Story asks whether one mission-level semantic root can drive independently owned flight and ground engineering paths without forcing either side to adopt the other's implementation model.

The demonstrated vertical slice uses OrbitFabric, F Prime, and OpenC3 COSMOS around one real command-and-telemetry verification loop.

- [Read the R1 Engineering Story](r1-flight-ground/index.md)
- [Read the R1 Technical Deep Dive](r1-flight-ground/technical-deep-dive.md)
- [Inspect the accepted R1 Reference Project baseline](https://github.com/OrbitFabric/orbitfabric-reference-mission/tree/d66f6068235d425bdc2335d4b0cb09a58e70c1de/engineering-stories/01-one-contract-flight-ground/reference-project)

The executable project remains repository-side under `engineering-stories/01-one-contract-flight-ground/reference-project/`; the published Story and Deep Dive remain under `docs/`.

## R2 — One Intent, Two Executions

The second Engineering Story explores whether one unchanged mission intent can be projected into an independently owned FlatSat runtime, while distinguishing authorized invocation, controlled presentation, target-produced observations, and evidence-supported execution occurrences.

The published Front Story presents the engineering reasoning and the reproducible offline work; it **does not claim physical FlatSat execution**.

Current status:

- G0 offline contract and identity proof: **accepted / closed**;
- G1 offline PWNSAT projection lineage: **accepted / closed**;
- bounded runtime harness: **implemented and verified offline (33/33 runtime tests at the published offline baseline)**;
- physical FlatSat execution: **NOT RUN**, so no physical P1/P2 or accepted E1/E2 and no observed FlatSat multiplicity;
- final runtime phase acceptance: **pending physical evidence and a separate review**;
- publication model: **Front Story + Reference Project**; no separate Technical Deep Dive is required for the current R2 baseline.

The Front Story retains a commit-pinned Reference Project link as an archival publication checkpoint. For the maintained publication status and complete offline harness documentation, use the current Reference Project link below.

- [Read the R2 Front Story](r2-pwnsat/index.md)
- [Inspect the R2 Reference Project](https://github.com/OrbitFabric/orbitfabric-reference-mission/tree/main/engineering-stories/02-one-intent-two-executions/reference-project)
- [Read the PWNSAT Maintainer Review](https://github.com/OrbitFabric/orbitfabric-reference-mission/blob/main/engineering-stories/02-one-intent-two-executions/PWNSAT-MAINTAINER-REVIEW.md)

The Story explains why the current evidence is deliberately bounded. New external hardware evidence or maintainer corrections can be added later without rewriting the historical offline conclusions.

## R3: One Bit, Zero Telemetry, and an Unknown Command That Ran

The third Engineering Story follows an existing native EDS-cFS integration, including a real DDS/IDL generation failure, a command that ran without successful status telemetry, and an undefined Function Code that reached a valid typed handler.

The same mission meaning travels through explicit target representation, mission-owned identifier allocation, and native runtime dispatch. Each boundary remains separately responsible for what it accepts and what it guarantees.

The published product's historical P0-P3 native evidence is inspectable through retained source log excerpts, exact pinned references, causal controls and engineering diagrams. P3 is **accepted characterization**, not automatic rejection of unknown commands. The Story makes no claim of physical flight-hardware execution.

- [Read R3: One Bit, Zero Telemetry, and an Unknown Command That Ran](r3-eds-cfs/index.md)
- [Inspect R3 Technical Deep Dive](r3-eds-cfs/technical-deep-dive.md)
- [R3 native source and retained evidence index](https://github.com/OrbitFabric/orbitfabric-reference-mission/tree/main/engineering-stories/03-standards-backed-path-to-cfs)

## R4: SAFE Is Not Ready

The fourth Engineering Story examines what a spacecraft's reported SAFE mode and available telemetry can actually establish about thermal recovery. It combines OrbitFabric, OpenOBSW and OpenSVF in a collaborative host-SIL experiment using a dedicated synthetic thermal demonstrator, rather than a slice of the canonical Reference Mission.

The December 9, 2026 C+ rerun on OpenSVF v1.4.0 passed locally through the public CLI from a clean checkout; the original December 3 evidence is retained. It distinguishes a supported thermal violation, supported clearance and incomplete retained evidence, and demonstrates a separate later assessment after a native read-only observation request. Final maintainer source-level and editorial review approved publication on 24 December 2026; independent end-to-end reproduction of C+ is not claimed, and the result does not authorize SAFE exit or operational recovery.

- [Read the R4 Engineering Story](r4-safe-is-not-ready/index.md)
- [Inspect the R4 Technical Deep Dive](r4-safe-is-not-ready/technical-deep-dive.md)
- [Inspect the pinned executable Reference Project](https://github.com/OrbitFabric/spacecraft-recovery-evidence-poc/tree/358955540ccc86d1dee8d16fd62acba1a5a26dcf/experiments/g1)
