# Custom Module｜專案專屬模組契約

Definition Ref：`V4.CORE.CUSTOM_MODULE_CONTRACT`。

> TWINMOD v4.0｜正式發布規格（4.0.0；具名 Ref revision `4.0.0-rc2.1`）。

## 1. 定位與階級

Custom 是「專案專屬 Module」的類別，不是一個全域業務模組。每個 Custom 實例本身就是一個獨立 Module Definition，與通用模組及專業模組同級，遵循完全相同的 Module Contract、唯一 owner、Mode、相依、exports、Off 與生命週期規則。

- 不建立全域 `MOD.CUSTOM`，不建立共用 `Custom.Standard`，也不因 Custom 標籤降低其規格要求。
- 每個 Custom Module 有自己的穩定 Module Ref、Definition revision、唯一目的、排除責任、作用範圍及維護權責。
- 專案特有且持續維護的規則、角色、方法、資源或領域能力，若具有可辨識的獨立責任，歸屬於適當 Custom Module；一般單次指令、普通資料、既有模組合法參數及短暫操作不自動成立新模組。
- 不把多個無關需求塞進單一「雜項」Custom。可共同維護且具有一致目的的局部能力可組合；需要不同 owner 或生命週期時應拆分。
- Custom 不得覆寫 Core、Project、Operation 及其他已採模組的共同不變量，也不得藉專屬規則繞過 Off、權限、證據、Task 結案或版本治理。

## 2. Definition 必要契約

每個 Custom Definition 必須可定位並包含下列語意；可以同一份原件或多份原位文件表達，不強制建立三份實體文件。

| 必要項 | 規格要求 |
|---|---|
| Module Ref | 穩定、具 scope 的 Module ID；不得只以名稱或檔名識別 |
| Definition revision | 明確版本；每個正式引用固定 scope、ID、revision |
| Scope | 預設 Project-local；跨 Project 共用須明確列出作用範圍及合法授權 |
| Purpose | 一個可辨識主要目的及必要排除責任 |
| Owner / Maintainer | 唯一規範 owner；維護、使用、提議與正式決策權分開 |
| Capability / Exports | 明示對外可消費能力、Method、Activity、ArtifactType、Quality、Rule 或其他精確 Ref；若僅供模組內部使用可為空，但須明示內部消費者與作用位置 |
| Inputs / Conditions | 必要輸入、前置、適用條件、scope 與相依 |
| Outputs / Acceptance | 可定位輸出、品質／完成判準、證據及未知限制 |
| Mode | 自己的有限非 Off Mode 值域；每個 Instance 選擇一個有效 local Mode |
| Params | 只有存在合法變異時才宣告；每個參數有型別、允許值及適用條件 |
| Lifecycle | 建立、修訂、合併、拆分、停用、替代與退役的合法責任及未完義務承接 |

## 3. module-contract 結構

Custom Module 使用與原生模組相同的結構，不另創一套 Custom 專用運行語法。下列欄位按實際能力需要使用；未使用的可選欄位省略，不得為填表而創造空義務。

| 欄位 | 必要性與語意 |
|---|---|
| `module` | 必要；等於 Custom Module 的穩定 Module Ref |
| `owner` / `definition` / `revision` | 必要；精確指向唯一 Definition 及 revision |
| `requires` | 必要，可為空集合；列出必要模組／能力相依，禁止隱性相依 |
| `fields.mode` | 必要；有限、明確、非 Off 的 local Mode 集合 |
| `params` | 條件式；只有實際需要配置變異才宣告 |
| `requires_resources` | 條件式；精確引用必要 Resources，不以自然語言名稱替代 |
| `exports` | 必要欄位；列出實際對外可消費的具名能力／元件，引用需可解析；若僅供模組內部使用可為空，但須明示內部消費者與作用位置 |
| `base` / `branches` | 有事件導向操作時使用；明確 event、operation 及條件，不建立隱性流程 |
| `bindings` / `composition` | 有跨模組或元件組合時使用；精確引用 provider 與 owner |
| `flows` / `flow_roots` / `obligations` | 有規格化流程或持續義務時使用；仍由原責任 owner 維護 |
| `effect_types` | 有需要辨識的實際效果型別時使用；不得將意圖當效果 |
| `forbidden` | 有需明確排除的配置或組合時使用 |
| `Resources` | 按需；可定位知識、方法、工具、驗證資源及適用限制 |
| `Instance` | 由 Project 唯一 CONFIG 按共同 active/off binding 契約指定；active 必填 capability_bindings（只在不供應 Domain 責任時可空），按需 params、resource_refs、authorization_ref |

