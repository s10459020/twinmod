# Outcome Management｜成果管理（同級專業管理模組）

正式模組名稱：Outcome Management。Module Ref：`TWINMOD.v4|MOD.OUTCOME|4.0.0-rc2.1`；內部 owner key：`Outcome`。`Standard` 已核定為完整原加權成果管理的 provider-local Mode。它不是全域預設或必配能力；只有 Project CONFIG 明確採用才生效。採用 Standard 時，`weight_granularity` 必須配置；有效 OPEN Target 權重總和為 100%。未採用不要求 RESEARCH 或成果比率。既有義務不可因停用消失。

以下 revision 同本文件；欄位為足夠語意，允許沿既有文件與具名 Ref 表達，不新增強制資料庫、獨立文件或管理層級。

| Ref | 必要語意與主責 |
|---|---|
| V4.OUTCOME.ASPECT | Project scope、穩定 Local ID、內容範圍/分類原則、有效定義及歷史；按功能/知識/系統等內容完整性分類，非工作順序、工時、優先或固定階段。內容重點為可選索引。 |
| V4.OUTCOME.TARGET | scope/Local ID、所屬 Aspect、獨立可評估的預期成果/條件、完整 Criteria、有效性與歷史、Weight（採原加權方法時）；不等於 Task 交付、里程碑或配額。 |
| V4.OUTCOME.CRITERIA | Target 完整充分性判準；可引用已採專業模組的具名品質標準及適用條件。作 Target 屬性或可定位子項，不增固定管理層級；同一專業標準不複製維護。 |
| V4.OUTCOME.COVERAGE | Target → Check 的正式覆蓋關係、精確端點及支援判準；多對多，單一 Target 定義端為正向權威、Check 端為衍生索引；不是 Task Dependency，不獨立建 Coverage 管理元素。一般 Evidence 引用與正式註冊分開。 |
| V4.OUTCOME.WEIGHT | 有效 Target 依面向構成/覆蓋範圍配置之正權重，粒度由本模組配置，採用前核對可組成 100%；不是重要度/工時/難度/優先順序。只對原有加權成果主張計算。 |
| V4.OUTCOME.ASSESSMENT | Target 於現行定義 revision 下的完整標準判定、具名證據、適用性、限制及未決；Outcome 定義並評估自身主張，Project RECORD 為正式判定唯一日常載體；來源 Project/專業 owner 不失其原有事實權威。 |
| V4.OUTCOME.PROGRESS | 由有效 Target、Weight、Assessment 及核可工作推導的即時唯讀視圖；成果達成、規劃預期與工作執行狀態分離；不是新增狀態權威。 |

採用配置重用 `V4.CORE.BINDING`：成果管理 owner/revision、合法 Mode/variant、scope、權重粒度（如使用加權）、委託責任及必要參數/資源均由單一 CONFIG 可定位；不得因有歷史 RESEARCH 或報告即視為已採用。Project 依 Core；Outcome 依 Project 的 `V4.PROJECT.PROJECT`、`V4.PROJECT.GOAL`、`V4.PROJECT.CHECK`、`V4.PROJECT.CLAIM_EVIDENCE` 等已供應語意；需要規劃、實際操作、協作、報告時按各自適用能力取用，不把所有協作者列為無條件相依。Project/Core 不反向要求 Outcome 才能成立；Mode 與必要能力綁定依本包 Core COMPOSITION、MODE-CATALOG。

RESEARCH 原位承載 Aspect/Target/Criteria、Weight 及正式正向註冊；如個案已有其他唯一等價載體，可依配置指向，不雙寫。TASKS 仍唯一 Task/Check 定義及 Dependency 權威；若有正式註冊，Check 端保存/呈現由 Target 正向清單導出的必要反向索引，不授予 Outcome 修改 Task/Check 的權限。RECORD 保存 Target 判定、來源及歷史；原專業資料留其原權威。Goal 由 Project 擁有，可普通引用，不強制父子映射、權重或 Goal 完成率。同一 Project 所有既有 Local ID 保持唯一及可定位，跨案帶完整 scope，移交 owner 不等於改 ID。採用/關閉、權威與資料移交見 R4 R07/R11/R12 及下列規則。

