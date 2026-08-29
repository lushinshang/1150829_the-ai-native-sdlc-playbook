# 任務清單：rwd-top-overview-image

- [x] 1. 產出並配置橫式全覽圖（`images/overview-desktop.png`）與直式全覽圖（`images/overview-mobile.png`）
- [x] 2. 在 `index.html` 頂部置入 HTML5 `<picture>` 響應式全覽圖組件，並支援 Lightbox 燈箱放大
- [x] 3. 透過 Playwright 驗證桌面端（橫式）與手機端（直式）RWD 響應式切換無誤
- [x] 4. 更新 `README.md` 並 commit/push 至 GitHub 觸發 GitHub Pages 部署

## 驗收條件
- 情境：使用電腦螢幕（寬度 > 768px）開啟 `index.html` 時，文章頂部自動呈現 16:9 高解析橫式全覽圖，點擊可放大橫向檢視。
- 情境：使用手機（寬度 ≤ 768px）開啟 `index.html` 時，文章頂部自動切換為直式長圖，文字大小適配手機，點擊可放大直向檢視。
- 情境：頁面完全符合 RWD 標準，無任何破版或橫向滾動條。
