# Agent Desk

Windows 桌面版的程式代理介面：選一個資料夾，用對話請 AI 代理讀檔、改檔、執行指令；需要許可的動作會先問你。Powered by Claude。

用量以你自己的 **Anthropic API 金鑰**計費（Claude Console 的 API 額度）。

這個程式庫只放安裝檔，也是已安裝程式的自動更新來源。

## 下載

到 [Releases](https://github.com/liaodetw/agent-desk-releases/releases/latest) 下載最新的 `Agent-Desk-Setup-x.y.z.exe`，執行即可。

- 需求：Windows 10（1809 以上）或 Windows 11，64 位元。
- 不需要系統管理員權限，也不需要另外安裝 Node.js。
- 安裝檔沒有程式碼簽章，Windows 可能顯示「Windows 已保護您的電腦」：按「其他資訊」→「仍要執行」。

## 第一次使用

1. 到 [Claude Console](https://platform.claude.com/keys/api-keys) 建立 API 金鑰。
2. 開啟 Agent Desk，在「設定」貼上金鑰並按「儲存並驗證」。金鑰會以 Windows 系統加密存在這台電腦。
3. 選一個工作資料夾，輸入要完成的工作。

## 自動更新

程式啟動後會定期檢查這裡的最新版本，在背景下載；下載完成後側欄會出現提示，按下去就重新啟動並更新（不按的話，下次關閉程式時自動安裝）。可以在「設定 > 更新」關閉。

## 注意事項

- 每位使用者必須使用自己的 Anthropic API 金鑰，費用由金鑰所屬的帳號負擔。
- 安裝檔內含 Anthropic 的 Claude Agent SDK 與其代理執行檔（未經修改），其使用受 [Anthropic 的條款](https://code.claude.com/docs/en/legal-and-compliance)規範。
- Agent Desk 不是 Anthropic 的官方產品。
