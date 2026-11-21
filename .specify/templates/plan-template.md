# Implementation Plan: [FEATURE]

**Branch**: `[###-feature-name]` | **Date**: [DATE] | **Spec**: [link]

**Input**: Feature specification from `spec/specs/[###-feature-name]/spec.md`

**Note**: This template is filled in by the `/speckit-plan` command; its definition describes the execution workflow.

## Summary

[Extract from feature spec: primary requirement + technical approach from research]

## Technical Context

<!--
  ACTION REQUIRED: Replace the content in this section with the technical details
  for the project. The structure here is presented in advisory capacity to guide
  the iteration process.
-->

**Language/Version**: [e.g., Python 3.11, Swift 5.9, Rust 1.75 or NEEDS CLARIFICATION]

**Primary Dependencies**: [e.g., FastAPI, UIKit, LLVM or NEEDS CLARIFICATION]

**Storage**: [if applicable, e.g., PostgreSQL, CoreData, files or N/A]

**Testing**: [e.g., pytest, XCTest, cargo test or NEEDS CLARIFICATION]

**Target Platform**: [e.g., Linux server, iOS 15+, WASM or NEEDS CLARIFICATION]

**Project Type**: [e.g., library/cli/web-service/mobile-app/compiler/desktop-app or NEEDS CLARIFICATION]

**Performance Goals**: [domain-specific, e.g., 1000 req/s, 10k lines/sec, 60 fps or NEEDS CLARIFICATION]

**Constraints**: [domain-specific, e.g., <200ms p95, <100MB memory, offline-capable or NEEDS CLARIFICATION]

**Scale/Scope**: [domain-specific, e.g., 10k users, 1M LOC, 50 screens or NEEDS CLARIFICATION]

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

Evaluate concrete compliance against `.specify/memory/constitution.md` (boilerplate passes are invalid):

- **Principle I (HIPAA Privacy, Synthetic Safety & Consent)**: Encryption, RBAC/purpose-bound context, distinct consent/proxy semantics, break-glass, tamper-evident audit, and `SYN-` synthetic-only fixtures.
- **Principle II (Provenance, Append-Only Succession & Guarded API)**: Explicit epistemic provenance class, `exposure`/`reliance` tags where applicable, immutable succession amendments, and guarded `open_chart.api.*` atomic writes.
- **Principle III (Species-Neutral Identity & Default-Closed Authority)**: Wallet-free human operability preserved; autonomous AI acts off by default unless all four runtime gates hold.
- **Principle IV (Test-First Conformance & Security Review)**: Failing golden round-trip, negative/neutralization, guard, and bench tests planned before implementation; security risk analysis impact noted.
- **Principles V–VII (Boundary, Versioned Contracts & Bench Portability)**: Within `openChart` clinical scope (no billing/slot-scheduling), zero runtime dependency on Medx/openPractice/HealthLinc, additive API/FHIR contracts, and standard-bench portability preserved.

## Project Structure

### Documentation (spec leg: `spec/`)

```text
spec/specs/[###-feature]/
├── plan.md              # This file (/speckit-plan command output)
├── research.md          # Phase 0 output (/speckit-plan command)
├── data-model.md        # Phase 1 output (/speckit-plan command)
├── quickstart.md        # Phase 1 output (/speckit-plan command)
├── contracts/           # Phase 1 output (/speckit-plan command)
└── tasks.md             # Phase 2 output (/speckit-tasks command - NOT created by /speckit-plan)
```

### Source Code (code leg: `code/`)
<!--
  ACTION REQUIRED: Replace the placeholder tree below with the concrete layout
  for this feature inside the Triad code leg (`code/`). Delete unused options
  and expand with real paths. The delivered plan must not include Option labels.
-->

```text
# [REMOVE IF UNUSED] Option 1: Frappe clinical backend (DEFAULT)
code/
├── open_chart/
│   ├── api/
│   ├── open_chart/doctype/
│   └── [domain_module]/
├── scripts/
└── tests/
    └── fixtures/

# [REMOVE IF UNUSED] Option 2: Backend + Flutter clinical surface / Companion sidecar
code/
├── open_chart/
├── companion_service/
├── apps/[flutter_surface]/
└── tests/
```

**Structure Decision**: [Document the selected structure and reference the real
directories captured above]

## Complexity Tracking

> **Fill ONLY if Constitution Check has violations that must be justified**

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| [e.g., 4th project] | [current need] | [why 3 projects insufficient] |
| [e.g., Repository pattern] | [specific problem] | [why direct DB access insufficient] |
