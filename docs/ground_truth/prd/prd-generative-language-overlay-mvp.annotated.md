# Annotated Export — PRD: Generative Language Overlay MVP

Source: `.omx/plans/prd-generative-language-overlay-mvp.md`

<ID_prd_context_0001>
## Context
Greenfield MVP for a self-hosted intelligent reading engine. Source of truth: deep-interview spec + persisted official grounding memo.
</ID_prd_context_0001>

<ID_prd_baseline_stack_0002>
## Locked Baseline
- Next.js + TypeScript
- Bun for local dev/build ergonomics only
- Node 20.9+ for production runtime via `next build` / `next start`
- PostgreSQL as primary source of truth
- Internal AI Broker for provider isolation
- MediaWiki Action API + embedded offline dictionary fallback
</ID_prd_baseline_stack_0002>

<ID_prd_constraint_no_new_deps_0003>
## Constraint Reminder
No new dependencies are assumed or approved by this plan. ORM, SQL client, migrations, and reverse-proxy choices stay tool-agnostic unless explicitly approved later.
</ID_prd_constraint_no_new_deps_0003>

<ID_prd_principle_reading_flow_0004>
## Principle 1
Preserve reading flow first: lookup must degrade gracefully instead of blocking reading.
</ID_prd_principle_reading_flow_0004>

<ID_prd_principle_operationally_boring_0005>
## Principle 2
Keep MVP operationally boring: one required data store by default, with clear promotion triggers for extra infrastructure.
</ID_prd_principle_operationally_boring_0005>

<ID_prd_principle_failure_boundaries_0006>
## Principle 3
Make failure boundaries explicit: provider, parser, dictionary, anchor, and cache failures must return bounded degraded states.
</ID_prd_principle_failure_boundaries_0006>

<ID_prd_principle_user_trust_0007>
## Principle 4
Protect user trust: saved references must resist light edits, and unsafe Markdown or model output must never silently render dangerous content.
</ID_prd_principle_user_trust_0007>

<ID_prd_principle_node_validation_0008>
## Principle 5
Validate on the real runtime path: Bun ergonomics are allowed locally, but Node production behavior is the ship gate.
</ID_prd_principle_node_validation_0008>

<ID_prd_driver_lookup_continuity_0009>
## Decision Driver 1
Reliable lookup continuity under provider trouble without overcomplicating MVP operations.
</ID_prd_driver_lookup_continuity_0009>

<ID_prd_driver_data_correctness_0010>
## Decision Driver 2
Durable document and user-data correctness across import, reimport, and light document edits.
</ID_prd_driver_data_correctness_0010>

<ID_prd_driver_safe_self_host_0011>
## Decision Driver 3
Safe multi-user self-host deployment with bounded privacy, logging, and credential-abuse risk.
</ID_prd_driver_safe_self_host_0011>

<ID_prd_option_postgresql_only_0012>
## Option A — Recommended
PostgreSQL-only cache and circuit-breaker state in MVP.
- Pros: one required stateful service, simplest deploy/debug path, aligns with no-new-dependency posture.
- Cons: extra primary-store load risk during provider trouble.
</ID_prd_option_postgresql_only_0012>

<ID_prd_option_postgresql_valkey_0013>
## Option B
PostgreSQL + Valkey in MVP default.
- Pros: lower cache latency ceiling, cleaner breaker/cooldown hot path.
- Cons: adds infrastructure weight before evidence justifies it.
</ID_prd_option_postgresql_valkey_0013>

<ID_prd_option_memory_only_0014>
## Option C
In-memory per-instance cache only.
- Pros: minimal implementation surface.
- Cons: unsafe for multi-user or multi-instance correctness, weak under restarts.
</ID_prd_option_memory_only_0014>

<ID_prd_decision_cache_posture_0015>
## Cache Posture Decision
Choose PostgreSQL-only cache and circuit-breaker state for MVP. Valkey is explicitly deferred and only introduced after measured evidence shows PostgreSQL-only is insufficient.
</ID_prd_decision_cache_posture_0015>

