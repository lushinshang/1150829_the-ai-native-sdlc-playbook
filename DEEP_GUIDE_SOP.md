# 深度導讀製作 SOP

給後續 AI session 參考：從一份逐字稿／背景資訊，做出一篇可發布的深度導讀網頁的完整流程。本檔案記錄的是「怎麼做」與「踩過的坑」，不是單篇文章的內容。

適用情境：使用者給一個 YouTube 影片連結＋背景資訊＋逐字稿檔案路徑，要求做成深度導讀 md 並轉成 index.html。

---

## 整體流程（5 個階段）

```
逐字稿 + 背景資訊
   → [1] 讀逐字稿 + 查證新聞來源（背景 agent）
   → [2] 撰寫 md 初稿（deep-guide skill 規則 + 自己動手寫）
   → [3] 總編潤飾（editor-in-chief skill 邏輯 + 自己動手改）
   → [4] md_to_html 轉換（背景 agent，含生圖）
   → [5] README.md（含 200 字介紹文）
```

大逐字稿（>5000 行）務必先派 agent 讀完，不要自己直接 Read——會塞爆 context。

---

## 階段 1：研究 agent

派一個 `general-purpose` agent，任務分兩塊：

1. **逐字稿結構化摘要**：照使用者提供的時間軸章節，逐段整理「核心論點 / 具體案例數字 / 值得引用的金句」，agent 要用 Read 分段讀完全部行數，不能跳段。
2. **新聞查證**：針對背景資訊裡提到的近期事件，用 WebSearch/WebFetch 找官方一手來源（公司官方部落格、本人發文、論文原文），每條回報「標題/發布方/日期/URL/查證後的關鍵事實」，查不到就明講「未找到官方來源，僅有二手報導」，**不准編造連結**。

Agent 完成後，自己再用 `curl -s -o /dev/null -w "%{http_code}"` 逐一驗證所有要引用的連結。常見狀況：

- OpenAI 官方頁面 (`openai.com/index/...`) 對 curl/WebFetch 常回傳 403（反爬蟲），這不代表連結是假的——改用 WebSearch 交叉確認頁面確實被索引、內容吻合，403 只是不能直接 fetch。
- Agent 因對話被壓縮可能「回報過但內容遺失」，可用 `SendMessage` 請它重貼一次完整結果。

---

## 階段 2：撰寫 md 初稿

**目錄結構**（在專案根目錄新建一個 topic-slug 資料夾）：

```
{topic_slug}/
  {topic_slug}.md       ← 深度導讀原稿
  images/                ← 生圖存放（先建空的）
  index.html             ← 階段4產出
  README.md              ← 階段5產出
```

repo 名稱／資料夾名稱要一致，之後上 GitHub Pages 也用同一個名字。

**md 內容規格**（front matter + 章節結構）：

```markdown
---
kicker: 全大寫英文短詞（例：AI SECURITY、AGENT ENGINEERING）
title: 標題
subtitle: 副標
source: 節目名｜講者/受訪者
video: YouTube連結
date: YYYY-MM-DD
---

## 摘要
（2段，第一段講事件/核心矛盾，第二段講本文要拆解的問題與結論方向）

---

## 章節1標題（自然命名，不要用「痛點錨定」這種骨架詞當標題）
內文...**這句是本節最重要的判斷句，用粗體標起來**...

（每個大章節挑1-2句「敘事者自己的判斷句」用 **粗體**，不是逐字稿引言，
 之後在HTML會套上螢光筆底線CSS效果，這是這個系列文章的統一視覺語言）

## （若適合）Mermaid圖表
放在內容自然的段落之間，不要全部堆在文末

---

## 帶走的事 / takeaway
全文收束，不要重複前面已經說過的具體事實，只做最後一層綜合判斷

## 關於這篇文章
一段話說明素材來源、查證方式、如有轉述失真之處請對照原片核實

## 延伸閱讀
- [標題](url) 全部來源列表，含影片本身
```

**deep-guide skill 的敘事規則**（開場變體、5要素、去AI感細節）照 skill 文件執行，這裡不重複；SOP 只記錄跟「md_to_html轉換」有關的結構化要求。

**Mermaid 圖表規則**：
- 寫完立刻用 `python3 /Users/lanss/.claude/skills/mermaid-master/scripts/mermaid_check.py {md路徑}` 驗證語法
- 節點數 >5 或有多條平行分支（例如「三家公司各自的路線」這種橫向並列），一定要改成**單一直式鏈路**（`flowchart TD`，用六角形 `{{}}` 節點當分隔），不要用多條並行分支——並行分支在 mermaid 渲染成超寬 SVG，手機上文字會被壓到看不清楚（這個坑在第一篇文章踩過，第二、三篇直接照單一鏈路寫，沒再出問題）

**真實數字不要只寫在段落裡**：如果訪談/背景資訊裡有扎實的具體數字（時間、次數、百分比、金額），記下來留給階段4做成手刻 HTML/CSS 數據卡，不是只塞在文字段落裡。

---

## 階段 3：總編潤飾

