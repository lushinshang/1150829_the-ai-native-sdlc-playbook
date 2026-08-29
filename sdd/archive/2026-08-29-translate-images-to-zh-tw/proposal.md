# 提案：使用 Codex Exec 與 md_to_html 規範將文章圖表翻譯為台灣繁體中文

- **分類**：新功能
- **短名稱**：translate-images-to-zh-tw

## 為什麼做
目前 `images/` 目錄下的 4 張核心架構圖皆為英文原文。為了讓台灣讀者在閱讀《The AI-Native SDLC Playbook》時能更直觀、輕鬆地掌握核心概念，需依照 `md_to_html` 規範，利用 `codex exec`（`codex_imagegen.py`）將這些圖表重新繪製並翻譯為白話易懂、具備台灣 IT/AI 專業用語的繁體中文資訊圖表。

## 要改什麼
1. **分析原圖結構與內文意涵**：
   - `01-sdlc-lifecycle-shifts.png`（傳統 vs AI-Native 生命週期各階段時間與瓶頸轉移）
   - `02-ai-native-sdlc-overview.png`（AI 原生 SDLC 閉環架構與各階段產出 Artifacts）
   - `03-stage-controls-and-workflow.png`（六大階段控制項、防護機制與執行相依順序圖）
   - `04-incident-response-flow.png`（Claude Tag 即時線上值班與事件處理流程）
2. **撰寫繁體中文 Prompt 並執行 Codex 生成**：
   - 參考 `md_to_html` 提示詞範本（包含台灣 IT/資安/AI 專業用語、白話易懂、清晰版面、16:9 比例）。
   - 透過 `python3 /Users/lanss/.gemini/config/skills/md_to_html/scripts/codex_imagegen.py` 逐一執行生成。
3. **儲存繁體中文圖片並更新 Markdown / README 引用**：
   - 輸出為繁體中文版圖片（例如 `images/01-sdlc-lifecycle-shifts-zh-tw.png` 或直接覆蓋/並存於 `images/`）。
   - 更新 `the-ai-native-sdlc-playbook.md` 與 `README.md` 中的圖表標籤與路徑。

## 影響範圍
- 新增 `sdd/translate-images-to-zh-tw/proposal.md`
- 新增 `sdd/translate-images-to-zh-tw/tasks.md`
- 新增/更新 `images/` 內的 4 張繁體中文架構圖
- 修改 `the-ai-native-sdlc-playbook.md`
- 修改 `README.md`
