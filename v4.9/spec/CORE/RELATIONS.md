# Core｜跨模組關係契約與 owner 交叉表

> TWINMOD v4.0｜正式發布規格（4.0.0；具名 Ref revision `4.0.0-rc2.1`）。

## RELATION_CROSSWALK｜目的與界線

本文件把 RC1 已提出的九類跨模組關係，收斂成可定位的端點、方向、基數、成立條件、生命週期與 owner Ref。它是 Core 的共通關係語意與導航交叉表，不是新的業務模組、中央關係資料庫、通用 DAG、Runtime 或第二份業務權威。

每種關係的實際定義、資料與判定仍由下表列出的 owner 規格原位維護。此處不得覆寫 owner 的正式語意；若交叉表與 owner 定義衝突，先標示規格缺口並回到該 owner，不任意選擇。只有真實存在或當次需要的關係才建立，不要求每個 Module／Task 都具備全部九種關係。

共同識別原則：正式端點使用精確 `scope + id + revision`；必要時附來源版本、digest、selector、適用條件及授權。關係本身不自動授予權限、不代表採用、不構成 Task Dependency、不代表執行成功或驗收通過。各類關係不強制相同欄位或統一儲存格式。

## 2. 九類關係契約

### REL.AUTHORITY｜權威歸屬
- **端點／方向**：Owner Module／Project Ref → 被維護的 subject、claim、definition、判準或決策 Ref。
- **基數**：同一 `(scope, subject, responsibility/predicate, applicable revision)` 僅一個 primary owner；可有多個非權威貢獻者。不同主張即使引用同一 Artifact，仍可各有 owner。
- **成立條件**：subject、責任、scope 與 revision 可定位；owner 的決策／維護權限明確。
- **生命週期**：轉移、合併或替代需明示新舊 owner、責任範圍及未完義務；歷史判定仍指向當時 owner/revision。
- **不等於**：讀取權、寫入權、派工權、採用權或實際執行權。
- **權威 Ref**：`V4.CORE.C03.OWNERSHIP`、`V4.CORE.C08.CHANGE`；各資料 owner 依 `V4.PROJECT.PROJECT/TASK/CHECK`、`V4.OUTCOME.TARGET/ASSESSMENT` 等原位定義。

### REL.CAPABILITY｜能力供應與採用綁定
- **端點／方向**：Project 的唯一 CONFIG binding → provider Module Definition、local Mode、具名 Capability／Method／Type／Quality Ref。
- **基數**：每個已採用 Module Instance 選一個有效 local Mode；一個 Project 可綁定多個互補 provider。對同一完全相同的責任／主張，不得默認多個競爭 primary provider。
- **成立條件**：provider、Definition revision、精確 scope、Mode、必要 params、requires 與資源均合法；Domain 供應須有合格出口及指派；條件／primary 衝突依 [CAPABILITIES](CAPABILITIES.md) §5。Off 不提供能力，未知不等於 Off。
- **生命週期**：採用、改配、停用及替代依 Core/Project 授權；替代必須完整承接既有義務，不能用舊 provider 補新版缺口。
- **不等於**：Task Dependency、執行授權、專業成果驗收或一個獨立 Profile 真值。Capability Profile 已依 D02 正式確立為從 CONFIG／Definition／Mode／exports 推導的唯讀視圖；本契約不新增 Profile 實例或第二權威，實際 binding 仍以 `V4.CORE.BINDING` 及現行 CONFIG 為準。
- **權威 Ref**：`V4.CORE.BINDING`、`V4.CORE.R07.CAPABILITY`、`V4.CORE.C02.BIND`、`V4.CORE.C08.CHANGE`。

### REL.WORK｜正式工作依賴
- **端點／方向**：Provider Task → Consumer Task；正式定義位於 Consumer Incoming，Provider Outgoing 是同鍵衍生反向索引。
- **基數**：多對多；同一 Task 對可有多條不同交付／限制依賴，但每個 Consumer 內的 Dependency ID 必須唯一。
- **成立條件**：端點有效、交付內容／port／selector、REQUIRED／CONDITIONAL／REFERENCE、START／FINISH、條件及判準明確；跨 Project 另需雙方合法權責與雙向維護。
- **生命週期**：新增、修改、拆合、撤銷或退役同步處理 Incoming／Outgoing 與受影響交付；局部交付可先釋出，不要求 Provider Task 全部結案。
- **不等於**：方法先後、一般資訊引用、Handoff、成果 Coverage 或能力相依。
- **權威 Ref**：`V4.PROJECT.FLOW`、`V4.PROJECT.DEPENDENCY`、`V4.PROJECT.R05.DEPENDENCY`、`V4.PROJECT.R06.INTEGRITY`、`TYPE.PROJECT.TASK_REF`、`TYPE.PROJECT.DEPENDENCY_REF`、`TYPE.PROJECT.DEPENDENCY_KIND`。

