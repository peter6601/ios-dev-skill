---
name: ios-investigate
description: >-
  iOS 系統化除錯：找到 root cause 前不修 code，分五階段（收集症狀 → 模式比對 → 假設驗證 → 修復 → 驗證回報），內建 iOS 常見 bug pattern（concurrency data race、main thread、StoreKit、retain cycle、Core Data、Multipeer、Translation framework）。用於調查 iOS app 的 bug、crash、閃退、行為異常，或使用者貼出 iOS 的 crash log／錯誤訊息時。
---

# iOS 系統化除錯流程

## 概覽

這個 skill 將 iOS 除錯從「猜測→亂改→祈禱」升級為結構化的工程方法。
核心哲學來自 gstack 的 investigate skill，針對 Swift / SwiftUI / UIKit / StoreKit / 
Multipeer Connectivity 等 iOS 技術棧深度客製。

語言採中英混合：主體用繁體中文，技術術語、class 名稱、method 名稱、error message 保留英文原文。

---

## 鐵律 Iron Law

<!-- touchpoint: ios-investigate-001 kind=gate -->
**沒有找到 Root Cause 前，禁止修改任何 Code。**

修症狀只會製造打地鼠式的 debug 循環。每一次沒有解決根因的修改，都讓下一個 bug 更難找。
先找到根因，再動手修。

---

## Phase 1：症狀收集 Symptom Collection

在形成任何假設之前，先完整收集證據。

<!-- touchpoint: ios-investigate-011 kind=engineering -->
### 1.0 先問使用者的猜測

使用者在場時，在你說出自己的 Root Cause 假設之前，先問一句：

> 你自己覺得可能是什麼原因？猜錯或不知道都沒關係。

<!-- touchpoint: none -->
可以一邊收集證據一邊等回答，但要拿到回答後才公開你的假設。原文記下來，放進最後的 Debug Report。看過條理分明的分析之後，就很難再想到別的可能，所以要先讓使用者形成自己的判斷。使用者不在場或明確說「直接查」就跳過，Report 寫「未提供」。

### 1.1 讀取錯誤訊息

仔細閱讀完整的 error message、crash log、stack trace。特別注意：

- **Crash Report**：Exception Type、Exception Codes、Triggered by Thread
- **Console Log**：`[error]`、`[fault]` 級別的 os_log 輸出
- **Xcode Issue Navigator**：Runtime warnings（紫色標記）
<!-- touchpoint: ios-investigate-010 kind=engineering -->
- **線上 crash／效能問題**（使用者裝置上發生、本機重現不了）：有 Xcode MCP（Xcode 27+）時先撈 Apple 後台資料——`GetTopCrashIssues`（近 14 天、依受影響裝置數排序）→ 挑簽名用 `GetCrashIssueLogs` 取 crash log 與 Apple 的分析建議；hang、耗電等用 `GetTopFieldPerformanceIssues`／`GetFieldPerformanceIssueLogs`。`is_beta` 可分開 TestFlight 與 App Store。沒有 Xcode MCP 時請使用者從 Xcode Organizer 匯出 `.crash` 貼上

### 1.2 讀取相關程式碼

從症狀反向追蹤程式碼路徑。使用 Grep 找出所有相關引用，Read 理解邏輯流程。

重點追蹤：
- 出錯的 function / method 的完整呼叫鏈
- 相關的 State 管理流程（`@State`、`@Observable`、`@Published`）
- 非同步操作的 lifecycle（`Task`、`async/await`、`Combine` pipeline）

### 1.3 查看近期變更

```bash
# 查看受影響檔案的近期修改
git log --oneline -20 -- <affected-files>

# 如果是 regression，找出哪個 commit 引入問題
git log --oneline --since="1 week ago" -- <affected-directory>
```

問自己：這之前是正常的嗎？什麼時候壞的？如果是 regression，root cause 就在 diff 裡。

### 1.4 重現問題