<ID_prd_valkey_promotion_triggers_0016>
## Valkey Promotion Triggers
Promote to Valkey only if verified evidence shows:
1. sustained DB pressure from cache/circuit-breaker queries
2. hot-path cache latency misses targets after tuning
3. provider-failure bursts amplify primary-store load
4. multi-instance deployment needs lower-latency shared ephemeral state
5. verifier evidence shows meaningful p95/p99 improvement at acceptable ops cost
</ID_prd_valkey_promotion_triggers_0016>

<ID_prd_adr_runtime_cache_0017>
## ADR-001 Runtime + Cache Posture
Ship MVP with PostgreSQL as the only required persistence layer and as the default store for cache metadata, fallback cooldowns, and circuit-breaker state.
</ID_prd_adr_runtime_cache_0017>

<ID_prd_adr_document_model_0018>
## ADR-002 Canonical Document Representation
Define one immutable canonical document model centered on `document_revision`.
</ID_prd_adr_document_model_0018>

<ID_prd_document_storage_model_0019>
### Canonical Storage Model
- Store raw imported Markdown exactly as received
- Store parsed canonical representation:
  - block list with stable block order
  - sentence/segment list per block
  - normalized plain-text projection for anchoring/re-anchoring
- Reimport creates a new immutable revision
</ID_prd_document_storage_model_0019>

<ID_prd_anchor_generation_0020>
### Anchor-ID Generation
- deterministic anchor ids from revision-local block identity plus normalized text content
- supporting anchor evidence: block index, sentence range, offsets, normalized text hash, context-window hash
- anchor ids reproducible from the same canonical parse
</ID_prd_anchor_generation_0020>

<ID_prd_light_edit_semantics_0021>
### Light Edit Semantics
Light edits include typo fixes, punctuation changes, short wording substitutions, nearby sentence insertion/removal, and paragraph-local formatting changes. Major rewrites, deleted target text, structural rewrites, or large passage moves are not light edits.
</ID_prd_light_edit_semantics_0021>

<ID_prd_reimport_matching_0022>
### Reimport Matching Strategy
1. exact anchor-id match
2. exact normalized text-hash + nearby context match
3. fuzzy candidate search by context windows and offset proximity
4. unresolved degraded state below confidence threshold
</ID_prd_reimport_matching_0022>

<ID_prd_adr_auth_boundary_0023>
## ADR-003 Local Auth Boundary with Future OIDC/Keycloak Seam
Implement MVP local authentication behind provider-agnostic identity/session contracts so the reader domain, role model, and persistence schema do not depend on local-auth-only assumptions.
</ID_prd_adr_auth_boundary_0023>

<ID_prd_auth_schema_constraints_0024>
### Auth Schema Constraints
- identity subject model remains provider-agnostic
- session contract is backend-agnostic
- role enforcement (`admin`, `reader`) stays domain-owned
- future OIDC identity can map onto an existing local user
- reader-domain data references stable internal user ids
- provider metadata is isolated from reader-domain tables
</ID_prd_auth_schema_constraints_0024>

<ID_prd_phase_foundation_0025>
## Phase 1 — Foundation, Contracts, Canonical ADR Lock
- establish workspace/app skeleton, env validation, DB baseline, Node/Bun scripts, runtime parity harness
- finalize canonical document representation contracts
- define auth, AI key, log, and user-data boundaries
- acceptance:
  - app boots in Bun dev and Node prod smoke
  - `document_revision`, user data, ops/audit boundaries represented in schema/contracts
  - canonical ADR translated into schema + unit contract fixtures
</ID_prd_phase_foundation_0025>

<ID_prd_phase_auth_import_reader_0026>
## Phase 2 — Auth, Document Import, Safe Reader Shell
- local accounts with `admin` / `reader`
- admin-only Markdown import
- safe Markdown render pipeline
- reader shell with selection capture
- acceptance:
  - admin imports Markdown and readers open revisions
  - unsafe content is stripped or neutralized
  - selection payload carries document id, revision id, anchor evidence, selected text context
  - auth remains provider-agnostic for future OIDC/Keycloak
</ID_prd_phase_auth_import_reader_0026>

