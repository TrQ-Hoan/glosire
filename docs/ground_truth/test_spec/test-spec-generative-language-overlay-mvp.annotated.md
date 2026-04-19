# Annotated Export — Test Spec: Generative Language Overlay MVP

Source: `.omx/plans/test-spec-generative-language-overlay-mvp.md`

<ID_test_spec_scope_0001>
## Scope
Verification artifact paired with the PRD for deliberate-mode consensus planning.
</ID_test_spec_scope_0001>

<ID_test_spec_assert_auth_reader_flow_0002>
## Core Assertion 1
Reader can authenticate, open imported Markdown safely, and use inline gloss + contextual explanation flows.
</ID_test_spec_assert_auth_reader_flow_0002>

<ID_test_spec_assert_lookup_continuity_0003>
## Core Assertion 2
Lookup continuity survives provider timeout, rate limit, malformed output, missing fields, empty output, irrelevant output, and policy-rejected output.
</ID_test_spec_assert_lookup_continuity_0003>

<ID_test_spec_assert_pg_cache_posture_0004>
## Core Assertion 3
PostgreSQL-only cache/circuit-breaker state is sufficient for MVP baselines, or benchmark evidence clearly triggers Valkey promotion.
</ID_test_spec_assert_pg_cache_posture_0004>

<ID_test_spec_assert_mediawiki_api_0005>
## Core Assertion 4
MediaWiki Action API path is compliant and never depends on scraped HTML.
</ID_test_spec_assert_mediawiki_api_0005>

<ID_test_spec_assert_offline_fallback_0006>
## Core Assertion 5
Offline dictionary preserves a basic fallback floor when remote dictionary is unavailable.
</ID_test_spec_assert_offline_fallback_0006>

<ID_test_spec_assert_dictionary_persistence_0007>
## Core Assertion 6
Dictionary persistence writes only normalized, sanitized, schema-valid results, including source URL, extraction timestamp, and parser version, and drops low-quality/incomplete parse results.
</ID_test_spec_assert_dictionary_persistence_0007>

<ID_test_spec_assert_user_memory_reanchor_0008>
## Core Assertion 7
User history, flat vocabulary, and bookmarks persist per user and re-anchor safely after defined light document edits.
</ID_test_spec_assert_user_memory_reanchor_0008>

<ID_test_spec_assert_auth_boundary_0009>
## Core Assertion 8
Local authentication remains behind a provider-agnostic identity/session boundary so future OIDC/Keycloak migration does not force reader-domain rewrites.
</ID_test_spec_assert_auth_boundary_0009>

<ID_test_spec_assert_node_parity_0010>
## Core Assertion 9
Node-run integration and e2e behavior matches Bun-driven local workflow expectations on the production-sensitive path.
</ID_test_spec_assert_node_parity_0010>

<ID_test_spec_assert_abuse_safety_debug_0011>
## Core Assertion 10
Multi-user AI key handling, Markdown safety, minimized-logging debugability, and provider-trouble anti-amplification are explicitly verified.
</ID_test_spec_assert_abuse_safety_debug_0011>

<ID_test_spec_corpus_baseline_0012>
## Test Data Baseline — Corpus
- 200 Markdown documents
- 120 small (1–3 KB)
- 60 medium (10–40 KB)
- 20 large (80–200 KB)
</ID_test_spec_corpus_baseline_0012>

<ID_test_spec_reference_anchor_set_0013>
## Test Data Baseline — Reference/Anchor Set
- 2,000 saved references
- mix of glossary-worthy selections, sentence spans, paragraph-local bookmarks
- at least 500 references exercised through reimport/edit scenarios
</ID_test_spec_reference_anchor_set_0013>

<ID_test_spec_user_traffic_set_0014>
## Test Data Baseline — User/Traffic Set
- 50 test users
- 10 admin-capable sessions
- 10,000 lookup requests
- provider-failure scenarios injected into at least 30% of hot-state load tests
</ID_test_spec_user_traffic_set_0014>

<ID_test_spec_environment_required_0015>
## Environment Matrix — Required
- Bun local dev/build sanity environment
- Node 20.9+ production-like environment using `next build` + `next start`
- PostgreSQL required in all integration/e2e/benchmark runs
</ID_test_spec_environment_required_0015>

<ID_test_spec_environment_optional_0016>
## Environment Matrix — Optional / Comparative
- Valkey-enabled comparative run only if implementation adds it later or evaluator wants promotion evidence
- reverse proxy comparative smoke only if implementation explicitly includes one
</ID_test_spec_environment_optional_0016>

<ID_test_spec_unit_matrix_0017>
## Functional Test Matrix — Unit
- auth role checks, session guards, quota/rate guards
- Markdown import normalization and canonical parse generation
- anchor id, offsets, text hash, context hash
- re-anchoring scoring and degraded unresolved states
- lookup branching for cache hit, breaker open, provider success/failure, MediaWiki fallback, offline fallback
- cache/breaker TTL and negative-cache policy
- log minimization, correlation ids, retention pruning
- AI key usage budget and abuse detection helpers
</ID_test_spec_unit_matrix_0017>

<ID_test_spec_integration_persistence_auth_0018>
## Functional Test Matrix — Integration (Persistence + Auth Boundary)
- PostgreSQL persistence for users, documents, immutable `document_revision`, history, vocabulary, bookmarks, cache/breaker state, ops/audit separation
- provider-agnostic session contract
- role enforcement independent of auth backend details
- stable internal user ids for reader-domain tables
- migration-safe identity linkage expectations for future OIDC/Keycloak
</ID_test_spec_integration_persistence_auth_0018>

