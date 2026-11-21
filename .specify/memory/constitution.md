<!--
SYNC IMPACT REPORT
==================
Version change: (none — initial adoption from template) → 1.0.0

Modified principles: n/a (initial adoption)

Added principles:
  - I. HIPAA Privacy, Synthetic-Only Repository & Clinical Safety by Design (NON-NEGOTIABLE)
  - II. Epistemic Provenance, Append-Only Succession & Guarded Write Surfaces (NON-NEGOTIABLE)
  - III. Species-Neutral Practitioner Identity & Default-Closed Clinical Authority
  - IV. Test-First Conformance & Security Review Gate (NON-NEGOTIABLE)
  - V. Product Boundary, Standalone Independence & Original Implementation
  - VI. Versioned Integration Contracts & Runtime Separation
  - VII. Standard-Bench Portability & Optional Confidential-Compute Profiles

Added sections:
  - Technology Stack & Triad Architecture Constraints
  - Development Workflow & Quality Gates
  - Governance

Removed sections: none (all template placeholders resolved)

Templates & config status:
  - .specify/templates/plan-template.md        ✅ updated — aligned feature doc
    and source paths with Triad layout (`spec/specs/` and `code/open_chart/`)
    and enumerated explicit Constitution Check gates.
  - .specify/templates/spec-template.md        ✅ reviewed — technology-agnostic;
    no conflicts with principles.
  - .specify/templates/tasks-template.md       ✅ updated — test tasks changed
    from OPTIONAL to MANDATORY test-first per Principle IV, with Triad path
    conventions documented.
  - .specify/templates/checklist-template.md   ✅ reviewed — generic; no
    constitution references requiring updates.
  - .specify/extensions/git/git-config.yml     ✅ updated — `worktree_root`
    aligned to `worktrees` for the three-leg Triad layout.
  - .specify/templates/commands/               ✅ not present in this repo; skipped.

Follow-up TODOs: none deferred.
-->

# openChart Constitution

## Core Principles

### I. HIPAA Privacy, Synthetic-Only Repository & Clinical Safety by Design (NON-NEGOTIABLE)

Every feature that creates, receives, maintains, or transmits Protected Health
Information (PHI) MUST enforce technical and clinical safeguards by default as
part of the feature itself rather than as post-hoc hardening:

- Encryption in transit (TLS 1.2+) and encryption at rest for all PHI storage.
- Minimum-necessary, purpose-bound access control evaluated over authenticated
  actor, tenant/facility, patient subject, role, and declared purpose.
- First-class structured consent and proxy directives that keep treatment
  consent, AI-practitioner consent, ambient capture consent, and external
  disclosure consent distinct, with explicit forward revocation semantics.
- Operational break-glass access with narrow scope, mandatory reason capture,
  expiry, notification, and linked retrospective review.
- Session controls including automatic idle timeout and tamper-evident local
  audit logging of every clinical read, write, amendment, export, and refusal.

Real PHI, patient identifiers, credentials, decrypted clinical records, wallet
secrets, and encryption keys MUST NEVER appear in source code, test fixtures,
seed data, log output, live-evidence records, documentation, or Git history.
All repository fixtures and automated QA runs MUST use synthetic (`SYN-`
discipline) or explicitly de-identified data verified by automated safety gates.

**Rationale**: openChart is the system of record for clinical care and
foreseeable medico-legal scrutiny. Retrofitting privacy, consent, or repository
hygiene after clinical features ship creates unrecoverable exposure.

### II. Epistemic Provenance, Append-Only Succession & Guarded Write Surfaces (NON-NEGOTIABLE)

Clinical records MUST preserve who asserted what, when, from what source, and
under what authority:

- Every clinical assertion MUST carry an explicit epistemic provenance class
  distinguishing at minimum `patient_reported`, `external_imported`,
  `device_reported`, `ai_proposed`, and `practitioner_attested` content.
- Patient-reported or externally imported statements MUST NEVER silently
  self-promote into authoritative diagnoses, active medication summaries,
  prescriptions, or clinical orders without an explicit reconciliation or
  practitioner exercise act. Identity conflicts MUST route to explicit review
  and MUST NEVER merge silently.
- Companion prompts, working differentials, and unspoken AI/clinician reasoning
  layers MUST capture contemporaneous `exposure` and `reliance` provenance tags
  at the time of the encounter.
