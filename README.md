# JumpCloud AI Gateway Plugin for Antigravity (US)

將 Google Antigravity 連接至公司 **US 節點** 的 **JumpCloud AI Gateway**（`https://ai.jumpcloud.com/mcp`），透過單一 MCP 控制面安全存取公司授權資源（例如 Gmail、Google Calendar、Dropbox、以及管理員在 JumpCloud 後台掛載的其他企業工具）。

## 1. 節點設定（US）

- **MCP Endpoint**：`https://ai.jumpcloud.com/mcp`（定義於 `mcp_config.json`）
- **上游 SaaS OAuth Callback**：`https://console.jumpcloud.com/userconsole/mcp/servers/callback`

> 注意：請勿隨意更改 `mcp_config.json` 內的 server 名稱 `jumpcloud-ai-gateway`，否則本機快取的 OAuth Token 會失效並需要重新授權。

## 2. 首次登入為何需要貼上 `CODE`？

1. Antigravity 透過託管回呼頁 `https://antigravity.google/oauth-callback` 完成 OAuth 2.0 認證，瀏覽器登入 JumpCloud 後會在頁面上顯示一組授權碼（`code`）。
2. 將該 `code` 複製貼回 Antigravity 提交，即完成本機 Token 交換；後續日常使用不需重複輸入。

## 3. 上游工具授權過期怎麼辦？

如果某項整合（例如 Dropbox）出現 `AUTHENTICATION REQUIRED` 並附帶 `https://console.jumpcloud.com/userconsole#/mcp/oauth/reconnect?connect=...` 連結，直接點擊該連結在 JumpCloud User Console 重新授權該服務，完成後讓 Agent 重試即可。

## 4. 管理員與團隊派發

- **JumpCloud 管理後台**：於 **Access > AI Gateway > Servers** 新增公司資源，綁定啟用 **Manage MCP Servers** 的 App，並透過 **User Groups** 控制員工權限（RBAC）。
- **Gemini Enterprise（若有啟用政策）**：請於 Google Cloud Console 的 **Gemini Enterprise > Settings > AI developer tools** 將 `https://ai.jumpcloud.com/mcp` 加入 MCP Server 白名單。
- **團隊統一分發**：
  - 放入專案 `.agents/plugins/jumpcloud-ai-gateway/`（進 Git 自動載入），或
  - 透過 JumpCloud / MDM 派發至員工電腦的 `~/.gemini/config/plugins/jumpcloud-ai-gateway/`。
