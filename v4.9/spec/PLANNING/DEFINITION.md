# Planning｜Definition

目的：發展有價值的研究/工作方向與可行計畫；不認列事實、修改正式承諾或決定時間容量。

具名能力：V4.PLANNING.CAP.DEVELOP, V4.PLANNING.CAP.RESEARCH, V4.PLANNING.CAP.VERSION_ROUTE, V4.PLANNING.CAP.SELECT。

詳細責任由本目錄正文及 MODE-CATALOG 中同 owner 定義供應；能力識別不是新增 Task、權限或運行程序。

## R6 必要行為邊界
Progressive、Version-led 原發展語意保持；研究/版本路線不等於框架版本。版本進度依可比母集；只有採 Outcome 才另外引用其進度。原 Shared-ranked 的 rank_ref 仍由原權威維護。

## D01｜Domain capability exports
本區是本 Definition 的唯一 Domain 能力供應宣告。local_capabilities 為本地具名能力的合取，不是另一套 CONFIG；modes 僅限定可供應之現有模式，實際採用、適用性與 primary 仍由 CONFIG 判定。既有方法及權威不變。

```json
{
  "domain_capability_exports": [
    {
      "capability_ref": "TWINMOD.v4|CAP.DEVELOPMENT.DIRECTION_AND_WORK_SELECTION|4.0.0-rc2.1",
      "local_capabilities": [
        "V4.PLANNING.CAP.DEVELOP",
        "V4.PLANNING.CAP.RESEARCH",
        "V4.PLANNING.CAP.SELECT"
      ],
      "modes": [
        "Progressive",
        "Version-led"
      ],
      "responsibility": "研究／設計／方向及工作選擇之建議；只在有效授權內安排，正式 Goal、承諾、生命週期變更歸 Governance；Version-led 的 VERSION_ROUTE 仍為局部能力。",
      "applicability": "存在發展、研究、設計或工作選擇責任。"
    }
  ]
}
```


## v4.6-R6 候選｜獨立審視與清算來源
當既有政策或明確授權已選定近期規劃審視，Planning 依 Project 已確認之工作事實、紀錄與可讀證據執行必要審視；不得因 Reconciliation Off 取消原有已核可的審視義務。若 Reconciliation 合法採用並提供有效的清算結果，可作來源資訊引用，但不能作為 Planning 啟用或該審視的必要 provider。清算未讀回、被拒絕或未知，不可被推定為已完成的前置審視；其自身必要清算仍由 Reconciliation 承擔。這是一項行為契約變更，舊版特定「清算後」時序之遷移須獨立驗收，不聲稱天然等價。


## 4.6.0｜v4.6 新 Ref 定義與來源說明

本版使用 `TWINMOD.v4|RULE.PLANNING.RECONCILIATION_REVIEW|4.6.0`，完整 owner 片段見 `definitions/fragments/da62d32c3891f12a3d20.txt`；`TWINMOD.v4|RULE.PLANNING.RECONCILIATION_REVIEW|4.0.0-rc2.1` 與其來源 SHA 保留作歷史語義定位，不改寫或以新解釋套用舊 revision。Ref 是否可使用，以正式 Mode Catalog、當案合法 CONFIG 與適用權限共同判定；本包發布不代表已通過實際個案履約。