<ID_test_spec_integration_dictionary_lookup_0019>
## Functional Test Matrix — Integration (Dictionary + Lookup)
- AI broker adapters with happy/failure fixture sets
- MediaWiki client:
  - GET JSON
  - descriptive headers
  - Retry-After
  - exponential backoff
  - dictionary-side circuit breaker
  - bounded concurrency
  - continuation
  - maxlag-aware non-interactive behavior
- dictionary persistence contract:
  - normalized/sanitized/schema-valid writes only
  - source URL, extraction timestamp, parser version persistence
  - no persistence on low-quality or incomplete parse
</ID_test_spec_integration_dictionary_lookup_0019>

<ID_test_spec_integration_reanchor_antiamplification_0020>
## Functional Test Matrix — Integration (Re-anchoring + Anti-Amplification)
- Markdown import -> canonicalize -> render parity
- reimport matching order:
  1. exact anchor-id
  2. exact normalized hash/context
  3. fuzzy candidate recovery
  4. unresolved degraded state
- anti-amplification:
  - breaker cooldown honored
  - negative cache honored
  - bounded retries
  - repeated failures do not create unbounded DB churn
- Node-run integration parity required
</ID_test_spec_integration_reanchor_antiamplification_0020>

<ID_test_spec_e2e_core_flow_0021>
## E2E Coverage — Core Flow
1. admin signs in
2. imports Markdown
3. reader opens document
4. selects text and receives Vietnamese inline gloss
5. requests richer contextual explanation
6. provider failure triggers automatic fallback
7. remote dictionary unavailable triggers embedded offline fallback
</ID_test_spec_e2e_core_flow_0021>

<ID_test_spec_e2e_user_state_and_auth_0022>
## E2E Coverage — User State, Abuse, Auth Boundary
- bookmark with note
- history and vocabulary retrieval
- light edit/reimport recovery or degraded unresolved state
- abuse-control path throttles one user/session while preserving system availability
- debug-minimal-logging path traces failed request via correlation id and reason codes
- Node-run e2e parity
- auth-boundary path proves role-gated actions do not depend on provider-specific auth fields
</ID_test_spec_e2e_user_state_and_auth_0022>

<ID_test_spec_markdown_safety_0023>
## Markdown Safety Coverage
Malicious fixtures include inline HTML/script attempts, unsafe links/protocols, nested formatting edge cases, oversized Markdown blocks, and malformed Markdown. Unsafe content must be stripped, escaped, or rejected deterministically.
</ID_test_spec_markdown_safety_0023>

<ID_test_spec_observability_metrics_0024>
## Observability Coverage — Metrics
- cache hit rate
- breaker open/close counts
- AI latency p50/p95/p99
- dictionary fallback latency p50/p95
- fallback reason counts
- re-anchor outcomes
- auth failures
- quota/abuse events
- DB pressure indicators for lookup cache path
</ID_test_spec_observability_metrics_0024>

<ID_test_spec_observability_logs_alerts_0025>
## Observability Coverage — Logs and Alerts
- structured operational logs separated from user-owned tables
- no raw provider payloads or secrets by default
- correlation ids and reason codes present
- retention pruning verifies 30-day ops retention
- sampled redacted diagnostics available
- alerts: provider failure spike, breaker-open surge, dictionary throttle spike, re-anchor confidence drop, quota anomaly, Node parity failure
</ID_test_spec_observability_logs_alerts_0025>

<ID_test_spec_performance_states_0026>
## Performance and Load Gates — Required States
- cold: empty cache/breaker state, concurrency 1
- warm: partially primed cache, concurrency 10
- hot: high cache reuse plus provider failures, concurrency 25
</ID_test_spec_performance_states_0026>

<ID_test_spec_performance_measurements_0027>
## Performance and Load Gates — Required Measurements
Every benchmark reports:
- dataset size
- state (cold/warm/hot)
- concurrency
- runtime (Node required; Bun optional comparative)
- provider mode
- cache mode
</ID_test_spec_performance_measurements_0027>

<ID_test_spec_thresholds_lookup_dictionary_0028>
## Thresholds — Lookup and Dictionary
- PostgreSQL-only cache hit:
  - warm p50 < 300ms
  - hot p95 < 750ms
- AI lookup:
  - warm p50 < 2s
  - hot p95 < 6s
- dictionary fallback:
  - warm p50 < 1.5s
  - hot p95 < 3s under remote-dictionary trouble
</ID_test_spec_thresholds_lookup_dictionary_0028>

<ID_test_spec_thresholds_reanchor_antiamplification_0029>
## Thresholds — Reimport and Anti-Amplification
- 500-reference light-edit batch:
  - >= 95% exact or fuzzy recovery where target text still exists
  - 0 silent false-positive matches
  - remainder must surface degraded unresolved state
- repeated failing lookups must not create retry storms
- DB query volume must flatten after breaker/negative-cache engagement
</ID_test_spec_thresholds_reanchor_antiamplification_0029>

<ID_test_spec_pass_fail_gates_0030>
## Pass / Fail Gates
A run passes only if:
1. all PRD acceptance criteria are satisfied
2. Node-run integration passes
3. Node-run e2e passes
4. Markdown safety fixtures pass
5. abuse-control scenarios pass
6. debug traceability scenarios pass
7. anti-amplification checks pass for PostgreSQL-only posture
8. failure to meet PostgreSQL-only cache targets yields either a tuned pass or an evidence-backed Valkey promotion recommendation
</ID_test_spec_pass_fail_gates_0030>

<ID_test_spec_exit_artifacts_0031>
## Exit Artifact Bundle
Verifier must provide:
- unit / integration / e2e summaries
- Node parity evidence
- benchmark tables for cold/warm/hot states
- Markdown safety results
- abuse-control results
- anti-amplification results
- residual risk list
- explicit recommendation: keep PostgreSQL-only or promote to Valkey
</ID_test_spec_exit_artifacts_0031>
