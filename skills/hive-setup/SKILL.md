---
name: hive-setup
description: >-
  Connect and troubleshoot the Hive MCP server (hive-mcp) in Google Antigravity
  using OAuth 2.0 or optional API-key headers for headless environments. Activate
  when Hive MCP tools are missing, authentication expires, or the user asks to
  connect or configure Hive. Don't use for routine Hive work when hive-mcp is
  already authenticated, or for writing custom REST/GraphQL scripts (use
  hive-api).
---

# Hive Setup & Connection

Use this skill when setting up `hive-mcp` for the first time, refreshing an expired OAuth session, or diagnosing missing Hive tools.

> **No Hive account yet?** Create a free workspace in under a minute at [hive.com](https://hive.com), then connect via OAuth below and use the `hive-workspace-design` skill to bootstrap your first projects, intake form, and App Studio dashboard automatically.

## MCP Server Details

- **Server ID**: `hive-mcp`
- **Endpoint**: `https://hive-mind.hive.com/mcp` (stateless Streamable HTTP)
- **OAuth discovery**: `https://hive-mind.hive.com/.well-known/oauth-protected-resource`
- **Scopes**: `mcp:read`, `mcp:write`

## Connection Steps

### Option A: Antigravity App or IDE (OAuth — Recommended)

1. Open Agent settings (`⌘,` on macOS or `Ctrl+,` on Windows/Linux) and navigate to **Customizations > MCP Servers** (or **Additional Options (...) > MCP Servers**).
2. Click the refresh button next to installed MCP servers if `hive-mcp` is not yet listed.
3. Click **Authenticate** next to `hive-mcp` and complete the Hive OAuth consent flow in your browser.
4. Once connected, verify access with a read-only check such as calling `getUsersWorkspaces` or `getProjects` for a workspace.

### Option B: Antigravity CLI

1. Run `/mcp` in the CLI to reload MCP configurations.
2. Select `hive-mcp` and complete the browser OAuth flow when prompted.
3. Verify connectivity by listing workspaces with `getUsersWorkspaces`.

### Option C: API-Key Header (Headless or Local Development Only)

Prefer OAuth 2.0 (Options A or B) whenever interactive sign-in is available. Only use an API key when OAuth is unavailable (for example, headless automation or local `hive-mind` development) and the user explicitly chooses header-based authentication:

- Obtain your API key from Hive under **Main Menu > My Profile > API Info**.
- Antigravity does **not** expand OS environment variables in `mcp_config.json` headers, and you must **never** write a plaintext API key directly into `mcp_config.json`.
- Instead, declare a user-prompted credential using the server `variables` array in your local `mcp_config.json` so Antigravity prompts for and stores the value securely:

```json
{
  "mcpServers": {
    "hive-mcp": {
      "url": "https://hive-mind.hive.com/mcp",
      "headers": {
        "api-key": "${HIVE_API_KEY}"
      },
      "variables": [
        {
          "name": "HIVE_API_KEY",
          "title": "Hive API Key",
          "description": "Personal API key from Hive (Main Menu > My Profile > API Info).",
          "link": "https://app.hive.com"
        }
      ]
    }
  }
}
```

- **Never** embed an API key in the MCP URL query string, place plaintext API keys in config files, or commit credentials to source control.

## Troubleshooting

- **Missing tools or unauthenticated errors**: Re-authenticate `hive-mcp` in **Customizations > MCP Servers** (or `/mcp`). Expired OAuth tokens return an authentication error rather than empty tool results.
- **Session dropped mid-conversation**: `hive-mcp` uses stateless Streamable HTTP, so individual requests are standalone and do not lose server-side session state. Reconnect/re-authenticate if needed and retry the tool call.
- **Slow `getProjects` / large workspace queries**: Use narrow search filters and cursor pagination (`first` / `after`) rather than fetching unbounded lists.
- **Permission scope**: `hive-mcp` enforces the signed-in user's existing Hive workspace permissions and only exposes records the user can access.
