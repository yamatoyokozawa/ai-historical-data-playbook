# 以AI代理構建歷史資料數據：通用手冊
# Building Datasets from Historical Records with AI Agents: A General Playbook

版本 Version 1.1（2026-12-07）｜中英對照 Chinese–English

> **給AI代理的指示 / Instruction to the AI agent**
> 把本手冊當作工作規範。每一階段開始前，先讀該階段的「失敗類型」「預防規則」「自動檢查」，並在產出中留下檢查結果。遇到需要人判斷的事項，不要自行決定：記入「待決事項」檔案，跳過並繼續，最後一併報告。
> Treat this playbook as your operating rules. Before each stage, read its *failure modes*, *prevention rules* and *automated checks*, and record the check results in your outputs. Never decide on matters reserved for the human: log them in the pending-decisions file, skip, continue, and report them together at the end.

---

## 0. 本手冊的目的與適用範圍 / Purpose and scope

**中文**
應用微觀研究常需要從印刷名冊、年報、職員錄、電話簿、檔案影像、網頁存檔等歷史資料建立「個人（或單位）×時間」的面板。AI代理能把轉錄、配對、追蹤的速度提高一個數量級，但錯誤也以同樣的速度累積，而且往往是**系統性的**（同一條錯誤規則套用到成千上萬筆紀錄）。本手冊的核心主張是：

1. 用AI節省下來的時間，應投入**驗證設計**，而不是更多的分析。
2. 每一種已知的失敗類型，都要有**事前的預防規則**和**事後的自動檢查**。
3. 只能由人做的判斷（定義、制度解釋、取捨）必須明確記錄，AI不得代為決定。

本手冊不綁定任何特定資料、國家或時期。附錄的「事例篇」（另一檔案）示範如何把這些通則落實到一個具體研究。

**English**
Applied micro research often needs person- (or unit-) by-time panels built from printed registers, annual reports, staff lists, telephone directories, archival images and web archives. AI agents speed up transcription, linkage and tracing by an order of magnitude, but errors accumulate just as fast and are usually **systematic** (one wrong rule applied to thousands of records). The core claims of this playbook:

1. Spend the time AI saves on **verification design**, not on more analysis.
2. Every known failure mode needs a **preventive rule** applied beforehand and an **automated check** applied afterwards.
3. Judgements only a human can make (definitions, institutional interpretation, trade-offs) must be logged explicitly; the agent never makes them.

The playbook is not tied to any dataset, country or period. The separate *case study* shows how these rules were applied in one concrete project.

---

## 1. 基本原則 / Core principles

| # | 原則 Principle | 說明 Explanation |
|---|---|---|
| P1 | **不推估 Never impute silently** | 資料沒有寫的值（日期、出生年月、去向）不得推估。只可記錄「資料所載」或「範圍」（最早／最遲）。如需敏感度分析，另行明示。<br>Never fill in values a source does not state. Record only what is stated, or a bound (earliest/latest). Sensitivity analyses that assume values must be labelled as such. |
| P2 | **雙向檢查 Audit both directions** | 假陽性與假陰性（例如假離職與假在職）、處理組與對照組，必須用同一程序、同等力度檢查。只修正一個方向會令估計系統性偏移。<br>False positives and false negatives (e.g. false exits and false stays), treated and control units, must be audited with the same procedure and effort. Correcting one direction only biases estimates. |
| P3 | **缺席不等於事件 Absence is not an event** | 某人在某資料中消失，只有在該資料「本應觀察到他」時才算事件；否則是截尾。<br>Disappearing from a source counts as an event only if that source *would have observed* the unit; otherwise it is censoring. |
| P4 | **紀錄有時點 Every record has an as-of date** | 每一筆紀錄都要附「資料反映的時點」，而非出版日期。舊資訊不得當作新證據。<br>Attach to every record the date the information refers to, not the publication date. Stale information is not current evidence. |
| P5 | **人判斷、AI執行 Humans decide, agents execute** | 定義、制度解釋、樣本取捨、主推定的選擇由人決定並記錄；AI提出選項與後果。<br>Definitions, institutional interpretation, sample choices and the primary specification are decided and logged by the human; the agent lays out options and consequences. |
| P6 | **先定義後看結果 Define before you look** | 事件定義、處理對象、主推定須在看到估計結果之前，依制度或理論決定並寫下理由。之後的更改必須並列舊版結果。<br>Fix event definitions, treatment eligibility and the primary specification from institutions or theory before seeing estimates, and write down why. Any later change must report the old version alongside. |
| P7 | **文件由數據生成 Documents are generated from data** | 報告與簡報中的每一個數字、方法描述，都由程式從計算結果與設定檔自動帶入；不得手抄。<br>Every number and method description in reports and slides is filled in by code from results and configuration files; never typed by hand. |
| P8 | **每步可追溯、可重啟 Traceable and resumable** | 每階段輸出獨立檔案；長時間作業逐筆儲存，可在中斷處續跑；保留備份與變更紀錄。<br>Each stage writes its own files; long jobs save after every item and resume where they stopped; keep backups and a change log. |

---

## 2. 專案結構與工作紀錄 / Project setup and logs

**中文**
建立以下結構（名稱可改，但功能要齊）：

```
project/
  raw/            原始影像、影片、下載的網頁（唯讀）
  transcripts/    第一次、第二次轉錄（分開存放）
  adjudication/   差異清單與裁定結果
  reference/      別名表、縮寫辭典、非人名詞表、分類規則、資料覆蓋表
  linked/         配對後的個人主檔
  verified/       外部資料核實的日期與事件（附來源與日期種類）
  panel/          面板資料與估計輸入
  checks/         各項自動檢查的輸出
  reports/        由程式生成的報告與簡報
  logs/           DECISIONS.md（人做的決定）、PENDING.md（待決事項）、CHANGELOG.md
```

三個必備的紀錄檔：
- **DECISIONS.md**：人做過的每個決定（日期、內容、理由、影響範圍）。AI在每次開工前讀取，不得重新討論已決定的事。
- **PENDING.md**：AI遇到須人判斷的事項時寫入，附選項與各自後果；跳過並繼續。
- **CHANGELOG.md**：每次規則或資料修改（修改前後的主要數字）。

