# Fynch Extension for Gemini CLI

Connect **Fynch** to **Gemini CLI** in a single command—bundling the Fynch Remote MCP Server (`https://mcp.getfynch.com/mcp` with OAuth 2.1 + PKCE), workspace-scoped `GEMINI.md` context rules, and the `fynch` Agent Skill (`skills/fynch/SKILL.md`).

## Quick Install

1. Install the extension:
   ```bash
   gemini extensions install https://github.com/getfynch/fynch-gemini-extension
   ```
   *(Or test locally from this repository: `gemini extensions install ./integrations/gemini-cli/fynch`)*

2. Authenticate inside Gemini CLI:
   ```text
   /mcp auth fynch
   ```
   Existing Fynch workspaces connect in one click via Google or a 6-digit email code, and new users can start a free trial directly inside the browser sign-in window.

## Headless CI / Personal API Key Mode

For non-interactive CI pipelines, mint a scoped personal token (`fyn_mcp_...`) in **Fynch Workspace → Settings → Integrations** and configure `headers` in `~/.gemini/settings.json`:

```json
{
  "mcpServers": {
    "fynch": {
      "httpUrl": "https://mcp.getfynch.com/mcp",
      "headers": {
        "Authorization": "Bearer fyn_mcp_<YOUR_KEY>"
      }
    }
  }
}
```

## Publishing to the Gemini CLI Extension Gallery

1. Publish the contents of `integrations/gemini-cli/fynch/` to the root of a public GitHub repository (e.g., `https://github.com/getfynch/fynch-gemini-extension`) so `gemini-extension.json` sits at the repository root.
2. Add the **`gemini-cli-extension`** topic under the GitHub repository's **About** settings so the official Gemini CLI Extension Gallery crawler automatically indexes it.
