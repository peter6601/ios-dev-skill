---
name: ios-dev
description: iOS 開發工作流的唯一入口 skill。任何 iOS 開發需求都從這裡進：Step 0 先認七種情境（新專案／大功能、小功能、純畫面、修正、優化、重構、接 ticket）與內容軸（功能／畫面），秀出這次會載入的 skill 與派出的 agent 讓使用者確認一次，再交棒或走 Phase 0（產品思考）→ Phase 1（規劃）。任何會改變行為的任務**開發前都要做架構影響檢查**（五問 → 直接擴充／局部整理／模組邊界）；命中模組邊界的工作交 phase-workflow 切 ticket（與 ticket 數無關），之後每張 ticket 用 `/ios-dev tickets/<T>.md` 接回來開發。觸發場景：「我要開發 XXX 功能」、「新增 XXX 需求」、「開始做 XXX」、「修 XXX bug」、「優化 XXX」、「重構 XXX」、「接 T3」、「做下一張 ticket」。
user-invocable: true
arguments: [feature]
argument-hint: "[功能或需求的簡短描述，也可以留空在對話中說明]"
---

> 呼叫方式：`/ios-dev [功能或需求的簡短描述 | ticket 路徑]`。描述是選填的，也可以在對話中再說明。

# iOS Dev — 工作流入口

## 你的任務

<!-- touchpoint: ios-dev-001 kind=gate -->
作為 iOS 開發工作流的**唯一入口**：先認情境（Step 0），秀出這次會載入的 skill 與派出的 agent 讓使用者確認一次，再依情境交棒或往下走。

規劃類情境（新專案／大功能、小功能）留在本 skill 的 Step 1–8，**產出是計畫，不寫 code**。其他情境（純畫面、修正、優化、重構、接 ticket）在 Step 0 交棒後由該 skill 執行，本 skill **不再介入執行，但仍持有收尾清單**。

## 四份 reference

| 檔案 | 什麼時候讀 |
|---|---|
| `references/skill-router.md` | 每次進場。Step 0 的流程、七情境組合表、兩軸分流、輕／重與門檻，全在那裡 |
| `references/architecture-impact-check.md` | **任何會改變行為的任務，開發前**。五問、中型觸發條件、presentation 轉移表、async ownership 契約、重構路徑 |
| `references/handoff-checklist.md` | 交棒情境 3–7 時。交棒訊息帶三段：「開發前」＋「共通收尾」＋該情境段 |
| `references/plan-template.md` | Step 6 寫實作計畫時。含重閘門的 agent 清單與統一修復規則 |

---

## Step 0：情境路由（所有進場都先過這裡）

**流程的單點真相是 `references/skill-router.md` §0——先讀它，照它的步驟跑**（第 0 步先判是不是開發需求：問觀念、有專門 skill 的周邊工作不出確認畫面），這裡不重述，以免兩份漂移。

只有三件事寫在這裡：

<!-- touchpoint: none -->
- **交棒後誰持有收尾**：情境 1（無 PM spec）與情境 2 留在本 skill 往 Step 1；情境 1 有 PM spec 立即交棒 `phase-workflow` 入口 B；情境 3–7 交棒給下游 skill 執行，但交棒訊息**一定要附上 `references/handoff-checklist.md` 的三段拼接：「開發前」全文 ＋「共通收尾」全文 ＋ 該情境那一段**——下游是獨立 context，只貼情境段的話輕／重怎麼判、review 三路線、人工核准前的禁止事項與回寫順序全都讀不到。
- **開發前一定要有架構結論**：情境 2–7 在確認畫面就要講出這次是「直接擴充／局部整理／模組邊界」，依據是 `references/architecture-impact-check.md` 的五問；情境 4 診斷階段依 `references/handoff-checklist.md`「開發前」例外處理。命中中型觸發條件就改走 router §2 的中型路線，**與 ticket 數無關**。
- `careful-ios` 與 `verification-before-completion` 不進 bundle、永遠生效。
- 同名兩份的 skill 一律用無前綴的本機版（router §9）。
- 引用到的 skill／agent 沒裝時，照 router §9 的替代表走，並在確認畫面的「提醒」行講出來——不要默默略過。
- **測試檔護欄**：測試的硬規則只靠交棒訊息「開發前」那段原樣帶給下游與 subagent，沒有 hook 代勞（frontmatter 原本掛的 PreToolUse hook 已拿掉：`${CLAUDE_SKILL_DIR}` 在部分環境展開成空字串，腳本找不到，之後每次 Edit／Write 都被擋）。