**English**
Create the structure above (names may differ; functions may not). Three mandatory logs:
- **DECISIONS.md** – every decision the human has made (date, content, reason, scope). The agent reads it before each session and never re-litigates settled items.
- **PENDING.md** – the agent writes items needing human judgement, with options and consequences, then skips and continues.
- **CHANGELOG.md** – every change of rule or data, with headline numbers before and after.

---

## 流程一覽 / The nine stages at a glance

以下第3–10節與第12節各對應一個階段。每一節的順序相同：**作業 → 難處 → 對應的失敗類型 → 做法與指示 → 預防規則 → 自動檢查**；後面各項都由「難處」推出。
Sections 3–10 and 12 each cover one stage, in the same order: **task → difficulty → failure modes → steps and instructions → prevention → checks**; everything after the difficulty follows from it.

| 階段 Stage | 節 § | 作業：輸入 → 產出 Task: input → output | 主要難處 Main difficulty |
|---|---|---|---|
| 1 清點 Inventory | 3 | 資料、頁面 → 覆蓋表 / sources, pages → coverage matrix | 誰不會出現 / who will not appear |
| 2 轉錄 Transcribe | 4 | 影像 → 表格 / images → tables | 誤讀、錯欄、非人名列 / misreads, shifted columns, non-person rows |
| 3 盲讀 Blind second pass | 5 | 影像 → 第二份表 / images → second table | 照抄第一次結果 / copying the first pass |
| 4 裁定 Adjudicate | 6 | 兩份表 → 定稿 / two tables → final | 無法追溯的裁定 / untraceable decisions |
| 5 配對 Link | 7 | 各時點紀錄 → 個人 / records → persons | 寫法不一、同名、縮寫多義 / variants, namesakes, ambiguous abbreviations |
| 6 追蹤 Trace | 8 | 個人 → 在職或離開的證據 / persons → status evidence | 痕跡少、日期種類混雜 / few traces, mixed date kinds |
| 7 事件 Events | 9 | 證據 → 事件判定 / evidence → event verdicts | 缺席不等於事件 / absence is not an event |
| 8 面板 Panel | 10 | 判定 → 人×區間 / verdicts → person × interval | 邊界日期 / boundary dates |
| 9 報告 Report | 12 | 結果檔 → 文件 / results file → documents | 數字與文字不一致 / numbers and text drift apart |

---

## 3. 資料清點與擷取 / Source inventory and capture

**中文**

**作業**：把所有資料來源與頁面清點成清單與資料覆蓋表。

**難處**（為何會出錯）
- 每份資料只涵蓋部分單位，而文件本身不會說明誰「不會出現」。
- 拍攝或下載時會漏頁、模糊。
- 未清點就開始轉錄，覆蓋的缺口之後會被誤當作事件。

**對應的失敗類型**
- F2 不可觀察的子群體被當作離開；F12 覆蓋缺口令事件時點錯位。

**做法與給代理的指示**
1. 列出所有資料來源：名稱、版次、反映時點、涵蓋的單位範圍（哪些機構、哪些職級、哪些人**不會**出現）、取得方式。
2. 用相機或影片擷取時，建立頁碼清單，標記缺頁、模糊頁、影片中未拍到的頁。
3. 填寫**資料覆蓋表**（見F2）：資料 × 子群體，標明「可觀察／不可觀察／部分」。

**預防規則**
- 未建立覆蓋表之前，不得定義「離開」事件。
- 缺頁必須列入待補清單，不得默默跳過。

**自動檢查**
- 每個資料版次的頁碼連續性；每個子群體在各版次的出現人數（突然歸零即覆蓋問題的訊號）。

**人工確認**（何時交人判斷）
- 缺頁、模糊頁由人重新拍攝或取得；補拍前，該頁上的人不作判定。
- 資料不涵蓋哪些人，需要人依制度知識確認。

**English**

*Task:* Inventory every source and page into a list and a coverage matrix. *Difficulty:* Each source covers only part of the population and never says who will *not* appear; capture misses or blurs pages; if transcription starts before the inventory, coverage gaps are later mistaken for events.

1. List every source: title, edition, reference date, coverage (which organisations, ranks and people will *not* appear), access method.
2. When capturing by camera or video, keep a page list and flag missing, blurred or unfilmed pages.
3. Fill in a **coverage matrix** (see F2): source × subgroup, marked observable / not observable / partial.

Failure modes: F2, F12. Prevention: no exit definition before the coverage matrix exists; missing pages go to a to-do list, never silently skipped. Checks: page continuity per edition; head counts per subgroup per edition (a sudden drop to zero signals a coverage problem). Human checks: Missing or blurred pages are re-captured by the human; until then, people on those pages are not classified. Which people a source cannot see is confirmed by the human from institutional knowledge.

---

## 4. 轉錄 / Transcription

**中文**

**作業**：把影像逐頁轉成結構化表格，每一列都能追溯到影像的位置。

**難處**（為何會出錯）
- 版面不一（跨欄、跨頁、續表）。
- 影像中混有非人名列（空缺、合計、標題）。
- 字跡不清時，代理傾向猜測補全。
- 備註容易附錯列。

**對應的失敗類型**
- F4 非實體列被當作個人；F8 欄位錯位、備註附錯列；F6 異體字與誤讀。

**做法與給代理的指示**
1. 先定義欄位（姓名的各部分、職級、單位、日期、備註、頁碼、行號、來源影像檔名）。每一列必須能追溯到影像的位置。
2. 不確定的字以統一符號標記（例如「[?]」），不得猜測補全。
3. 版面跨欄、跨頁、表格續行要明確處理；備註欄要記錄它屬於哪一列。
4. 非人名的列（空缺、待補、合計、標題列）要標記，不得當作人。

