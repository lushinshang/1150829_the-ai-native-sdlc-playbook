# 提案：優化 index.html 頂部導航列直連官方原文與本地 Markdown

- **分類**：新功能
- **短名稱**：link-to-original

## 為什麼做
依據使用者確認之選項 1，直接在 `index.html` 頂部導航列提供直覺醒目的官方原文直連按鈕（`https://claude.com/blog/the-ai-native-sdlc-playbook`）以及本地 Markdown 原文連結（`the-ai-native-sdlc-playbook.md`），使讀者能一鍵跳轉閱讀官方原文，無需額外建置繁複的本地次級 HTML 頁面。

## 要改什麼
1. **優化 `index.html` 頂部導航**：
   - 強化頂部導航列按鈕設計（加入醒目的「📖 閱讀官方原文 ↗」外連按鈕與「📄 本地 Markdown」連結）。
2. **驗證與 QA**：
   - 驗證連結存活與點擊行為，確保新分頁開啟（`target="_blank"`、`rel="noopener noreferrer"`）。
3. **更新 `README.md`**：
   - 確認文件導覽表格對應關係。

## 影響範圍
- 修改 `index.html`
- 修改 `README.md`
- 新增 `sdd/link-to-original/proposal.md`
- 新增 `sdd/link-to-original/tasks.md`
