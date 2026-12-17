# Operation｜實際執行契約

| Ref | 必要語意（不強制重複儲存） | 唯一主責 |
|---|---|---|
| V4.OPERATION.EXECUTION | 實際操作授權、執行、Attempt、Effect、Readback、停止與恢復；僅保存理解執行事實所需的最小資訊，不要求通用序列化 Schema | Operation；實際效果由宿主與原權威佐證，不等於 Project 結案 |

| Rule Ref（revision 同上） | 適用條件 → 必要結果 / 禁止事項 | owner |
|---|---|---|
| V4.OPERATION.R08.EXECUTE | 有效工作定義、權限及必要條件成立才實際操作；保全結果、未知與合法恢復。規格存在、方法可用、已派發、回傳、效果、讀回及專業驗收分離；不規定固定執行器或每次強制 checkpoint。 | Operation |


## 共通執行語意（D05 已核定方向）

- **Task Flow**：由 Project 維護已核可 Task 集及其正式 Dependency／條件；它是預期工作規格，不是執行日誌、排程器或 Runtime。Flow 可表達條件、局部釋出、迭代與回作；關係是否阻塞仍依 Project 的 Dependency 語意。
- **Attempt**：Operation 對一個已授權 Task／Work scope 的一次實際執行事實。Task 可沒有或有多次 Attempt；每個被記錄的 Attempt 必須能定位工作 scope、當次授權及適用方法／版本（若有）。Attempt 成功或工具回應不等於 Effect 已確認，更不等於 Task 結案。
- **Effect**：實際發生或可觀測的副作用／結果；不得由意圖、命令已送出或工具回覆自行推定。一次 Attempt 可無效果或產生多項效果。Effect 狀態未知時保留 UNKNOWN，先查證／讀回，不得盲目重播；已確認的副作用不得盲目重送。
- **Readback**：對目標原件、狀態或效果的獨立觀測；與工具回應及 Effect 分開。讀回一致仍不自動代表專業品質或 Project Task Acceptance 通過。
- **Checkpoint**：可選的續作邊界，只在長時間工作、非冪等效果、重大輸出或中斷後確有續作價值時按需保存；由 Operation／專業 Method owner 維護其方法專屬上下文，不要求每個 Attempt 都有 Checkpoint，不建立全域 Checkpoint schema 或服務。
- **Recovery**：是否恢復、重作及其範圍，由原 Project／授權權威依當前有效授權決定；Reliability 提供已知風險與恢復方法，Operation 核對當前授權、執行合法處置並獨立讀回效果。 `Recovery Decision` 僅是對該原權威決策事實的描述名稱，不是 Operation 新增的管理物件、Project 新管理元件、第二決策權威、獨立狀態或通用 Schema。必要追溯時，決策記錄於原 Project／授權權威既有紀錄；Operation 僅引用該紀錄，不複製或移轉決策權。
- **Method Context**：由提供該 Method 的原 Module owner 維護；不把 Git、命令列、測試、Library 寫入或其他方法專屬欄位提升為全域必填。

以上為共同語意及責任契約，不要求固定狀態枚舉、通用 JSON Schema、Attempt Manager、Checkpoint Service、Recovery Manager、Runtime、Executor、Host Adapter 或固定六步流程。若個別方法需要結構化資料，依其 owner 的實際需要原位定義。

升級的實際寫入與異常恢復依 [Core ADOPTION](../CORE/ADOPTION.md) 的 V4.OPERATION.U10.APPLY、U12.RECOVER；該處為唯一規則定義。


## 寫入專用型別的適用範圍（D05）

共通語意中的 **Attempt／Effect／Readback** 可適用於不同專業 Method；這不表示每種 Method 都使用同一組 typed declaration。`TYPE.OPERATION.ATTEMPT_ID` 是本 release中可供一般 Attempt 識別使用的型別；下列既有宣告則屬有界的寫入／讀回方法族：

- `TYPE.OPERATION.WRITE_INTENT`、`TYPE.OPERATION.WRITE_STAGE`、`TYPE.OPERATION.WRITE_EFFECT`、`TYPE.OPERATION.OBSERVED_WRITE_EFFECT`。
- 與該寫入路徑綁定的 `TYPE.OPERATION.EFFECT_OBSERVATION`、`TYPE.OPERATION.READBACK_OBSERVATION`。
- 寫入路徑的輔助型別／投影：`TYPE.OPERATION.READBACK_RECEIPT_SLICE`、`TYPE.OPERATION.RETRY_CONTEXT`、`TYPE.OPERATION.WRITE_ATTEMPT_PROJECTION`。
- 有界介面與狀態切片：`IFACE.OPERATION.READBACK_SLICE`、`SM.OPERATION.WRITE_ATTEMPT_SLICE`、`NORMSET.OPERATION.TYPED_RETRY_SLICE`。