**預防規則**
- 建立**非人名詞表**（空缺、待定、署理、從缺、合計等各語言用語），轉錄時即標記。
- 每列至少要有一個能識別個人的欄位（姓名或編號），否則不得進入配對。
- 備註必須以行號連結到對應的列。
- 同一人在同一版次出現多次時，各列的備註應合併判斷。

**自動檢查**
- 非人名詞表比對；每列識別欄位非空；同一頁同一欄位的格式一致性（例如日期欄全是日期）。

**人工確認**（何時交人判斷）
- 多次重讀仍無法辨認的字，交人看原件或補拍。

**English**

*Task:* Turn images page by page into structured tables, every row traceable to a location in an image. *Difficulty:* Layouts vary (multiple columns, page breaks, continued tables); images mix in non-person rows (vacancies, totals, headers); agents guess illegible characters; remarks attach to the wrong row.

Define fields first (name parts, rank, unit, dates, remarks, page, line, image file). Every row must trace back to a location in an image. Mark uncertain characters with one symbol (e.g. “[?]”); never guess. Handle multi-column layouts, page breaks and continued tables explicitly; link each remark to its row. Flag non-person rows (vacant, to be filled, totals, headers).

Failure modes: F4, F8, F6. Prevention: a **non-entity term list** in every language of the source; at least one identifying field per row before linkage; remarks linked by line number; when a person appears more than once in one edition, read the remarks of all rows together. Checks: term-list matching; non-empty identifiers; per-column format consistency on each page. Human checks: Characters still illegible after repeated re-reads go to the human, who checks the original or re-captures the page.

---

## 5. 獨立的第二次轉錄 / Independent second transcription

**中文**

**作業**：由另一代理在看不到第一次結果的情況下再轉錄一次，並自動比對。

**難處**（為何會出錯）
- 同一模型會重複同樣的誤讀。
- 看過第一次結果的重讀會照抄。
- 格式差異（全形半形、空白、異體字）會製造假差異。

**對應的失敗類型**
- F8 結構性錯誤（欄位錯位、漏列、重複列）；F6 誤讀。

**做法與給代理的指示**
1. 第二次轉錄由另一個代理（或另一個工作階段）進行，**看不到**第一次的結果（盲讀）。
2. 只需對分析相關的頁面做第二次轉錄；明顯無關的頁可省略，但要記錄省略理由。
3. 兩次結果自動比對，產生差異清單。

**預防規則**
- 第二次轉錄的指示中不得包含第一次的內容。
- 比對前先做相同的正規化（全形半形、空白、異體字），避免假差異。

**自動檢查**
- 差異率按頁、按欄位統計；差異率異常高的頁整頁重讀。

**人工確認**（何時交人判斷）
- 差異率異常高的頁，整頁重讀後仍高時，交人判斷是否重新擷取。

**English**

*Task:* Have a different agent transcribe again without seeing the first pass, and compare automatically. *Difficulty:* The same model repeats the same misreadings; a re-read that sees the first pass copies it; formatting differences (width, spaces, variant characters) create false discrepancies.

A different agent (or session) transcribes again *without seeing* the first pass (blind). Second passes may be limited to analysis-relevant pages, with the reason logged. Compare automatically to produce a discrepancy list. Prevention: never include first-pass content in the second-pass prompt; apply the same normalisation (width, spaces, variant characters) before comparing. Checks: discrepancy rates per page and field; re-read pages with unusually high rates. Human checks: If a page's discrepancy rate stays high after a full re-read, the human decides whether to re-capture it.

---

## 6. 差異裁定 / Adjudication

**中文**

**作業**：對照影像裁定兩次轉錄的每一項差異，並套用到資料。

**難處**（為何會出錯）
- 裁定若不留理由與信心，之後無法追溯或重做。
- 套用程式可能覆寫既有的裁定。
- 有些差異無法從影像判斷。

**對應的失敗類型**
- F8；套用程式覆寫既有裁定。

**做法與給代理的指示**
1. 每一項差異由第三方（另一代理或人）對照影像裁定，記錄：差異內容、裁定結果、理由、信心。
2. 無法判斷的保留第一次結果並標記「不確定」，列入敏感度分析。
3. 裁定結果套用時，只套用新的裁定檔，不得重新編號或覆寫舊檔。

**預防規則**
- 裁定檔編號只增不減；套用程式只處理指定範圍。
- 套用前後各存一份資料備份。
- 原書本身的誤記（重讀影像也無法解決）附影像交人判斷，並記入DECISIONS.md。

**自動檢查**
- 套用後重新比對：已裁定的差異應全部消失；未裁定的差異數目不變。

**人工確認**（何時交人判斷）
- 原書本身的誤記、同一人在兩處的記載互相矛盾時，附放大影像交人判斷。

**English**

*Task:* Settle every discrepancy between the two passes against the images, and apply the decisions to the data. *Difficulty:* Decisions without a reason and confidence cannot be traced or redone; applying code may overwrite earlier decisions; some discrepancies cannot be resolved from the image.

A third party (another agent or a human) adjudicates each discrepancy against the image, logging content, decision, reason and confidence. Unresolvable items keep the first reading, are flagged uncertain, and enter sensitivity analysis. Misprints in the source itself (not fixable by re-reading) go to the human with the image, and the decision is logged in DECISIONS.md. Apply only new adjudication files; never renumber or overwrite earlier ones; back up before and after. Check: after applying, adjudicated discrepancies disappear and the count of unadjudicated ones is unchanged. Human checks: When the source misprints or contradicts itself about one person, the human decides, with enlarged images attached.

---

## 7. 正規化與個人配對 / Normalisation and entity resolution

**中文**

**作業**：把各時點的紀錄連成個人，並依身分作分類（職系、處理組等）。

**難處**（為何會出錯）
- 同一人在各時點寫法不同，同名者多。
- 同一縮寫在不同上下文代表不同機構。
- 職位名稱不等於身分。
- 一條錯誤規則一次影響上千筆紀錄。

**對應的失敗類型**
- F3 縮寫多義；F5 以職位名稱推斷分類；F6 名稱變體；F7 同名誤併、同一人被拆開。