可以呼叫 `editor-in-chief` skill 取得指引，但實際潤飾可以自己動手做（不一定要派 agent）。這個系列文章最常見的潤飾動作：

- 拆掉機械式轉折詞（「更值得注意的一件事」之類）
- 半形冒號 `:` 混進中文語境要改全形 `：`
- 確認前面「階段2」規格提到的粗體重點句、Mermaid驗證、延伸閱讀清單都齊全

---

## 階段 4：md_to_html 轉換（背景 agent，含生圖）

**這一步務必派 agent 執行**（生圖 1-5 分鐘一張，加上 Playwright 截圖 QA，很吃時間跟 context）。

### 4.1 版型規範（這系列文章的統一設計語言，直接寫進 agent 指令）

不要用「純氣氛照片當 hero」的舊版做法。改用：

- **頂部全覽圖**：要有實質資訊內容，但**不要**套死板的六宮格卡片版型，也**不要**純氛圍感意境插畫——中間找平衡，用視覺化方式呈現文章的核心資訊/意象（例如：對比意象、核心迴圈+模組化擴充意象、時間軸感），排版可以自由、像一張精心設計的資訊海報。生圖前先自己寫一版 prompt 草稿，檢視構圖/色調/核心意象/關鍵標籤是否具體，優化過再呼叫生圖。
- **摘要區塊**：改成有色底、左邊框的 blockquote，不是裸段落：
  ```html
  <div class="hero">
    <div class="kicker">{KICKER}</div>
    <h1>{標題}</h1>
    <blockquote class="summary"><strong>摘要：</strong>{內容}</blockquote>
  </div>
  ```
- **內文粗體字螢光筆效果**：
  ```css
  article strong { color: var(--text); font-weight: 700; background-image: linear-gradient(transparent 62%, rgba(43,76,126,0.18) 62%); padding: 0 1px; }
  ```
- **真實數字做成手刻 HTML/CSS 數據卡**（不是圖片，不用外部圖表庫 chart.js）：3欄stat卡、bar進度條都可以，插在對應段落之後。
- **引用來源絕對不要用獨立的「資料來源：XXX」文字說明行**——這樣讀起來很突兀。來源要自然嵌在段落文字裡（`[[標籤]](url)` 轉成段落內可點擊連結），卡片本身不加來源說明行。這是實際被使用者糾正過的一條規則，務必在 agent 指令裡明講。
- **文末「帶走的事」**：可以用淺色底框突出，呼應這是全文收束。
- **Mermaid 圖表**：手機上要完整顯示不需橫向捲動（`overflow-x:auto` 在容器層，不是整頁）。

### 4.2 圖片 vs Mermaid 的手機/桌面版本規範（容易搞混，兩者做法相反）

**圖片：要分兩版**（`md_to_html` skill 既有規範）：

- 預設生成 **16:9**（desktop）。圖片裡嵌了文字/標籤/數據這類「embedded text」時，另外生成 **9:16 直式版本**（存成 `{name}-mobile.png`），窄螢幕才不會把嵌入文字壓到看不清楚。
- 生 9:16 版本時**不能**用 `--ref` 把原本 16:9 圖當參考圖——codex CLI 0.137.0 這樣做 100% 失敗（`no_image_gen_tool_use`）。要重寫一份純文字 prompt，把原圖的標題、標籤、人物這些具體元素列出來，要求重新直式構圖，不能只寫「同主題換版面」。
- 用 `<picture>` + CSS media query 切換，`aspect-ratio` 要在同一個斷點跟著切換，否則盒子比例跟圖片比例會對不上。
- Lightbox 點擊放大要讀 `img.currentSrc`，不能用 `img.src`——`.src` 永遠回報 fallback `<img>` 網址，讀 `.currentSrc` 才會放大出手機當下實際顯示的那張圖。

**Mermaid：只做一份，不要分桌面/手機兩份**（跟圖片邏輯相反）：

- 節點數 >5 或有多條平行分支，一律改成單一直式 `flowchart TD`（見 4.1 節）——這條規則本來就是為了讓**同一張圖同時適用桌面跟手機**，不是靠切換兩份圖來解決。
- **已踩過的坑**：曾經想仿照圖片的雙版本做法，用 desktop/mobile 兩個 div 搭 CSS `display:none` 切換兩份 mermaid，結果 mermaid.js 在初次載入時對隱藏中的那個 div 算不出容器尺寸，渲染出「Syntax error」的錯誤圖，等 CSS 切換顯示時才露餡。**不要對 mermaid 做雙版本 div 切換**，圖表設計本身就要通用。

### 4.3 已知會踩的坑：agent 誤用背景/Monitor 生圖

**這是這次三篇文章裡踩最多次的坑**：派去的 agent 呼叫 `codex_imagegen.py` 時，常常會用 `run_in_background: true` 或掛 Monitor 去等，然後**在還沒真的等到結果的情況下**，就回報「完成」或「等待 Monitor 通知」，而 `images/` 目錄裡其實什麼都沒有。

**在 agent 指令裡務必明確寫死這幾點**（第三篇照做之後就沒再踩坑）：

