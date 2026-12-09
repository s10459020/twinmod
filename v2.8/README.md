# TWINMOD v2.8｜Twin-Track Modular Framework

模組導向框架；Core 只管理模組架構。專案雙軌與六元素定義見 [Project STRUCTURE](PROJECT/STRUCTURE.md)，實際運行見 [Operation INTERACTION](OPERATION/INTERACTION.md)。本版已在原維護環境完成核可、正式寫入及讀回驗收。對外發布範圍與來源說明見 [Release notes](../RELEASE.md)；發布與各 Project 的採用分離。

## 啟動與模組索引
- [Core ARCHITECTURE](CORE/ARCHITECTURE.md)、[ADOPTION](CORE/ADOPTION.md)：唯一模組架構、模式、合法組合及採用契約。
- [Project STRUCTURE](PROJECT/STRUCTURE.md)、[INTEGRITY](PROJECT/INTEGRITY.md)、[EVIDENCE](PROJECT/EVIDENCE.md)、[LIFECYCLE](PROJECT/LIFECYCLE.md)：專案正式語義與事實權威。
- [Operation INTERACTION](OPERATION/INTERACTION.md)：專案實際合法工作執行、互動、驗收操作與恢復。
- Planning：[DESIGN](PLANNING/DESIGN.md)、[MAINTENANCE](PLANNING/MAINTENANCE.md)、[PRIORITY](PLANNING/PRIORITY.md)、[REVIEW](PLANNING/REVIEW.md)。
- Reconciliation：[RECONCILIATION](RECONCILIATION/RECONCILIATION.md)。
- Scheduling：[CAPACITY](SCHEDULING/CAPACITY.md)、[SCHEDULE](SCHEDULING/SCHEDULE.md)。
- Reporting：[BASELINE](REPORTING/BASELINE.md)、[REPORT](REPORTING/REPORT.md)、[VISUALIZATION](REPORTING/VISUALIZATION.md)。
- Feedback：[FEEDBACK](FEEDBACK/FEEDBACK.md)。
- Presentation：[PRESENTATION](PRESENTATION/PRESENTATION.md)。
- Collaboration：[COLLABORATION](COLLABORATION/COLLABORATION.md)。
- Reliability：[RELIABILITY](RELIABILITY/RELIABILITY.md)。

每個適用模組選唯一模式，含 Core 共通 Off（僅可停用者）；非 Off 能力由各自模組自行定義，必要參數、組合及切換合法性依 Core。有效模式映射是唯一採用權威，啟用清單與跨案矩陣由此推導。模式及必要參數以各模組正式宣告及 Core 架構契約為準。升級入口：[upgrade.md](../upgrade.md)。既有專案的歷史規範與採用契約保持；本共享包不包含早期版本原件。