**做法與給代理的指示**
1. **正規化**：異體字、繁簡、全半形、羅馬拼音的變體、頭銜與勳銜的剝離。
2. **別名表**：同一人的不同寫法（含誤植），要能處理連鎖（A→B→C）。
3. **縮寫辭典**：每個縮寫在不同上下文的可能意義（同一縮寫常代表不同機構）。
4. **配對規則**（多屬性）：
   - 同一人：主要姓名相同，且其他屬性（外文名、性別、出生日期、初任日期、職級連續性）不矛盾。
   - 姓名只差一字：必須有強屬性一致（例如出生日期相同）。
   - 不同人：主要姓名不同而外文名也不同；初任日期相差一年以上且單位不同；同一版次同時出現兩列。
5. **分類**（例如職系、處理組）：依**身分屬性的歷史**（例如職級序列），不得只依職位名稱推斷。

**預防規則**
- 縮寫只能在上下文條件下展開（例如必須與某職級詞同時出現），不得單詞比對。
- 分類規則先列出例外清單（例如某些高層職位由不同職系出任）。
- 配對以多屬性診斷為準，而不是只加嚴單一條件（嚴格單一條件會增加漏配，不會減少誤併）。

**自動檢查**
- 配對診斷：同一人主檔內的性別、出生日期、初任日期、外文名矛盾清單。
- 分類交叉表：分類結果 × 職級欄位；不一致者列出。
- 縮寫展開的抽樣人工核對。

**人工確認**（何時交人判斷）
- 屬性不足以判定是否同一人的候補（姓名只差一字、冠夫姓、只有外文名），交人決定並記入決定檔。

**English**

*Task:* Link records across waves into persons and classify them by status (grade, treatment group, etc.). *Difficulty:* The same person is written differently across waves and namesakes abound; one abbreviation stands for different bodies in different contexts; a post title is not a status; one wrong rule affects thousands of records at once.

Normalise variant characters, scripts, widths, romanisation variants; strip titles and honours. Keep an alias table that resolves chains (A→B→C) and an abbreviation dictionary listing every meaning by context (one abbreviation often stands for different bodies). Link with multi-attribute rules: same person = same main name and no contradiction in other attributes (foreign-script name, sex, birth date, first-appointment date, rank continuity); one-character differences require a strong attribute match; different persons = different names in both scripts, first-appointment dates more than a year apart with different units, or two rows in the same edition. Classify (grade, treatment) from the *history of status attributes*, never from post titles alone.

Failure modes: F3, F5, F6, F7. Prevention: expand abbreviations only under context conditions; list exceptions before applying a classification rule; rely on multi-attribute diagnostics rather than tightening one condition (a stricter single rule raises missed links without reducing false merges). Checks: contradiction lists within linked persons; classification × rank cross-tab; manual review of a sample of abbreviation expansions. Human checks: Candidate pairs whose attributes cannot settle identity (one-character differences, married surnames, foreign-script names only) go to the human, and the decision is logged.

---

## 8. 跨時點追蹤與外部核實 / Tracing over time and external verification

**中文**

**作業**：用後續的外部資料延長觀察，或核實在職與離開，並取得日期。

**難處**（為何會出錯）
- 中層人員在網上痕跡少。
- 外部日期的種類混雜（離開日、休假開始、繼任生效、最後提及、只有年份）。
- 代理少量搜尋即回報「找不到」。
- 人物誌等資料會繼續列出已離開的人。

**對應的失敗類型**
- F1 過時紀錄被當作在職；F9 敷衍的搜尋被報告為「找不到」；F10 把非離開日期當作離開日；F11 只有年份的資訊；F12 名冊漏列導致時點錯位。

**做法與給代理的指示**
1. 用後續資料（例如網頁存檔、公報、新聞、立法機關文件）延伸觀察期，或核實在職／離開。
2. 每一個外部日期都要附**日期種類**：
   - 確實離開日、休假開始日、繼任者生效日（＝最遲離開日的上限）、最後一次被提及、宣布日、只有年份。
3. 外部證據與名冊衝突時，依規則處理：確認的離開日之後，名冊中的出現視為過時紀錄。
4. 委託代理做網上搜尋時，要求逐筆記錄搜尋詞、來源與耗時，區分「未搜尋」與「搜尋後找不到」。

**預防規則**
- 日期欄位必須有種類；讀取程式拒絕沒有種類或帶有限定語（「之前」「之後」「約」「到達某年齡」）的值。
- 只有年份的離開：記錄「確定在職的最後一日＝前一年12月31日」與「確定已離開＝當年12月31日」兩個界限。
- 搜尋任務設最低工作量並逐筆記錄；結果中「找不到」的比例過高時，抽查其搜尋紀錄。

**自動檢查**
- 不變式：任何確認離開日之後，不得有被當作在職證據的紀錄。
- 日期種類分佈；限定語偵測。
- 每筆搜尋的查詢次數與耗時分佈。

**人工確認**（何時交人判斷）
- 外部證據與名冊互相矛盾，或名冊漏列確定在職的人時，由人決定採用哪一方。

**English**

*Task:* Extend observation or verify status with later external sources, and obtain dates. *Difficulty:* Mid-level staff leave few traces online; external dates are of mixed kinds (exit, leave start, successor effective, last mention, year only); agents report “not found” after a few queries; biographical directories keep listing people who have left.

Extend observation or verify status with later sources (web archives, gazettes, news, legislative papers). Every external date carries a **date kind**: actual leaving date, leave start, successor’s effective date (an upper bound), last mention, announcement, year only. When external evidence contradicts a register, apply the rule: list appearances after a confirmed leaving date are stale. When delegating web searches, require per-item logs of queries, sources and time, and distinguish *not searched* from *searched, not found*.

Failure modes: F1, F9, F10, F11, F12. Prevention: date fields must carry a kind, and the reader rejects values without a kind or with qualifiers (“before”, “after”, “about”, “reached age …”); year-only leaving becomes two bounds (last certain day in service = 31 Dec of the previous year; certainly gone = 31 Dec of that year); set a minimum effort per search item and audit search logs when the share of *not found* is high. Checks: no in-service evidence after a confirmed leaving date; distribution of date kinds; qualifier detection; per-item query counts and time. Human checks: When external evidence contradicts a register, or a register omits someone known to be in service, the human decides which to follow.