<!-- touchpoint: ios-investigate-002 kind=product -->
能否穩定重現？記錄：
- 重現步驟（越精確越好）
- 重現率（100%？偶發？特定條件？）
- 環境（Simulator vs 實機、iOS 版本、裝置型號）
- **Sandbox vs Production**（StoreKit 相關問題必須記錄）

如果無法重現，回到收集更多證據，不要猜。

**輸出**：`Root Cause 假設：...` — 一個具體、可驗證的聲明，說明什麼壞了、為什麼壞了。

---

## Phase 2：iOS Bug Pattern 比對

將症狀與以下常見 iOS bug pattern 比對：

| Pattern | 典型症狀 | 去哪裡找 |
|---------|---------|---------|
| **Swift Concurrency Data Race** | `EXC_BAD_ACCESS`、間歇性 crash、Thread Sanitizer 警告 | 多個 Task 同時存取 non-isolated mutable state；Actor 邊界違規 |
| **Actor Reentrancy** | 狀態偶爾錯亂、重複執行、只在快速連續操作時出現 | actor method 在 `await` 前讀 state、`await` 後直接使用，沒有重新檢查 |
| **Main Thread Violation** | 紫色 runtime warning、UI 卡頓或不更新、`[UIView setNeedsLayout] must be used from main thread` | 在 background thread 操作 UI；`@MainActor` 漏標 |
| **Retain Cycle / Memory Leak** | 記憶體持續增長、`deinit` 不被呼叫、Instruments Leaks 顯示 leak | Closure 捕獲 `self`、delegate 未用 `weak`、`Task` 在 `deinit` 後仍持有 reference |
| **StoreKit Receipt 異常** | 購買成功但點數/訂閱沒入帳、跨 Apple ID 資料殘留、sandbox receipt 混 production | StoreKit 1 receipt 跨 Apple ID 持久化、`originalTransactionId` 混淆、Server Notification V2 漏處理 |
| **Task Lifecycle 問題** | `CancellationError`、`BUG_IN_CLIENT_OF_LIBMALLOC`、Unit Test 間歇性失敗 | `Task` 在 view/VM 的 `deinit` 後仍執行；Task 沒有被正確 cancel |
| **NSInternalInconsistencyException** | `UIAlertController` 相關 crash、`UITableView` / `UICollectionView` section mismatch | 在非預期時機 present/dismiss VC；data source 與 UI state 不同步 |
| **Core Data Concurrency** | `NSInternalInconsistencyException`、data corruption、intermittent crash | 跨 context 存取 managed object；main context 在 background thread 操作 |
| **Multipeer Connectivity 斷線** | Session disconnect、peer 找不到、資料傳輸中斷 | MCSession state 管理不當、未處理 `notConnected` callback、background 限制 |
| **Apple Translation Framework 限制** | 翻譯失敗、語言對不支援、iOS 版本不相容 | iOS 18+ 限定、離線模型未下載、不支援的語言對 fallback 沒處理 |
| **Keychain / 帳號歸戶** | 登入後資料混亂、多帳號切換殘留、subscription 歸屬錯誤 | Keychain 存取權限、App Group 設定、`originalTransactionId` 歸戶邏輯 |
| **SwiftUI State 異常** | View 不更新、State 被意外重置、NavigationStack 行為怪異 | `@State` 放錯位置（應在 parent）、`@Observable` 未觸發 view update、`id()` modifier 導致 view recreation |
| **Configuration Drift** | 本機正常 CI 失敗、Simulator 正常實機 crash | Build Configuration 差異、Provisioning Profile、entitlements、環境變數 |

額外檢查：
- 使用者指定的、或 repo 裡真的存在的已知問題清單（TODO／ROADMAP／issue tracker；沒有就跳過）
- `git log` 同區域的歷史修復紀錄 — **同一批檔案反覆出 bug 是架構問題的訊號**，不是巧合

---

## Phase 3：假設驗證 Hypothesis Testing

