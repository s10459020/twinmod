# Core｜能力領域與最低充分基線

> TWINMOD v4.0｜正式發布規格（4.0.0；具名 Ref revision `4.0.0-rc2.1`）。

## 1. 定位

Capability Domain 是用來表達 Project 必須具備或依實際情境需要具備的**責任能力範圍**，不是 Module、Mode、Task、Check 或獨立管理層級。它描述「工作需要什麼能力」，不預先指定「必須啟用哪個模組」。

Project／Task／Task Flow 是共同工作核心。所有通用、專業及 Custom Module 同級；各 Module 依自己的唯一目的提供能力。Core 維護合法組合及 binding 語意，不接管 Project 業務或專業判斷。

最低基線採六個責任領域。領域必須被充分供應，但不代表六個固定模組必須全部啟用；一個 Module 可供應多項能力，多個同級 Module 也可共同供應同一領域內不同的原子責任。

## 2. 六個最低責任領域

| Domain Ref | 領域 | 最低責任 | 預設主責／提供者 | 適用性 |
|---|---|---|---|---|
| `CAP.DOMAIN.GOVERNANCE` | Governance／治理 | Project 身分、目的、範圍、Goal、核可權責、正式承諾、Project 生命週期決策及唯一配置權威 | Project；Core 僅負責框架模組組合 | 任何 Project 均適用 |
| `CAP.DOMAIN.DEVELOPMENT` | Development／發展 | 方向建議、研究／設計規劃、發展工作選擇及必要變更規劃；正式決策歸 Governance | Planning；其他同級 Module 僅在 Definition 明確 exports 完整對應能力時可替代 | 有發展、研究、設計、方向決策或相關規劃責任時適用；不能只因 Planning=Off 就推定不需要 |
| `CAP.DOMAIN.WORK` | Work／工作 | 事前定義 Task、Task Flow、Dependency、Check；以及按工作需要合法執行並取得效果證據 | Project 負責 Task／Flow 定義；Operation 負責實際操作／Attempt／Effect／Readback | 有正式 Task 時適用；定義與執行是不同原子責任，可由不同同級 Module 承擔 |
| `CAP.DOMAIN.REVIEW` | Project Review／工作審查與驗收 | Task 完成判準及驗收決策；Goal／Project 方向及 Project 生命週期判定歸 Governance | Project；專業 Module 可提供其自身品質判準與證據 | 任何正式 Task 驗收適用 |
| `CAP.DOMAIN.COORDINATION` | Coordination／協調 | 釐清與等待、持續角色協作、正式委派／交接三項獨立責任 | Collaboration；其他 Module 僅在明確承接相同責任時可替代 | 多方參與、委派、handoff、跨案或共享責任存在時適用；單一執行者且無協調義務時可判不適用 |
| `CAP.DOMAIN.ASSURANCE` | Assurance／保障 | 合法授權與安全操作、必要止損、證據完整性、未知效果處理及按需異常恢復 | Operation 負責操作安全／效果核對；Project 負責正式證據與驗收；Reliability 提供進階診斷／恢復方法 | 基本保障適用於所有實際工作；Reliability 等進階提供者只在風險、異常或恢復需求成立時要求 |

## 3. 成果管理是可選的同級專業能力

`CAP.DOMAIN.OUTCOME_MANAGEMENT` 是可選專業領域，不屬於六個最低基線的強制部分。正式模組名稱為 **Outcome Management**，Module Ref 為 `MOD.OUTCOME`，內部 owner key 保留 `Outcome`；SAPS 僅保留為歷史來源用語，不作正式名稱且不展開縮寫。其責任包含 Aspect、Target、Criteria、Weight、Coverage、Target Assessment 及衍生進度。

Project 的 Task Acceptance 永遠由 Project 保有正式權威，不依賴 Outcome Management。Outcome Management 未採用時，不建立空白 Target／Coverage 結構；已成立的成果承諾則必須由合法責任者承接，不能因 Off 消失。Outcome Management Target 達成不自動代表 Task 完成，Task 完成也不自動代表 Outcome Management Coverage 達成。

## 4. 能力供應與替代