---

## Step 1：確認功能描述

如果用戶還沒說清楚要做什麼，先問：
- 要做什麼功能？（一句話描述）
- 在哪個專案？（repo 名稱或路徑）
- 這個功能的規模？（Step 0 已認出情境時不再問；小功能／大功能的分界在 Step 5 估 ticket 數）

### 共識入口路由表

先看「Code 現在存在嗎」，再決定共識入口：

<!-- touchpoint: ios-dev-002 kind=gate -->
<!-- touchpoint: ios-dev-003 kind=engineering -->
| 起始狀態 | 路由 |
|---|---|
| 功能文件已成形、還沒有 Code | `consensus-plan`（唯讀文件審查）→ **人工改文件** → `re-review` |
| 已有實作或 SDD 已完成的 Code | 預設路線 B（純 agent）；使用者在確認畫面選了「加 Codex 審核」才走 A（`consensus-review --profile ios`）；很小且風險三條全綠可走 C（router §3） |
| 低風險 Bug | `ios-investigate` → 修正 → 依所選 review 路線收尾（很小且風險三條全綠可走 C） |
| Root cause 未知或高風險 Bug | `ios-investigate`，先停下來取證與決策，再走對應共識路由 |

共識入口看「Code 在不在」，不看「流程走到哪」：還沒有 Code 時審的是**文件**
（`consensus-plan` 唯讀，產出 findings，不改文件也不寫 code），既有 Code 走
`references/skill-router.md` §3 選定的 review 路線（預設 B）。文件審查沒有核准這件事——改文件的是人，Codex 的 `PASS` 只是
一次仔細的閱讀，不是放行。

根據情境決定要走哪些 Step（修正情境已在 Step 0 交棒給 `/ios-investigate`，這裡只剩規劃類）：
- **小功能（情境 2）**：Step 2（有第二大腦才讀）→ Step 3 的 grill 縮成 1 輪 → **Step 4 精簡版（五問；有 async 補 ownership 契約、有流程補轉移表）** → Step 5 → Step 6（短 plan）→ Step 7；閘門走輕
  <!-- touchpoint: ios-dev-004 kind=command -->
- **大功能（情境 1，無 PM spec）**：走完整 Step 2–5（Step 3 由使用者輸入 `/grill-with-docs`）；Step 4 的責任邊界結論是**模組邊界**（或本來就是跨模組大功能）→ 交 `phase-workflow` 入口 A（帶 Decision Log 與 §0，Step 6–7 跳過）；沿既有契約增加操作 → Step 6–7。ticket 數只決定 phase-workflow 產幾份檔
- **大功能（情境 1，有 PM spec）**：不走這裡，Step 0 已交棒 `phase-workflow` 入口 B；§0 由它的 Step 3B 產在 rd-spec.md
  <!-- touchpoint: ios-dev-005 kind=gate -->
  <!-- touchpoint: ios-dev-006 kind=gate -->
  <!-- touchpoint: ios-dev-007 kind=code-review -->
  <!-- touchpoint: ios-dev-008 kind=gate -->
- **複雜 Bugfix**（`/ios-investigate` 認定 root cause 未知或高風險時會回到這裡）：repair plan 文件 → `/consensus-plan`
  （唯讀文件審查，findings 交回人工改文件，需要再一輪就 `re-review`）→ 依文件修正
  → `/consensus-review`（複雜 Bugfix 一律走路線 A——唯一不問、強制加 Codex 的情況；Codex 不可用才降 B）→ 人工 Code Review；人工核准前不得 commit、push、merge 或建立 PR