---

## 9. 事件定義與全面檢查 / Event definitions and audits

**中文**

**作業**：依定義判定事件；逐一核實所有事件，抽查非事件，公開清單。

**難處**（為何會出錯）
- 「從名冊消失」可能是離開、借調或資料不涵蓋。
- 只檢查一個方向的錯誤，會令錯誤單向累積。
- 看到結果後再改定義或資格，會變成挑選結果。

**對應的失敗類型**
- F14 單向檢查；F15 定義與問題不符、處理資格錯置；F2 缺席當作事件。

**做法與給代理的指示**
1. **事件定義**依研究問題決定：例如「自願離開」應排除制度強制的離開（如法定退休年齡）；在到達該年齡時截尾，而不是刪除整個區間。
2. **處理對象**依制度決定：受政策影響的資格條件（例如誰有可能獲得某職位）必須先寫明；不符合資格的人不屬處理組，可作安慰劑組。
3. **全面檢查**：
   - 事件（例如離開）全數逐筆核實；
   - 非事件（例如在職）高風險樣本加隨機樣本核實；
   - 處理組與對照組同樣程序；
   - 結果以清單公開（姓名、最後紀錄、證據、判定、信心）。

**預防規則**
- 事件定義與處理資格在估計前寫入DECISIONS.md，並附制度依據。
- 檢查設計表：哪一類、多少筆、誰檢查、標準是什麼，處理組與對照組對稱。
- 「缺席＝事件」只用於覆蓋表中「可觀察」的格。

**自動檢查**
- 各組的錯誤率並列比較（處理組／對照組、事件／非事件）。
- 安慰劑組（不受政策影響的人）上的「效應」。
- 事件集中於某一時點的子群體是否屬於覆蓋表的「不可觀察」格。

**人工確認**（何時交人判斷）
- 事件定義、處理資格、截尾規則，以及核實後仍「不確定」的個案，由人決定並設敏感度分析。

**English**

*Task:* Classify events by definition; verify every event, sample-audit non-events, and publish the lists. *Difficulty:* “Vanishing from a list” may be an exit, a secondment or a coverage gap; auditing errors in one direction only makes them accumulate one way; changing definitions or eligibility after seeing results turns into choosing results.

Define events from the research question: “voluntary exit” excludes mandatory exits (e.g. statutory retirement age) by censoring at that age, not by dropping whole intervals. Define treatment eligibility from institutions: write down who could be affected; ineligible units are not treated and can serve as placebo groups. Audit all events individually, a high-risk plus random sample of non-events, with the same procedure for treated and control units, and publish the lists (name, last record, evidence, verdict, confidence).

Failure modes: F14, F15, F2. Prevention: log event definitions and eligibility with their institutional basis before estimation; keep an audit-design table that is symmetric across groups; treat absence as an event only in *observable* cells of the coverage matrix. Checks: error rates side by side by group; placebo “effects” on ineligible units; whether events concentrated in one period belong to *not observable* cells. Human checks: Event definitions, eligibility, censoring rules, and cases still uncertain after verification are decided by the human, with a sensitivity analysis.

---

## 10. 面板構建 / Panel construction

**中文**

**作業**：把紀錄歸入時點與區間，計算人年並處理截尾。

**難處**（為何會出錯）
- 剛好落在時點邊界的日期容易歸錯。
- 區間內確切時間不明時，人年的算法帶有任意性。
- 過時紀錄會令某一區間失真。

**對應的失敗類型**
- F16 日期歸入時點錯誤；F1；F12。

**做法與給代理的指示**
1. 時點（wave）由資料的反映日期決定；網頁存檔依擷取日期歸入時點，規則要明文化。
2. 區間的長度與人年：事件發生的區間，若不知區間內確切時間，按規則（例如整段）計入，並寫明。
3. 截尾：政治任命、到達強制年齡、資料不可觀察等，各有明確規則。
4. 若資料的時點使某一區間受過時紀錄影響，考慮合併區間，並並列分開與合併的結果。

**預防規則**
- 時點歸入函數要有邊界日期的單元測試。
- 人年的算法寫入方法說明（由程式生成）。

**自動檢查**
- 單元測試：邊界前後一天的日期歸入正確時點。
- 每區間的人數、事件數、人年表（分組）。

**人工確認**（何時交人判斷）
- 資料反映日期不明時的假定（例如印刷名冊視為某一日），由人決定。

**English**

*Task:* Assign records to waves and intervals, compute exposure and apply censoring. *Difficulty:* Dates at wave boundaries are easily misassigned; exposure is arbitrary when the timing within an interval is unknown; stale records distort particular intervals.

Waves follow the reference dates of sources; web captures are assigned by capture date under a written rule. Document how exposure is counted in the event interval when the exact timing is unknown. Write explicit censoring rules (political appointment, mandatory age, unobservable). If stale records distort one interval, consider merging intervals and report both versions. Prevention: unit tests for wave assignment at boundary dates; exposure rules written into the generated methods text. Checks: boundary tests; persons, events and person-years per interval by group. Human checks: Assumptions about undated sources (e.g. treating a printed register as of a given day) are decided by the human.

---

## 11. 估計與推論的最低要求 / Minimum standards for estimation and inference

**中文**
- 主推定的基準期、定義、樣本必須與文字描述一致（由設定檔生成描述）。
- 報告信賴區間與t值，但不以「t≥2即顯著」作結論。
- 處理單位很少時（例如只有一個處理群），加做置換檢定，並注意小單位造成的保守性。
- 事前各期的波動（事件研究）、時點安慰劑、逐步加入控制變數、比例與加法兩種尺度、脆弱性（改判幾件就失去顯著）。
- 敏感度：每一項待決的人為判斷都要有對應的另一種編碼。

