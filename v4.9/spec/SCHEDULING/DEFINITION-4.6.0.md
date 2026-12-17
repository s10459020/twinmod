# Scheduling｜Dual-track 最小完整 Definition（4.6.0）

狀態：正式規格；是否作為某 Project 的 Provider 仍以該案 CONFIG 合法採用為準。具名定義：`TWINMOD.v4|DEF.SCHEDULING.DUAL_TRACK|4.6.0`。

## Owner 與必要依賴
Scheduling 只以 Planning 為直接父系（Project／Core 為祖先）。Reconciliation 是獨立模組，Off 不影響 Scheduling 自身成立，也不可取用其資源、Ref、方法、事件或資料。

## 唯一必要輸入
`capacity_ref`：可追溯容量與必要保留來源。
`schedule_ref`：適用作用域唯一正式 A/B 排程資料，核可後保存於 schedule.md。
`schedule_cycle_ref`：Scheduling 自身的週期來源，包含 scope、cycle_id、period_end、schedule_version、approved_A_baseline_ref、A_B_source、capacity_source 與必要 Project／Planning 證據；不指向 Reconciliation 清算。
缺少有效來源、期別或版本衝突時保留 OPEN，不自行填補。

## 最小完整執行
1. 核對期別、唯一 A 基準、實際 TASKS／RECORD、可用工時、共用資源、有效 Planning 決策；不推定未知工時或成果。
2. 保留 A 原核可基準，區分當期 A／B 實際投入、未完成、等待與阻塞，單一 Task、人工時與資源不得重複計量。
3. 依必要投入、合法優先序及實際容量重建下一期 A 與可選 B；A 不超配，B 不虛構額外容量。
4. 取得必要原權責核可後，才可寫入唯一 schedule.md 與必要投影，核對版本並獨立讀回；未核可／不可寫／效果未知不得宣稱完成。
5. 只有上述必要輸入、核可、A/B、容量、寫入及讀回完整成立，才可 `CYCLE_CLOSED`；否則 OPEN／PARTIAL 並保留接續依據。

週期觸發：`EVT.SCHEDULING.PERIOD_DUE`，處理由 `TWINMOD.v4|RULE.SCHEDULING.WORK_COMPOSITION|4.6.0` 與 `TWINMOD.v4|OP.SCHEDULING.CLOSE_A_B_CYCLE|4.6.0` 負責；`policy_param=schedule_cycle_ref`。既有 establish A/B、adjust B、capacity 及外部容量規則仍是不同的必要功能，不因去除重複週期入口而刪除。

Reconciliation 若合法 On，可在其自身權責下引用已驗收的排程結果，但不得生成、覆寫 Scheduling 的 A/B，亦不得以管理清算代替週期閉合。Scheduling 不要求其 On，亦不把此選用結果設為必要參數。

詳細 A/B、等待、容量、核可與提交條件承接 `spec/SCHEDULING/SCHEDULE.md` 和 `spec/SCHEDULING/CAPACITY.md`。本 Definition 不新增執行器、背景週期或其他模組權責。