閘門走輕的五條件見 `references/skill-router.md` §3，不在這裡複述——改門檻只改那一處。

---

## Step 2：讀取相關第二大腦（有 context budget）

先讀專案產品 MOC 的索引（例如 `<產品名>-產品MOC.md`），不遞迴展開全部 wikilink。
只選最多三個與本任務直接相關的來源，優先順序：
1. 架構紅線與 ownership。
2. 近期踩坑與既有 invariant。
3. 本功能直接涉及的 code path。

<!-- touchpoint: ios-dev-009 kind=engineering -->
**交付物是 `--source` 候選清單**，不是 manifest 檔：每個來源寫成
`"/絕對路徑.md#精確標題"`（`consensus-plan` 只吃 Markdown 章節錨點，最多 5 個、
16,000 token 預算，它在 `init` 前會再跟使用者確認一次）。已檢查但未選入的來源與
理由記進 Step 3 的 Decision Log——`consensus-plan` 沒有這個欄位，寫給它會掉。

第二大腦與 code/test 衝突時，以可執行證據為準。

---

## Step 3：需求訪談與 Decision Log（以 `/grill-with-docs` 執行）

<!-- touchpoint: ios-dev-010 kind=command -->
<!-- touchpoint: ios-dev-011 kind=mixed -->
請使用者輸入 `/grill-with-docs`（repo 內；尚無 repo 用 `/grill-me`）——這兩個是 mattpocock plugin 的 user-invoked skill，模型呼叫不到；使用者不在時用 `mattpocock-skills:grilling` 頂替，但要自己補 `CONTEXT.md`／`docs/adr/`。

涵蓋面要包含：**題目本身**（大功能必問、小功能可略：
「如果這個需求問錯了，對的問題是什麼？」——先確認題目對了，再往下問細節）、問題與使用情境、
現有與預期行為、scope/out-of-scope、可接受取捨、架構限制、邊界與錯誤狀態、
適用的 UX/i18n/accessibility、驗收條件、測試方式與裝置限制。

每個回答記錄為：
問題 → 使用者回答 → 最終決策 → 對 Plan 的影響

grill 長出的 `CONTEXT.md`（術語）與 `docs/adr/`（決策理由）是真相來源；第二大腦 MOC 只連結不複製。

<!-- touchpoint: ios-dev-012 kind=engineering -->
<!-- touchpoint: ios-dev-013 kind=command -->
規則：**同一功能只 grill 一次**；時間預算 3 輪或 30 分鐘，未收斂的標記為未知事項。
grill 結束後提醒使用者：「需要再跑一次 `/brainstorming` 發散當保險嗎？」（備選，預設不跑）。
前置：repo 首次使用前跑一次 `setup-matt-pocock-skills`（需 `mattpocock-skills` plugin）。

<!-- touchpoint: ios-dev-014 kind=gate -->
只有必要問題都有答案、未知事項被標記，且使用者確認需求摘要後，
才能寫實作 Plan。

整理出一份簡短的 Design Doc（落檔位置見 Step 6）：
```
## 功能名稱
## 解決的問題
## 目標用戶
## MVP 範圍（這次要做的）
## Out of Scope（這次不做的）
## 成功標準（怎麼知道做好了）
```

<!-- touchpoint: ios-dev-015 kind=mixed -->
答案不清楚就停下來問使用者，不要假設。

---

## Step 4：架構規劃（篇幅隨規模，但**不能跳過**）