### REL.PROFESSIONAL｜專業方法與品質引用
- **端點／方向**：Consumer Task／Check／Artifact → 已綁定專業 Module 的 Activity、Method、Lifecycle、ArtifactType 或 Quality Ref。
- **基數**：多對多；一個 Task 可組合多種專業方法／判準，一個方法或品質定義可供多個 Task 消費。
- **成立條件**：provider Module 已合法採用且非 Off；精確引用其 Definition revision、scope、適用條件及輸出；專業 owner 保有定義與品質判定權。
- **生命週期**：專業規格變更只重評實際受影響 Task／Check；等價引用可保留，實質變更須按 owner 的變更契約處理。Activity 不自動變成 Task。
- **不等於**：正式 Task Dependency、Project 結案、Outcome Coverage 或自動派發。
- **權威 Ref**：`V4.PROJECT.TASK`、`V4.PROJECT.CHECK`、`V4.PROJECT.C04.WORK_COMPOSE`、`V4.PROJECT.C05.ACCEPT_COMPOSE`、`V4.CORE.CUSTOM_MODULE_CONTRACT`；專業 owner 自身的 Method／Quality Ref。

### REL.EVIDENCE｜主張與證據引用
- **端點／方向**：Claim／Check／Target／Criteria → Evidence Artifact、原件或來源定位。
- **基數**：多對多；同一 Evidence 可支援多個彼此獨立的主張，但每個主張都必須依自身標準重新判斷適用性與充分性。
- **成立條件**：來源、scope、版本／revision、selector、digest（適用時）、歸屬、適用性、限制及可讀性可定位。Evidence 被引用不代表已接受或達成。
- **生命週期**：來源更新、撤銷或失效時，只重評實際受影響的主張；歷史判定保留當時 Evidence 版本。
- **不等於**：正式 Outcome Coverage 註冊、Task Dependency、知識採用或自動通過。Outcome 的 Target→Check 正式 Coverage 仍由 Outcome 正向清單唯一維護。本版不採直接證據替代正式 Coverage 註冊。
- **權威 Ref**：`V4.PROJECT.CLAIM_EVIDENCE`、`V4.PROJECT.C07.EVIDENCE_REUSE`、`V4.OUTCOME.ASSESSMENT`、`V4.OUTCOME.R04.EVIDENCE`、`V4.OUTCOME.R05.ASSESS`。

### REL.KNOWLEDGE｜知識／資源消費
- **端點／方向**：Consumer Task／Method／Module → Provider Resource／Knowledge Ref／可定位原件。
- **基數**：多對多；一個消費者可引用多項資源，一項資源可供多個合法消費者使用。
- **成立條件**：來源 owner、scope、revision／版本、使用目的、適用條件、證據資格、存取權及限制可定位；必要時保存 digest／selector。
- **生命週期**：來源 owner 維護資源；消費者只維護引用及本案適用性判斷。更新或退役時依實際影響重評，不複製第二份權威。
- **不等於**：Evidence（知識可作方法／資源，不必然證明主張）、Module Adoption、權限移轉或跨案自動共用。
- **權威 Ref**：`V4.CORE.REF`、`V4.CORE.BINDING`、各 Module Definition／Resources；例 `RESOURCE.PRESENTATION.BASIC`、`METHOD.RELIABILITY.KNOWN_RECOVERY`。

### REL.EXECUTION｜工作授權與實際執行
- **端點／方向**：已核可 Task／Work scope → Operation execution intent／Attempt → Effect observation／Readback。
- **基數**：一個 Task 可沒有或有多次實際 Attempt；每個被記錄的 Attempt 必須可定位其授權工作 scope。一次 Attempt 可有零或多項實際 Effect；Effect 與 Readback 是分離觀測，不得由意圖或工具回執推定。Checkpoint 不是每次 Attempt 的必要資料；僅在重要續作邊界由 Operation／Method 按需保存，不建立全域 Checkpoint schema。
- **成立條件**：工作定義、scope、權限、必要前置與可行性成立；Attempt、實際效果、讀回及 Project／專業驗收分開。
- **生命週期**：已確認副作用不得盲目重播；未知效果先對帳；恢復不移轉 Project 權威或工作 scope。
- **不等於**：Task 結案、Handoff 接收、專業品質通過或自動 Runtime。D05 共通執行語意與責任分工由 Operation Contract 定義；不因此建立通用 Attempt／Effect／Readback Schema、強制 Checkpoint 或 Runtime。
- **權威 Ref**：`V4.OPERATION.EXECUTION`、`V4.OPERATION.R08.EXECUTE`、`TYPE.OPERATION.ATTEMPT_ID`、`V4.PROJECT.R09.ACCEPT`。
- **寫入專用型別**：`WRITE_*`、其綁定的 `EFFECT_OBSERVATION`／`READBACK_OBSERVATION`、`READBACK_SLICE` 與 `WRITE_ATTEMPT_SLICE` 等既有資產，只適用於 Operation `WRITE_READBACK` 寫入路徑，不屬本通用關係的必要 Ref；詳見 [Operation Contract](../OPERATION/CONTRACT.md)「寫入專用型別的適用範圍」。