在寫任何修復之前，先驗證假設。

### 3.1 先寫下判準，再驗證

動手加 log 之前，先寫下：

```
假設：[...]
若假設成立，應該看到：[具體的 log 輸出／行為]
若看到：[...]，假設就被否定
```

事先定好判準，避免跑完之後把任何結果都解讀成「符合假設」。

然後在懷疑的根因位置加入臨時 log、assertion 或 debug output（統一加 `⚠️ DEBUG` 前綴，方便 4.6 清除）：

```swift
// 範例：驗證是否為 main thread violation
print("⚠️ DEBUG: Current thread: \(Thread.current), isMain: \(Thread.isMainThread)")

// 範例：驗證 Task lifecycle
print("⚠️ DEBUG: Task started, self is \(type(of: self)) at \(Unmanaged.passUnretained(self).toOpaque())")

// 範例：驗證 StoreKit transaction
print("⚠️ DEBUG: originalTransactionId=\(tx.originalID), currentId=\(tx.id), productId=\(tx.productID)")
```

執行重現步驟，拿實際輸出對照事先寫下的判準。

<!-- touchpoint: none -->
**不改 code 的驗證方式**（有 Xcode MCP、Xcode 開著目標專案時；分工見 `ios-dev` router §11）：判準一樣先寫下來，再挑一種取證，不用加 `⚠️ DEBUG` log、也不用請使用者貼輸出：

- **app 停在中斷點或 crash 現場**：`InvokeDebuggerCommand` 下 LLDB 指令（`bt all` 看所有 thread、`po` 看物件、`frame variable` 看區域變數、`thread list` 確認是不是 main thread）。
- **要看 app 執行時印出的東西**：`RunProject` 跑起來、照重現步驟操作，再用 `GetConsoleOutput` 讀 console，`os_log` 的 `[error]`／`[fault]` 也在裡面。
- **假設只跟一段純邏輯有關**（日期換算、排序、解碼、狀態機轉換）：用 `RunCodeSnippet` 單獨跑那段 code 餵邊界值，不用整個 app 重現。

沒有 Xcode MCP，或 bug 只在實機上出現時，照上面加 log 的方式。

### 3.2 假設錯誤時

回到 Phase 1，收集更多證據。**不要猜。**

### 3.3 三振出局規則 3-Strike Rule

<!-- touchpoint: ios-investigate-003 kind=engineering -->
如果 3 個假設都失敗了，**停下來**。向使用者提問：

```
3 個假設都測試了，沒有一個符合。這可能是架構層級的問題，不是單純的 bug。

A) 繼續調查 — 我有新假設：[描述]
B) 升級給人工 review — 這需要熟悉系統的人來看
C) 加 instrumentation 等待 — 在問題區域埋 log，下次觸發時收集資料
```

### 紅旗 Red Flags

看到以下任一項，放慢腳步：

- **「先這樣修」** — 沒有「先這樣」。修對或升級，沒有第三選項。
- **還沒 trace data flow 就提修法** — 你在猜。
- **每次修完又冒出新問題** — 問題在錯誤的層級，不是錯誤的 code。
- **跑完才決定什麼結果算符合假設** — 回到 3.1 先寫判準。

---

## Phase 4：實作修復 Implementation

Root cause 確認後：

### 4.1 修根因，不修症狀

最小的改動消除實際問題。

### 4.2 最小 Diff

改最少的檔案、最少的行數。抵抗順手重構旁邊 code 的衝動。

### 4.3 寫 Regression Test

寫一個測試，然後**實際跑給自己看**：
1. 修復還沒 commit 時，從 HEAD 開一個獨立 git worktree（等於沒有修復的版本），只把新測試檔複製進去，跑這個測試 → 必須**失敗**，貼出輸出。不要用 `git stash`（stash 跟其他 worktree 共用）
2. 回到原本的工作目錄（有修復）跑同一個測試 → 必須**通過**，貼出輸出
3. 刪掉那個 worktree

