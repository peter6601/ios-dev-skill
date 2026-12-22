# 實作計畫模板（`/ios-dev` Step 6 用）

> `/writing-plans` 產出這份文件。落檔位置與命名見 SKILL.md Step 6；
> 輕／重判準見 `skill-router.md` §3，收尾見 `handoff-checklist.md`；
> 架構約束段怎麼填、轉移表與 async 契約的格式見 `architecture-impact-check.md`。

<!-- touchpoint: ios-dev-042 kind=engineering -->
<!-- touchpoint: ios-dev-070 kind=command -->
````markdown
# [功能名稱] 實作計畫

## 前置條件
- Design Doc 已審核
- Test cases 已審核（每個 case 標了「依規格」或「鎖現況」；鎖現況只用在重構的 `characterization_` 測試）
- 停損：同一個 Task 驗證失敗 **<N，建議 3>** 輪就停——不再換寫法硬試，把問題記進完成回報的「刻意沒處理」段（問題、為什麼現在不處理、記在哪），然後往主線的下一個 Task 走。一輪＝改一次 code 再跑一次該 Task 的驗證指令

## 測試的硬規則（實作全程適用，不因趕時間放寬）

- **不得為了讓測試通過**而修改既有斷言、刪測試、skip 測試（`.disabled`、`XCTSkip`、註解掉）或降低門檻（放寬容差、加長 timeout、調低覆蓋率要求）。
- 確實要改時，回報寫明**是哪條 AC 變了**（AC 編號、舊→新、誰決定的）。寫不出是哪條 AC 變了，就是在改測試遷就程式碼——回去修實作。

## 架構約束（實作時不可違反；收尾時 `architecture-auditor` 拿這一段當尺）

- 所屬模組與責任：
- state owner／presentation owner／async owner：
- 依賴方向與注入點（composition root）：
- 非同步工作生命週期：<每項六格：持有者／生命週期／清理／重入／舊結果失效／isolation；沒有寫「不適用」>
- 不可破壞的不變條件：<導航、取消、錯誤處理、時序>
- 行為驗收與可執行的驗證指令：
- （選用）專案驗證說明：目標 repo 有 `docs/agent-verification.md` 時，驗證步驟優先用裡面列出的既有 DEBUG 啟動參數、測試資料與測試時鐘，寫出要到哪個畫面、帶哪些參數。沒有就不寫；這份說明不新增入口、不改 app，也不是 commit 前必跑。

> 小任務可以精簡或逐項標「不適用」，但**不要整段刪掉**。
> 涉及流程時另附 presentation 轉移表（目前狀態／事件／下一狀態／副作用）。

## 中途架構檢查點（不要等全部寫完才檢查）

- **檢查時機**：<哪一段完整行為走通之後，例如「同意 → 授權檢查 → 導航」這條打通時>
- **由誰檢查**：<`architecture-auditor`／`concurrency-auditor`／兩者；小任務寫「主 session 自檢」>
- **對照什麼**：<上面的架構約束段 ＋ 根文件 §0 的哪幾條>
- **偏離時怎麼辦**：先判**是實作違約還是契約不適用**——
  **實作違約**（契約是對的）→ **修實作**並重新驗證，**不准改契約來遷就程式碼**；
  **契約確實不適用**（當初判斷錯或需求變了）→ 寫下理由、更新設計決策與對應測試，再繼續。
  判不出來就停下來問人。缺契約才回流補那幾格；**不要先寫完再說**

## Phase 2 實作任務

