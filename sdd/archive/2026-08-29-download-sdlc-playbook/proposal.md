# 提案：下載 The AI-Native SDLC Playbook 文章與圖片至本地 Markdown

- **分類**：新功能
- **短名稱**：download-sdlc-playbook

## 為什麼做
使用者需要將 Claude 官方部落格文章《The AI-Native SDLC Playbook》（URL: `https://claude.com/blog/the-ai-native-sdlc-playbook`）保存至本地，包含完整文章內容轉換為 Markdown 格式，以及離線保存所有文章內嵌圖片。

## 要改什麼
1. 抓取 `https://claude.com/blog/the-ai-native-sdlc-playbook` 網頁內容與圖片資源。
2. 建立 Python 爬蟲與轉換腳本（或 Shell/Curl + 工具），解析文章主要內容、標題、作者、日期及正文。
3. 下載文章內嵌圖片至本地 `images/` 目錄。
4. 產出 HackMD 相容的 Markdown 檔案（`the-ai-native-sdlc-playbook.md`），內嵌圖片連結替換為本地相對路徑。

## 影響範圍
- 新增 `sdd/download-sdlc-playbook/proposal.md`
- 新增 `sdd/download-sdlc-playbook/tasks.md`
- 新增 `the-ai-native-sdlc-playbook.md`
- 新增 `images/` 目錄及圖片檔案
- 新增/使用暫存下載腳本（若需要）
