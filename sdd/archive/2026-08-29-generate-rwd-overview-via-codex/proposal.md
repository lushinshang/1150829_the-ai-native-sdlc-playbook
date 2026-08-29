# 提案：使用 codex exec 生成專屬 RWD 全覽導覽圖（16:9 橫式 + 9:16 直式）

- **分類**：新功能
- **短名稱**：generate-rwd-overview-via-codex

## 為什麼做
目前 `index.html` 頂部的全覽圖先前是以現有圖檔作為臨時替代，並非專屬繪製的全篇統整地圖。為了給讀者最強大直觀的全文導覽體驗，需依據 `md_to_html` 規範，使用 `codex exec`（`codex_imagegen.py`）專門生成兩張高資訊密度的繁體中文專屬全覽圖：
1. **橫式全景圖（16:9）**：專為電腦螢幕設計，將全篇四大核心（瓶頸位移對比、版本控制閉環、六大階段控制項、落地心法）整合為一張橫向的《AI 原生 SDLC 全景導覽地圖》。
2. **直式全景圖（9:16）**：專為手機螢幕設計，垂直排版六大階段與閉環流程，適配手機單手滑動與直向全螢幕放大。

## 要改什麼
1. **使用 `codex_imagegen.py` 生成 16:9 橫式全覽圖**：
   - 輸出路徑：`images/overview-desktop.png`（aspect ratio `16:9`）。
   - 設計風格：溫暖米白底色 `#f9f7f4`、精緻扁平向量插畫、繁體中文清晰標題、完整涵蓋四大技術主軸。
2. **使用 `codex_imagegen.py` 生成 9:16 直式全覽圖**：
   - 輸出路徑：`images/overview-mobile.png`（aspect ratio `9:16`）。
   - 設計風格：直式資訊圖表，結構清晰，字體大且易於在手機或 LINE 上閱讀。
3. **驗證與更新**：
   - 驗證 `index.html` 頂部 `<picture>` 組件自動切換效果與 Lightbox 放大效果。
   - 更新 `README.md` 並推播至 GitHub 與 GitHub Pages。

## 影響範圍
- 重新生成 `images/overview-desktop.png`
- 重新生成 `images/overview-mobile.png`
- 更新 `index.html`
- 更新 `README.md`
- 新增 `sdd/generate-rwd-overview-via-codex/proposal.md`
- 新增 `sdd/generate-rwd-overview-via-codex/tasks.md`