1. 每個適用的原子責任只有一個 primary owner；可有多個 contributor。Domain 可以橫跨多個 owner，不能用一個粗粒度 owner 取代不同責任。
2. 預設提供者不等於固定必配 Module。只有 provider Definition 明確 exports 對應原子能力、Mode／scope／條件相容且已由 Project CONFIG 綁定，才算有效供應。
3. Module 名稱相似、擁有 Task Flow、能產生類似文件或曾在別案使用，均不足以證明可替代。替代必須逐項承接責任、輸入、輸出、判準、限制及在途義務。
4. 一個 Module 可以提供多個 Domain 的能力；同一 Domain 內的不同原子責任可以由不同 Module 提供。不得為了湊固定模組數量拆分或合併 Module。
5. Domain 的適用條件不成立時，可記為不適用並保留理由；不適用不等於 Off。適用但缺少合法 provider、binding、權限或必要資源時，狀態為未滿足／未知，不能默認完成或改判 Off。
6. 缺口只阻塞真正依賴該能力的工作；其他已合法且獨立的工作可繼續。不得因某一選配 Module Off 而取消其他 owner 已成立的責任。

### 4.1 唯一能力映射與模式邊界
Domain Ref 只識別共同責任；各 provider 的 `spec/<OWNER>/DEFINITION.md` 中 `domain_capability_exports` 是該 Definition 對應能力的唯一宣告。逐項以完整 Ref 比對，`local_capabilities` 為共同承擔該責任的既有本地識別（合取），`modes` 明示允許供應的 local Mode。原 Mode Catalog 的 exports 保持規則／方法／元件出口，不另存 Domain 映射，不以名稱或預設 provider 推定能力。替代 provider（包含 Custom）應在其 Definition 宣告同一 Domain Ref 且承接完整責任、判準及限制；同一 Definition 不得重複宣告同一 Ref。Off、未知或不符 Mode 不構成供應。實際 binding、scope、condition、相依、授權仍依既有規格，非此映射自動授予。

- Governance 擁有正式 Goal／Project 方向與生命週期決策；Development 僅供應發展建議及合法工作選擇；Review 只裁決正式 Task 驗收。Evidence Integrity 保全證據，不再定義第二驗收權威。
- Coordination 按實際責任分 Interaction（所有三種模式）、Cooperation（Cooperative／Delegated）、Handoff（僅 Delegated）；需求不成立不強迫升級。
- Assurance 區分已知恢復與進階診斷；Recovery 不得供應後者。原進階知識與觀測保持各 Mode 的本地義務。
- Outcome Management 依原四項本地能力分 Definition、Target Coverage、Assessment、Progress；不是四個新模組或強制分開配置。`Standard` 為已核定的 provider-local Mode；本版不採直接證據替代正式 Coverage 註冊；一般證據引用保留。
- 原子指獨立可綁定責任，不指單一方法或一對一本地識別；同一本地能力可支援不同責任，不重複正式事實或決策權威。

## 5. Capability Profile 與唯一 CONFIG

Project CONFIG 是唯一採用及能力綁定權威。Capability Profile 只是一個從指定 Project CONFIG、Module Definition、local Mode、exports、requires 及本文件 Domain 定義推導的唯讀視圖：

- 不另建 Profile 檔、ID、revision、手動狀態或第二真值。
- 不由 Profile 反向修改 CONFIG，也不授予權限或執行授權。
- 可按需呈現每個 Domain 的適用性、原子能力、primary provider、contributors、Mode／scope 及缺口；呈現內容必須能回溯至 CONFIG 與原 Definition。
- 若為呈現而暫存衍生結果，暫存不具權威；CONFIG 或 Definition 變更後必須重新推導，不得用舊 Profile 作現行依據。

### 5.1 CONFIG binding 的最低語意

共同結構以 `definitions/CAPABILITY-MODEL.json` 的 `$defs.active_module_binding`、`off_module_binding`、`capability_assignment` 為準；原位可解析表示亦須具相同語意，並非要求一份新的 JSON CONFIG。所有通用、專業、Custom Instance 一律適用。

- Active 必填 `module_ref`、`definition_ref`、單一 `mode`、有效 `scope`、`capability_bindings` 陣列；按需 `params`、`resource_refs`、`authorization_ref`。空陣列只表示該 binding 不供應本 Project 的適用 Domain 原子責任；本地方法出口不自動構成 Domain 供應。缺欄不是空陣列。
- Ref 以精確 scope/id/revision 三元組比對（可與原 Catalog 的 `scope|id|revision` 等價轉寫），不得只比名稱、ID、alias 或自動取最新版。Ref 的 namespace 與 binding 的有效作用域不同。
- 每項 assignment 必有 `capability_ref` 與 `role`（primary／contributor），可選 `condition_ref`。須以 D01 唯一 Definition 出口與 Mode eligibility 驗證；不可由預設 provider 推定。重複 assignment 無效。
- Off 只允許 `module_ref`、`mode=Off`、按需 scope；未指定 scope 表該 Module 在本 Project 未採用。不得同時存在同一穩定 Module 身分的 active／Off、多個 binding 或不同 revision 的 binding，不得讀取 Off 業務 Definition。缺失、矛盾或不可讀不是 Off。

