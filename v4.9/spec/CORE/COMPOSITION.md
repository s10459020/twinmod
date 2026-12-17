# Core｜共同組合與識別

## 共同框架契約
所有通用及專業模組同級。每個 Definition 明示唯一目的、排除責任、具名能力、輸入、條件、輸出、判準、相依、Mode 及參數；Resources 按需提供；Instance 由 Project 唯一 CONFIG 定位。Foundation 為必備技術層，非 Project 模組開關。Core 不接管業務判定。
Bootstrap 為 Core 模組的 System Mode + Foundation。純歷史查閱依實際讀取 Project 權威；活動 Project 以 Project/Task/Task Flow 為共同工作核心。最低能力採六個責任領域（Governance、Development、Work、Project Review、Coordination、Assurance），其適用條件、原子責任及預設提供者見 [CAPABILITIES](CAPABILITIES.md)；此為能力覆蓋基線，不是固定模組啟用清單。Project 是 Task／Flow／Dependency／Check／Task Acceptance 的主責；Operation 是一般實際執行／效果／讀回提供者；Planning、Collaboration、Reliability 及其他專業模組只在其能力適用且由 CONFIG 合法綁定時供應相應領域。替代提供者必須明確 exports 相同原子責任並承接判準、條件與在途義務；模組同級不代表自動互換。Outcome 成果管理是可選同級專業能力，不是 Task Acceptance 的必備前置。Reporting 的唯一直接父模組是 Presentation（其祖先 Project／Core 仍有效），Reporting 所需 Presentation 合法 Mode 不變；Scheduling 的唯一直接父模組是 Planning（其祖先 Project／Core 仍有效），排程週期閉合由 Scheduling 直接供應，不依賴 Reconciliation。必要業務行為不得藉拓樸修改而省略。
Project CONFIG 是唯一 Module／Capability binding 權威。Capability Profile 是由 CONFIG、各 provider Definition、local Mode、exports 與 Capability Domain 推導的唯讀視圖，不另建檔案、Profile instance ID、revision 或第二真值；`V4.CORE.CAPABILITY_PROFILE_VIEW` 僅是此推導語意的 Definition Ref，不是 Profile 實例。每個已採用 provider 使用一個明確 local Mode；Off 零採用，禁止取用專屬正文、方法、資源、實例或以替代稱呼旁路。未知不等 Off。
模組關係 REQUIRED、CONDITIONAL、REFERENCE 不等於 Task DAG；採用、能力、授權、事件、執行與驗收分離。模式固定義務、參數、觸發、例外、完成條件以本包 owner Definition 與具名 Mode 資料為準；相同義務合併操作但保留各自判準，不建立背景執行保證。原正式目的、責任、相依及 Mode 的有效語意均須在新版原位維護。
## 跨模組共同關係
Ref = scope + id + revision；原件另帶版本/digest/selector。Authority、Capability、Work、Professional、Evidence、Knowledge、Execution、Handoff、Lifecycle 九類關係各按其 owner 定義語意。Authority 只標示合法決策/維護；Capability 依採用綁定；Work 依 Task Flow；Professional 依具名活動/方法/品質；Evidence 依主張與證據；Knowledge 依原件引用/消費/影響；Execution 依意圖、Attempt、Effect、讀回；Handoff 依交付事實；Lifecycle 依合法替代/遷移/退役。共同 envelope 不強制所有關係共享同樣欄位或中央圖資料庫。

