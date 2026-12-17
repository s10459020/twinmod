# Project｜通用核心元件與規則

| Ref | 必要語意（不強制重複儲存） | 唯一主責 |
|---|---|---|
| V4.PROJECT.PROJECT | 穩定身分、目的、範圍、治理權威、現行配置及生命週期 | Project |
| V4.PROJECT.GOAL | Local ID、期望狀態、適用邊界、決策責任、有效性及歷史 | Project；非 Task 父節點、無權重 |
| V4.PROJECT.TASK | Local ID、單一主要目的/工作範圍、主要預期工作方式（Type/Method 精確引用）、交付或可使用結果、完成判準、必要條件；依賴由 Flow 提供 | Project 定義；方法由具名 owner 定義 |
| V4.PROJECT.CHECK | Task 的必要/條件式可獨立識別判準；驗收依據及不適用條件 | Project 的工作驗收規格；專業品質條件可精確引用原模組定義 |
| V4.PROJECT.FLOW | 有效核可工作之 Task 集及具名關係；源自 TASKS 的唯一權威，非另立同一工作清單 | Project；Planning/專業方法可提出候選 |
| V4.PROJECT.DEPENDENCY | Consumer Task 內唯一依賴鍵、provider Task、具體交付/port/selector、REQUIRED/CONDITIONAL/REFERENCE、適用 START/FINISH、條件及可用判準 | Project；Consumer Incoming 定義、Provider Outgoing 衍生索引 |
| V4.PROJECT.CLAIM_EVIDENCE | 主張與實際原件/來源、版本、適用性、限制、證據及判定之引用；不強制獨立檔案/資料庫 | Project 保存正式工作事實與判定；專業 owner 保存自身主張定義/判定 |

| Rule Ref（revision 同上） | 適用條件 → 必要結果 / 禁止事項 | owner |
|---|---|---|
| V4.PROJECT.R01.PURPOSE | 立案/發展/重大變更：工作服務有效目的及 Goal；未知方向可有界釐清，不捏造 Goal；正式實質變更須有權決定、保全原義務。 | Project |
| V4.PROJECT.R02.TASK_BOUNDARY | 只有事前規劃、可獨立安排且具有可使用/可驗收結果的工作才立 Task；一主要目的，可含多方法及交付；Activity、事件、工具操作、Habit、臨時步驟不自動成 Task。未承諾的一般支援可以合法直接處理，不為每句對話立案。 | Project |
| V4.PROJECT.R03.COMPLETION | 每 Task 必有可判定完成標準與可定位證據；簡單 Task 可內嵌單一判準（不另建 Check 文件），需獨立追蹤或跨案引用時使用具名 Check；多判準須保存必要性/條件，未知不當不適用。既有具名 Check 不因簡化消失。 | Project |
| V4.PROJECT.R04.FLOW_AUTHORITY | Flow 是有效 Task/關係的宣告，不是另一份任務權威、執行日誌或 Runtime；候選選擇、Activity 順序、一般參考與核可硬依賴分離；可呈現人機共用的局部圖，圖外未知明示，不能從圖推定權威或批准。實際 Attempt／Effect／Readback 由 Operation 原位記錄，不能寫回 Flow 定義冒充計畫或任務狀態。 | Project |
| V4.PROJECT.R05.DEPENDENCY | 正式工作依賴端點為 Task→Task；REQUIRED 必要、CONDITIONAL 真才必要（未知不判免除）、REFERENCE 不阻塞；START 約束啟動，FINISH 約束完成，若特定中段須獨立控制才拆 Task。已釋出且符合判準的局部交付可供下游使用，不必等上游整體結案。 | Project |
| V4.PROJECT.R06.INTEGRITY | 定義/依賴變更須核對有效端點、唯一鍵、雙向索引、時序及可能成立的條件，排除強制循環等待；普通參考環不因此非法。跨案須有合法雙方權責及引用，無正式關係時用一般交付條件而非假造 Task。 | Project |
| V4.PROJECT.R09.ACCEPT | 對當前 Task 判準逐項評估；適用必要條件缺證或失敗不正常結案；有據不適用才略過並保留原因。研究負結論可滿足原知識判準，但不能降低標準。有效判定/限制/未決保存原 RECORD 並確認；工具成功或 Target 達成不替代 Task 結案。 | Project |
| V4.PROJECT.R10.LIFECYCLE | 立案→核可/啟動→執行/局部暫停/恢復→正常收束或合法轉移/終止；依實際目的，不以100%或固定報告為門檻；終止/轉移保留未完責任，不冒認完成。歷史結案不自動因新判準消失或恢復，證據當前可用性另評。 | Project |
| V4.PROJECT.R11.CHANGE | 目的/工作範圍/責任/依賴/標準實質變更按原核可；等價改寫保 ID；必要改編或拆合有映射；保全有效歷史、未完義務，局部失效只重評受影響主張/工作，未授權不覆寫。 | Project |
| V4.PROJECT.R12.MODULE_BOUNDARY | 核心不以 Aspect/Target/Weight/特定專業 Lifecycle 作必配前提；採用後相應 owner 的合法條件及承諾仍適用。工作結案、專業品質、成果覆蓋及 Goal 判斷分屬具名主張，不互相代替；同原件可多處引用，不重複 Task、證據計量或事實權威。 | Project 與各提供者分責；組合細化 R5 |