在本 release中，這組 typed assets 僅於實際採用 `OP.OPERATION.WRITE_READBACK` 及其明確引用的寫入／讀回路徑時適用。Operation Mode 的 `effect_types` 宣告表示該模式可供應此寫入路徑的既有型別，不表示每個 Attempt、每種 Effect／Readback，或每個專業 Method 都必須採用它們。

非寫入 Method 仍須保留共通的效果與觀測語意，但其資料形狀、上下文及證據由原 Method owner 依實際需要定義；不得把上述寫入型別推廣為全域 Effect／Readback Schema，也不得因它們位於 Operation 模組就推定其他 Method 必須依賴。若其他 Method 確有相同需求，須由該 Method 的原 owner 明確宣告其適用型別與契約。既有 typed assets、Ref、Mode 與方法行為均保留，本節只限定適用範圍，不新增或刪除型別。

## 局部執行不變量（由舊 Workflow check key 移交）

### INV.OPERATION.NO_BLIND_RETRY
任何重試前先確認前次 Attempt 的實際效果、當前授權、依賴與重試條件。效果未知時先驗證／讀回，不得盲目重送；授權已撤銷時不得重試；只有明確符合重試資格才可重試。對應舊 check key：`GUARD_AND_DEPENDENCY`，舊選項 `OPT.FLOW.RETRY`；新版依據 `RULE.OPERATION.RETRY_ELIGIBLE_SLICE`、`RULE.OPERATION.UNKNOWN_EFFECT_VERIFY`、`RULE.OPERATION.UNKNOWN_EFFECT_NO_RETRY`、`RULE.OPERATION.REVOKED_NO_RETRY`。

### INV.OPERATION.NO_INDEPENDENCE_WITH_COMMON_HAZARD
只有當候選獨立工作確實在授權 scope 內、必要依賴已滿足、與受阻／異常工作有足夠隔離、可合法執行且不存在共同危害時，才可繼續獨立執行。若共享資源、資料、副作用或安全條件仍受同一未知／危害影響，不得以「獨立工作」名義繞過。對應舊 check key：`GUARD_AND_DEPENDENCY`，舊選項 `OPT.FLOW.CONTINUE`；必要局部事實由 `FACT.FLOW.COMMON_SAFE`、`FACT.FLOW.INDEPENDENT_DISJOINT`、`FACT.FLOW.INDEPENDENT_AUTHORIZED`、`FACT.FLOW.INDEPENDENT_DEPS_SATISFIED`、`FACT.FLOW.INDEPENDENT_IN_SCOPE` 及 `FACT.FLOW.INDEPENDENT_FEASIBLE` 提供。

以上是不變量，不建立新的 Task、全程日誌、Runtime 或固定 checkpoint。舊版混合操作 `CONTAIN_AND_RECOVER` 在新版拆分：`OP.OPERATION.CONTAIN_AND_PRESERVE` 只負責即時隔離／保全，`OP.RELIABILITY.DIAGNOSE_RECOVER` 負責原因診斷與恢復選擇；兩者不互相接管 owner。Attempt／Effect／Readback 的共通語意依本文件「共通執行語意」；不要求全域 Schema 或 Runtime。


## 4.6.0｜v4.6 新 Ref 定義與來源說明

本版使用 `TWINMOD.v4|DEC.OPERATION.RETRY_WRITE|4.6.0`，完整 owner 片段見 `definitions/fragments/6da95bb58808254de604.txt`；`TWINMOD.v4|DEC.OPERATION.RETRY_WRITE|4.0.0-rc2.1` 與其來源 SHA 保留作歷史語義定位，不改寫或以新解釋套用舊 revision。Ref 是否可使用，以正式 Mode Catalog、當案合法 CONFIG 與適用權限共同判定；本包發布不代表已通過實際個案履約。

本版同時將寫入副作用查證更新為 `TWINMOD.v4|DEC.OPERATION.VERIFY_WRITE_EFFECT|4.6.0`，歷史 `DEC.OPERATION.VERIFY_WRITE_EFFECT` 原 fragment 不動；詳 `definitions/fragments/e8a622d9a54c3aa973e6.txt`。
