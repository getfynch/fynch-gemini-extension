# Fynch MCP Tools, Resources & Scopes Reference

## 1. Resources

| URI / Template | Description |
| :--- | :--- |
| `fynch://context/brand-guidelines` | Canonical Brand Voice, tone calibrations, and editorial rules (`text/markdown`). Also readable via `get_note({ note_id: "spec-brand-guide" })`. |
| `fynch://context/business-overview` | Canonical ICP, positioning, product lines, and business overview (`text/markdown`). Also readable via `get_note({ note_id: "spec-business-overview" })`. |
| `fynch://context/seo-strategy` | Active SEO/AEO keyword pillars, topic clusters, and visibility targets (`text/markdown`). Also readable via `get_note({ note_id: "spec-seo-strategy" })`. |
| `fynch://notes/{note_id}` | Full Markdown body for any user-facing workspace note (`note`, `report`, `brief`, `plan`, `content`, `persona`). |

---

## 2. Read-Only & Local Audit Tools (15 Tools — Available in `read_only` & `read_write`)

| Tool | Key Arguments | Notes |
| :--- | :--- | :--- |
| `audit_url_seo_aeo` | `url` (req), `keyword?`, `content?`, `force_refresh?` | Scores a public `http(s)` URL (ports 80/443 only) for SEO & AEO citability, entity schema, `/robots.txt`, `/llms.txt`, and simulated buyer prompts. Pass pasted/local HTML in `content` if `status === "waf_protected"`. |
| `get_seo_aeo_fix_package` | `url?`, `platform?`, `keyword?`, `allow_ai_training?`, `include_answer_capsule?`, `force_refresh?` | Generates deficit-only remediation artifacts. Allowed `platform` values: `wordpress`, `shopify`, `squarespace`, `wix`, `webflow`, `hubspot`, `ghost`, `nextjs`, `custom`. |
| `resolve_local_business` | `query?` \| `url?` \| structured `name`+`city`/`zip`/`street`/`phone`, `keyword?`, `resolve_session_id?`, `candidate_index?` | Step 1 of a US Local Google Maps & AI search visibility audit. Resolves GBP/Yelp listings (including GBP-only trades without a website), handles multi-branch disambiguation, and returns a private `report_id`. |
| `run_local_rank_audit` | `report_id` (req), `keyword?`, `create_share_link?` (default `false`, requires `read_write`), `share_variant?` (`"agency"` \| `"smb"`), `poll_only?` | Step 2 of a US Local Rank audit. Benchmarks Google Maps Top 3 standing, 90-day review pace, competitor complaints, NAP consistency, and ChatGPT/Google AI local recommendations. Poll with `poll_only: true` if `status === "computing"`. |
| `check_ai_mentions` | `queries` (req, max 5), `query_type` (`"domain"` \| `"keyword"`), `platform?` (`"google"` \| `"chat_gpt"`) | Checks live brand or keyword citations in Google AI Overviews or ChatGPT. |
| `get_keyword_metrics` | `keywords` (req, max 20), `target_country?` (ISO-2, default `"US"`) | Returns search volume, CPC, and competition metrics. |
| `recommend_verified_links` | `domain?`, `content?`, `current_url?`, `include_internal?`, `include_external?`, `limit?` (max 25) | Returns verified sitemap URLs and optional external citations, excluding `current_url` self-links. |
| `query_first_party_analytics` | `group_by` (req), `metric?`, `domain?`, `cohort_filter?`, `days_ago?` (0–90), `goal_filter?`, `limit?` (max 50) | Metrics: `pageviews`, `unique_visitors`, `conversions`, `engagement`, `bot_traffic`, `active_users`, `impressions`, `attribution`. Cohorts: `chatgpt_paid`, `chatgpt_organic`, `paid_ads`, `organic_or_direct`. |
| `grade_draft_slop` | One of `content` \| `url` \| `note_id`; `content_format?` (`email` \| `social` \| `article` \| `auto`), `mode?` (`auto` \| `fast` \| `deep`), `brand_voice_name?`, `target_audience?`, `industry_topic?` | Scores copy for AI clichés, robotic phrasing, readability, and Brand Voice alignment. |
| `generate_grounded_content_ideas` | `url` or `social_url` (req), `focus_topic?`, `force_refresh?`, `locale?`, `country?` | Generates content pillars, weekly ideas, unbacked claim checks, and SME interview questions grounded in live pages, Google Trends, and news. |
| `search_notes` | `query_text` (req), `content_type?`, `include_tags?`, `date_filter_start?`, `date_filter_end?`, `project_id?` | Semantic vector search across workspace notes (`note`, `report`, `brief`, `plan`, `content`, `persona`). |
| `list_notes` | `query_text?`, `content_type?`, `content_subtype?`, `include_tags?`, `project_id?` | Lists recent notes with metadata and 250-char previews. |
| `get_note` | `note_id` (req) | Reads full Markdown body of a user `note_id` or canonical spec (`spec-brand-guide`, `spec-business-overview`, `spec-seo-strategy`). |
| `get_audit_task_status` | `task_id` (req) | Polls status (`task.is_terminal`), summary output, and generated report note IDs for a task queued via `queue_deep_background_audit`. |
| `get_current_workspace` | *(none)* | Returns the connected workspace's opaque `workspace_id` (`external_id` UUID), `brand_email`, `scope`, and `connection_type`. |

