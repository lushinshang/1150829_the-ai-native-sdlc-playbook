# 任務清單：download-sdlc-playbook

- [x] 1. 抓取目標網頁 HTML 並分析文章本文區塊與圖片 URL 清單
- [x] 2. 下載所有文章內嵌圖片至本地 `images/` 目錄
- [x] 3. 解析本文 HTML 轉為結構完整、排版乾淨的 Markdown（`the-ai-native-sdlc-playbook.md`），並將圖片引用替換為本地相對路徑
- [x] 4. 驗證 Markdown 語法、圖片顯示與文字完整度

## 驗收條件
- 情境：當在本地檢視 `the-ai-native-sdlc-playbook.md` 時，文章標題、段落、清單、程式碼區塊等結構均完整保留且符合 HackMD 相容 Markdown。
- 情境：當文章中有引用圖片時，圖片均已下載至 `images/` 資料夾，且 Markdown 中的圖片路徑為相對路徑（例如 `![alt](images/xxx.png)`），能正常離線載入顯示。