| 規模 | 這一步要產出什麼 |
|---|---|
| 大功能／跨模組 | 完整「§0 架構形狀」四段 ＋ feature PR checklist |
| 中功能／新增模組 | 模組邊界與對外契約、三種 owner、狀態轉移表、async 契約——然後交 `phase-workflow` 中型 |
| 小功能 | `architecture-impact-check.md` 的五問答案（一句話寫進 plan）；有 async 補契約、有流程補轉移表 |
| 純呈現畫面 | 只答第 3 問（會不會多出第二份真相或互斥旗標）|

<!-- touchpoint: ios-dev-016 kind=engineering -->
呼叫 `swift-architecture-skill`：新功能用 Quick Recommendation Mode，既有模組改造用 Deep Refactor Mode。它會先跑決策矩陣（state 複雜度、單向流需求、非同步編排、既有慣例、學習成本）再選主從組合；預設落點是 **Clean 分層 ＋ MVVM 或 MVI 當 presentation**，SOLID 體現在 protocol DI 與 state ownership。它的護欄照守：小功能不換架構、不引入 TCA 除非使用者接受、取最小改動。

**產出寫成「§0 架構形狀」四段**，放進 Design Doc；交 phase-workflow 時原樣填進 overview.md 的 §0：

1. **Pattern 與理由**：主從組合＋決策矩陣裡決定它的 2–3 個因素
2. **模組邊界**：每個模組誰 own 什麼 state、對外 protocol、注入點（composition root）。**資料夾結構與各層職責寫在這一段**，由 skill 依選定的 pattern 產出——本 skill 不預設任何資料夾模板，因為矩陣可能沒有選 MVVM
3. **State 與 presentation 建模**：誰是互斥呈現的**單一管理者**；sheet／alert／navigation／toast 的優先序；**關閉開始 vs 關閉完成**各掛什麼副作用；ViewModel 只暴露狀態（`phase`、`route`），不用 `should*`／`did*` 旗標指揮 View。涉及流程時附一張轉移表（`architecture-impact-check.md` 的四欄格式）。純局部開關保留 Bool，**只有互斥才**整合成 `Identifiable` enum ＋ `.sheet(item:)`
4. **非同步工作的 ownership 契約**：每一項工作填六格（啟動者與持有者／生命週期／結束與清理／重入策略／舊結果如何失效／isolation 與逾時）。優先 structured concurrency（`.task(id:)`、`async let`、task group）；需要 handle 才存 `Task`，存了就寫清楚誰 cancel、何時 cancel。**不為了符合規則把工作硬搬到 Service，也不要求全部塞進單一 `run()`**——Task 的數量與位置是線索，不是判準。Combine 只在邊界

外加 skill 產出的 **feature 專屬 PR checklist**（5–8 條）——它就是 Phase 3 `architecture-auditor` 對這個功能每張 ticket 的稽核尺。

---

## Step 5：TDD Test Cases 規劃（`superpowers:test-driven-development` 精神）

<!-- touchpoint: ios-dev-017 kind=gate -->
根據 Design Doc 和架構，列出 Test Cases。**先列 test cases，讓用戶審核後才進入實作。**
列完順便估 ticket 數（一個 ticket ≈ 一組可獨立驗收的 test cases）。**ticket 數不決定要不要進 phase-workflow**（那是 Step 4 的責任邊界結論），它只決定進去之後產幾份檔：1–8 張中型 4 份、>8 張大型 7 份。

格式：Swift Testing 的 `@Test`，命名 `方法_情境_預期`（例：`fetchData_emptyResponse_showsEmptyState`），依 ViewModel／Service 分組，每組分 Happy Path／Edge Cases／Error States。

**怎麼挑 case（先列條件，再挑代表）**：