**English**
The base period, definitions and sample of the primary estimate must match the text (generated from configuration). Report confidence intervals and t-values without the “t ≥ 2 means significant” shortcut. With few treated units, add permutation tests and note the conservativeness caused by small units. Show pre-period volatility (event study), timing placebos, stepwise controls, ratio and additive scales, and fragility (how many reclassifications remove significance). Give every pending human judgement an alternative coding in sensitivity analysis.

---

## 12. 報告的自動生成 / Generating reports

**中文**

**作業**：由結果檔生成報告與簡報。

**難處**（為何會出錯）
- 數字在程式、文件、備註之間各自更新，會不一致。
- 方法的文字描述跟不上程式的改動。
- 簡報的版面溢出或重疊不會報錯。

**對應的失敗類型**
- F13 文件與計算不一致（方法描述錯誤、舊數字殘留）。

**做法與給代理的指示**
1. 計算程式輸出一個結構化結果檔（例如JSON）；報告與簡報的程式只讀這個檔。
2. 文字中的數字、方法描述、標題中的數字都由程式帶入；條件性的措辭（例如「信賴區間包含1／不包含1」）由程式依數值選擇。
3. 生成後做兩項檢查：(a) 文件中的關鍵數字與結果檔一致；(b) 掃描文件中所有數字，找出不在結果檔中的「孤兒數字」（多半是舊版殘留）。
4. 簡報要做視覺檢查（匯出圖片逐頁檢視），找出溢出、重疊、截斷。

**人工確認**（何時交人判斷）
- 主要估計的選擇與結論的措辭，由人決定。

**English**

*Task:* Generate reports and slides from the results file. *Difficulty:* Numbers updated separately in code, documents and notes drift apart; method descriptions lag behind code changes; slide overflow or overlap raises no error.

Analysis code writes one structured results file (e.g. JSON); report and slide generators read only that file. Numbers in text, method descriptions and titles are filled in by code; conditional wording (“the interval includes / excludes 1”) is chosen by code from the values. After generation, (a) match key numbers against the results file and (b) scan for “orphan numbers” not present in the results (usually left-overs from older versions). Render slides to images and inspect every page for overflow, overlap and truncation. Human checks: The choice of the primary estimate and the wording of conclusions are decided by the human.

---

## 13. 代理的運作 / Operating agents

**中文**
- **長時間作業**一律在背景執行，並同時設定看門狗：完成時通知，且**20分鐘沒有可量度的進度**（新檔、新列、計數）時也通知；只有涓滴進度也算停滯。
- 等待迴圈（例如「直到伺服器可連線」）要接受所有合法的成功回應（包括重新導向），本身也受停滯規則約束。
- **分批並行**：把清單切成互不重疊的批次，每批一個代理；結果檔分開；合併時去重。
- **逐筆儲存、可續跑**：每完成一筆即寫入；重啟時跳過已完成的。
- **使用上限**：假設會被中斷；設定恢復時間；恢復後先讀狀態檔。
- 代理回報「完成」時，檢查實際產出（筆數、欄位、搜尋紀錄），不只看回報文字。
- 代理的權限受限（例如被拒絕下載）時，不要繞過；記錄並請人處理。

**English**
- Run every **long job** in the background with a watchdog that notifies on completion *and* on **20 minutes without measurable progress** (new files, rows, counters); a trickle counts as a stall.
- Wait loops must accept every legitimate success response (including redirects) and are themselves subject to the stall rule.
- **Parallel batches**: split lists into non-overlapping batches, one agent each, separate result files, de-duplicate when merging.
- **Save per item, resumable**: write after every item; skip completed items on restart.
- **Usage limits**: expect interruption; schedule resumption; read the state file first after resuming.
- When an agent reports “done”, check the actual output (row counts, fields, search logs), not the message.
- If an agent is denied a permission (e.g. a download), do not work around it; log it and ask the human.

---

## 14. 失敗類型總表 / Catalogue of failure modes

