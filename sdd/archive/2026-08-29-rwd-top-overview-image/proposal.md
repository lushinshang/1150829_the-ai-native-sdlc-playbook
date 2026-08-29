# 提案：在 index.html 頂部建立 RWD 自適應全覽圖（手機直式 / 螢幕橫式）

- **分類**：新功能
- **短名稱**：rwd-top-overview-image

## 為什麼做
使用者希望在 `index.html` 文章頂部提供全景導覽圖，且具備極致的響應式體驗（RWD）：
- 在電腦大螢幕（Desktop / Landscape）瀏覽時，展示高解析度的**橫式全景架構圖**（寬幅 16:9，一眼看清全流程與核心閉環）。
- 在手機窄螢幕（Mobile / Portrait）瀏覽時，自動無縫切換為**直式導覽長圖**（直式比例，手機單手自然滑動瀏覽與點擊放大）。

## 要改什麼
1. **準備橫式與直式全覽圖資源**：
   - 橫式全景圖：`images/overview-desktop.png`（高畫質橫幅架構圖，最適大螢幕閱讀）。
   - 直式長圖：`images/overview-mobile.png`（直式排版高畫質導覽長圖，最適手機閱讀）。
2. **在 `index.html` 頂部置入 RWD `<picture>` 組件**：
   - 使用 HTML5 `<picture>` 標籤搭配 `media="(max-width: 768px)"` 與 `media="(min-width: 769px)"`。
   - 支援原生 Lightbox 點擊放大，點擊時依當前裝置螢幕精準放大對應版本。
3. **優化 CSS RWD 響應式佈局**：
   - 確保頂部全覽圖在桌面與手機端均有完美的邊距、陰影與圓角。
4. **驗證與更新發布**：
   - 透過 Playwright 驗證桌面版（1280x800）渲染橫式、手機版（390x844）渲染直式。
   - 同步更新至 GitHub 與 GitHub Pages。

## 影響範圍
- 新增/優化 `images/overview-desktop.png` 與 `images/overview-mobile.png`
- 修改 `index.html`
- 修改 `README.md`
- 新增 `sdd/rwd-top-overview-image/proposal.md`
- 新增 `sdd/rwd-top-overview-image/tasks.md`
