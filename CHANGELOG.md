# Changelog

All notable changes to this repository are documented here. Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versioning is semantic: the major version changes when a layer, a trust mechanism, a pipeline stage or a topology is added, removed or reordered, the minor version when substantive architectural content is added, and the patch version for corrections that do not change meaning.

## [Unreleased]

### Changed

- Licence switched from MIT to Apache-2.0 (CR-046).

## [0.3.0] - 2026-11-05

### Added (Wave H3: CR-022/025)

- ARC-IR1/IR2: the Detect/Respond/Recover lifecycle and active-case handling.
- ARC-WS1/WS2: workload identity and deny-by-default egress profiles.


## [0.2.0] - 2026-11-05

### Added (Wave H2: CR-020)

- The observation plane clauses ARC-OP1 to ARC-OP4: the trust boundary over connectors, stitching, storage, compiler reads, administrators and exports; authenticated source identity; quarantine on provenance failure; administrators as audited principals.
- Threat entry T8 (observation plane compromise) with its testable mitigations.


## [0.1.1] - 2026-11-05

### Added (CR-009 block 1)

- The trust base: ARC-TB1 to ARC-TB4 (signed bundles with rollback, key custody and external anchoring as deployment obligations, separation of duties, the emergency stop as a governed action).
- Threat model entries T6 (guardrail or policy bundle compromised) and T7 (case-record truncation or wholesale tampering), each with testable mitigations.


## [0.1.0] - 2026-11-03

### Reference architecture

- Published the layered reference architecture: the five layers, the dependency rule, the four runtime responsibilities, and the runtime entity vocabulary carried forward from the staged metamodel.
- Published the trust architecture: the four assurance mechanisms (prevent, verify, oversee, audit), the guardrail decision flow, the credential model, and the recovery model.
- Published the compile-and-run pipeline: observe, model, compile, execute, the shadow-mode bridge, and the feedback path that closes the loop.
- Published the three deployment topologies: single-harness, multi-harness, and brownfield, with the selection conditions.
- Published the threat model: the trust assumptions, the four primary threats (malicious or confused AOP, compromised agent, credential leak, prompt injection into the procedure) plus substrate poisoning, and the mechanism answering each.
- Named the interfaces that Phases 4 and 5 implement against, closing the Phase 3 interface obligation for this repository's tier.

[0.1.0]: https://github.com/agentic-operating-procedure/aop-architecture/releases/tag/v0.1.0
[0.1.1]: https://github.com/agentic-operating-procedure/aop-architecture/compare/v0.1.0...v0.1.1
[0.2.0]: https://github.com/agentic-operating-procedure/aop-architecture/compare/v0.1.1...v0.2.0
[0.3.0]: https://github.com/agentic-operating-procedure/aop-architecture/compare/v0.2.0...v0.3.0
[Unreleased]: https://github.com/agentic-operating-procedure/aop-architecture/compare/v0.3.0...HEAD
