# 任務清單：generate-rwd-overview-via-codex

- [x] 1. 使用 `codex_imagegen.py` 生成 16:9 橫式專屬全覽圖（`images/overview-desktop.png`），統整四大核心精華
- [x] 2. 使用 `codex_imagegen.py` 生成 9:16 直式專屬全覽圖（`images/overview-mobile.png`），直式適配手機與 LINE 閱覽
- [x] 3. 透過 Playwright 驗證 `index.html` 頂部 RWD 切換與 Lightbox 放大效果
- [ ] 4. 更新 `README.md` 並 commit/push 至 GitHub 觸發 GitHub Pages 部署更新

## 驗收條件
- 情境：`images/overview-desktop.png` 是一張專屬繪製的 16:9 繁體中文全景導覽地圖，整合瓶頸轉移、版本控制閉環、六大階段控制項與落地心法。
- 情境：`images/overview-mobile.png` 是一張專屬繪製的 9:16 直式繁體中文導覽圖，文字清晰，適配手機螢幕垂直閱覽。
- 情境：在電腦與手機瀏覽 `index.html` 時，頂部全覽圖能依裝置自動切換為對應的專屬全覽圖，且點擊後可在燈箱中放大檢視。
