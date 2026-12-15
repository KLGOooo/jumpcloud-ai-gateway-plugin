---
name: jumpcloud-ai-gateway
description: >-
  Connect, operate, and troubleshoot company resources exposed through the
  JumpCloud AI Gateway MCP server. Use when accessing company data via
  JumpCloud, handling OAuth reconnect prompts, or troubleshooting gateway
  permissions.
---

# JumpCloud AI Gateway

This skill operates and maintains the `jumpcloud-ai-gateway` MCP connection
(`https://ai.jumpcloud.com/mcp`).

## 1. Endpoint & Callback

- **MCP Endpoint**: `https://ai.jumpcloud.com/mcp` (in `mcp_config.json`)
- **Upstream OAuth Callback**: `https://console.jumpcloud.com/userconsole/mcp/servers/callback`

*(Do not rename the `jumpcloud-ai-gateway` key in `mcp_config.json`, as renaming resets the cached OAuth session.)*

## 2. Two-Layer OAuth Authentication

1. **Antigravity <-> JumpCloud AI Gateway**
   - Triggered from **Additional Options (...) > MCP Servers** (or `/mcp` in CLI).
   - Uses `https://antigravity.google/oauth-callback`, displaying an authorization `code` to paste back into Antigravity on first connection.
2. **JumpCloud <-> Upstream Apps (e.g., Dropbox, Gmail, Calendar)**
   - If a tool returns `AUTHENTICATION REQUIRED` with a `Reconnect URL`, show that exact URL to the user to re-authorize in their browser, then retry the tool call.

## 3. Admin Portal & RBAC Troubleshooting

If an expected tool is missing or returns a permission error:
1. Check **JumpCloud Admin Portal > Access > AI Gateway > Servers** to confirm the integration is enabled.
2. Confirm the associated JumpCloud App has **Manage MCP Servers** enabled and the user is in an authorized **User Group**.
3. If **Gemini Enterprise** enforces an MCP allowlist (**Gemini Enterprise > Settings > AI developer tools**), verify `https://ai.jumpcloud.com/mcp` is allowlisted.
