# Annotated Export — Official Grounding Memo

Source: `.omx/research/generative-language-overlay-official-grounding-20260419T163350Z.md`

<ID_research_scope_0001>
## Scope
Persisted official-source grounding used by `$ralplan` before finalizing the planning handoff.
</ID_research_scope_0001>

<ID_research_nextjs_deploy_0002>
## Next.js Fact 1
Node.js server and Docker are full-featured deployment paths; static export is limited.
Source: Next.js Deploying
</ID_research_nextjs_deploy_0002>

<ID_research_nextjs_self_host_0003>
## Next.js Fact 2
`next start` is the standard production server path, and self-hosting guidance recommends a reverse proxy in front of the app server.
Source: Next.js Self-Hosting
</ID_research_nextjs_self_host_0003>

<ID_research_nextjs_multi_instance_0004>
## Next.js Fact 3
Multi-instance deployments require the same build, consistent server-action configuration, deployment coordination, and durable/shared cache behavior.
Source: Next.js Self-Hosting
</ID_research_nextjs_multi_instance_0004>

<ID_research_nextjs_custom_server_0005>
## Next.js Fact 4
Next.js generally advises against a custom server because it removes optimizations and does not combine with standalone output.
Source: Next.js Custom Server
</ID_research_nextjs_custom_server_0005>

<ID_research_bun_node_0006>
## Bun / Node Fact
Bun documents Next.js workflows for dev/build/start, but Node compatibility is incomplete and evolving. Bun is a verified adapter, not the product’s production source of truth.
Sources: Bun docs, Next.js docs
</ID_research_bun_node_0006>

<ID_research_mediawiki_api_entrypoint_0007>
## MediaWiki Fact 1
The Action API endpoint is `/w/api.php`, and the docs direct developers to etiquette and usage guidance.
Source: MediaWiki Action API main page
</ID_research_mediawiki_api_entrypoint_0007>

<ID_research_mediawiki_headers_rate_limits_0008>
## MediaWiki Fact 2
MediaWiki etiquette recommends JSON, descriptive User-Agent headers, caching reusable data, and GET for reads. Wikimedia usage is rate-limited and clients should keep concurrency low and honor `Retry-After`.
Sources: API Etiquette, Wikimedia Rate Limits
</ID_research_mediawiki_headers_rate_limits_0008>

<ID_research_mediawiki_continuation_maxlag_0009>
## MediaWiki Fact 3
`action=query` supports continuation and documented request limits, and `maxlag` is recommended so clients back off when servers are busy.
Sources: API Query, API Continue, API Etiquette
</ID_research_mediawiki_continuation_maxlag_0009>

<ID_research_implication_nextjs_prod_0010>
## Planning Implication 1
Use the standard Node-hosted Next.js path for production, not static export.
</ID_research_implication_nextjs_prod_0010>

<ID_research_implication_bun_dev_node_prod_0011>
## Planning Implication 2
Treat Bun as local ergonomics and validate the ship path under Node.
</ID_research_implication_bun_dev_node_prod_0011>

<ID_research_implication_mediawiki_backend_0012>
## Planning Implication 3
Keep MediaWiki access server-side, cached, low-concurrency, continuation-aware, and etiquette-compliant.
</ID_research_implication_mediawiki_backend_0012>

<ID_research_implication_reverse_proxy_tool_agnostic_0013>
## Planning Implication 4
Do not assume a specific reverse proxy product in MVP planning; keep the reverse-proxy boundary tool-agnostic unless explicitly approved later.
</ID_research_implication_reverse_proxy_tool_agnostic_0013>

<ID_research_caveats_0014>
## Caveats
- MediaWiki behavior can vary by deployed version
- Bun compatibility is a moving target and should be re-verified before upgrades
</ID_research_caveats_0014>