- Accepted submissions, signed notes, orders, attestations, and audit/exercise
  records are immutable: corrections, addenda, and amendments MUST use
  append-only succession linking superseded and superseding records so the
  chart as-of any historical timestamp remains reconstructible.
- Every durable clinical mutation MUST enter exclusively through a guarded,
  versioned Python service boundary (`open_chart.api.*`) whose DocType
  controllers reject direct ORM or SQL writes lacking the verified API guard,
  committing clinical state and its audit/exercise/outbox evidence atomically
  within one transaction boundary (or recording explicit indeterminate state
  until idempotent reconciliation).

**Rationale**: A clinical chart's evidentiary and safety value depends on never
confusing what a patient reported, what an algorithm suggested, and what a
credentialed clinician attested — and on proving nothing bypassed the gate.

### III. Species-Neutral Practitioner Identity & Default-Closed Clinical Authority

openChart models clinical practitioners species-neutrally from the ground up
using the `openXwallet` holder vocabulary (`person`, `practitioner`,
`organisation`, `agent`) on a single first-class practitioner surface, subject
to strict authority boundaries:

- `openXwallet` credential binding is optional and a wallet holder identifier
  MUST NEVER serve as a practitioner or patient subject key. Every clinical
  domain — charting, ordering, signing, and reconciliation — MUST remain fully
  operable in wallet-free human practitioner mode.
- Autonomous clinical action is **OFF by default**. Unless explicitly unlocked
  under the four-gate rule below, diagnoses, signed clinical notes, care plans,
  orders, and prescriptions require accountable human practitioner sign-off.
- Unsupervised AI clinical authority (`act_unsupervised`) MAY execute in
  openChart ONLY when all four runtime gates hold simultaneously at exercise
  time:
  1. Active patient AI-treatment consent is in force, and revoking that consent
     triggers a continuity-preserving transfer of care to a named human
     practitioner without abandoning active orders or plans.
  2. A verified `openXwallet` license binding is active whose append-only
     covered hash set contains the acting AI's exact runtime composition hash
     (`model_version` and `policy_version` changes require re-licensure; minor
     component changes require attested reissue).
  3. A monotonically narrowed scope grant with cryptographic proof of
     possession authorizes the act and object class, and openChart's own zone
     calculator places the intended action inside an allowed zone (`green`, or
     `yellow` with soft-block notification; `red` escalates to a supervising or
     treating practitioner; `black` halts clinical authority).
  4. Active jurisdiction-registry rules permit the act in the encounter's
     jurisdiction (or execution is confined to isolated `SYN-` synthetic QA).

**Rationale**: Designing for human and credentialed AI physicians on one
accountability model prevents bolting unsafe automation onto legacy workflows
while guaranteeing standard human clinics require zero wallet infrastructure.

### IV. Test-First Conformance & Security Review Gate (NON-NEGOTIABLE)

All production code MUST be developed test-first: tests are written before
implementation, confirmed to fail, and made to pass (red-green-refactor).

Mandatory verification discipline:

- Every supported clinical resource, statement family, and versioned API
  operation MUST have positive golden round-trip coverage, negative rejection
  fixtures with neutralization probes, controller-guard bypass probes, and
  synthetic-safety probes enforced by `make validate`.
- Features claiming runtime, migration, or bench conformance beyond static
  contract checks MUST pass clean-site installation, `bench migrate`, and live
  round-trip bench tests on the pinned matrix via `make validate-docker`.
- Prose capability claims MUST match machine-enforced contract censuses;
  declared-only schemas without round-trip conformance MUST be labeled as such.
- Any change touching PHI access, clinical authority or zone calculation,
  consent enforcement, guarded controllers, external adapters, or cryptographic
  verification MUST pass a documented security review and update the living
  HIPAA Security Rule risk analysis (45 CFR §164.308(a)(1)(ii)(A)).

**Rationale**: Silent regressions in clinical charting, order staging, or
authorization gates endanger patients; machine-verified negative and round-trip
harnesses keep specification claims honest.

### V. Product Boundary, Standalone Independence & Original Implementation

openChart owns the clinical chart and clinical companion domain: patient
identity and intake, practitioner and care-team identity, scope/zone
enforcement, clinical consent and audit, longitudinal chart and reconciliation,
encounters and clinical documentation, working differentials and diagnostic
reasoning, orders/CPOE and prescribing, diagnostic results and document
acknowledgment, care plans and clinical follow-up intent, clinical
interoperability and patient-loop contracts, pre-visit preparation and
knowledge citations, live visit companion sessions and case conferences, sealed
medico-legal evidence packages, and clinical quality registries.