1. **先列條件**：每個要測的行為，列出會影響結果的輸入與狀態（例：登入與否、網路有無、清單空／一筆／滿）。
2. **等價分割**：同一類輸入只挑一個代表，邊界值另外各挑一個。同一等價類寫三個 case 是廣而淺，不是多測。
3. **決策表**：條件之間有組合規則（「已授權 且 未過期 才能用」）時畫成決策表，每一欄一個 case。條件多到組合爆炸時用組合縮減（pairwise：每兩個條件的每種取值組合至少出現一次），不要全排列。
4. **風險加權**：碰到錢（IAP、訂閱、計費）、授權、持久化，或最近出過錯的地方，多測邊界與錯誤路徑；其他地方點到為止。
5. **至少一個互動案例**：組合（兩個功能同時開）、順序（先 A 後 B 與先 B 後 A）、同時（連點、重入、取消後舊結果回來）至少列一個。
6. **（選用）一條不變條件的性質測試**：碰到 state machine、reducer 或持久化時，從計畫或 ticket 的「不可破壞的不變條件」（`references/plan-template.md`「架構約束」段）挑**一條**，寫一條性質測試：用固定 seed 產生隨機動作序列，跑 N 組，每一步後檢查這條不變條件，失敗時印出 seed。失敗案例手動縮成最短的動作序列，再固定成一個一般測試。反例要在真實程式裡重現才修。Swift Testing 的 `@Test` 或 XCTest 都可以（專案以 XCTest 為主），用自己寫的小 helper，不加套件、不做自動縮短。
   - 不在人寫的不變條件清單上的條件（例：「同一筆購買只入帳一次」「登出後 Keychain 不留 token」），AI 只提出候選，經 DinDin 確認才寫成測試；PM 也可以確認，但不強制。
   - 只有既有程式、而且超出這次 ticket 範圍的失敗，才只記進完成回報的「刻意沒處理」段、不修；這次改動造成的失敗照常修，測試不能紅著交出去。

**每個 case 標明來源**：「依規格」（對得到某條 AC 或 Design Doc）或「鎖現況」（照目前行為拍快照）。**只有重構的行為快照可以鎖現況**，命名加 `characterization_` 前綴或在註解寫明；其他情境的 case 都要依規格——照現況寫等於把 bug 鎖成規格。

<!-- touchpoint: ios-dev-018 kind=mixed -->
**列出後暫停，詢問用戶：**
「以上是初步規劃的 test cases，有需要調整或新增嗎？確認後我們進入實作計畫。」

---

## Step 6：產出實作計畫（`/writing-plans` 精神）

**先分叉**（router §2）：

<!-- touchpoint: ios-dev-019 kind=command -->
- **責任邊界命中中型或大型觸發條件**（router §2；新模組／多畫面流程／多 async 協調／要先拆 View 才加得進去）→ 不產整體 plan。Design Doc、Decision Log、§0 寫進功能資料夾：**預設 iOS repo 的 `docs/features/<功能>/`**；你另外有跨 repo 的 workspace（筆記庫或獨立文件 repo）而且明講要用它時，才寫到 `<workspace>/Projects/<專案>/<功能>/`。印出 `/phase-workflow <design doc 路徑>` 並建議開新 session 執行；Step 6–7 跳過。之後每張 ticket 用 `/ios-dev tickets/<T>.md` 接回來（情境 7）。
- **沿既有清楚契約增加操作**（不論幾張 ticket）→ 文件落在**目標 iOS repo 內**，沿用既有命名：
  - Design Doc：`docs/plans/YYYY-MM-DD-<feature>-design.md`
  - 實作計畫：`docs/plans/YYYY-MM-DD-<feature>.md`
  - Step 7 呼叫 `consensus-plan` 時 `--repo` 就是這個 iOS repo（`--doc` 必須在 `--repo` 內）；走 phase-workflow 的那條路，`--repo` 是文件實際落點所在的 repo——預設仍是這個 iOS repo，只有指定了 external workspace 才是 workspace。

Test cases 確認後，用 `/writing-plans` 產出完整的實作計畫，格式與 Phase 3 的 agent 清單見
`references/plan-template.md`。

Phase 3 品質閘門的輕／重照 `references/skill-router.md` §3 判，流程與收尾照
`references/handoff-checklist.md` 的「共通收尾」跑——這裡不重畫一次。
Phase 3 的產物就是 Code，所以收尾一律走 §3 的 review 路線（預設 B）；
沒有另一條依 Plan 收尾的路。