## 核心元件
| Ref | 必要語意（不強制重複儲存） | 唯一主責 |
|---|---|---|
| V4.CORE.REF | scope、kind/id、definition revision；需消費原件才附來源版本/digest/selector | Core 共通識別與解析；各 owner 擁有定義 |
| V4.CORE.BINDING | Project 唯一 CONFIG 中的 Module Instance、Definition revision、local Mode、scope、params 與必要授權引用 | Core 定義採用/組合規則，Project 依法決定配置 |
| V4.CORE.CAPABILITY_DOMAIN | 最低責任領域、適用條件及所含原子能力；不是 Module 或必配清單 | Core 定義共同領域語意；實際能力 owner 由各 Module 維護 |
| V4.CORE.CAPABILITY_BINDING | CONFIG 對原子 Capability Ref 指派 primary／contributor provider；每項適用責任唯一 primary | Project 配置；Core 定義 binding 規則 |
| V4.CORE.CAPABILITY_PROFILE_VIEW | 由 CONFIG 與 provider Definition 推導的唯讀能力覆蓋視圖，不具獨立權威 | Core 定義推導語意；不另存真值 |

## 核心規則
| Rule Ref（revision 同上） | 適用條件 → 必要結果 / 禁止事項 | owner |
|---|---|---|
| V4.CORE.R07.CAPABILITY | 取用 Method/Type/品質條件前確認有效 binding、scope、Mode、相依；未採/Off 不解析其專屬規格或執行其方法，不能以換名稱旁路；缺合法提供者只阻塞實際需要該能力的工作。已成立義務保留待解或依法變更。 | Core；Operation 依其執行 |

## 同級組合
| Rule Ref | 必要組合語意 |
|---|---|
| V4.CORE.C01.PEER | 通用與專業 Module 使用同一 Definition/Resources/Instance、具名 Ref、採用及 Mode 契約；不因專業或通用標籤取得階級優先、權限或必配身分。每個責任保有唯一 owner；Core 提供組合規格而非業務裁決。 |
| V4.CORE.C02.BIND | 每個確有需求的能力以 CONFIG 解析提供者 Definition revision、Mode、scope、條件、必要依賴/參數與 owner；只綁必要能力，不為每個方法立 module。缺合法供應、循環依賴、衝突、未知只影響實際需求。Off 完全不取用，不可用同名/替代稱呼旁路；既有承諾保留，真正替代須確認完整責任並依法改配。 |
| V4.CORE.C03.OWNERSHIP | 以 `(scope, subject/ref, predicate/責任, applicable revision)` 區別主張及其權威：同一正式事實/判準/決策僅一 primary owner，其他貢獻者不維護競爭真值；不同主張即使共享 artifact 或名稱亦可由不同 owner 分別判定。對相同責任的互斥 provider 不能默認兩個都生效。 |
| V4.CORE.C06.CONFLICT | 同一事項出現不相容規格、競爭 owner、互斥輸出或資源/時序條件：先辨識是不同主張、可共用的相同責任、實際矛盾、缺前置或授權未知。不同主張分別評估；真正相同且等價則引用原 owner；可合法局部組合則保留共同成果；真正互斥僅停止受影響工作並交原決策權責依法修訂 binding、範圍、判準或安排，不按模組類別、最新訊息、進度或 AI 偏好任意選邊。共同最低安全/治理責任不得被專業規格豁免。 |
| V4.CORE.C08.CHANGE | 模組採用、變更、停用、替代及升級，須定位受影響責任/Ref/在途承諾與原權威，按實際合法決策承接或保留未決；同級不等同互換。新版統一運行，不以舊框架 provider 補缺；轉換期間歷史及資料可讀但不是新版運行規則。R7 細化單一版本切換及失敗處理。 |


## 跨模組關係契約入口
九類關係的端點、方向、基數、前置、生命週期及責任交叉表由 `V4.CORE.RELATION_CROSSWALK` 定義，見 [RELATIONS](RELATIONS.md) 與 `definitions/RELATION-CATALOG.json`。Core 只維護共通關係語意與定位；實際關係資料、判定與原位權威仍由各 owner 維護，不建立中央關係資料庫或第二份業務圖。

## Custom 模組契約入口
Custom 是專案專屬 Module 類別，不是全域 `MOD.CUSTOM`，也沒有共用 `Custom.Standard`。每個 Custom 實例均須符合 `V4.CORE.CUSTOM_MODULE_CONTRACT` 及 `definitions/CUSTOM-MODULE-CONTRACT.json`；其 Definition、Resources、Instance 與通用／專業模組同級。

