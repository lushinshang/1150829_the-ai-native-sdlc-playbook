# 任務清單：translate-images-to-zh-tw

- [x] 1. 解析 4 張核心英文原圖內容與結構，編寫符合台灣用語的繁體中文 Prompt
- [x] 2. 使用 `codex_imagegen.py`（codex exec）逐一生成 4 張 16:9 台灣繁體中文架構圖表至 `images/`
- [x] 3. 更新 `the-ai-native-sdlc-playbook.md` 與 `README.md` 引用繁體中文版圖片
- [x] 4. 驗證圖片內容文字準確性、解析度與 Markdown 連結完整度

## 驗收條件
- 情境：當檢視 `images/` 目錄時，已生成 4 張對應原圖內容的台灣繁體中文資訊圖表，且文字使用台灣 IT/AI 習慣用語（例如：生命週期、規格書、關卡/審批、控制項、值班回應等），無簡體中文或中國大陸用語。
- 情境：當在本地檢視 `the-ai-native-sdlc-playbook.md` 時，文章中引用的架構圖表皆已更新為繁體中文版本，圖片能正常加載且圖文對應一致。
