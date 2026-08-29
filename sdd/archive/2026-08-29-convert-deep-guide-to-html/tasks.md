# 任務清單：convert-deep-guide-to-html

- [x] 1. 執行中文標點符號標準化（`normalize_punctuation.py`），產出標準化內容
- [x] 2. 依照 `md_to_html` 與 `editor-in-chief` 規範建置 `index.html`（含護眼排版、響應式佈局、Lightbox 圖片放大與乾淨 CSS）
- [x] 3. 驗證 HTML 語法並透過 Playwright 進行桌面版與手機版視覺 QA 截圖檢查
- [x] 4. 更新 `README.md`，納入 `index.html` 網頁說明與離線預覽方式

## 驗收條件
- 情境：當以瀏覽器開啟 `index.html` 時，頁面展現極度舒適的閱讀版面（護眼米白底色、720px 置中正文、精緻繁中字體、全形標點符號），且完全無外部依賴框架（純 HTML + CSS + 原生 JS）。
- 情境：點擊任一張 16:9 繁體中文架構圖時，可透過 Lightbox 燈箱放大檢視細節，按 Esc 或點擊背景可立即關閉。
- 情境：Playwright 桌面版與手機版全頁截圖中，文字無重疊、無橫向滾動溢出，排版自然大方。
