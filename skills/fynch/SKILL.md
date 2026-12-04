---
name: fynch
description: >-
  Use when auditing URLs or codebases for SEO and AI search (AEO) citability,
  generating JSON-LD schema, robots.txt, or llms.txt fixes, writing or editing
  marketing copy in the user's Brand Voice, grounding internal links from a
  verified sitemap, grading drafts for AI clichés ("slop"), stress-testing hooks
  with buyer personas, querying first-party Fynch Pixel or AI crawler analytics
  (GPTBot, ClaudeBot, PerplexityBot), or reading/saving Fynch Workspace Notes.
---

# Fynch Growth, SEO/AEO & Brand Voice Workflows

Use the `fynch` MCP server to ground technical SEO/AEO fixes, marketing copy, internal links, and analytics in the user's live Fynch workspace rather than guessing brand positioning or inventing URLs. Only invoke `fynch` tools when working on the user's connected Fynch brand/website or when explicitly asked about Fynch, marketing, SEO/AEO, or analytics.

For complete parameter schemas, resource URIs, scope boundaries, and rate tiers, read [references/tools-and-resources.md](./references/tools-and-resources.md).

## 1. Calling Fynch MCP Tools & Resources

1. **Context Resources**: Read canonical workspace context via MCP resources (or call `get_note` with `"spec-brand-guide"`, `"spec-business-overview"`, `"spec-seo-strategy"`):
   - `fynch://context/brand-guidelines` — Brand Voice, tone calibrations, and editorial rules
   - `fynch://context/business-overview` — ICP, product positioning, and value propositions
   - `fynch://context/seo-strategy` — Target keyword pillars and visibility goals
2. **Authentication, Scopes & Rate Limits**:
   - If an MCP call fails with `401` (unauthenticated), prompt the user to run `/mcp auth fynch` to complete browser OAuth sign-in (new users can start a free trial directly inside the OAuth popup). If it fails with `403` (`Workspace subscription or agent is not active`), direct them to reactivate in their Fynch Workspace.
   - **Read-Only** tokens expose 15 diagnostic, local Maps/AI rank audit, context, link-grounding, grading, workspace identity, and analytics tools (plus OAuth `disconnect_workspace`).
   - **Read & Write** tokens unlock 4 additional workspace-write tools (`create_note`, `update_note`, `stress_test_copy`, `queue_deep_background_audit`) plus opt-in public local audit share links. If a write tool is unavailable or returns a `read_only` permission error, offer the output inline or tell the user they can reconnect with **Read & Write** access.
   - If a tool returns `-32029` (rate limit exceeded: `60 req/60s` standard, `10 req/60s` heavy crawl/LLM tier), pause briefly rather than retrying in a tight loop.

---

## 2. Core Workflows

### A. Technical SEO & AI Search (AEO) Audits + Repo Fixes

When asked to audit a page, improve AI search visibility, or add metadata / JSON-LD / `llms.txt`:

1. **Audit the Target URL**: Call `audit_url_seo_aeo` with a public `http(s)` `url` (and optional `keyword`).
   - **WAF / Local File Fallback**: If the response reports `status === "waf_protected"` (or the page is not deployed yet), read the local HTML/template from the workspace and re-call `audit_url_seo_aeo` passing `content`.
2. **Compile Framework Remediation**: Identify the project stack (`nextjs`, `wordpress`, `shopify`, `webflow`, `squarespace`, `wix`, `hubspot`, `ghost`, or `custom`) and call `get_seo_aeo_fix_package` alongside `recommend_verified_links`.
3. **Apply Changes Safely**:
   - When working inside the website repository, patch only the deficient artifacts (page `<title>` / meta description, OpenGraph tags, JSON-LD `@graph` schema, direct-answer summary block, `/robots.txt`, `/llms.txt`, and verified internal links).
   - For multi-page sitewide audits that exceed synchronous tool limits, call `queue_deep_background_audit` (`audit_type: "aeo" | "seo" | "cro"`) and poll `get_audit_task_status` with bounded backoff intervals until `task.is_terminal === true`.

### B. On-Brand Copywriting, Landing Pages & Anti-Slop Grading

Whenever drafting or rewriting landing pages, blog posts, emails, or UI copy for the brand:

1. **Load Brand Context First**: Read `fynch://context/brand-guidelines` and `fynch://context/business-overview` before writing.
2. **Ground Demand & Internal Links**:
   - Call `get_keyword_metrics` (up to 20 keywords) when optimizing for search intent.
   - Call `recommend_verified_links` (pass `current_url` when editing an existing page to prevent self-links). **Never invent or guess internal website URLs.**
3. **Verify Copy Quality (Target 90+)**:
   - Run `grade_draft_slop` on the draft (`mode: "fast"` while iterating; `mode: "deep"` before presenting final copy).
   - Revise flagged AI clichés, passive filler, cadence issues, and Brand Voice drift until the draft scores 90+ (or resolves all actionable deductions).
4. **Optional Buyer Stress-Test & Workspace Handoff**:
   - For high-stakes headlines, ads, or outbound emails, run `stress_test_copy` (`test_type: "hater_only"` for fast `<1.5s` critique, or `"full_panel"` for multi-persona feedback).
   - Save finalized briefs, plans, or drafts to Fynch Notes via `create_note` or `update_note` when requested.

### C. AI Search Visibility & First-Party Analytics

When diagnosing traffic, conversions, or AI search presence:

1. **Live AI Answer Citations**: Call `check_ai_mentions` (`query_type: "domain" | "keyword"`, `platform: "google" | "chat_gpt"`, max 5 queries per call).
2. **AI Bot Crawl Telemetry**: Call `query_first_party_analytics` with `metric: "bot_traffic"` and `group_by: "bot_name"` (or `group_by: "url_path"`) to inspect `GPTBot`, `ClaudeBot`, `PerplexityBot`, and Google crawler hits.
3. **AI & Campaign Attribution**: Call `query_first_party_analytics` with `metric: "conversions"` or `"pageviews"`, using `cohort_filter` (`"chatgpt_organic"`, `"chatgpt_paid"`, `"paid_ads"`, `"organic_or_direct"`) and `days_ago` (up to 90).

---

## 3. Guardrails

- **Scope to the connected Fynch brand**: Do not invoke Fynch tools in unrelated software repositories unless requested, as uncached audits and research calls consume workspace task allowances.
- **Never hallucinate internal URLs**: Always ground internal links with `recommend_verified_links`.
- **Canonical specs are read-only**: `spec-brand-guide`, `spec-business-overview`, and `spec-seo-strategy` cannot be overwritten via `update_note`; save proposed updates as a new `brief` or `note` via `create_note`.
- **No live production mutations over MCP**: Fynch MCP never publishes directly to live CMSs, sends emails, or modifies ad spend; workspace write tools only create or version notes/tasks inside Fynch.