`requires_binding` 若使用，依 [CAPABILITIES](../CORE/CAPABILITIES.md) §5 共同契約直接對 Project 唯一 CONFIG 求值；所有 scope、condition_ref、primary 互斥與出口判定均相同，scalar 允許值 OR、capability_refs ALL-of。供應 Domain 能力時按 D01 明示 domain_capability_exports。它不是要求讀取或建立獨立 Capability Profile。Custom 必須遵循既有 Mode／相依契約，不得自創不受 Core 管理的啟用旗標。

## 4. Mode 與 Off

- 每個 Custom Module 自行定義具實質區別的非 Off Mode；單一模式足夠時只定一種。Mode 表示能力及責任範圍，不是頻率、品質階級或任意開關。
- 每個 Project Instance 只能選擇一個該 Custom Module 的 local Mode；全域 Off 由 Core 保留，不列入 `fields.mode` 的業務能力集合。
- Off = 完全不採用。Off 後不得讀取該 Custom 的業務 Definition、Resources、方法、Instance 或從歷史、記憶、別名、其他模組旁路取用其專屬能力。
- 停用前已成立的 Task、交付、證據、授權、在途工作及必要義務必須依法完成、移交、撤銷或明確保留未決；Off 不刪除歷史或取消責任。
- 若仍有工作依賴該能力，缺少合法替代時只阻塞該相依工作，不假裝通用模組已提供相同能力。

## 5. 相依、組合與權威

- Custom 的每個能力由自身 owner 維護；其他模組以精確 Ref 消費，不複製定義或建立競爭真值。
- 相依須明示 provider、Mode／能力、scope、revision、條件及必要參數；循環、Off provider 或不相容組合不得視為有效。
- 專業 Activity、Method、Lifecycle、ArtifactType 與 Quality 由其 owner 定義；Project Task 可引用多個專業方法及判準，但 Activity 不自動建立 Task。
- Custom 不能因為專屬性而取得 Project、Outcome、Operation、Collaboration 或其他 owner 的權限。正式 Task、成果、證據、實際效果及交付判定仍由原 owner 負責。
- 多 Project 共用同一 Custom Module 僅在 Definition 明示 shared scope、所有參與方授權及唯一維護權威後成立；否則各案獨立。

## 6. 變更與退役

- 等價修訂保留 ID；實質變更依 Core/Project 的有效變更權限建立新 revision 或替代關係。
- 合併、拆分或轉為原生專業模組時，逐項處置舊 Ref、owner、相依、使用中 Instance、在途義務與歷史證據；不得把舊正文包成相容層，讓新版仍依賴舊框架規則。
- 退役後保留必要歷史與追溯，但停止提供新版運行能力。任何仍需履行的義務必須由新版 owner 承接或明示未決。
- 多案相似需求可成為通用模組研究候選，但不因數量、名稱或一次重用自動升格；須比較責任、差異、適用範圍與原 owner，經合法裁決才可移轉。

## 7. 實例與本版邊界

`Example.Custom@1` 及 TWINMOD 自身 Example.Custom 可作為專案專屬模組實例參照；這些歷史實例不因被引用而自動採用 v4，實際升級時仍須依本契約重新表達其 Module Ref、Mode、相依與 exports。Outcome Management 名稱及 Standard Mode 已人工核定 05；本版不納入通用 Software Engineering Module；既有個案工程方法可依法使用 Custom。本版不採 Outcome 直接證據替代正式 Coverage；Capability Profile 與共通 Attempt／Effect 語意依本 release Core 契約，本文件不另建立運行權威。