## 成果規則
| Rule Ref | 觸發條件 → 必要結果與禁止事項 |
|---|---|
| V4.OUTCOME.R01.DEFINITION | 有合法採用及成果管理需求時，依 Project Goal、責任與內容範圍建立可獨立檢核的 Aspect/Target；維持覆蓋完整、分類無必要重疊、完整 Criteria、權威及有效 revision；不因 Task 數、工作先後、報告或工時增刪。未知範圍明示，不造假完備。 |
| V4.OUTCOME.R02.WEIGHT | 加權成果配置按原正數粒度及其整數倍，全案 OPEN Target 權重總和必須 100%；Aspect 權重為其 OPEN Target 和；不能硬塞零權重、重複分配、靜默正規化或調權美化進度。沒有 OPEN Target 或無可靠基準時無可計算值，不宣稱 0%/100%；若採其他評估方法，須明確核定方法而非擅自修改原加權義務。 |
| V4.OUTCOME.R03.REGISTER | 需要正式 Check 覆蓋時，以 Target 所在 Project 的正向清單唯一權威，Check 端由此導出反向索引；查核端點、適用標準、唯一性、雙向一致、必要覆蓋、跨案權限/責任及存取。可多對多，不是硬依賴。部分覆蓋可合法存在但不得認列達成；不以多次註冊增加權重。變更只同步受影響端點。 |
| V4.OUTCOME.R04.EVIDENCE | 消費 `V4.PROJECT.CLAIM_EVIDENCE` 的原件、主張、revision、適用範圍、證據限制及有效性。已有合法註冊者依原標準逐項評估，不以已完成、已跳過、工具成功或另一模組結論自動推定 Target 成立；已跳過僅有據不適用。原有必要 Check 必須全數評估且仍充分覆蓋完整 Criteria，空/部分註冊不能認列原 Target。 |
| V4.OUTCOME.R05.ASSESS | 只在完整 Criteria 全數有有效充分證據時認列達成；部分/未知/失效不取得部分權重；有據負結論可以符合知識類原 Criteria。評估應定位版本、判斷理由、證據、限制及必要後續缺口，在 Target 所屬 Project RECORD 保存正式結果。歷史與現行可消費性分開。 |
| V4.OUTCOME.R06.REVIEW_IMPACT | 當 Task/Check 有新評估、變更、撤銷或成果失效，依具名正反註冊與實際主張定位受影響 Target；只有本模組已採且存在適用責任才取用其規格。必要時依原權限通知真正消費方並確認原件；不得把全案成果重評變成每個 Task 通用結案前置。保留跨案責任未決；Task 本身依 R4 R09 結案。 |
| V4.OUTCOME.R07.PROGRESS | 由有效定義及正式判定推導當前成果、Aspect 完整性、規劃預期；不得以部分 Criteria、Check 數量、Task 完成數或時間進度替代。沒有有效資料或分母時明示不可計算；只按需形成視圖。 |
| V4.OUTCOME.R08.CHANGE | 維持現行目標/範圍及原承諾；等價改寫保 ID，實質變更需有權核可、定義版本/替代關係、受影響證據/Check 註冊/工作與歷史調整；不自動繼承達成。原整體重構例外只能在使用者明確授權後運用，實際事實及外部呈現不得抹除；本 release不授權變更既有 Criteria、權重或 ID。 |
| V4.OUTCOME.R09.DELEGATION | 他案僅按真實授權之事項維護成果定義或評估；Target 所屬 Project 仍保有唯一權威，Check 所屬 Project 保有工作評估/事實與必要合法提供義務；提議、維護、決定與存取分離。缺證保留未決，不冒寫他案，不因委託形成上層 Project、共用進度或跨案硬依賴。 |
| V4.OUTCOME.R10.LIFECYCLE | 採用/暫停/退役按 `V4.CORE.R07.CAPABILITY` 及 R4 R10/R11：未採/Off 不取用其專屬規格或運行方法；既有承諾不可藉停用消失，須依法改配、接續或具名保留未決。正常結案、停止與退役保留歷史/引用/證據；不能因不採模組就把未完成成果列為已達成。 |

**直接證據邊界**：本版維持正式 Target→Check Coverage 註冊及完整 Criteria 的認列條件；必要 Check 全數有效評估且覆蓋完整標準才可認列。一般具名來源、專業 Artifact、既有研究及判定仍可合法引用並支援原 Check，不能取代正式註冊；空或不足覆蓋不得認列，不為重用既有證據虛構 Task／Check。R5 的替代路徑留作歷史研究，不具本版規範效力。

### 3.1 成果數值的明確語意

