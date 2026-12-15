When accessing company resources through the JumpCloud AI Gateway (US):

- Prefer tools exposed by the `jumpcloud-ai-gateway` MCP server over manual workarounds or asking the user to paste API tokens.
- Never store static secrets, passwords, or bearer tokens inside `mcp_config.json` or project files; rely on JumpCloud's OAuth flow.
- When an upstream integration returns `AUTHENTICATION REQUIRED` and a JumpCloud `Reconnect URL`, present that exact URL clearly to the user and wait for them to re-authorize before retrying.
- Respect JumpCloud RBAC boundaries: if a tool call fails due to authorization or scope, explain which JumpCloud App permission, User Group, or OAuth re-authentication is required rather than bypassing access controls.
