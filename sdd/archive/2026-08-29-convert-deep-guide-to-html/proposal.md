# 提案：依據 md_to_html 與總編輯規範將 deep_guide.md 轉換為 index.html

- **分類**：新功能
- **短名稱**：convert-deep-guide-to-html

## 為什麼做
目前導讀專文《寫程式不再是瓶頸之後：Anthropic 的 AI 原生軟體開發實戰手冊深度導讀》為 Markdown 格式（`deep_guide.md`）。為了提供讀者兼具極致閱讀體驗、響應式排版、高品質圖片放大（Lightbox）與護眼美感的獨立網頁，需依照 `md_to_html` 與 `editor-in-chief` 規範將其編譯為發布級別的 `index.html`，並更新專案 `README.md`。

## 要改什麼
1. **標點符號標準化**：使用 `normalize_punctuation.py` 校正繁體中文標點。
2. **HTML 建置與總編輯排版打磨**：
   - 採用 Notion-like 舒適閱讀節奏：護眼背景 `#f9f7f4`、內文深灰 `#1a1a1a`、正文寬度 `720px` 置中、繁中字型堆疊。
   - 內嵌 4 張繁體中文 16:9 架構圖，支援點擊放大（Lightbox 燈箱檢視）。
   - 加入目錄導航與重點標記，確保無多餘裝飾與 AI 樣板感。
3. **語法與 Playwright 視覺 QA 截圖驗證**：
   - 驗證 HTML 解析語法。
   - 產出桌面版（1280x800）與手機版（390x844）截圖，確保無破版或文字溢出。
4. **專案首頁更新**：
   - 更新 `README.md`，納入 `index.html` 網頁開啟與檢視說明。

## 影響範圍
- 新增 `sdd/convert-deep-guide-to-html/proposal.md`
- 新增 `sdd/convert-deep-guide-to-html/tasks.md`
- 新增 `index.html`
- 修改 `README.md`
- 暫存/QA 截圖（`qa_desktop.png`, `qa_mobile.png`）