設 A 為現行有效 OPEN Target 集合，w(t) 為已核可權重，ach(t) 為依 R05 有據達成之布林判斷（未知不可設 true），W=Σw(t)。有效非空集合 W=100%。全案成果達成比率 Σ{w(t):ach(t)=true}/W，Aspect 以所屬非空 OPEN 集合及其權重和為分母。只有資料充分才輸出；未知證據可明示未認列，不把未知定義、缺漏權重、來源不全當成可靠分母；不得把已知部分外推為全案。

按需把 A 互斥分為 ACHIEVED、PLANNED（未達成，但依現行核可工作及證據、成功完成後足以滿足完整標準）、UNPLANNED（其餘，含不足/未知充分性）。當前成果比率為 ACHIEVED 權重占比；規劃預期為 ACHIEVED+PLANNED 占比。不要求補齊遠期工作、不可把候選算為核可；不排程不等於未規劃。這是衍生分類，不是新的 Target lifecycle 狀態、正式 Reporting 基準或實際履約證據。相同 Target/主張僅計一次；同一證據可支持不同獨立主張，不表示重複計量。跨案百分比不相加。規格文件的完成與既有業務/實績標準的驗收分開。

## 原完整註冊與重構細則（Outcome 主責）
- 經使用者明確核可的成果結構重構，可以整體替換舊 Target 定義、舊達成判定，不要求保留無用途的舊判定或逐項舊新映射；實際執行事實、Task 結案、有效證據及已發生的對外呈現事實不得抹除。重構後依現有證據逐項重新評估。此為明確核可的重構，不是一般日常修訂的預設行為。
- 變更成果結構須核對主題完整性、面向重疊、標準可檢核性、ID 唯一及所屬 Project 的 OPEN 權重合計100%；檢查內容索引及必要引用是否仍可解讀。若新工作範圍確實引發工作缺口，再獨立審查是否需要修訂 Task；不得為美化進度或維持排程而增刪成果面向。
- 唯一正式註冊來源為 RESEARCH 中每個 Target 的「註冊 Check」ID 清單；TASKS 每個 Check 的「註冊 Target」為由此推導的反向 ID 索引。Project 內可用本 Project 唯一 ID，跨 Project 使用兩端完整 Index。跨 Project 正式註冊（含不同正式 release，依 XP06）僅在實際覆蓋需求、端點、標準及契約相容性、雙方責任、核可、必要存取與雙向維護成立時建立。Target 所屬 Project 的 RESEARCH 為註冊權威，Check 所屬 Project 的 TASKS 保存反向索引；Check 評估事實由其所屬 Project RECORD 保存，Target 判定由 Target 所屬 Project RECORD 保存。新增、修訂、撤除須核對兩端與覆蓋；各端依自身 Project 規則維護，正式註冊本身不授予修改他案內容的權限，例外須符合目標 Project 自身授權、範圍及程序；新關係任一端缺少條件時不成立正式註冊；已成立關係失去條件時保留原定義與缺口，依核可修訂同步兩端，不得單邊刪除或假定已評估，既有有效證據仍可按 XP03、XP04 引用，不能直接認列 Target 或抹除歷史。沒有其他 Coverage、Group、替代路徑、條件欄位；沒有反向註冊時可省略反向索引。不得建立第二套人工維護的正式映射或狀態表。
- 同一 Check 可註冊到多個 Target；一個 Target 可註冊多個 Check。只註冊確實支援相應完整標準的必要驗收項目（現階段可僅覆蓋部分標準），避免不必要的後續工作或重複渲染阻塞已有成果。註冊關係不是 Task-to-Task 依賴，不參與依賴圖或執行關卡。
- 註冊評估及 Target 達成依 本文件 R04–R07；註冊不等於充分證據，暫時覆蓋缺口合法。
- 每次新增、修改、拆合、刪除或改 ID 時，核對已知受影響的各 Project 權威端點、Target 完整覆蓋及雙向 ID 引用，反向索引由正式清單同步推導。結構驗收：所有已建立的註冊語義適切、端點存在、ID 唯一、雙向集合一致、無重複或懸空。覆蓋完整性另行逐項審查；暫時缺口可合法存在，不設獨立覆蓋狀態或量化管理指標；按需衍生成果進度依 本文件 R04–R07 的動態資訊，不改變註冊及覆蓋契約。條件式未排程不等同未覆蓋；待確定工程範圍的工作應明示具體化條件及未知工作量（若有估算），不假裝已具備執行資源。若仍有規劃缺口，明示缺口、待決條件與後續修訂，不稱為完整可執行安排。