沒有親眼看過它失敗的 regression test，不知道它到底有沒有測到這個 bug。

iOS 測試重點：新寫的 regression test 用 Swift Testing。`measure { }` 效能測試維持 XCTest。UI test 照該 UI 測試 target 既有檔案的寫法；整個 target 還沒有 UI test 時，Xcode 27.3 以上可以用 Swift Testing 搭配 XCUIAutomation（suite 標 `@MainActor`，在 `init()` 啟動 app），Xcode 27.2 以下用 XCTest。不確定 Xcode 版本就用 XCTest。既有的測試檔是 XCTest 時，照該檔原本的寫法，不要順手改寫；要整批遷移時走 `modernize-tests`（Xcode plugin 附帶），並跟修復分開 commit。

```swift
import Testing

@Test("帳號切換後訂閱仍歸給原帳號")
func subscriptionAttributionAfterAccountSwitch() async throws {
    // Arrange: 模擬帳號切換情境
    // Act: 執行購買流程
    // Assert:
    #expect(transaction.originalID == expectedOriginalID)
}
```

### 4.4 跑完整測試

依序選第一個可用的方式跑，並貼出結果：

1. **XcodeBuildMCP**：`test_sim`（先 `session_show_defaults` 確認 scheme 和模擬器）。
2. **Xcode MCP**（Xcode 開著目標專案時）：`RunAllTests`；只想先確認相關測試時用 `GetTestList` 找出來、`RunSomeTests` 跑。
3. **命令列**：

```bash
xcodebuild test -scheme <Scheme> -destination 'platform=iOS Simulator,name=iPhone 16' | xcpretty
```

同一台模擬器同時只給一個工具用，兩邊一起跑會互搶，結果不能信。機器有限制 xcodebuild 同時只能跑一個的規則（例如 hook 要求改走包裝腳本）時，照那條規則。

不允許任何 regression。

### 4.5 大範圍修改警示

<!-- touchpoint: ios-investigate-004 kind=engineering -->
如果修改超過 5 個檔案，先向使用者確認：

```
這次修復影響了 N 個檔案。對一個 bug fix 來說 blast radius 偏大。

A) 繼續 — root cause 確實跨越這些檔案
B) 拆分 — 先修 critical path，其餘延後
C) 重新思考 — 可能有更精準的做法
```

### 4.6 清除臨時 Debug Code

移除 Phase 3 加的所有臨時 log：

```bash
grep -rn "⚠️ DEBUG" --include="*.swift" .
```

結果必須為空。

---

## Phase 5：驗證與回報 Verification & Report

### 5.1 重新驗證

<!-- touchpoint: ios-investigate-005 kind=gate -->
用原始的重現步驟確認 bug 已修復。**這不是可選步驟。**

跑測試 suite 並貼出結果。

<!-- touchpoint: none -->
### 5.2 同類問題掃描（我漏了什麼？）

如果 root cause 是一種寫法（例如漏標 `@MainActor`、closure 沒用 `[weak self]`、`transaction.finish()` 太早呼叫），用 Grep 找 codebase 裡其他相同寫法的位置。列出來但**不要順手修**（維持最小 diff），讓使用者決定要不要另開 task。

最後問自己一次：「這次調查有沒有漏掉什麼？」想到的寫進 Report 的「未驗證」。

### 5.3 結構化 Debug Report

```
DEBUG REPORT
════════════════════════════════════════
症狀 Symptom:      [使用者觀察到的現象]
使用者猜測 Initial Guess: [1.0 的原始猜測；沒問就寫「未提供」]
根因 Root Cause:   [實際出了什麼問題、為什麼]
修復 Fix:          [改了什麼，附 file:line 參考]
證據 Evidence:     [執行的指令與原始輸出：regression test 修復前失敗、修復後通過；原始重現步驟的結果]
回歸測試 Regression Test: [新測試的 file:line]
同類問題 Similar Patterns: [5.2 找到的其他位置，或「無」]
未驗證 Not Verified: [例如只在 Simulator 驗證、沒在 production StoreKit 環境確認]
相關 Related:      [已知問題清單的對應項、同區域歷史 bug、架構筆記]
狀態 Status:       DONE | DONE_WITH_CONCERNS | BLOCKED
════════════════════════════════════════
```

