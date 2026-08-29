# 提案：產出全覽預覽圖、總編輯 200 字社群分享文並推播至 GitHub

- **分類**：新功能
- **短名稱**：publish-and-share

## 為什麼做
專案已完成 Anthropic 官方指南《The AI-Native SDLC Playbook》的繁體中文深度導讀專文（`deep_guide.md`）與發布級網頁（`index.html`）。為了方便在社群與通訊軟體（如 LINE、FB/X）傳播推廣，並做好雲端開源備份，需要：
1. 為 `index.html` 產出適合 LINE 快速滑動瀏覽的高清晰全覽長圖。
2. 由總編輯（`editor-in-chief`）撰寫約 200 字吸睛短文（明確標註從官方來源文章提煉的導讀），更新至 `README.md`。
3. 初始化 Git 儲存庫並透過 GitHub CLI 發布上傳至 GitHub。

## 要改什麼
1. **建立 LINE / 手機適配的全覽長圖**：
   - 使用 Playwright 將 `index.html` 截取為高解析度全頁預覽長圖（`images/full-preview.png`），字體清晰、適合 LINE 或社群閱覽。
2. **總編輯撰寫 200 字吸睛分享文**：
   - 依據 `editor-in-chief` 規範，撰寫約 200 字、具備衝突感與技術張力的短文，強調是從 Anthropic 官方文章 `https://claude.com/blog/the-ai-native-sdlc-playbook` 整理的深度導讀。
   - 將分享文置入 `README.md`「📢 社群分享速覽」區塊。
3. **推播至 GitHub**：
   - 初始化本地 git 儲存庫（`git init`、`.gitignore` 配置）。
   - 建立 commit 並使用 `gh repo create` 建立公開儲存庫推播上傳。

## 影響範圍
- 新增 `images/full-preview.png`
- 修改 `README.md`
- 新增 `.gitignore`
- 初始化 `.git` 並推送至 GitHub
- 新增 `sdd/publish-and-share/proposal.md`
- 新增 `sdd/publish-and-share/tasks.md`