> 依實際變更裁，不要照抄五層：沒有外部依賴就不生 Service，沒有狀態就不生 ViewModel。
> 每個 Task 都要寫出**動到哪些檔案**、**可貼上去跑的驗證指令**、**模型級別**與**非主線路徑**。下面是滿編版的例子。
>
> **非主線路徑**（每張 Task 一行，不可省略）：
> - 點名這張至少一條主流程以外的路，並寫出對應的測試名稱或驗證方式。從這幾類挑：**中途停止／取消**（取消後舊結果還會不會寫回、已收到的資料留不留）、**順序**（先 A 後 B 與先 B 後 A、上一個沒清乾淨就開始下一個）、**混合輸入**（多語言、多來源混在同一筆）、**特殊字元與資料形狀**（`"\r\n"`、多位元組、開頭 `=`、空、單筆、非遞增）。
> - 真的沒有就寫「無，因為⋯」，理由要具體（例如「純資料結構，沒有流程」）。只寫「無」不算。
> - 測試資料要讓**常見的錯誤實作得到不同答案**：遞增資料分不出「記當下值」和「記最大值」，極值不落在窗口邊界就鎖不住窗口大小。
> - **SDD 的 task reviewer 第一件事核對這一行**：派 reviewer 時把這行原文放進交給它的 global constraints，並要求它先回答兩件事——這條路有沒有對應的測試、測試資料會不會讓錯的實作也過。缺測試或測不到，算 spec ❌，進 fix loop。
> - 為什麼：實測一張 6 個 Task 的 ticket，有 3 個在 review 被抓到 Important，全是這類路徑（中途停止丟資料、切換處理順序、混合輸入），計畫層的「至少一個互動案例」沒有傳到 Task brief。
>
> **模型級別**（分派判準的單一來源）：
> - **實作級**：規格完整、動 1–2 個檔案，且 `skill-router.md` §3 的風險三條全綠。
> - **審查級**：踩到任一風險條件、跨多檔整合、需要設計判斷，或實作級補足 context 後仍卡住。
> - SDD 的 spec／code-quality reviewer、Phase 3 稽核與統一修復一律審查級；這條優先於 SDD 的模型選擇預設，不以主 session 的模型代替判定。
> - 寫 plan 前讀同目錄 `platform-models.md`；每個 Task 的「模型」填級別與解析後的模型 ID，並在 plan 前置條件記下審查級模型 ID，讓下游不必再找對應表。
> - 分派時明確指定模型。主 session 要做統一修復，它本身也得是審查級；不是的話在確認畫面提醒使用者手動切換（目前沒有工具能替他切）。

### Task 1: Model 層
- **模型**：實作級（<模型 ID>）
- 建立資料結構（純資料，無 UI 依賴）
- **非主線路徑**：舊資料 decode（新欄位缺席時為 nil）→ `decode_legacyPayload_newFieldsAreNil`
- **驗證**：xcodebuild 能編譯

### Task 2: Service Protocol
- **模型**：實作級（<模型 ID>）
- 建立 Protocol 與 Mock（測試用）
- **非主線路徑**：無，因為只有介面宣告與 Mock，沒有流程（行為在 Task 3 測）
- **驗證**：test target 能編譯

### Task 3: ViewModel（TDD）
- **模型**：實作級（<模型 ID>）；踩風險條件改審查級（<模型 ID>）
- 先寫 tests（Red）→ 實作（Green）→ Refactor
- **非主線路徑**：載入中按取消、再立刻開始 → 舊結果不寫進新的一次（`start_cancelThenRestart_staleResultDropped`）
- **驗證**：所有 tests pass

### Task 4: View 層
- **模型**：實作級（<模型 ID>）
- 實作主要 View、拆分子元件、各 state 都有 Preview
- **非主線路徑**：空清單、超長文字、最大字級各一個 Preview
- **驗證**：Preview 能渲染，各 state 正常

### Task 5: 整合
- **模型**：審查級（<模型 ID>；跨多檔整合）
- 接上真實 Service、加入 Navigation
- **非主線路徑**：服務回錯誤後重試；畫面離開再回來時狀態保留
- **驗證**：在 Simulator 上 E2E 測試

## Phase 3 品質閘門

- 這次判定：**<輕／重>**（理由：<情境，或風險三條／規模兩條裡踩到的那一條>）
- Review 路線：**<B 純 agent（預設）／A 共識（使用者選了加 Codex，或複雜 Bugfix）／C 輕量（很小且風險三條全綠）>**（理由：<為什麼是這條>）
- 架構結論：**<直接擴充／局部整理／模組邊界>**（開發前的檢查結論；實作中若改變要回寫）
- 會派的 agent：<把名字列出來，不要寫「依情境裁」；diff 會動到測試檔就加 `test-auditor`，輕重都一樣；有 AC 就加 `spec-auditor`，輕重與三條路線都一樣>
- 變異測試：<踩到風險三條時寫要改反的 1–3 個關鍵判斷（檔案:函式）；沒踩到寫「不做」>
- iPhone Duo 版面驗證：<有動到畫面 → 「Phase 3 跑完、宣稱完成前提醒使用者跑 `/duo-verify`」，並寫好三句描述：畫面怎麼走到／應該長怎樣／主要按鈕與點了的預期；只動功能、沒動 UI → 「不適用」>。不自動跑（要開著 Duo 模擬器、登入測試帳號）；使用者決定不跑，完成回報寫「Duo 未驗證」
- 走 A 或 B 時，三個 specialist（`swiftui-reviewer`／`ux-critique`／`resilience-auditor`）
  一定要跑；走 A 時它們的 JSON 是 `--preflight` 的唯一合法內容