### REL.HANDOFF｜跨人員／工具交付
- **端點／方向**：Sender → Collaboration Handoff／交付包 → Receiver；涉及多個接收者時必須明確列出，不由群組名稱推定。
- **基數**：一個交付實例至少識別送出方、接收方、交付 scope 與內容；同一 Task 可有多次或多方交付，但各次交付須可區分。
- **成立條件**：合法授權、交付內容／版本、接收端存取、必要驗收條件及回傳位置明確。
- **生命週期**：已準備、已派發、已啟動、已回傳、已接收、已接受分開記錄；送出不等於接收，接收不等於接受。
- **不等於**：正式 Task Dependency、來源資料權威轉移、共同 Project 或自動驗收。
- **權威 Ref**：`RULE.COLLABORATION.HANDOFF_CONTINUITY`、`OP.COLLABORATION.RECEIVE_AND_VERIFY`；若同時構成正式工作依賴，另由 `V4.PROJECT.DEPENDENCY` 維護。

### REL.LIFECYCLE｜定義／責任生命週期
- **端點／方向**：Subject 的有效 revision／狀態 → 合法 successor、替代、拆分、合併或退役事實。
- **基數**：一般等價修訂可維持同一 ID；實質替代通常具一個明確 successor；拆分／合併可一對多或多對一，但必須明確映射。
- **成立條件**：原 owner、變更權限、受影響引用、歷史、在途義務及接收責任可定位。
- **生命週期**：每個 owner 定義自己的有效狀態與轉移，不建立跨所有模組共用的單一狀態機；退役不刪除歷史或取消未完義務。
- **不等於**：所有模組共用同一狀態列舉、Task 執行狀態或框架版本升級本身。
- **權威 Ref**：`V4.CORE.C08.CHANGE`、`V4.CORE.U13.RETIRE`、`V4.PROJECT.R10.LIFECYCLE`、`V4.PROJECT.R11.CHANGE`、`V4.OUTCOME.R10.LIFECYCLE`、`V4.OPERATION.U12.RECOVER`。

## 3. 組合及衝突規則

1. 一項實際工作可同時涉及多類關係，但每一類仍依自己的 owner、端點及判準維護；不得把所有關係壓成 Task Dependency。
2. 關係成立不等於其條件已滿足；未知、未授權、未讀回或來源失效均不得默認成立。
3. 同一 Artifact 可同時是 Evidence 與 Knowledge Resource，但兩種用途、owner 及接受標準分開。
4. 同一 Task 可同時引用專業 Method、正式 Dependency、Execution Attempt 與 Handoff；它們不是同一件事，狀態不得互相推定。
5. 發生衝突時，先定位唯一 owner 及受影響主張；只停止衝突部分，其他合法獨立工作可繼續。
6. 本交叉表不新增中央圖資料庫、必填關係台帳、全域關係 ID、固定工作流程或新人工審查關卡。

## 4. 已核定方向與本版範圍

- D01：最低能力以責任領域表達，不等於固定模組清單；Project／Task／Task Flow 是共同工作核心，同級 Module 依明確 exports 供應能力。六個最低領域及可選成果管理的分界見 `CAPABILITIES.md`。
- D02：Project CONFIG 是唯一 binding 權威；Capability Profile 僅為唯讀衍生視圖；`requires_binding` 直接對 CONFIG 求值。
- D05：只核定共通執行語意與責任分工，不核定通用 Attempt／Checkpoint／Recovery Schema、Runtime、Executor 或 Host Adapter。
- Outcome Management 名稱及 Standard Mode 已人工核定 05；本版不採 Target 直接證據替代正式 Coverage 註冊，保留普通證據引用。
- 本版正式裁決不納入通用 Software Engineering Module，保留合法 Custom。本版不採 R10 Task Flow schema／evaluator；保留 Project Task Flow 正式語意，不要求固定序列化格式或執行器。

## v4.5｜跨關係實質前置與權威最小化
- 依賴分類以**實際效果**而非關係名稱裁決：若某跨模組專業、知識、執行或服務引用構成另一 Module 啟用／必要能力使用的不可缺前置，須以原 Core 相依規格明確揭露並接受合法組合驗證，不得以 `REFERENCE`、`REL.KNOWLEDGE` 或代理名稱隱藏。這不把一般跨 Task 的多對多關係誤變成 Module 相依。
- 使用外部工程回傳時，Sender 已執行、GitHub 已提交、Receiver 已取得及 Project 正式接受是分立事實；各 owner 僅維護自己的判定，未經必要讀回、品質與授權驗收不可沿 Handoff 或 Evidence 直接推定完成。
- 來源版本／digest 更新或並行寫入衝突時，先核對確切受影響引用和唯一 owner，保留未受影響的原始證據與在途承諾；不建共用的第二份關係圖、強制全量轉存或跨案自動採用。
