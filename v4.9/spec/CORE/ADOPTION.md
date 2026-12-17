# Core｜版本升級與採用

> TWINMOD v4.0｜正式發布規格（4.0.0；具名 Ref revision `4.0.0-rc2.1`）。

版本發布、升級準備、正式個案採用、舊規格退役是不同事實。v4.0 已正式發布；尚未切換的 Project 仍依自身合法採用版本（例如 v3.5.3）正常運行。已核定的 Project 層級邊界是：每一 Project 在任一正常運行時點，只由一套有效正式 TWINMOD framework release 及其 CONFIG／local Mode／責任權威組合管轄；同一 Project 不雙框架運行。所有 Project 最終須收斂至同一正式 release；不指定目標版本、期限、切換次序或個案 cutover。完成 v4 採用的 Project 只按 v4 規格工作，v3.5.3 歷史包只作唯讀歷史、來源解析及依法授權的轉換／保全資料，不作 v4 的 runtime provider。

**升級過渡政策（01～04 已核定；本 release 發布後生效）。** 不同正式 release 的 Project 得在契約相容、雙方授權、責任歸屬及適用關係必要雙向維護條件成立時建立正式依賴、Outcome 註冊、管理、協作與交付；不相容或授權不足時不得建立。禁止跨版本 Runtime Provider 依賴。各案只依自身規則維護本案內容；跨案關係不授予編輯他案權限，例外須遵循目標 Project 自身授權、範圍、程序及其他控制。各 Project 依自身準備程度、授權及合法 cutover 條件分批獨立切換；尚未完成自身 cutover 者可依 v3.5.3 及自身現行 CONFIG 正常工作，直至合法切換（核定 02／03）。不得以其他案的切換狀態強制提前或等待。不以 v4 發布即凍結所有未升級 Project 作預設。任何過渡方案仍須保全原授權、交付、安全與在途責任。普通外部工程、產品版本、外部資料與未採 TWINMOD 的合作方不是舊框架 provider。

每一 Project 在任一正常運行時刻只能有一套有效 framework release、CONFIG、每 provider 的 local Mode 與責任權威；此單一 Project 限制不要求同步切換；最終同一正式 release 是另經核定的長期治理目標。升級期間的候選資料沒有正式運行權威；已寫入部分不代表切換完成。資料可跨世代保留，現行規則不得依賴歷史 Definition 才能生效。對已完成 v4 採用的 Project，完整 v3.5.3 舊版本包只作唯讀歷史與有據修復基準，不是回到舊框架正常運行的備援；尚未完成自身 cutover 的 Project 可依 v3.5.3 與自身現行 CONFIG 正常工作；部分轉換、來源衝突或未知副作用仍按 U12 有界恢復，不得混用兩套規則。

## 具名升級規則
以下 Ref 是本 release 的具名識別，本包統一 revision 4.0.0-rc2.1；不增業務模組、常設台帳、強制新資料檔或自動部署機制。Core 擁有升級規格，Project 擁有本案決定與原權威，其他 owner 負責自身資料及責任的轉換，Operation 承擔實際合法操作、效果與恢復。沿 R4 `V4.CORE.REF/BINDING`、`V4.PROJECT.PROJECT/GOAL/TASK/CHECK/FLOW/DEPENDENCY/CLAIM_EVIDENCE`、`V4.OPERATION.EXECUTION`、R5 `V4.CORE.C01.PEER/C02.BIND/C03.OWNERSHIP/C06.CONFLICT/C08.CHANGE`。

