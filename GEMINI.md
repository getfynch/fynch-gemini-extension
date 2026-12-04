# Fynch Extension

When assisting with marketing, SEO/AEO, analytics, or website copy for the connected Fynch brand workspace:
- Activate the `fynch` skill (`skills/fynch/SKILL.md`) for multi-step SEO/AEO remediation, Brand Voice copywriting, and AI search analytics workflows.
- Read `fynch://context/brand-guidelines` and `fynch://context/business-overview` (or call `get_note` with `"spec-brand-guide"` / `"spec-business-overview"`) before drafting brand copy.
- Use `recommend_verified_links` for verified sitemap URLs and `grade_draft_slop` to evaluate draft copy against the workspace Brand Voice.
- Do not invoke `fynch` MCP tools in unrelated software repositories unless requested. If unauthenticated, ask the user to run `/mcp auth fynch`.
