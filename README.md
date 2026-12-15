# JumpCloud AI Gateway

透過 JumpCloud AI Gateway 將 Antigravity 安全連接到公司資源（如 Gmail、Google Calendar、Dropbox 及管理員授權的其他企業工具）。

## 團隊使用方式

1. **安裝插件**：將本插件加入專案的 `.agents/plugins/jumpcloud-ai-gateway/`，或執行 `agy plugin install <GitHub 倉庫網址>`。
2. **首次登入授權**：在 Antigravity 打開 **Additional Options (...) > MCP Servers**（或 CLI 輸入 `/mcp`），點選 `jumpcloud-ai-gateway` 完成 JumpCloud OAuth 登入，並將頁面上顯示的授權碼（`CODE`）貼回送出即可（之後不需重複輸入）。
3. **個別工具過期重連**：若某項工具（如 Dropbox）提示 `AUTHENTICATION REQUIRED`，直接點擊畫面提供的 `Reconnect URL` 重新授權即可恢復使用。

## 管理員設定

- **端點設定**：預設連接 `https://ai.jumpcloud.com/mcp`（定義於 `mcp_config.json`，請勿更改 server 名稱以免重設登入狀態）。
- **新增公司資源**：在 JumpCloud Admin Portal 的 **Access > AI Gateway > Servers** 新增服務，並透過 App 與 User Groups 控制員工權限；若上游應用需要 OAuth Callback，請填入 `https://console.jumpcloud.com/userconsole/mcp/servers/callback`。
- **企業白名單**：若公司有啟用 Gemini Enterprise 的 MCP 白名單，請將 `https://ai.jumpcloud.com/mcp` 加入允許清單。