<ID_prd_phase_lookup_continuity_0027>
## Phase 3 — Lookup Broker, Dictionary Fallback, PostgreSQL Continuity Controls
- AI Broker + provider adapters
- strict output validation
- PostgreSQL-backed cache and circuit-breaker state
- MediaWiki Action API path
- offline dictionary fallback
- acceptance:
  - English selection returns Vietnamese gloss + explanation when valid
  - fallback on timeout, rate-limit, malformed, empty, missing-field, irrelevant, or policy-rejected output
  - cooldowns, negative caching, concurrency caps, anti-amplification rules
  - MediaWiki path uses GET JSON, descriptive user agent, bounded concurrency, Retry-After, circuit breaker, exponential backoff, maxlag-aware behavior
  - dictionary persistence stores only normalized/sanitized/schema-valid results with source URL, extraction timestamp, parser version; low-quality/incomplete results are dropped
</ID_prd_phase_lookup_continuity_0027>

<ID_prd_phase_memory_reanchor_0028>
## Phase 4 — User Memory Surfaces and Resilient Re-Anchoring
- per-user history
- flat vocabulary
- bookmarks with notes
- revision-aware anchor recovery
- degraded unresolved states
- acceptance:
  - history/vocabulary/bookmarks isolated per user
  - saved references survive defined light edits
  - uncertain matches never silently bind to wrong text
</ID_prd_phase_memory_reanchor_0028>

<ID_prd_phase_hardening_packaging_0029>
## Phase 5 — Hardening, Observability, Abuse Controls, Self-Host Packaging
- structured logs and metrics
- retention pruning
- AI key abuse protections
- debug path under minimized logging
- deployment packaging
- full verification
- acceptance:
  - logs exclude raw provider payloads and secrets by default
  - deployment guidance covers Node runtime, PostgreSQL baseline, optional future reverse proxy
  - verification evidence includes unit, integration, e2e, benchmark, Node parity
</ID_prd_phase_hardening_packaging_0029>

<ID_prd_premortem_0030>
## Premortem
1. provider trouble amplifies primary-store load
2. re-anchoring silently binds user data to wrong text
3. unsafe Markdown import/render creates XSS or abuse
4. multi-user AI key abuse or logging blind spots create operational/security failure
</ID_prd_premortem_0030>

<ID_prd_risk_controls_0031>
## Risk Controls
- deployment-level AI key abuse controls
- provider-agnostic auth boundary enforcement
- Markdown safety policy and malicious fixtures
- debug path with correlation ids / reason codes / redacted diagnostics
- anti-amplification protections for PostgreSQL-backed continuity state
- no accidental dependency lock-in
</ID_prd_risk_controls_0031>

<ID_prd_verification_gates_0032>
## Verification Gates
- Node-run unit, integration, and e2e parity
- benchmark reporting for dataset, concurrency, state, cache mode, provider mode
- benchmark baseline:
  - 200 Markdown documents
  - 2,000 saved references
  - 50 test users
  - 10,000 lookup requests
- concurrency profiles:
  - cold = 1
  - warm = 10
  - hot = 25 with provider failures
- required runtime gates:
  - `next build` + `next start` smoke
  - Node-run integration
  - Node-run e2e
  - Bun local sanity only as secondary evidence
</ID_prd_verification_gates_0032>

<ID_prd_staffing_and_handoff_0033>
## Staffing and Handoff
- Available agent types: planner, architect, critic, executor, test-engineer, verifier, security-reviewer, researcher, explore
- Ralph path: one executor owner + architect/security-reviewer/verifier checkpoints
- Team path:
  1. document/import/anchor model
  2. lookup broker/dictionary/fallback/cache
  3. auth + user data + ops/privacy boundaries
  4. verifier/test-engineer lane
- team verification path requires Node-run evidence, benchmark reports, Markdown safety results, anti-amplification results, and residual-risk list
</ID_prd_staffing_and_handoff_0033>

<ID_prd_approval_gate_0034>
## Approval Gate
The plan is execution-ready but not execution-approved. No post-MVP scope additions or dependency additions are allowed without explicit user approval.
</ID_prd_approval_gate_0034>