| 代號 | 失敗類型 Failure mode | 典型表現 Typical symptom | 預防（階段）Prevention (stage) | 自動檢查 Automated check |
|---|---|---|---|---|
| F1 | 過時紀錄 Stale records | 已離開的人仍出現在較晚出版的名冊 / People still listed after leaving | 紀錄附反映時點；確認離開日優先於名冊（§8）/ As-of dates; confirmed leaving dates override lists | 確認離開日之後無在職證據 / No in-service evidence after a confirmed exit |
| F2 | 不可觀察的子群體 Unobservable subgroup | 某群體在某資料起全數「消失」/ A whole group “vanishes” from some edition | 覆蓋表；不可觀察者截尾，且各期對稱（§3、§9）/ Coverage matrix; censor, symmetrically over time | 事件集中於某期的群體是否屬不可觀察格 / Whether period-concentrated events fall in unobservable cells |
| F3 | 縮寫多義 Ambiguous abbreviations | 同一縮寫被當作錯誤的機構 / Abbreviation mapped to the wrong body | 帶上下文條件的縮寫辭典（§7）/ Context-conditioned dictionary | 展開結果抽樣核對 / Sample review of expansions |
| F4 | 非實體列 Non-entity rows | 「空缺」「待補」被當作人 / “Vacant” treated as a person | 非人名詞表；識別欄位必填（§4）/ Term list; mandatory identifier | 詞表比對、屬性數量 / Term matching; attribute counts |
| F5 | 以職位推斷分類 Classification by title | 高層職位一律歸入某職系 / Senior posts all coded to one grade | 依身分屬性歷史；例外清單（§7）/ Status history; exception list | 分類 × 職級交叉表 / Classification × rank cross-tab |
| F6 | 名稱變體 Name variants | 異體字、誤植令同一人斷開 / Variants split one person | 正規化、別名表（§7）/ Normalisation; alias table | 配對診斷 / Linkage diagnostics |
| F7 | 配對錯誤 Linkage errors | 同名誤併、同一人拆開 / False merges and splits | 多屬性規則（§7）/ Multi-attribute rules | 屬性矛盾清單 / Contradiction lists |
| F8 | 轉錄結構錯誤 Structural transcription errors | 欄位錯位、備註附錯列 / Column shifts, misattached remarks | 盲讀第二次轉錄、裁定（§5、§6）/ Blind second pass; adjudication | 差異率；跨期欄位一致性 / Discrepancy rates; cross-edition consistency |
| F9 | 敷衍的搜尋 Shallow search | 大量「找不到」/ Many “not found” | 最低工作量、逐筆搜尋紀錄（§8）/ Minimum effort; per-item logs | 查詢次數與耗時分佈 / Query count and time distribution |
| F10 | 日期種類混淆 Date-kind confusion | 「最後提及」「到達年齡日」被當作離開日 / Last mention read as exit | 日期種類必填；拒絕限定語（§8）/ Mandatory kind; reject qualifiers | 種類分佈、限定語偵測 / Kind distribution; qualifier detection |
| F11 | 不完整日期 Partial dates | 只有年份 / Year only | 以界限處理（§8）/ Treat as bounds | 界限一致性 / Bound consistency |
| F12 | 覆蓋缺口 Coverage gaps | 名冊漏列令事件提前 / Omissions move events earlier | 用其他在職證據補缺（§8）/ Fill with other evidence | 各單位各版次的覆蓋率 / Coverage by unit and edition |
| F13 | 文件與計算不一致 Document–code drift | 方法描述錯、舊數字殘留 / Wrong description; stale numbers | 由數據生成文件（§12）/ Generate documents from data | 關鍵數字比對；孤兒數字 / Key-number match; orphan numbers |
| F14 | 單向檢查 One-sided auditing | 只查假事件不查假非事件 / Only false events checked | 對稱的檢查設計（§9）/ Symmetric audit design | 各組錯誤率並列 / Error rates by group |
| F15 | 定義與資格錯置 Definition/eligibility mismatch | 強制事件算作自願；不受影響者算作處理組 / Mandatory events as voluntary; ineligible as treated | 事前依制度定義（§9）/ Define from institutions beforehand | 安慰劑組的「效應」/ Placebo effects |
| F16 | 時點歸入錯誤 Wave assignment | 擷取日期歸錯時點 / Captures assigned to wrong wave | 明文規則與單元測試（§10）/ Written rule; unit tests | 邊界測試 / Boundary tests |
| F17 | 無聲停滯 Silent stalls | 背景作業卡住無人知 / Background job hangs unnoticed | 看門狗（§13）/ Watchdog | 進度計數 / Progress counters |
| F18 | 中斷 Interruptions | 使用上限令作業中止 / Usage limits stop work | 逐筆儲存、可續跑（§13）/ Per-item saving; resumable | 狀態檔 / State file |
| F19 | 默默推估 Silent imputation | 缺失值被補上 / Missing values filled | 不推估；界限分析（§1）/ Never impute; bound analysis | 推估旗標必須為空 / Imputation flags empty |
| F20 | 分叉路徑 Forking paths | 看結果後改主推定 / Primary changed after results | 事前定義；變更須並列舊版（§1 P6）/ Pre-specify; report old version | 變更紀錄 / Change log |

---

## 15. 人必須做的決定 / Decisions reserved for the human

**中文**（AI只提出選項、根據與後果）
1. 研究問題與事件的定義（例如何謂「離開」、是否排除強制退休）。
2. 處理資格與對照組（依制度）。
3. 主推定、樣本範圍、基準期。
4. 模稜兩可的個案（不同來源的出生日期矛盾、是否同一人、事件時點）。
5. 不可觀察子群體的處理方式。
6. 個人資料的公開範圍。
7. 各階段的「人工確認」（見第3–10、12節）：結果一律記入DECISIONS.md，並附影像或證據。

**English** (the agent supplies options, evidence and consequences)
Research question and event definitions; treatment eligibility and controls; primary specification, sample and base period; ambiguous individual cases (conflicting birth dates, identity, timing); handling of unobservable subgroups; disclosure of personal data; the stage-level human checks in sections 3–10 and 12, each logged in DECISIONS.md with the image or evidence.

---

## 附錄A：指示範本 / Appendix A: Prompt templates

**A1 轉錄 Transcription**
```
任務：轉錄影像 {file}（第{p}頁）中的表格。欄位：{fields}。每列附頁碼、行號。
規則：不確定的字以 [?] 標記，不猜測；空缺、待補、合計、標題列以 row_type 標記（不當作人）；
備註寫明所屬行號；跨欄、續表照原順序。輸出 UTF-8 CSV，每頁完成即儲存。
Task: transcribe the table in image {file} (page {p}). Fields: {fields}. Include page and line for every row.
Rules: mark uncertain characters as [?], never guess; flag vacant/to-be-filled/total/header rows in row_type
(not persons); attach remarks to line numbers; keep column/continuation order. Output UTF-8 CSV, saved after each page.
```

**A2 盲讀第二次轉錄 Blind second pass** — 同A1，但不得提供第一次的輸出；只列出頁碼。/ Same as A1; never include the first-pass output.

**A3 裁定 Adjudication**
```
對下列每項差異，查看影像並裁定正確值。輸出：差異編號、裁定值、理由（引用影像位置）、信心（高/中/低）。
無法判斷時寫「不確定」，不要猜。逐項儲存。
For each discrepancy, inspect the image and decide. Output: id, value, reason (cite image location),
confidence (high/medium/low). Write “uncertain” if you cannot tell; never guess. Save after each item.
```

**A4 外部核實 External verification**
```
對清單中的每個人，找出他離開（或仍在職）的證據。
必須記錄：搜尋詞、來源URL、日期、日期種類（確實離開日／休假開始／繼任者生效日／最後提及／宣布／只有年份）、
引文、信心。不得推估日期。區分「未搜尋」與「搜尋後找不到」。每人至少 {n} 次查詢（中、外文各半）。逐人儲存；可續跑。
For each person, find evidence of leaving (or continued service). Record queries, URL, date, date kind
(actual leaving / leave start / successor effective / last mention / announcement / year only), quote, confidence.
Never estimate dates. Distinguish “not searched” from “searched, not found”. At least {n} queries per person
in each language. Save after each person; resumable.
```

