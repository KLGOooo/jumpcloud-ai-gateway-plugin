---
name: jumpcloud-ai-gateway
description: >-
  Connect, operate, and troubleshoot company resources exposed through the US
  JumpCloud AI Gateway MCP server (Gmail, Google Calendar, Dropbox, and other
  enterprise tools). Use when accessing company data via JumpCloud, handling
  OAuth reconnect prompts, or managing US gateway configuration.
---

# JumpCloud AI Gateway (US)

This skill operates and maintains the `jumpcloud-ai-gateway` MCP connection for
the **US datacenter** (`https://ai.jumpcloud.com/mcp`).

## 1. Active Endpoint Configuration

- **US MCP Endpoint (active)**: `https://ai.jumpcloud.com/mcp`
- **US Upstream OAuth Callback**: `https://console.jumpcloud.com/userconsole/mcp/servers/callback`
- **Config file**: `~/.gemini/config/plugins/jumpcloud-ai-gateway/mcp_config.json`

*(Other regions for reference only: EU `https://ai.eu.jumpcloud.com/mcp`, IN `https://ai.in.jumpcloud.com/mcp`. Do not rename the `jumpcloud-ai-gateway` server key unless intentional, as renaming resets the cached OAuth session.)*

## 2. Two-Layer OAuth Authentication

JumpCloud AI Gateway uses two separate OAuth layers:

1. **Antigravity <-> JumpCloud AI Gateway**
   - Initiated from **Additional Options (...) > MCP Servers** (or Agent Settings > Customizations > **Authenticate**, or `/mcp` in CLI).
   - Redirects via `https://antigravity.google/oauth-callback`, which displays an authorization `code` to copy and paste back into Antigravity.
   - Once exchanged, the token is cached locally; users do not need to re-enter the code for normal requests.

2. **JumpCloud <-> Upstream Company Apps (e.g., Dropbox, Gmail, Calendar)**
   - If a tool call returns `AUTHENTICATION REQUIRED` with a `Reconnect URL` (e.g., `https://console.jumpcloud.com/userconsole#/mcp/oauth/reconnect?connect=...`), surface that exact URL to the user so they can re-authorize the upstream app in their browser, then retry the tool call once they confirm.

## 3. Operational Guidelines

- **Read-first when helpful**: Inspect labels, threads, calendar events, or files with read-only tools (`GMAIL_list_labels`, `GMAIL_get_thread`, `GCAL_list_events`, `GCAL_search_events`, `dropbox_search`, `dropbox_who_am_i`) when discovering IDs or context.

## 4. Admin Portal & RBAC Troubleshooting

If an expected company resource or tool is missing or returns a permission error:
1. Check **JumpCloud Admin Portal > Access > AI Gateway > Servers** to confirm the integration is added and enabled.
2. Check the associated JumpCloud App has **Manage MCP Servers** enabled and the user belongs to an authorized **User Group**.
3. If the organization enforces a **Gemini Enterprise** MCP allowlist (**Gemini Enterprise > Settings > AI developer tools**), verify `https://ai.jumpcloud.com/mcp` is allowlisted.
