# 任務清單：claude-review-index-html

- [x] 1. 執行 `claude -p` 命令，傳入 `index.html`、原文 `the-ai-native-sdlc-playbook.md` 以及 `deepguide` / `editor-in-chief` 規範，取得完整的對照審查報告
- [x] 2. 評估 Claude Code 的審查報告，針對「原文關鍵洞察補充」與「總編輯去 AI 感潤飾」落實修改至 `index.html` 與 `deep_guide.md`
- [x] 3. 驗證 HTML 語法與視覺排版完整度

## 驗收條件
- 情境：`claude -p` 的審查提示詞明確標註 `index.html` 為 `the-ai-native-sdlc-playbook.md` 的深度導讀，並產出包含「原文核心意旨覆蓋度分析」與「總編輯文字審查」的完整報告。
- 情境：根據審查意見完成精修，導讀專文既不失原文的工程深度，又維持極度流暢自然的說書人節奏與台灣繁體中文語感。