| Rule Ref | 觸發 → 規定結果與禁止事項 |
|---|---|
| V4.CORE.U01.TARGET | 正式發布及合法升級指令 → 定位唯一目標正式 release/manifest、當前 Project scope、source revision、原有效授權；候選不得當正式目標，舊發布包不是新版 normal provider。跨多版直接依必要語意差異轉換，不逐版實際寫入。 |
| V4.CORE.U02.INVENTORY | 轉換前 → 確認實際受影響原權威、Mode/params、具名能力、全部現行與歷史引用、Custom、有效成果及在途義務。範圍依實際差異，不為每案建立中央清冊；缺關鍵原件/不明義務不可假定空或 Off，未知明示。 |
| V4.CORE.U03.MAP | 以完整舊識別與 revision、owner、適用條件定位來源 → 映射至新版具名 Definition/元件/規則/資源/Mode，裁決 KEEP/REWRITE/MOVE/MERGE/RETIRE 或 UNRESOLVED；映射保留語意與限制，不只替換字串；引用依 原歷史來源包內的一次性遷移索引（原件在 `/TWINMOD/TWINMOD-v4.0.zip`，不作當前 Runtime Provider；使用前另核其適用性），不能查無新版 Ref 而回讀舊規則履約。 |
| V4.PROJECT.U04.DATA | 轉換管理元素與原位資料 → 保留 Project/Goal/Task/Check ID、判準、權威、有效性、關係、權重及歷史；Aspect/Target 等移至 Outcome。僅等價重寫可直接承接，實質變更依 R4 R11 合法決定，不因升級重開、取消或重認列工作。 |
| V4.CORE.U05.BIND | 完成採用組合 → CONFIG 唯一版本與 binding，保留每項原能力的必要供應、Mode/params、授權、週期及真正相依；不自動擴權或啟用無需求選配。Outcome 是舊既有成果責任的必要承接者時，啟用它屬等價責任轉移而非新增成果義務；無該責任者可 Off，有未知先釐清。 |
| V4.CORE.U06.CUSTOM | 遇個案規則 → 完全承接者改引用新版並去重；部分或獨有能力依新版共同契約重寫為同級 Custom/專業模組或具名元件；普通資料仍在原 owner。不得把舊正文封裝成新 Custom 當相容層，不因新框架未供應而默默丟棄功能。 |
| V4.PROJECT.U07.OBLIGATION | 對既有核可、交付、報告、清算、協作、風險及其他在途/延期責任逐項保留，定位新版承接責任及真實狀態；待處置/未知不標完成。只需維持必要語意及其追溯，不要求實際完成全部業務才可升級；沒有合法承接路徑的必要責任阻塞受影響切換。 |
| V4.CORE.U08.SCOPE | 跨案、共同責任或共享資產 → 各案原權威不轉移；本案升級授權不等於寫入他案或外部系統。真實受影響雙端依各自權責處理，不造假新版端點，不建立跨版本 Runtime Provider Adapter。跨版本正式關係依 XP06／L17 的相容性及授權契約，不能以升級授權取代目標 Project 自身內容修改授權。切換依各案授權及核定 02／03 辦理。 |
| V4.CORE.U09.REVIEW | 書面審視規格/資料轉換差異 → 確認身份、必要能力、引用與資料語意、在途承接、相依合法、無舊規格運行引用；無實質影響直接收束，純改善不阻塞。Planning 已採且有實質規劃影響才取新版對應規格；已核可計畫不自行改寫。 |
| V4.OPERATION.U10.APPLY | 實際升級獲合法授權且必要轉換準備充分 → 依真實宿主完成必要寫入、效果確認與讀回，原件、已完成步驟及未決分開；非實機驗證，不要求程式或試行。不得假設全域鎖、跨檔交易或平台權限。 |
| V4.CORE.U11.ACTIVATE | 受影響權威、必要能力/義務承接、現行 Ref、CONFIG 及採用結果已充分核對 → 確立本案唯一新版權威；保留實際結果於 RECORD。未完成則不得標已採用；部分寫入或回執未知先依 U12 處理，不按「成功」字樣或新目錄存在推定。 |
| V4.OPERATION.U12.RECOVER | 實際失敗、來源漂移、權限或未知副作用 → 局部停止，確認最新來源及已寫/未寫/未知；依合法原權威修復、接續或必要回復資料一致性，不盲目重播、回滾或覆寫較新內容。未成功的案保留升級待解；未完成切換者依核定 03 維持自身有效舊版權威，受部分轉換、未知副作用或權威衝突影響的工作先恢復一致性，不藉混用舊新規格旁路；保留安全、事實、交付義務。 |
| V4.CORE.U13.RETIRE | 某 Project 的新版責任、資料、引用及在途承接均已成立且該 Project 已合法切換 → 該 Project 的舊框架規則/入口/重複 Custom 停止作現行運行權威，舊發布/原始證據保留唯讀歷史。此退役只對完成本案切換的 Project 生效，不因 v4 發布或其他 Project 採用而全域觸發。退役不是刪檔或取消義務；若新版不足先補新規格，不保留舊 provider。 |

上述規則不構成每次升級的 13 個手工步驟或新核可關卡；同一正常升級可按實際必要差異合併處理。規格發布的審查與實際資料寫入核對不同；前者不要求完成任何個案遷移，後者只有在個案實際升級時才適用。