---

## 3. Workspace-Write & OAuth Session Lifecycle Tools (5 Tools)

| Tool | Key Arguments | Scope / Notes |
| :--- | :--- | :--- |
| `stress_test_copy` | `content_to_test` (req), `industry_topic` (req), `test_type` (`"hater_only"` \| `"full_panel"`), `target_audience_ids?`, `source_note_id?`, `save_report?` | `read_write` — Pressure-tests hooks, emails, or landing copy against a fast skeptical buyer critic or full persona panel. |
| `create_note` | `content` (req), `title?`, `content_type?` (`note` \| `report` \| `brief` \| `plan` \| `content`), `content_subtype?`, `output_format?`, `status?` (`active` \| `draft`), `tags?`, `project_id?` | `read_write` — Saves a new document to Fynch Workspace Notes. |
| `update_note` | `note_id` (req), `new_title?`, `new_content?`, `prepend_content?`, `append_content?`, `new_tags?` | `read_write` — Updates a user-facing note with revision history (`spec-*` IDs are read-only). |
| `queue_deep_background_audit` | `audit_type` (`"aeo"` \| `"seo"` \| `"cro"`), `target` (req domain/URL), `project_id?` | `read_write` — Queues an asynchronous multi-page audit; poll progress with `get_audit_task_status`. |
| `disconnect_workspace` | `confirm` (req, must be `true`) | `oauth2` only (`read_only` or `read_write`) — Revokes the active OAuth session so the client opens the Workspace Picker on reconnect to switch workspaces. Hidden and blocked on static API keys. |

---

## 4. Built-In MCP Prompts

The Fynch MCP server registers five starter prompts (`prompts/list` / `prompts/get`):
- `audit-page` (`url?`) — Audits SEO/AEO citability, checks AI brand mentions, and compares 30-day AI bot crawl traffic.
- `draft-on-brand` (`topic`) — Loads Brand Voice & ICP, checks keyword demand, grounds sitemap links, and iterates until `grade_draft_slop` scores 90+.
- `ship-seo-fixes` (`url?`, `platform?`) — Generates framework-specific JSON-LD, metadata, verified links, and `/llms.txt` updates (`platform` defaults to `"custom"`).
- `pitch-local-client` (`business_query`, `keyword?`) — Audits a US local prospect's Google Maps standing, 90-day review pace, competitor complaints, and ChatGPT/Google AI recommendations to draft a concise pitch.
- `monthly-client-qbr` — Verifies the connected client workspace, pulls 30-day traffic & AI bot telemetry, checks AI brand mentions, reviews saved notes, and compiles a Monthly QBR summary.

---

## 5. Rate Tiers & Input Constraints

- **Unmetered Discovery**: `initialize`, `ping`, `tools/list`, `resources/list`, `resources/templates/list`, `prompts/list`, and `prompts/get`.
- **Standard Tier (`60 requests / 60s` per token)**: `resources/read`, `query_first_party_analytics`, `search_notes`, `list_notes`, `get_note`, `create_note`, `update_note`, `get_audit_task_status`, `get_current_workspace`, `disconnect_workspace`, `run_local_rank_audit` when `poll_only === true`, and `grade_draft_slop` when `mode === "fast"` without `url`.
- **Heavy Tier (`10 requests / 60s` per token)**: `audit_url_seo_aeo`, `get_seo_aeo_fix_package`, `resolve_local_business`, `run_local_rank_audit` (`poll_only !== true`), `check_ai_mentions`, `get_keyword_metrics`, `recommend_verified_links`, `generate_grounded_content_ideas`, `stress_test_copy`, `queue_deep_background_audit`, and `grade_draft_slop` (`mode: "auto" | "deep"`, or when `url` is supplied).
- **Public URL Safety**: URL parameters accept public `http://` or `https://` targets on standard ports (`80`/`443`) only; loopback/private IPs fail validation. For local or staging templates, read the HTML file locally and pass `content` to `audit_url_seo_aeo`.