---

## 重要規則 Important Rules

  <!-- touchpoint: ios-investigate-006 kind=engineering -->
- **3 次修復嘗試失敗 → 停下來質疑架構。** 不是假設錯了，是架構有問題。
- **無法驗證的修復不要提交。** 如果不能重現並確認，不要 ship。
- **永遠不要說「這應該能修好」。** 驗證並證明。跑測試。
  <!-- touchpoint: ios-investigate-007 kind=engineering -->
- **修改超過 5 個檔案 → 向使用者確認** blast radius 再繼續。

### 完成狀態定義

<!-- touchpoint: ios-investigate-008 kind=engineering -->
<!-- touchpoint: ios-investigate-009 kind=mixed -->
| 狀態 | 定義 |
|------|------|
| **DONE** | Root cause 找到、修復完成、regression test 已證明修復前會失敗、所有測試通過、臨時 debug code 已清除 |
| **DONE_WITH_CONCERNS** | 已修復但無法完全驗證（如：間歇性 bug、需要 staging 環境） |
| **BLOCKED** | 調查後 root cause 不明確，已升級 |
| **NEEDS_CONTEXT** | 缺少繼續所需的資訊，已說明需要什麼 |

---

## iOS 除錯工具快速參考

根據症狀選擇合適的工具：

| 症狀 | 首選工具 |
|------|---------|
| Crash / EXC_BAD_ACCESS | Zombie Objects + Address Sanitizer |
| Memory Leak | Instruments Leaks + Memory Graph Debugger；用命令列錄 trace 照 `xctrace` skill（Xcode plugin 附帶） |
| Hang／卡頓／耗電（使用者裝置上） | Xcode MCP `GetTopFieldPerformanceIssues` → `GetFieldPerformanceIssueLogs`；本機重現就用 `xctrace` 錄 Time Profiler |
| Data Race | Thread Sanitizer (TSan) |
| Main Thread Violation | Main Thread Checker（Xcode 預設開啟） |
| UI 不更新 | `Self._printChanges()` (SwiftUI) + Xcode MCP `RenderPreview` 截不同 state 的 Preview 對照 |
| 網路問題 | Charles Proxy / Instruments Network |
| StoreKit 問題 | StoreKit Configuration File + Sandbox 帳號 + Server Notification 日誌 |
| Core Data | `-com.apple.CoreData.SQLDebug 1` launch argument |
| Multipeer Connectivity | 實機雙機測試 + Console.app 過濾 MCSession log |

---

## 附錄：常見陷阱速查

### Swift Concurrency 陷阱
- `@MainActor` 標記的 class 中，non-isolated method 仍可能在 background 執行
- `Task { }` 繼承 actor context，`Task.detached { }` 不繼承
- `nonisolated` function 中存取 actor-isolated property 會在 Swift 6 報錯
- actor 在每個 `await` 都可能被其他呼叫插隊，`await` 前讀到的 state 回來後不一定還成立

### StoreKit 陷阱
- StoreKit 1 的 receipt 會跨 Apple ID 持久化在裝置上
- Sandbox 環境的 subscription 自動續訂時間表跟 production 不同
- `Transaction.currentEntitlements` 只回傳 StoreKit 2 的交易

### SwiftUI State 陷阱
- `@State` 放在 child view 會在 parent 重繪時被重置（要放 parent 或用 `@StateObject`）
- `@Observable` 的 computed property 不會觸發 view update
- `.task` modifier 會在 view identity 改變時自動 cancel 並重新執行
