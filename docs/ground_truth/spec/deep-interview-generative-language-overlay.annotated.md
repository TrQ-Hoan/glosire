# Annotated Export — Interview Spec

Source: `.omx/specs/deep-interview-generative-language-overlay-self-hosted-reading-engine.md`

<ID_spec_metadata_0001>
## Metadata
- profile: standard
- context type: greenfield
- final ambiguity: 0.052
- threshold: 0.20
</ID_spec_metadata_0001>

<ID_spec_intent_0002>
## Intent
Create a self-hosted reading engine that preserves reading flow for English learners reading Markdown by providing instant inline glosses and richer contextual explanations in Vietnamese, without depending on a single AI vendor and without becoming unusable when AI is unavailable.
</ID_spec_intent_0002>

<ID_spec_desired_outcome_0003>
## Desired Outcome
Web-only MVP for multiple local users reading local Markdown documents with fast inline glosses, richer contextual explanations, and reliable dictionary/offline fallback, while preserving history, vocabulary, and bookmarks and remaining ready for future OIDC/Keycloak integration.
</ID_spec_desired_outcome_0003>

<ID_spec_in_scope_reading_auth_0004>
## In Scope — Reading and Auth
- web-only MVP
- local Markdown import
- multi-user local auth with `admin` and `reader`
- future-ready auth boundary for OIDC/Keycloak
- reading interface for Markdown
- selection-based lookup
</ID_spec_in_scope_reading_auth_0004>

<ID_spec_in_scope_ai_fallback_0005>
## In Scope — AI and Fallback
- inline gloss
- richer contextual explanation
- ChatGPT API support
- Gemini API support
- internal AI Broker
- MediaWiki Action API dictionary fallback
- embedded offline dictionary fallback
</ID_spec_in_scope_ai_fallback_0005>

<ID_spec_in_scope_persistence_anchoring_0006>
## In Scope — Persistence and Anchoring
- deployment-level API key configuration
- per-user lookup history
- per-user flat vocabulary with optional `document_id`
- free text-range bookmarks with optional notes
- stable anchoring using document id, anchor id, offsets, content hashes, fuzzy re-anchoring, multi-candidate recovery
- sanitized, normalized dictionary persistence
- operational logs with 30-day retention
</ID_spec_in_scope_persistence_anchoring_0006>

<ID_spec_out_of_scope_0007>
## Out of Scope / Non-goals
- native desktop app
- remote/synced/repository ingestion
- HTML scraping
- multiple dictionary sources / federation in MVP
- Ollama in MVP
- advanced admin analytics
- deeper operational dashboards
- vocabulary grouping/tags/folders in MVP
- autonomous execution without user-approved planning
</ID_spec_out_of_scope_0007>

<ID_spec_decision_boundaries_stack_0008>
## Decision Boundaries — Fixed Stack / Runtime
- Next.js
- TypeScript
- Bun for development
- Node for production
- PostgreSQL
- internal TypeScript AI Broker
- optional future Ollama
- Valkey recommended architecturally
- web-only MVP approved
- fast fallback allowed during outages
</ID_spec_decision_boundaries_stack_0008>

<ID_spec_decision_boundaries_governance_0009>
## Decision Boundaries — Governance
- detailed anchor/re-anchoring choices allowed only if they do not change user-visible behavior or expand scope
- no new scope may be added autonomously
- plan must be proposed first
- execution requires explicit user approval after planning
</ID_spec_decision_boundaries_governance_0009>

<ID_spec_constraints_latency_failure_0010>
## Constraints — Latency and Failure
- self-hosted deployment mandatory
- small self-host deployability required
- AI failure must not collapse lookup
- cached lookup target `< 300ms`
- AI lookup target `p50 < 2s`, `p95 < 6s`
- dictionary fallback target `p50 < 1.5s`
- inline gloss optimizes for speed
- richer explanation can tolerate slightly more latency
- unusable AI output includes timeout, rate-limit/quota, malformed structured output, empty output, missing required fields, or contextually irrelevant output
</ID_spec_constraints_latency_failure_0010>

<ID_spec_constraints_dictionary_persistence_0011>
## Constraints — Dictionary and Persistence
- MediaWiki Action API only
- proper User-Agent, circuit breaker, and exponential backoff are mandatory
- store normalized dictionary data only; no raw HTML by default
- persist source URL, extraction timestamp, parser version
- require sanitization and schema validation before persistence
- persist nothing if parse quality is low or required fields are missing
- user-facing saved data separated from audit/operational logs
- raw provider prompts/responses minimized by default
</ID_spec_constraints_dictionary_persistence_0011>

<ID_spec_acceptance_reading_lookup_0012>
## Acceptance Criteria — Reading and Lookup
1. local `reader` can sign in and read imported Markdown
2. selecting a word or phrase produces inline gloss in Vietnamese
3. richer contextual explanation can use surrounding sentence/paragraph context
</ID_spec_acceptance_reading_lookup_0012>

<ID_spec_acceptance_fallback_performance_0013>
## Acceptance Criteria — Fallback and Performance
4. AI failure or unusable output falls back automatically without breaking reading flow
5. dictionary fallback uses MediaWiki Action API, not scraped HTML
6. embedded offline dictionary provides basic fallback if remote dictionary is unavailable
7. cached lookups complete in under 300ms
8. dictionary fallback meets p50 < 1.5s
9. AI lookup meets p50 < 2s and p95 < 6s
</ID_spec_acceptance_fallback_performance_0013>

<ID_spec_acceptance_user_memory_0014>
## Acceptance Criteria — User Memory and Logging
10. lookup history, vocabulary, and bookmarks stored per user
11. vocabulary remains flat in MVP
12. bookmarks support arbitrary text ranges and optional notes
13. saved references survive light edits via content hash + fuzzy re-anchoring + multi-candidate recovery
14. dictionary persistence stores normalized/sanitized/schema-valid data only
15. operational logs retained for 30 days and separated from user-owned data
</ID_spec_acceptance_user_memory_0014>

<ID_spec_assumption_rejections_fallback_0015>
## Assumptions Exposed + Resolutions — Fallback
- HTML scraping rejected; MediaWiki Action API only
- multi-source dictionary fallback rejected for MVP; single-source Wiktionary API + embedded offline dictionary is enough
</ID_spec_assumption_rejections_fallback_0015>

<ID_spec_assumption_rejections_scope_0016>
## Assumptions Exposed + Resolutions — Scope / UX
- vocabulary collections/folders rejected for MVP
- bookmark UX limited to paragraph/heading anchors rejected; free text-range bookmarks are locked
- outage fallback prioritizing depth over latency rejected; fast fallback is preferred
</ID_spec_assumption_rejections_scope_0016>

<ID_spec_pressure_pass_findings_0017>
## Pressure-pass Findings
The vague “fallback exists” idea was refined into explicit unusable-output conditions, concrete latency targets, API-only dictionary access, mandatory circuit breaking/backoff, and embedded offline dictionary fallback.
</ID_spec_pressure_pass_findings_0017>

<ID_spec_technical_context_0018>
## Technical Context Findings
- stack fixed to Next.js + TypeScript
- Bun for development, Node for production
- PostgreSQL required; Valkey recommended
- AI integration sits behind internal TypeScript broker
- dictionary fallback should sit behind a modular `DictionaryService` interface for future expansion
</ID_spec_technical_context_0018>