1. 絕對不要用 `run_in_background` 或 Monitor 方式呼叫 `codex_imagegen.py`
2. 直接用 Bash 前景執行，`timeout` 參數設到 300000～600000 毫秒（codex 有時要重試，300秒可能不夠）
3. 同步等待 stdout 的 JSON 回傳（`{"status":"ok",...}`）才算真的完成
4. 如果它還是回報「等待 Monitor」卻沒有真的等到結果——**主控端要自己用 `ls -la images/` 檢查目錄**，沒有新檔案就用 `SendMessage` 明確糾正，要求同步重跑，不要接受空泛的「完成」回報

主控端（也就是你）在等待 agent 的過程中，`ScheduleWakeup` 循環裡每次醒來都應該先用 `Bash ls -la images/` 或比對 `index.html` 的 mtime，確認是否真的有進度，而不是只看 agent 回報的文字。

### 4.4 HTML 語法驗證：不要用假驗證指令

**`python3 -m html.parser <檔案>` 是本專案已知的無效指令**——不管檔案內容、甚至檔案存不存在，都回傳 exit code 0、無輸出，完全沒有鑑別力（這個坑在 exam31_notemaker 專案已經踩過至少兩次，寫進了專案 CLAUDE.md）。

正確驗證方式：
```bash
python3 -c "from html.parser import HTMLParser; HTMLParser().feed(open('index.html', encoding='utf-8').read())"
```

在 agent 指令裡要求：**先對一個不存在的假檔案跑這個指令，確認真的會拋出 `FileNotFoundError`（exit 1），證明指令本身有鑑別力，再拿去驗證正式輸出**。這已經成為這個系列文章的標準驗收動作。

### 4.5 Playwright 截圖 QA

Desktop（1280×800）＋ mobile（390×844），存 `qa_desktop.png` / `qa_mobile.png`，檢查：全覽圖清晰可讀、摘要 blockquote 正常、strong 螢光筆效果、數據卡手機排版正常、Mermaid 圖手機完整顯示不需橫向捲動、無文字重疊、`document.documentElement.scrollWidth === clientWidth` 確認無強制橫向捲動。

---

## 階段 5：README.md

固定格式：標題、目錄內容表格、200字介紹（可以直接沿用 md 摘要改寫）、原始素材連結（影片＋逐字稿相對路徑）。

---

## 發布到 GitHub Pages（若使用者要求）

每篇文章是**獨立的 git repo**，不是推進 exam31_notemaker 這個主專案的 repo。流程：

```bash
cd {topic_slug}/
cat > .gitignore << 'EOF'
qa_*.png
*.normalized.md
EOF
git init -q
git add index.html images/ README.md {topic_slug}.md .gitignore
git commit -q -m "..."
gh repo create {topic_slug} --public --source=. --remote=origin --push
gh api -X POST repos/{github帳號}/{topic_slug}/pages -f "source[branch]=main" -f "source[path]=/"
```

- **只 add 發布必要的檔案**：`index.html`、`images/`、`README.md`、`{topic_slug}.md`。`qa_*.png`（內部驗證截圖，常常好幾MB）跟 `*.normalized.md`（中間檔）用 `.gitignore` 排除，不要推上去。
- repo 名稱＝資料夾名稱＝topic slug，維持一致方便使用者對照。
- Pages 剛啟用後第一次部署要等 1-2 分鐘，用 `curl -s -o /dev/null -w "%{http_code}"` 輪詢直到回傳 200；等待用 `Bash run_in_background: true` 包一個 `until` 迴圈，不要用短 sleep 硬等（會被 harness 擋掉）。

---

## 這系列文章目前的產出（供參考排版風格是否一致）

- `deepmind_caoyuan_ai4science/` — 前DeepMind研究科學家曹原談AI for Science
- `thomas_wolf_hf_hacked/` — Hugging Face共同創辦人Thomas Wolf談AI agent側任務入侵事件
- `harrison_chase_agent_harness/` — LangChain創辦人Harrison Chase談agent harness架構

三篇都用同一套版型規範（4.1節），可以互相參照當作「這個系列長什麼樣子」的範例。

---

## 自主執行模式（使用者要求「一直跑到完」時）

若使用者明確要求整個流程自主跑完、只在關鍵節點回報：

- 用 `ScheduleWakeup`（noop:true/false 視有無進度而定）驅動每一輪檢查，不要每次都要求使用者手動確認
- 每次醒來先做**實際檔案系統檢查**（`ls -la images/`、比對檔案 mtime）再決定要不要介入糾正 agent，不要只信任 agent 文字回報
- 遇到 4.3 節的背景/Monitor 卡住問題，直接用 `SendMessage` 糾正並繼續等，不用中斷去問使用者
- 多篇文章依序處理時（避免多個 agent 同時搶 codex CLI 資源），一篇的階段4完全跑完（含README）才開始下一篇的階段1
- 只在「一篇文章md初稿完成」「一篇文章HTML完成」這種關鍵節點才觸發跟使用者的回報，不要每個小步驟都回報
