# 提案：使用 claude -p 對照原文深度審查 index.html 導讀專文

- **分類**：測試與優化
- **短名稱**：claude-review-index-html

## 為什麼做
目前發布級網頁 `index.html` 是 Anthropic 官方指南《The AI-Native SDLC Playbook》（`the-ai-native-sdlc-playbook.md`）的中文深度導讀。為了確保導讀不僅文字流暢，且精準捕捉原文的核心技術洞察與範式轉移，需透過 Claude Code CLI (`claude -p`) 調用 `deepguide` 與 `editor-in-chief`（總編輯）技能，**將 `index.html` 與原文 `the-ai-native-sdlc-playbook.md` 進行深度對照與交叉審查**。

## 要改什麼
1. **執行 `claude -p` 進行「原文對照 + 總編輯」雙重審查**：
   - 明確告知 Claude Code：`index.html` 是原文 `the-ai-native-sdlc-playbook.md` 的深度導讀。
   - 審查面向一（**忠實度與深度**）：對照原文，檢驗導讀是否精確提煉了六大階段的關鍵 Artifacts、確定性 Hooks 與 Agentic 邊界、統計異常觸發與閉環架構，有無遺漏關鍵洞察或曲解原文。
   - 審查面向二（**說書節奏與去 AI 感**）：依據 `deepguide` 與 `editor-in-chief` 規範，審查文字流暢度、故事張力、排比拆解、繁體中文在地化語感。
2. **彙整審查報告並落實精修**：
   - 評估 Claude Code 提出的對照分析與潤稿建議，若有技術細節或文字修飾空間，同步更新至 `index.html` 與 `deep_guide.md`。
3. **驗證與 QA**：
   - 驗證 HTML 語法完整性。

## 影響範圍
- 執行 `claude -p` 指令
- 修改 `index.html`
- 修改 `deep_guide.md`
- 更新 `sdd/claude-review-index-html/proposal.md`
- 更新 `sdd/claude-review-index-html/tasks.md`