Strict exclusions and independence rules:

- openChart MUST NOT own billing, claims, fee schedules, revenue cycle,
  slot/calendar scheduling inventory, workforce/HR, supply chain, or legal
  matter management workspaces; those belong to `openPractice`.
- Medx-specific commercial release bundles, scenario overlays, and research
  benches belong to `MedxEHR` / `MedxFactory` via neutral extension ports;
  patient-facing consumer apps (`HealthLinc` and third-party apps) sit outside
  openChart over open contracts.
- openChart MUST install, migrate, and pass validation standalone with no
  `MedxFactory`, `MedxEHR`, `openPractice`, or `HealthLinc` package installed.
  External test vectors MAY be vendored only with pinned digests and zero
  runtime path dependencies.
- openChart is an original Apache-2.0 implementation. OpenEMR, Marley/Frappe
  Healthcare, other EHR products, and clinical standards MAY inform
  requirements and interoperability mappings, but their code MUST NOT be copied
  or forked.

**Rationale**: Clean boundaries prevent shadow billing/scheduling logic inside
the chart, keep the public foundation genuinely standalone, and preserve
Apache-2.0 license integrity.

### VI. Versioned Integration Contracts & Runtime Separation

All internal surfaces and external systems integrate exclusively through
explicit, versioned contracts:

- Clinician and room Flutter clients, the dedicated companion streaming
  sidecar, `openPractice`, `HealthLinc` and third-party patient apps,
  `MedxEHR`, `openXwallet` verifiers, clinical knowledge connectors, and
  eRx/LIS/PACS gateways MUST communicate with `open_chart` only through
  published `open_chart.api.v*` endpoints or standards surfaces (FHIR R4 / US
  Core, C-CDA, SMART-on-FHIR, CDS Hooks).
- Direct database reads or writes across system or sidecar boundaries are
  prohibited in both directions.
- Real-time encounter audio/transcript streaming and low-latency companion
  inference MUST run in a dedicated sidecar service beside the Frappe bench
  (leaving `rq` workers to asynchronous post-visit jobs) and commit durable
  chart artifacts solely through openChart's guarded API.
- Changes within a major API version MUST remain additive and
  backward-compatible; breaking authority, context, or schema requirements
  MUST introduce a new API version (or explicit opt-in policy gate) with a
  documented client migration path.

**Rationale**: Isolating streaming runtimes, UI clients, and partner systems
behind versioned contracts preserves single-path clinical auditability and
prevents silent breaking upgrades.

### VII. Standard-Bench Portability & Optional Confidential-Compute Profiles

Core openChart — including clinical charting, RBAC, structured consent,
operational break-glass, human and wallet-free workflows, and tamper-evident
local audit — MUST run on any standard self-hosted, on-premise, or cloud Frappe
bench matching the pinned support matrix without requiring proprietary single-
vendor cloud services, external wallets, hardware enclaves, external KMS, or
public ledgers.

High-assurance confidential-compute capabilities — short-lived cryptographic
usage leases, Trusted Execution Environment (TEE) attestation appraisal,
external KMS key release, bounded confidential AI/research workloads, and
asynchronous public ledger anchoring — MUST be governed as optional,
adapter-isolated deployment profiles:

- Confidential workloads MUST fail closed when attestation appraisal or KMS
  release fails, while ordinary authorized clinical care paths remain operable.
- Attestation appraisal MUST NOT be treated as proof of safe AI clinical
  reasoning, and key-destruction receipts MUST NOT be represented as proof that
  previously displayed data was erased elsewhere.
- Public anchoring MUST remain asynchronous with zero PHI or correlatable
  clinical metadata on-ledger, never blocking clinical availability.

**Rationale**: Practices range from standalone clinics on local benches to
high-assurance enclaves; separating baseline clinical security from optional
confidential-compute profiles serves both without compromising either.

## Technology Stack & Triad Architecture Constraints

- **Repository shape**: Three-leg Triad (`openRepoShape`). This assembly root
  pins `openChart-spec` at `spec/` and `openChart-code` at `code/` via
  `project.yaml` and `contracts/*-pin.yaml`, and holds `.specify/` governance
  and root validators. Copied shape files pinned in `contracts/shape-pin.yaml`
  MUST NOT be hand-edited locally.