### 5.2 作用域與條件（D02）

有效 scope 是由既有 Project 權威可精確定位的非空識別；解析後逐字、區分大小寫比對。不採前綴、萬用字元、路徑階層或隱式繼承。同一 Project CONFIG 內每個穩定 Module 身分（Ref scope + id）只有一個 binding、唯一 Mode 與 active scope；revision 是固定引用，不構成另一個 Instance。真正不同 Instance 以不同穩定 Module 身分辨識。直接相依要求 consumer 與 provider scope 精確相等；跨 scope 取用另遵守既有明確合法關係，不冒充直接 binding 相等。未知 scope 不可匹配或用來證明互斥。

`condition_ref` 僅引用 provider Definition 中具名條件，或該 Definition 明確固定引用之已採用、獲授權 Definition 內的具名條件。精確 Ref、定義來源與 revision 必須可定位；不另立 registry、條件檔或 CONFIG 真值。省略為無條件。具名條件包含精確 Ref 與 tests；條件正文只允許有限合取：每個測試指定 `module_ref`（精確 Ref）、`scope`（有效作用域）、`field`（已宣告的 scalar mode／有限 provider-local field，後者在 CONFIG params 中）及 `allowed_values`（非空、不重複、型別精確的允許值集合）；相同 selector 不可重複。所有欄位 AND、允許值 OR。不得使用自由文字、外部事件、遞迴能力判定、腳本或隱式否定；這些情境仍依原 owner 的適用性與工作規格處理，不作 binding 互斥證據。

在同一 CONFIG 快照，以已驗證的 scalar 值判定條件；有效已知值不匹配為 false，缺值、Off、未知／非法來源為未滿足且不得用來證明互斥。不同條件 ID 本身不代表互斥。同一能力及精確 scope 的兩個 primary，只有共享至少一個 canonical selector 且其允許值集合不相交時，才證明互斥；否則視為可能重疊並拒絕配置，即使其中一個目前為 false。無條件與所有有效條件重疊；不合法條件直接拒絕。不同已確認 scope 不重疊，但不互相供應。此為保守、可判定的最小規則，不要求通用條件求解器。

每一適用責任在目前有效情境必須恰有一個合法 primary；contributors 不補足缺失 primary 或取得決策權。條件只限制供應，不取消 Domain 適用性、原義務或授權。無法證明供應時只阻塞真實相依工作。

### 5.3 `requires_binding` 解析

直接對唯一 CONFIG 求值；不建立 Profile 真值。先定位唯一 provider、Off、scope、精確 Definition、合法 Mode／params，再驗出口與指派、條件、primary 衝突及必要相依／資源／授權；循環相依不合法。條件只讀取已驗證的 scalar CONFIG 欄位，不遞迴求能力。

- 所有 provider 條目及欄位 AND；mode、scope、已宣告的有限 provider-local field 可用精確 scalar 或非空允許值陣列（OR），不做字串／數值／布林轉型。provider-local field 取自該 binding 的 params（如 periodic），不另維護根欄位真值。未知欄位無效。
- `capability_refs` 為例外：明確列出的 Domain Refs **全部**必須由該 binding 合法供應（ALL-of），不是任選其一。逐項查 D01 出口、Mode、primary assignment、condition 及必要前置；僅有 contributor 不滿足此 Domain 能力相依。
- provider 有效 scope 必須與 consumer 相等；若明示 scope 條件亦須匹配。短 Module ID 僅在宣告 Definition scope 內可唯一解析成精確 Module Ref 時合法；Custom／跨 scope 引用使用精確 Ref，但引用不等於授權或 scope 匹配。
- 缺失、Off、未知、衝突、scope 不符、條件不成立均不滿足；空物件 `{}` 表示無額外 binding 相依，不取消其他必要相依。

## 6. 不變原則

Capability Domain 不新增 Project 管理元素、Task Type、Check、獨立排程、中央 provider registry、Runtime 或強制審查流程。它只讓最低能力需求、提供者及其責任能被明確辨識與組合。正式 Task、Outcome Management、專業品質、實際效果、交接及授權仍由各自唯一 owner 維護。
