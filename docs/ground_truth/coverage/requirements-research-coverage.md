# Coverage Review — How Thoroughly the Research Covers the Ground Truth

This review evaluates how well the official grounding memo covers the product requirements defined by the interview spec and formalized in the PRD / test spec.

## Executive Assessment

<ID_plan_coverage_summary_0001>
### Summary
Research coverage is **strong but incomplete**.

- **Strongly covered:** runtime/deployment posture, Bun-vs-Node guidance, MediaWiki Action API etiquette, reverse-proxy caution, multi-instance cache considerations.
- **Partially covered:** cache posture rationale, Valkey deferral logic, server-side fallback behavior.
- **Weak or not directly covered:** auth boundary design, AI broker/provider contract details, canonical document model, re-anchoring semantics, user-memory persistence, Markdown safety, abuse controls, observability, logging retention, offline dictionary packaging, benchmark thresholds.

Overall research completeness against the product backbone is best described as **targeted infrastructure/API grounding, not full product-ground-truth coverage**.
</ID_plan_coverage_summary_0001>

<ID_plan_coverage_method_0002>
### Method
Coverage was assessed by tracing requirement IDs in:
- interview spec export
- PRD export
- test-spec export
- research export

Each requirement cluster is marked as:
- **Full** — directly grounded by research evidence
- **Partial** — indirectly supported or only partly grounded
- **Gap** — little or no direct grounding in the official memo
</ID_plan_coverage_method_0002>

## Requirement-to-Research Traceability Matrix

<ID_plan_coverage_matrix_runtime_0003>
### 1. Runtime / Deployment / Toolchain
- Requirements:
  - `ID_spec_decision_boundaries_stack_0008`
  - `ID_prd_baseline_stack_0002`
  - `ID_prd_principle_node_validation_0008`
  - `ID_prd_phase_foundation_0025`
- Research:
  - `ID_research_nextjs_deploy_0002`
  - `ID_research_nextjs_self_host_0003`
  - `ID_research_nextjs_custom_server_0005`
  - `ID_research_bun_node_0006`
  - `ID_research_implication_nextjs_prod_0010`
  - `ID_research_implication_bun_dev_node_prod_0011`
- Coverage: **Full**
- Notes: official grounding clearly supports Node-hosted Next.js, Bun-as-dev ergonomics, and avoidance of static export/custom server as the default MVP path.
</ID_plan_coverage_matrix_runtime_0003>

<ID_plan_coverage_matrix_mediawiki_0004>
### 2. Dictionary API Access and Etiquette
- Requirements:
  - `ID_spec_constraints_dictionary_persistence_0011`
  - `ID_spec_acceptance_fallback_performance_0013`
  - `ID_prd_phase_lookup_continuity_0027`
  - `ID_test_spec_assert_mediawiki_api_0005`
  - `ID_test_spec_integration_dictionary_lookup_0019`
- Research:
  - `ID_research_mediawiki_api_entrypoint_0007`
  - `ID_research_mediawiki_headers_rate_limits_0008`
  - `ID_research_mediawiki_continuation_maxlag_0009`
  - `ID_research_implication_mediawiki_backend_0012`
- Coverage: **Full**
- Notes: Action API endpoint, etiquette, header expectations, low concurrency, continuation, Retry-After, and maxlag are all directly grounded.
</ID_plan_coverage_matrix_mediawiki_0004>

<ID_plan_coverage_matrix_valkey_cache_0005>
### 3. Cache Posture / Valkey Recommendation
- Requirements:
  - `ID_spec_decision_boundaries_stack_0008`
  - `ID_prd_decision_cache_posture_0015`
  - `ID_prd_valkey_promotion_triggers_0016`
  - `ID_test_spec_assert_pg_cache_posture_0004`
- Research:
  - `ID_research_nextjs_multi_instance_0004`
  - `ID_research_implication_nextjs_prod_0010`
  - `ID_research_implication_mediawiki_backend_0012`
- Coverage: **Partial**
- Notes: research supports the idea that multi-instance deployments need durable/shared cache coordination, but it does **not** directly justify PostgreSQL-only MVP cache design or quantify when Valkey should be promoted. The PRD supplies that product decision.
</ID_plan_coverage_matrix_valkey_cache_0005>

<ID_plan_coverage_matrix_auth_boundary_0006>
### 4. Local Auth + Future OIDC/Keycloak Seam
- Requirements:
  - `ID_spec_in_scope_reading_auth_0004`
  - `ID_prd_adr_auth_boundary_0023`
  - `ID_prd_auth_schema_constraints_0024`
  - `ID_test_spec_assert_auth_boundary_0009`
- Research:
  - none directly
- Coverage: **Gap**
- Notes: the official memo does not research auth-library choices, session/account-linking patterns, or OIDC migration boundaries. This area is currently grounded by product intent and planning decisions, not by official research evidence.
</ID_plan_coverage_matrix_auth_boundary_0006>

<ID_plan_coverage_matrix_document_model_0007>
### 5. Canonical Document Model / Anchoring / Re-Anchoring
- Requirements:
  - `ID_spec_in_scope_persistence_anchoring_0006`
  - `ID_spec_acceptance_user_memory_0014`
  - `ID_prd_adr_document_model_0018`
  - `ID_prd_document_storage_model_0019`
  - `ID_prd_anchor_generation_0020`
  - `ID_prd_light_edit_semantics_0021`
  - `ID_prd_reimport_matching_0022`
  - `ID_test_spec_integration_reanchor_antiamplification_0020`
- Research:
  - none directly