- 完整收尾步驟：交棒訊息裡已展開的「共通收尾」那一段（來源：`ios-dev` skill 的 `references/handoff-checklist.md`）。
  交棒訊息沒帶到那一段就是交棒漏了，回去要，不要靠這行自己去讀檔——下游可能讀不到那個路徑

判定與 agent 清單在寫這份計畫時就填死：讀這份計畫的 session 不一定載入了 `/ios-dev`，
留一句「照 router §3 判」它查不到。
````

## 重閘門會派的 agent（一次發出、各自獨立 context、全部唯讀）

- `swiftui-reviewer`：code review（對照 `swiftui-expert-skill` checklist ＋ `latest-apis.md` 過時 API）
- `ux-critique`：設計批評（`ios-critique` 的 10 維度）
- `resilience-auditor`：韌性 ＋ Accessibility（`ios-harden` ＋ accessibility 檢查清單）
- `perf-auditor`：效能（`swiftui-performance-audit`；有疑慮升級 `trace-analyzer` 錄 trace 取證）
- `concurrency-auditor`：Swift 6 合規、**ownership 契約六格**（持有者／生命週期／清理／重入／舊結果失效／isolation）、Combine 邊界
- `architecture-auditor`：四個量化閘門 ＋ pattern 一致性，對照 §0 架構形狀與 feature PR checklist
- `test-auditor`：測試品質——上面「測試的硬規則」、Step 5 的挑 case 方法、廣而淺、斷言弱、照錯的程式寫測試、高風險處沒多測、缺互動測試、偷改測試、鏡像實作。**diff 動到測試檔就派，輕重閘門都派**（輕閘門也不省；沒動測試檔就不派）；走 A 時它的 finding 在 `init` 前修掉，不進 `--preflight`
- `spec-auditor`：需求對照——只拿 AC 與 diff，報漏做、多做、做錯，以及完成回報的 AC 對照對不上的地方，每條引用 AC 原文。**有 AC 就派，輕重閘門、三條路線都派**；報告跟其他 agent 分開列；走 A 時 finding 在 `init` 前修掉，不進 `--preflight`

外加 `review-swarm`（skill，不是 agent）當第四把：regression／安全隱私／測試覆蓋缺口。

情境裁法：情境 1 六個全上（`test-auditor`、`spec-auditor` 不算在六個裡，各照上面的條件另外判）；修正（重）裁掉 `ux-critique`；純畫面重構省 `concurrency-auditor`；
優化必含 `perf-auditor` 改前改後各一次。

## 誰能改 code：走路線 A 時以 `init` 為界，切成兩段

（走 B 或 C 沒有這條界線——全程由主 session 修，但一樣只修一次、修完就驗證。）

**`init` 之前——主 session 改**

- 收齊閘門 agent 與 `review-swarm` 的報告，**一次統一修復**。這些 findings 在這裡就修完，
  **不進 `--preflight`**（`consensus-review` 只認三個 specialist 的 category，餵別的會被拒）。
- 修完在這裡跑 `/ios-polish` 與 `/verification-before-completion`。
- **最後**才派三個 specialist（唯讀）各回一段 fenced JSON，收成一個信封
  （`{"specialists": [...]}`，三個都要有，沒發現就 `"findings": []`），餵
  `ai-review init review --profile ios --preflight <file>`。
- 這一段不算 repair round——round 數從 `init` 之後才開始計。

**`init` 之後——只有 workflow 內那一個 Claude 改**

- 主 session 不再動任何檔案，包括「順手」的 polish。
- `ios-distill`、`simplify`、`ios-polish` 變成那一次修復的**輸出約束**，不是額外的修改階段。
- 每次修改消耗一個 repair round，並且一定會被下一輪 Codex 看見。