---

## Step 7：文件共識閘門（還沒有 Code 時；只在**沒有**交 phase-workflow 的路徑）

走 phase-workflow 的功能，根文件（overview.md／rd-spec.md）已由它的 Step 4.5／3.5B 審過，這步跳過，不重複審。

<!-- touchpoint: ios-dev-020 kind=gate -->
呼叫 `/consensus-plan`，一次一份文件、一把尺，**尺照文件種類綁死，不臨場判**：

| 文件 | lens |
|---|---|
| Design Doc（`-design.md`） | `direction`——方向對不對、foreclose 了什麼、有沒有更便宜的做法 |
| 實作計畫（`docs/plans/<feature>.md`） | `implementation`——對不對得上既有 code 的名字、契約、呼叫點 |
| PM／RD 需求 spec | `requirement`（由 phase-workflow 的入口 B 處理，不在這裡） |

<!-- touchpoint: ios-dev-021 kind=engineering -->
它做的是**唯讀文件審查**：Codex 讀完這份文件、寫完 findings 就停在
`AWAITING_HUMAN_DOC_REVIEW`，**不改文件、不寫 code、也不產生可核准的 Plan run**。

<!-- touchpoint: ios-dev-022 kind=engineering -->
findings 就是交付物：人讀完自己改文件，改完用 `ai-review re-review` 跑下一輪
（文件沒動會被拒）。Codex 的 `PASS` 只是一次仔細的閱讀，不是核准——這道閘門沒有
簽章、沒有核准指令，文件收斂到什麼程度才開工由使用者說了算。

## Step 8：Code 審核閘門（Code 出現之後）

實作完成後——不論是這份文件展開的 SDD 產物、既有 branch，還是已修好的 Bug——先選一條
review 路線（`references/skill-router.md` §3 的三選一），**預設是 B**；Step 0 的確認畫面已經問過要不要加 Codex 審核。

**A 共識**（使用者選了「加 Codex 審核」，或複雜 Bugfix 強制）：呼叫 `/consensus-review`。它的 iOS profile 在 `init` 就用 `--preflight` 收下三個
specialist 的 findings（見 `references/handoff-checklist.md`），Codex 首輪之後直接合併進
單一 Claude 統一修復，**中途不停**。

**B 純 agent**（預設）：三個 specialist 唯讀跑完 → 主 session 一次統一修復 → `/ios-polish` →
`/verification-before-completion`，不呼叫 `ai-review`。

**C 輕量**：`ios-review` 的兩輪就是全部。門檻是 router §3 的**很小且風險三條全綠**（範圍單一、
production diff ≤50 行；不碰 concurrency／持久化／網路協定／migration／StoreKit／IAP／訂閱／登入與認證／Keychain／憑證／隱私權限、不改公開契約、測得出來——純呈現畫面以 Preview 或截圖可前後對照算數）；
趕時間不能當理由，使用者要求也不能放寬——不符合就走 B，不要另開「你堅持就走 C」的選項。

<!-- touchpoint: ios-dev-023 kind=code-review -->
B 與 C 沒有外部模型交叉驗證，PR 描述要註明。三條路線的終點都是人工 Code Review，
但**核准的形式不同**。

<!-- touchpoint: ios-dev-024 kind=gate -->
**只在 A 路線成立的規則**：`--preflight` 對 `--profile ios` 必填，且只認 `swiftui`／`ux`／
`resilience` 三個 category，所以走 A 時**輕重都要派這三個 specialist**——`ios-review`、
`perf-auditor`、`architecture-auditor` 那些的產出餵不進去，必須在 `init` 前就修掉（輕省下
的是 6 個閘門 agent 與統一修復循環，不是 specialist）。run 在第一次 PASS 或第六輪結束時
停在 `AWAITING_HUMAN_CODE_REVIEW`，**人工 `approve-code` 前不得 commit、push、merge
或建立 PR**。