## 資料轉換
| 舊權威／語意 | 新版目的端及保全規則 |
|---|---|
| README / Project 身分與範圍、Goal | R4 Project/Goal，保留原 ID、治理權威、目的、有效性及已成立決議；不增虛構 Goal。 |
| CONFIG / 全部 Mode 及必要參數 | R4 BINDING、R6 M01–M05；現有合法 Mode 在新版承接同等能力；Outcome-led 是 Operation 行為，不因命名啟用 Outcome。Scheduling A/B 不改；Reporting→Presentation 的相容 Mode 保留，Scheduling→Planning 為唯一父依賴；原需 Reconciliation/Settlement periodic=true 的 Scheduling 舊配置完整保留合法，但新獨立排程閉合允許 Reconciliation Off，此屬有意契約擴張，實際升級必須確證受影響功能。 |
| TASKS 的 Task、Type、Check、Dependency | R4 TASK/CHECK/FLOW/DEPENDENCY；原 Type 依新版方法 owner 精確映射；Check ID/必要性/條件/判準、Incoming/Outgoing 原關係、START/FINISH、局部 Port 可用性保全；Flow 由 TASKS 原權威供應。 |
| RESEARCH 的 Aspect、Target、Criteria、Weight、註冊 Check | R5 OUTCOME 專屬元件；原 RESEARCH 可繼續作其唯一資料載體，不重造平行表；保留 OPEN/CLOSE、原粒度、總權重、正向註冊、衍生反向索引及跨案權威；不能強制所有 Project 建空 RESEARCH。 |
| RECORD 的事實、Check 判定、Target 判定、歷史結案 | R4 CLAIM_EVIDENCE、R5 ASSESSMENT；原事實與原評估版本保存，現行工作判定與成果判定分屬各 owner；未證不得變更、歷史不得重新計算覆蓋取代原紀錄。 |
| PLANNING、核可路線、主子研究、短期主題、延期整備 | 原合法計畫與當前脈絡原位承接；只調整必要引用及 owner，保持候選與核可分離，不能以升級另行排程、清算或取消未完成研究。 |
| Collaboration 在途交付、權責、Handoff、外部交付 | 保留原交付 ID、scope、版本、約定、已送/回傳/接收/接受、效果、限制及原執行者；不可因新版重新派發或自動接受；只轉換框架規則引用。 |
| Operation 的 Attempt、Effect、未知操作與恢復 | 原事實和精確 binding 保留，已確認不重播，未知先依法對帳；舊紀錄的規格 revision 作歷史證據而非授權；新合法工作按新版契約。 |
| Reconciliation / Scheduling / Reporting / Presentation | 保留原日期、週期、基準、容量、時間排程、受眾、比較母集、原報告和已成立義務；不因成果管理拆分自動重排、重算或重做。 |
| Reliability / Feedback | 保留風險、事件、未知、診斷、已知恢復方法、回饋裁決與待辦；原史料不等於當前可執行規則，需用新版合法方法及 scope。 |
| Custom（含 Example.Custom）、專業資產、工具 | R5 同級組合、R6 共同契約；按唯一責任改寫有效行為、Mode/參數與資源引用；保留業務資料、安全及原授權；外部工具不必因此重新開發。 |
| 舊 framework rule/Ref、schema/alias、資源入口 | 原歷史來源包內的一次性遷移索引（原件在 `/TWINMOD/TWINMOD-v4.0.zip`，不作當前 Runtime Provider；使用前另核其適用性）及新版 Definition/Ref；相同語意保精確可追溯映射、實質變更附裁決，歷史引用仍指原 revision；正常工作只解析新版。 |

權重與進度保全：等價轉換下原 OPEN Target 母集、權重與有效歷史判定均不變；新格式衍生結果應保持原語意，但不能以舊報告百分比直接證明現行成果仍成立。本版不採 R5 的直接證據替代正式 Coverage 路徑；一般證據引用仍合法，既有註冊 Check 不得自動移除。原 Task/Check 及 Target 不要求完成才能轉換，要求義務具合法新版承接。Task 及專業成果各自依有效判準；遷移不形成新成果或權重。

## 跨案與歷史

### 已核定邊界
- 各 Project 保有獨立目的、資料及決策權威；一案的升級授權不授予修改他案或外部系統的權限。
- 同一 Project 在任一正常運行時點只由一套有效正式 TWINMOD framework release 管轄，不得雙框架運行。完成 v4 採用的 Project 只按 v4 規格工作。
- 對完成 v4 採用的 Project，v3.5.3 歷史包只作唯讀歷史、來源解析及依法授權的轉換／資料保全，不作 v4 的 runtime provider。v4 不依賴舊版 provider；引用舊事實或已交付原件不會因此把它變成 provider。
- U08 保全雙端各自權威；不虛構新版端點或建立跨版本 Runtime Provider Adapter。正式跨版本關係依 XP06／L17；不決定其他 Project 的 cutover 時點。

### 已核定跨版本政策
**政策狀態：事項 01～04 已核定；本 release 經正式發布並由個案合法採用後具運行效力。**