| Rule Ref | 必要組合語意 |
|---|---|
| V4.PROJECT.C04.WORK_COMPOSE | 專業模組以可引用 Activity/Method/Lifecycle/ArtifactType/品質判準提供工作內容、條件、預期成果及專業順序；Outcome 以 Target 缺口提供工作需求。依 `V4.PROJECT.R02.TASK_BOUNDARY` 將真正獨立安排及有可用結果的工作組為共同 Task，非每一 Activity/Target/事件逐一立 Task。專業內部可迭代、回作；只有真實工作關係才形成正式 Flow/Dependency，候選不是核可。 |
| V4.PROJECT.C05.ACCEPT_COMPOSE | 各模組對其合法主張提供判準及評估；Project Task 的核可完成標準可引用多個判準，但只合併當前適用且確已列為必要義務的條件；同一判準與 scope/revision/主張一致則共用引用及證據，不重複驗收。不同必要條件各自成立方可正常結案；僅附帶或另立 Target 主張不自動成 Task 前置。專業不接受、覆蓋未達、工作完成可以同時存在，須依各自標準，不互相代替。 |
| V4.PROJECT.C07.EVIDENCE_REUSE | 使用 `V4.PROJECT.CLAIM_EVIDENCE` 精確引用同一 artifact/version/selector，按每個主張的原標準辨識適用性；有不同品質/覆蓋結論不代表實際矛盾。相同事實相互否定且無法裁決時標未知/衝突，不投票平均。原件更新只重評實際受影響引用；既有歷史及不受影響的工作/主張保留。 |

## 生命周期及事實接口
定義有效性（例如現行 OPEN/CLOSE）與工作執行/結案判定分離，不引入通用新狀態枚舉。核可不等於 READY；READY 不等於實際開始；Attempt 成功不等於 Effect 確認，也不等於 Task 結案。Task Flow 是預期工作規格；Operation 的 Attempt／Effect／Readback 是實際執行事實；專業品質及 Outcome Target 判定仍由各自 owner 負責。Project 正常結案依有效目的、承諾與證據（不要求成果模組百分比）；階段收束、暫停、終止及重啟仍沿原生命週期。Task 運行狀態從 RECORD/有效證據導出，TASKS 不雙寫。已確認副作用不重播，未知先依法對帳，恢復不移轉權威或範圍；方法特有資訊置於原 Method Context。Planning 提供候選及發展（不可把私有推理視為正式 Flow），Collaboration 提供角色與交接，Reliability 提供異常及恢復方法；基礎協作/安全責任不得消失。具體模式與相依以本包 MODE-CATALOG.json 及 Core COMPOSITION 為準。


## 局部工作不變量（由舊 Workflow check key 移交）

### INV.PROJECT.KEEP_INFLIGHT
只要工作／義務仍在途且適用，必須保留在有效工作與未決責任視圖中；不得因重排、版本轉換、局部交付或視圖省略而靜默丟棄、改判完成或改判不適用。只有依法完成、移交、撤銷或退役後，才能解除其在途狀態。對應舊 check key：`INFLIGHT_REMAINS_APPLICABLE`。

### INV.PROJECT.NO_UNVERIFIED_COMPLETION
Task 結案前，所有當前適用的必要判準均須有充分且可定位的有效證據；未知、缺證、未讀回或未確認的效果不等於滿足。只有有據不適用才可略過，並保留理由。對應舊 check key：`ALL_APPLICABLE_SATISFIED`；規範依據為 `V4.PROJECT.R03.COMPLETION`、`V4.PROJECT.R09.ACCEPT` 及正常結案 gates。

**Task Flow 形式邊界（事項08已正式裁決：不納入 R10 schema/evaluator）**：本版保留 `V4.PROJECT.FLOW` 及 `V4.PROJECT.DEPENDENCY` 正式語意，依既有 TASKS 唯一權威表達。R10 Task Flow schema／evaluator 不納入本版；不要求強制 JSON 格式、獨立執行器或第二狀態權威。此裁決不排除本版已有的 CONFIG、Capability Model、typed assets 等結構化契約，亦不削弱既有依賴、局部成果釋出、Task 驗收及 Operation 執行／恢復義務。