<!-- touchpoint: ios-dev-025 kind=code-review -->
<!-- touchpoint: ios-dev-026 kind=gate -->
**B 與 C 不建立 ai-review run**，所以沒有 `approve-code` 可跑，也不會出現
`AWAITING_HUMAN_CODE_REVIEW`：改成使用者讀完 diff 口頭確認，確認前一樣不得 commit、
push、merge 或建立 PR。這條規則綁的是「人看過」，不是綁那一道指令。

**三條路線都要在 PR 描述留裁決紀錄**：人確認前 Claude 列逐條裁決草稿（採納／駁回／延後＋理由），
使用者改正後寫進 PR 描述。格式、放哪、沒有 PR 怎麼辦見 `references/handoff-checklist.md`
共通收尾第 4 步——沒寫裁決紀錄，review 不算完成。

**非同步審核模式**（Step 0 確認畫面選項 4）：A 路線跑到 `AWAITING_HUMAN_CODE_REVIEW` 就排隊，AI 接著做下一個
獨立功能，使用者用 `ai-review queue` 看所有 repo 的待審、有空再審。條件、流程與已知限制見
`references/handoff-checklist.md`「非同步審核模式」。

---

## 交接

計畫產出後，告訴用戶：

> 計畫已就緒。接下來必須依序：
> - 先執行 `/consensus-plan` 對這份文件做唯讀審查（lens 照 Step 7 的表綁），等 findings 出來。
> - 由使用者讀 findings、自己改文件；需要再跑一輪就用 `ai-review re-review`。
> - 文件收斂後，才執行 `/subagent-driven-development` 開始實作（每個 Task 一個 agent）。
> - 實作 SwiftUI 時：寫用 `swiftui-specialist`（Apple，Xcode plugin 版優先，見 router §9）、審用 `swiftui-expert-skill`（先查 latest-apis.md 避免過時 API）；架構層以 Step 4 產出的 §0 為準
> - 遇到 bug 時呼叫 `/ios-investigate`；效能問題先 `perf-auditor`，需要證據再用 `trace-analyzer` 錄 trace
> - **不要等所有 Task 做完才驗架構**：照計畫的「中途架構檢查點」，在每一段完整行為走通時就對照架構約束段驗一次。發現偏離先判是哪一種——**實作違約就修實作**並重驗（不准改契約遷就程式碼）；**契約確實不適用**才寫下理由、更新設計決策與測試後繼續。
> - 所有 Task 完成後，執行 Phase 3 品質閘門（輕／重照 router §3，收尾照 handoff-checklist）。
> <!-- touchpoint: ios-dev-027 kind=command -->
> - 走 phase-workflow 的功能：每張 ticket 用 `/ios-dev tickets/<T>.md` 開新 session 接手（情境 7），做完回寫看板再接下一張。
> <!-- touchpoint: ios-dev-028 kind=code-review -->
> - 再依所選的 review 路線收尾（預設 B；使用者選了加 Codex 才走 A `/consensus-review`；很小且風險三條全綠可走 C，見 router §3），最後一定交給使用者人工 Code Review。
> - Step 3 長出的 `CONTEXT.md`／`docs/adr/` 隨實作維護；Phase 6 建第二大腦時 MOC 連結過去，不複製。

<!-- touchpoint: ios-dev-029 kind=gate -->
固定順序是：`consensus-plan（唯讀文件審查）→ 人工改文件 → implementation →
review 路線（A／B／C）→ 人工 Code Review`。文件還沒審過就不要啟動 SDD——這條由工作流
自己守，工具端沒有閘門會擋。不要自動開始實作，讓用戶決定何時執行。

<!-- touchpoint: ios-dev-030 kind=code-review -->
Code 已經存在（既有 branch、SDD 產物、已修好的 Bug）時，直接從 Step 8 選一條 review
路線進場，終點一樣是人工 Code Review。