各 Project 依自身準備程度、授權及合法 cutover 條件分批獨立切換；尚未完成自身 cutover 者可依 v3.5.3 及自身現行 CONFIG 正常工作，直至合法切換（核定 02／03）。不得以其他案的切換狀態強制提前或等待。

- **XP06**：不同正式 release 的 Project 得在契約相容、雙方授權、責任歸屬及適用關係必要雙向維護條件成立時建立正式依賴、Outcome 註冊、管理、協作與交付；不相容或授權不足時不得建立。禁止跨版本 Runtime Provider 依賴。各案只依自身規則維護本案內容；跨案關係不授予編輯他案權限，例外須遵循目標 Project 自身授權、範圍、程序及其他控制。 原已成立關係的端點 ID、責任、權威及有效成果予以保全；失去必要條件依原契約處理，不偽造有效性。
- **L17**：跨版本協作與交付遵循 XP06 及 Collaboration 原有相容性、角色、回傳、接收及驗收契約；各案依自身正式 release 執行，不跨版本取用 Runtime Provider，不因交付授予他案內容修改權。原混合版本全面禁止提議已被人工核定 04 取代。

不同外部工具、平台、專業模型或產品版本依其有效接口、授權與實際契約合作，與兩個 TWINMOD Project 採用不同 framework release 是不同問題；前者不自動裁決後者。外部合作方不因合作而成為舊版 TWINMOD provider。

### 歷史與交付保全
歷史派發／回傳、已成立安全義務及原有責任依其權威保留；未決交付不重派、不捏造接收或驗收。實際受阻按其影響範圍處理，不連帶凍結無關且已合法可做的工作。歷史查閱、來源引用或已交付原件的使用，均不等於運行相容或授予舊版 provider 身分。

## 切換及恢復
正常升級：確定合法目標和範圍 → 取得必要權威並形成最小轉換差異 → 按既有工具契約寫入與核對 → 完成新版唯一採用並保存結果 → 退役舊現行規則。CONFIG 的版本指示不得提前充當整體成功證明；RECORD 記錄與實際採用結果相符，若發生中斷須明示未驗收狀態並恢復，不能假裝跨檔原子提交。無必要變更不重寫。新義務、真正衝突或不可等價取捨才回原決策責任，普通等價轉換不逐項核可。發布核可與個案寫入授權仍分離；本 release 不代替後者。

異常處置：已知未寫可依法接續；已知成功且讀回一致重用；效果未知先查原權威，禁止盲目重送。源版本變動按實際衝突合併必要差異；讀取受阻不得以舊副本冒充當前來源。修復可能使用歷史快照恢復資料，但不等於重新採用舊框架運行。必要能力未適配則補新版規格/個案配置，受影響工作留待解；不連帶阻塞其他已合法轉換的獨立工作，也不將延期整備改列完成。

退役判準是新版能力已充分承接、現行引用無舊版運行依賴、必要資料與義務完整且原權威合法切換；規格完成本身不等於所有個案退役。舊包、舊工作、原文證據、歷史 ID 可保存，不設任意刪除期限。不要求新中央管理者、常駐監控或歷史重驗。

## v4.5｜基礎收斂版採用邊界
本次基礎規格釐清不調整 Module 拓樸、local Mode、Definition Ref revision、Capability exports 或既有任務驗收判準；v4.6 才有權在獨立驗收下處理「模組相依僅允許樹」的新架構要求。對本案已採同等責任之 Project，可循 U01–U13 在受影響原件、授權、Config、Ref 與在途義務核對後合法切換；其他 Project 不因正式包發布自動切換。任何仍具多父或跨枝必要依賴的舊配置**不得冒稱已滿足 v4.6 樹狀要求**。

## v4.6 正式規格｜依賴樹與排程閉合變更的個案驗收

- 本版正式發布不等於 v4.5 已採 Project 可直接覆寫 Provider；每個個案需獨立完成全部必要相依掃描、實際功能及 Mode/Off 驗收、Custom 必要責任承接、Manifest／寫入讀回與合法 cutover。
- 舊 `Scheduling + Planning + Reconciliation Settlement periodic=true` 保留為合法組合，不取消管理清算或既有期別紀錄。由舊版升級時只將**排程專用閉合主責**移至 Scheduling，原 Reconciliation 管理清算保持本模組，舊基準、來源、當期狀態與授權不得失效或重複記錄。
- 新允許 `Scheduling + Planning + Reconciliation Off` 不等於舊版合法配置；只有當 Scheduling 自身閉合契約、專業 Owner、資料來源、核可、寫回／讀回與週期成果可真實驗收時才能啟用。
- Reporting 仍須 Presentation 合格 Mode；直接 Project 邊由其祖先承接，不放寬任何完成條件。樹狀單父依賴不等於所有 Task／證據／知識關係被強制改為樹。