- **Pinned backend matrix**: Python 3.11, Frappe v15 (`open_chart` app under
  `code/open_chart` with `OC`-prefixed DocTypes synced via `bench migrate`
  without ad-hoc SQL patches), and MariaDB 10.6. Widening or bumping the
  support matrix requires a governed OpenSpec change.
- **Clients & companion runtime**: Flutter delivers clinician-facing and
  room-resident encounter surfaces; Frappe Desk remains available for
  administration; a dedicated sidecar service beside bench hosts live streaming
  sessions. All surfaces obey Principle VI.
- **Interoperability**: FHIR R4 (US Core where applicable) is the primary
  external clinical exchange representation alongside versioned
  `open_chart.api.v*` service contracts and `spec/contracts/*.yaml` censuses.

## Development Workflow & Quality Gates

Product and architecture evolution uses OpenSpec (`spec/openspec/`) for change
governance and Spec Kit (`spec/specs/NNN-*/` worked in paired leg worktrees
under `worktrees/<NNN-feature>/{spec,code}/`) for feature specification,
planning, task execution, and verification, following
`$HOME/.agents/protocols/openspec-speckit-workflow.md`.

Every feature MUST pass six gates before assembly pin advancement:

1. **Governance & Proposal Gate**: Non-trivial capability, contract, authority,
   or runtime changes have an approved OpenSpec proposal in `spec/` before
   Speckit feature implementation begins; high-impact authority changes record
   explicit owner ratification where required by their design.
2. **Specification & Boundary Gate**: Feature `spec.md` confirms `openChart`
   scope under Principle V, identifies Principle I privacy/consent safeguards,
   and defines provenance classes under Principle II.
3. **Constitution Check Gate**: Feature `plan.md` evaluates concrete compliance
   against Principles I–VII (security, privacy, provenance/atomicity, authority
   gates, standalone portability, and test-first coverage). Boilerplate passes
   are invalid; any justified exception MUST be recorded in Complexity Tracking.
4. **Test-First & Standalone Conformance Gate**: Failing tests precede code;
   `make validate` passes from the assembly root (and `make validate-docker`
   passes on a standalone `open_chart` site before bench-level acceptance is
   claimed).
5. **Security & Synthetic-Safety Gate**: Security review and risk-analysis
   updates are completed per Principle IV; zero real PHI, secrets, or unpinned
   external dependencies exist in the diff.
6. **Triad Lockstep & Reconciliation Gate**: Bounded feature amendments in
   `code/` are reconciled back into `spec/`, leg PRs land, and the assembly
   root advances gitlinks, `contracts/*-pin.yaml` commits/tree digests, and
   workflow SHA pins in one lockstep commit (`make pins` green) before the
   OpenSpec change is archived.

## Governance

- **Authority**: The repository owner ratifies this constitution and all
  amendments. Contributors and AI agents propose amendments via pull request
  with explicit rationale; merge by the owner constitutes ratification.
- **Amendment procedure**: Amendments update `.specify/memory/constitution.md`,
  refresh the Sync Impact Report comment at the top of this file, and propagate
  any affected constraints to `.specify/templates/` and `AGENTS.md` in the same
  change.
- **Versioning policy**: Semantic versioning (`MAJOR.MINOR.PATCH`).
  - `MAJOR`: Backward-incompatible principle removal, relaxation of a
    NON-NEGOTIABLE safeguard, or product-boundary redefinition.
  - `MINOR`: New principle or section, or material expansion of governance
    gates.
  - `PATCH`: Wording clarifications, formatting, or non-semantic alignments.
- **Supremacy & compliance review**: This constitution supersedes conflicting
  local conventions, brainstorm catalog entries, and unratified drafts. Any
  OpenSpec proposal or Spec Kit plan that conflicts with a principle MUST be
  revised to comply or wait for a ratified constitutional amendment. Every
  `MAJOR` or `MINOR` amendment MUST state explicitly that HIPAA privacy,
  provenance integrity, and default-closed clinical safety (Principles I–III)
  are preserved or strengthened.
- **Dates**: ISO 8601 (`YYYY-MM-DD`).

**Version**: 1.0.0 | **Ratified**: 2026-11-15 | **Last Amended**: 2026-11-15
