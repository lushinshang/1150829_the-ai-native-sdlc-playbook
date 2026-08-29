# The AI-Native SDLC Playbook（本地離線手冊與深度導讀）

本專案收錄並整理由 Anthropic Claude 團隊發布的官方指南文章 **《The AI-Native SDLC Playbook》**，提供出版級的線上公開網頁（GitHub Pages，支援 RWD 自適應頂部全景導覽）、離線獨立網頁（`index.html`）、Markdown 深度導讀專文、完整中英對照原文，以及依據 `md_to_html` 規範由 `codex exec` 生成的台灣繁體中文專業資訊架構圖與專屬 RWD 全景地圖。

---

## 📢 社群分享速覽（約 200 字，可自由轉發）

> **【工程師寫 Code 快了十倍，為什麼專案上線還是那麼慢？】**  
> 
> 自從有了 AI，寫程式就像喝水一樣快，但 PR 隊列天天塞爆、上線依然卡在每週蓋章會議——真正的瓶頸早就不是「敲鍵盤」，而是兩側依然以人類速度運轉的審查流程！  
> 
> 本篇深度導讀精煉自 Anthropic 官方重磅指南《The AI-Native SDLC Playbook》（[原文出處](https://claude.com/blog/the-ai-native-sdlc-playbook)），完整拆解如何用「版本控制 Artifacts 閉環」加上「硬性 Hooks 沙盒防護欄」，讓 AI 自動跑完六大階段，人類專注在關鍵關卡審批。  
> 
> 🌐 **線上完整導讀網頁**：[https://lushinshang.github.io/1150829_the-ai-native-sdlc-playbook/](https://lushinshang.github.io/1150829_the-ai-native-sdlc-playbook/)  
> 📦 **GitHub 專案原始碼**：[https://github.com/lushinshang/1150829_the-ai-native-sdlc-playbook](https://github.com/lushinshang/1150829_the-ai-native-sdlc-playbook)

---

## 📌 來源資訊

- **原文標題**：The AI-Native SDLC playbook
- **原文副標**：How to transform your software development lifecycle with AI—stage by stage.
- **作者**：Louis Claxton (Anthropic Applied AI Team)
- **發布日期**：August 21, 2026
- **來源網址**：[https://claude.com/blog/the-ai-native-sdlc-playbook](https://claude.com/blog/the-ai-native-sdlc-playbook)

---

## 📁 核心文件導覽

| 文件名稱 | 類型 | 推薦度 | 說明 |
| :--- | :--- | :--- | :--- |
| [🌐 線上公開網頁 (GitHub Pages)](https://lushinshang.github.io/1150829_the-ai-native-sdlc-playbook/) | 🚀 線上即開網頁 | ⭐⭐⭐⭐⭐（最推薦） | 免下載直接線上閱讀，享頂部 RWD 自適應全覽圖、Notion 級護眼米白排版與 Lightbox 燈箱放大 |
| [index.html](index.html) | 🌐 本地發布網頁 | ⭐⭐⭐⭐⭐ | 瀏覽器直接開啟本地檔案，手機電腦全自適應 |
| [deep_guide.md](deep_guide.md) | 🌟 深度導讀專文 | ⭐⭐⭐⭐ | 融合專家思維與說書節奏，解構「寫 Code 快十倍，上線卻沒變快」的結構性瓶頸 |
| [the-ai-native-sdlc-playbook.md](the-ai-native-sdlc-playbook.md) | 📖 完整原文排版 | ⭐⭐⭐ | 完整中英對照原文，支援 HackMD 語法與繁中架構圖嵌入 |
| [images/overview-desktop.png](images/overview-desktop.png) | 🖥️ 橫式全覽圖 | ⭐⭐⭐⭐ | 16:9 寬幅，電腦大螢幕最佳全景導覽圖（Codex Exec 專屬繪製） |
| [images/overview-mobile.png](images/overview-mobile.png) | 📱 直式全覽長圖 | ⭐⭐⭐⭐ | 9:16 直式比例，手機 / LINE 快速滑動瀏覽的超高解析度長圖（Codex Exec 專屬繪製） |
| [README.md](README.md) | 📌 專案首頁 | — | 專案目錄結構與核心概念總覽 |

---

## 🚀 快速開始

### 1. 直接在線上閱讀
👉 **[點此開啟 GitHub Pages 線上深度導讀網頁](https://lushinshang.github.io/1150829_the-ai-native-sdlc-playbook/)**

### 2. 在本地以瀏覽器開啟
```bash
# macOS 快速開啟本地 HTML
open index.html
```

---

## 📁 檔案目錄結構

```text
.
├── README.md                                  # 本專案說明文件（含線上網址與社群短文）
├── index.html                                 # 深度導讀獨立網頁（頂部 RWD 全覽圖 + Lightbox）
├── deep_guide.md                              # 深度導讀專文（Markdown 格式）
├── the-ai-native-sdlc-playbook.md             # 完整文章 Markdown（支援 HackMD 語法）
├── images/                                    # 文章內嵌圖表與繁體中文圖片庫
│   ├── og-image.jpg                           # 文章封面圖
│   ├── hero-illustration.svg                  # 頂部向量插圖
│   ├── overview-desktop.png                   # [RWD 橫式] 16:9 電腦螢幕頂部全景導覽地圖
│   ├── overview-mobile.png                    # [RWD 直式] 9:16 手機端頂部直式全景導覽長圖
│   ├── full-preview.png                       # [全覽] 適合 LINE / 手機快速閱讀之全頁預覽長圖
│   ├── 01-sdlc-lifecycle-shifts-zh-tw.png     # [繁中] 傳統 SDLC vs AI 原生 SDLC 瓶頸轉移圖
│   ├── 02-ai-native-sdlc-overview-zh-tw.png   # [繁中] AI-Native SDLC 全景架構總覽圖
│   ├── 03-stage-controls-and-workflow-zh-tw.png # [繁中] 六大階段控制項與工作流依賴圖
│   ├── 04-incident-response-flow-zh-tw.png    # [繁中] Claude Tag 事件回應處理流
│   └── (原始英文 PNG 檔案備份)
└── sdd/                                       # SDD 開發流程記錄
    └── archive/
        ├── 2026-08-29-download-sdlc-playbook/ # 初始下載歸檔
        ├── 2026-08-29-translate-images-to-zh-tw/ # 圖片繁中化任務歸檔
        ├── 2026-08-29-create-deep-guide/      # 深度導讀任務歸檔
        ├── 2026-08-29-convert-deep-guide-to-html/ # HTML 網頁轉換任務歸檔
        ├── 2026-08-29-link-to-original/       # 導航直連官方原文與平滑滾動歸檔
        ├── 2026-08-29-review-and-polish-html/ # 總編輯審查與圖說對齊歸檔
        ├── 2026-08-29-claude-review-index-html/ # Claude 对照審查與技術補強歸檔
        ├── 2026-08-29-publish-and-share/      # 全覽長圖、社群短文與 GitHub 發布歸檔
        ├── 2026-08-29-rwd-top-overview-image/ # 頂部 RWD 自適應全覽圖基礎架構歸檔
        └── 2026-08-29-generate-rwd-overview-via-codex/ # Codex 專屬繪製 16:9/9:16 全覽圖歸檔
```

---

## 📖 文章核心章節摘要

1. **Code is no longer the bottleneck**：寫程式碼已不再是瓶頸，瓶頸移至計畫、審查、測試與部署等環節。
2. **What is an AI-native SDLC?**：從「線性交接」轉變為「以 Commit Artifact 驅動的自動化閉環工作流」。
3. **Six Stages & Plays**：
   - **Stage 01: Plan** — 以 `intent.md` 捕捉原始意圖（人或機器告警皆可觸發）
   - **Stage 02: Design** — 以 Skills 規範需求與設計，產出 `spec.md`
   - **Stage 03: Build** — Claude Code Plan 模式、Subagents 與 `CLAUDE.md`
   - **Stage 04: Test** — CI 連續評估（Continuous Evals）與 Verifier Subagent 獨立驗收
   - **Stage 05: Deploy** — Hooks 審批關卡、OS/網路層沙盒深度防禦（Sandbox Isolation）
   - **Stage 06: Maintain** — 統計指標異常閾值、Claude Security 排程掃描與 Claude Tag 線上值班
4. **Closing thoughts**：以人為主導、AI 自動化閉環驅動的現代軟體開發生命週期。