- Coverage: **Gap**
- Notes: no official-source memo currently covers Markdown canonicalization strategy, anchoring semantics, fuzzy matching, or degraded unresolved states.
</ID_plan_coverage_matrix_document_model_0007>

<ID_plan_coverage_matrix_ai_broker_0008>
### 6. AI Broker / Provider Contract / Unusable Output Rules
- Requirements:
  - `ID_spec_in_scope_ai_fallback_0005`
  - `ID_spec_constraints_latency_failure_0010`
  - `ID_prd_phase_lookup_continuity_0027`
  - `ID_test_spec_assert_lookup_continuity_0003`
- Research:
  - none directly
- Coverage: **Gap**
- Notes: the memo does not yet ground OpenAI/Gemini API behavior, structured output handling, timeout/retry semantics, or response validation contracts.
</ID_plan_coverage_matrix_ai_broker_0008>

<ID_plan_coverage_matrix_dictionary_persistence_0009>
### 7. Dictionary Persistence Metadata and Drop Rules
- Requirements:
  - `ID_spec_constraints_dictionary_persistence_0011`
  - `ID_prd_phase_lookup_continuity_0027`
  - `ID_test_spec_assert_dictionary_persistence_0007`
  - `ID_test_spec_integration_dictionary_lookup_0019`
- Research:
  - `ID_research_mediawiki_api_entrypoint_0007`
  - `ID_research_mediawiki_headers_rate_limits_0008`
  - `ID_research_mediawiki_continuation_maxlag_0009`
- Coverage: **Partial**
- Notes: research grounds how to talk to MediaWiki safely, but not the product-specific persistence schema choices (source URL, extraction timestamp, parser version, drop rules). Those remain plan-level decisions derived from the interview spec.
</ID_plan_coverage_matrix_dictionary_persistence_0009>

<ID_plan_coverage_matrix_offline_dictionary_0010>
### 8. Embedded Offline Dictionary
- Requirements:
  - `ID_spec_in_scope_ai_fallback_0005`
  - `ID_spec_acceptance_fallback_performance_0013`
  - `ID_prd_phase_lookup_continuity_0027`
  - `ID_test_spec_assert_offline_fallback_0006`
- Research:
  - none directly
- Coverage: **Gap**
- Notes: there is no official grounding memo yet for packaging, sourcing, licensing, update policy, or size constraints of the embedded offline dictionary.
</ID_plan_coverage_matrix_offline_dictionary_0010>

<ID_plan_coverage_matrix_markdown_safety_0011>
### 9. Markdown Safety and Render Policy
- Requirements:
  - `ID_prd_principle_user_trust_0007`
  - `ID_prd_phase_auth_import_reader_0026`
  - `ID_test_spec_markdown_safety_0023`
- Research:
  - none directly
- Coverage: **Gap**
- Notes: the current memo does not cover Markdown rendering safety, sanitization patterns, or XSS-related best practices.
</ID_plan_coverage_matrix_markdown_safety_0011>

<ID_plan_coverage_matrix_observability_abuse_0012>
### 10. Observability, Logging Minimization, and Abuse Controls
- Requirements:
  - `ID_prd_phase_hardening_packaging_0029`
  - `ID_prd_risk_controls_0031`
  - `ID_test_spec_assert_abuse_safety_debug_0011`
  - `ID_test_spec_observability_metrics_0024`
  - `ID_test_spec_observability_logs_alerts_0025`
- Research:
  - none directly
- Coverage: **Gap**
- Notes: the official memo does not yet cover logging/redaction patterns, abuse-control strategies, or observability best practices specific to this product.
</ID_plan_coverage_matrix_observability_abuse_0012>

<ID_plan_coverage_matrix_performance_targets_0013>
### 11. Product Performance Targets and Benchmark Shapes
- Requirements:
  - `ID_spec_constraints_latency_failure_0010`
  - `ID_spec_acceptance_fallback_performance_0013`
  - `ID_prd_verification_gates_0032`
  - `ID_test_spec_performance_states_0026`
  - `ID_test_spec_performance_measurements_0027`
  - `ID_test_spec_thresholds_lookup_dictionary_0028`
  - `ID_test_spec_thresholds_reanchor_antiamplification_0029`
- Research:
  - indirect support from `ID_research_implication_mediawiki_backend_0012`
- Coverage: **Partial**
- Notes: research supports low-concurrency/cached MediaWiki usage, but benchmark sizes, concurrency profiles, and numerical SLO thresholds are product decisions, not research-backed findings in the current memo.
</ID_plan_coverage_matrix_performance_targets_0013>

## Coverage Verdict

<ID_plan_coverage_verdict_0014>
### Verdict
The current research memo is **good enough to justify the platform/runtime and external dictionary-access strategy**, but it is **not broad enough to count as full product-requirements research**.

If the team wants research to fully support the PRD as single source of truth, the next research wave should add targeted official-grounding memos for:
1. auth/session/OIDC seam
2. OpenAI and Gemini provider contract behavior
3. Markdown rendering safety
4. offline dictionary sourcing/licensing/packaging
5. logging/redaction / abuse-control best practices
</ID_plan_coverage_verdict_0014>

<ID_plan_coverage_score_0015>
### Practical Score
- Runtime / deployment / MediaWiki access coverage: **high**
- End-to-end product requirement coverage: **moderate**
- Suggested overall completeness: **~45–55% of total ground-truth surface area is directly research-backed**

Reason: the research is deep where it exists, but it covers only a subset of the PRD backbone.
</ID_plan_coverage_score_0015>