## Capability binding 與 Profile 衍生視圖
- `V4.CORE.BINDING` 表示 Project CONFIG 中的 Module adoption binding；`V4.CORE.CAPABILITY_BINDING` 表示該 Module Instance 對具名原子能力的 provider 指派。兩者都以同一 Project CONFIG 為唯一權威，不另建 Profile 真值。
- 每個 active binding 至少定位 Module Ref、Definition Ref/revision、單一 local Mode、scope 及明確 `capability_bindings`（可為空僅限該 Module 不供應本 Project 的任何 Domain 原子能力）；按需包含 params、必要資源／授權引用。Capability assignment 指明 Capability Ref 與 `primary`／`contributor`；同一精確 scope 的同一原子責任在可能重疊的條件下最多一個 primary；每個現行適用責任恰有一個合法 primary。
- Off binding 表示零採用，不提供任何 capability，不能攜帶現行業務 params 或授權；缺欄、未列、讀取失敗或未知不等於 Off。
- Capability Profile 由唯一 CONFIG、provider Definition／Mode／exports 及 `CAPABILITIES.md` 推導；只作唯讀檢視，無獨立 ID、revision、序列化權威或授權效果。
- 直接依 [CAPABILITIES](CAPABILITIES.md) §5 的共同 binding、scope、condition_ref 與 requires_binding 契約求值。所有 provider／欄位 AND，scalar 允許值 OR；`capability_refs` 全部必須合法供應（ALL-of）。空物件無額外 binding 相依；Off／未知／scope 不符均不滿足。

### INV.CORE.NO_CROSS_SCOPE_REUSE（局部不變量）
任何 Ref、證據、能力、授權或執行事實只能在其精確 scope 內消費。跨 scope 使用必須有明確、有效且涵蓋該用途的合法關係（例如 Project 正式依賴或 Collaboration 交付）；名稱相似、ID 相同、曾經可讀或曾經共享均不足以授權重用。

### INV.CORE.NO_SILENT_VERSION_SWITCH（局部不變量）
所有正式引用均固定 `scope + id + revision`。來源 revision 改變時，必須經明確的版本轉換或合法重新綁定；不得自動解析到最新版本、以歷史 Ref 代替新版 Ref，或在同一工作中靜默切換版本。

## v4.5｜必要組合的責任邊界（基礎收斂）
- Module 的**正式採用相依**（requires／必要提供者／必要 Mode）與 Task FLOW、專業方法、Knowledge、Evidence、Handoff、Capability binding 是不同關係；需先按 `RELATIONS.md` 指明性質、實際前置及 owner，才可判定採用是否合法。不可因同名、同份 Artifact 或跨案可讀，形成未宣告的新必要模組或第二權威。
- 相同責任僅由當次 CONFIG 指派的唯一 primary provider 承擔；contributor 不能自行取代 primary。能力可由合法 Custom/專業模組提供，但不能免除 Project 驗收、Operation 授權或 Off 的零採用義務。
- v4.6 候選將 Scheduling→Planning、Reporting→Presentation 各設唯一父依賴；必須逐一查核其跨枝引用是否形成實際硬依賴，且不能在 Off 下調用未採模組。此處只定義候選拓樸，尚未表示所有模組實際可用性、歷史採用與正式發布已驗收。


## v4.6-R6 候選｜能力樹安全限制
一個非根模組必須恰有一個正式父模組，所需的必要能力 provider 僅可來自本模組或其有效祖先；一般資料引用不可作跨枝隱藏硬依賴。過去由同級 Reconciliation 供應的 Planning 選配審視前置，以及 Operation 向 Reliability 請求的基本重試前置，分別由合法已確認工作事實與 Operation 本身的安全效果核對取代。這是待自然工作驗收的候選變更；不縮減原有必要義務、未完承諾、歷史引用、授權或 Off 隔離。