**A5 非事件的抽查 Audit of non-events**
```
下列人員被判定為整段期間在職。逐人核實最後期間的紀錄是否同一人（姓名、性別、職位連續性），
並找出期間結束後的在職證據。判定：在職確認／實為離開（附最後在職日與理由）／不確定。
These units are coded as in service throughout. Check that late records are the same person (names, sex,
post continuity) and find evidence of service after the period. Verdict: confirmed / actually left
(with last date and reason) / uncertain.
```

## 附錄B：自動檢查的程式範本（Python）/ Appendix B: Check templates (Python)

```python
import re
import pandas as pd

# F1 — no in-service evidence after a confirmed leaving date
def check_no_presence_after_exit(sightings: pd.DataFrame, verified: pd.DataFrame) -> pd.DataFrame:
    """sightings: person_id, date, source ; verified: person_id, date, date_kind"""
    left = verified[verified.date_kind == 'actual_leaving'].groupby('person_id').date.min()
    s = sightings.join(left.rename('left_on'), on='person_id')
    return s[s.left_on.notna() & (s.date > s.left_on)]            # must be empty

# F2 — events concentrated in a period among units the source cannot observe
def check_events_in_unobservable_cells(events: pd.DataFrame, coverage: pd.DataFrame) -> pd.DataFrame:
    """events: person_id, subgroup, source_after ; coverage: source, subgroup, observable (bool)"""
    m = events.merge(coverage, left_on=['source_after', 'subgroup'], right_on=['source', 'subgroup'], how='left')
    return m[m.observable == False]                                  # these 'events' should be censored

# F3 — abbreviation expanded without its required context
def check_abbreviation_context(df: pd.DataFrame, col: str, abbr: str, expansion: str, required_context: str) -> pd.DataFrame:
    hit = df[col].str.contains(re.escape(abbr), na=False) & (df['expanded'] == expansion)
    return df[hit & ~df[col].str.contains(required_context, na=False, regex=True)]

# F4 — non-entity rows treated as persons
NON_ENTITY = r'^(vacant|to be (filled|appointed)|post vacant|total|subtotal|空缺|懸空|待定|合計|從缺)$'
def check_non_entities(persons: pd.DataFrame, name_cols=('name_local', 'name_foreign')) -> pd.DataFrame:
    bad = False
    for c in name_cols:
        bad = bad | persons[c].astype(str).str.strip().str.lower().str.match(NON_ENTITY)
    return persons[bad]

# F5 — classification disagrees with status history
def check_classification(persons: pd.DataFrame, cls_col: str, history_col: str, pattern: str) -> pd.DataFrame:
    has = persons[history_col].astype(str).str.contains(pattern, regex=True)
    return persons[(persons[cls_col] == 1) & ~has]                 # coded treated without the defining status

# F7 — attribute contradictions inside a linked person
def check_linkage(records: pd.DataFrame, attrs=('sex', 'birth_date', 'first_appointment')) -> pd.DataFrame:
    out = []
    for a in attrs:
        n = records.dropna(subset=[a]).groupby('person_id')[a].nunique()
        out.append(n[n > 1].rename(f'n_{a}'))
    return pd.concat(out, axis=1).dropna(how='all')

# F9 — shallow searches
def check_search_effort(log: pd.DataFrame, min_queries: int = 4) -> pd.DataFrame:
    """log: person_id, query, seconds"""
    g = log.groupby('person_id').agg(n=('query', 'size'), sec=('seconds', 'sum'))
    return g[g.n < min_queries]

# F10 — dates without a kind or with qualifiers
QUAL = r'before|after|about|around|approx|reached|by |circa|約|之前|之後|左右'
def check_dates(verified: pd.DataFrame) -> pd.DataFrame:
    return verified[verified.date_kind.isna() | verified.raw_text.str.contains(QUAL, case=False, na=False)]

# F13 — orphan numbers in a generated document
def orphan_numbers(doc_text: str, results: dict, ignore=r'^(19|20)\d\d$') -> list:
    known = {f'{v:.2f}' if isinstance(v, float) else str(v) for v in _flatten(results)}
    found = set(re.findall(r'\d+\.\d+|\d+', doc_text))
    return sorted(x for x in found if x not in known and not re.match(ignore, x))
def _flatten(x):
    if isinstance(x, dict):
        for v in x.values(): yield from _flatten(v)
    elif isinstance(x, (list, tuple)):
        for v in x: yield from _flatten(v)
    else: yield x

# F14 — error rates side by side
def audit_table(audit: pd.DataFrame) -> pd.DataFrame:
    """audit: group (treated/control), kind (event/non-event), verdict (ok/error/uncertain)"""
    return audit.pivot_table(index=['group', 'kind'], columns='verdict', aggfunc='size', fill_value=0)

# F16 — wave assignment at boundaries
def test_wave_assignment(assign, boundaries: dict):
    """boundaries: {wave_start_date (Timestamp): wave_index}"""
    for d, w in boundaries.items():
        assert assign(d) == w and assign(d - pd.Timedelta(days=1)) == w - 1, d
```

## 附錄C：看門狗範本（bash）/ Appendix C: Watchdog template (bash)

```bash
# 完成或 20 分鐘無進度時各輸出一行（由代理的監控工具轉為通知）
# Emits one line on completion or after 20 minutes without progress
OUT=results.csv; last=-1; idle=0
while true; do
  sleep 60
  if grep -q "Traceback" job.log; then echo "ERROR"; exit 0; fi
  if [ -f DONE ]; then echo "DONE $(wc -l < $OUT) rows"; exit 0; fi
  n=$(wc -l < $OUT 2>/dev/null || echo 0)
  if [ $((n-last)) -ge 5 ]; then last=$n; idle=0; else idle=$((idle+1)); fi   # trickles do not reset
  if [ $idle -ge 20 ]; then echo "STALL: $n rows, no progress for 20 min"; idle=0; fi
done
```
