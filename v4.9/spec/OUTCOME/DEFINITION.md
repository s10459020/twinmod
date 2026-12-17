# Outcome Management｜Definition

> TWINMOD v4.0｜正式發布規格（4.0.0；具名 Ref revision `4.0.0-rc2.1`）。

正式名稱：Outcome Management。Module Ref：`TWINMOD.v4|MOD.OUTCOME|4.0.0-rc2.1`。內部 owner key：`Outcome`。正式 provider-local Mode：`Standard`。SAPS 僅保留為歷史來源用語，不作正式名稱且不展開縮寫。

目的：成果分類、完整標準、覆蓋及定量評估。與軟體工程等專業模組同級。

具名能力：V4.OUTCOME.CAP.DEFINITION, V4.OUTCOME.CAP.COVERAGE, V4.OUTCOME.CAP.ASSESSMENT, V4.OUTCOME.CAP.PROGRESS。

詳細責任由本目錄正文及 MODE-CATALOG 中同 owner 定義供應；能力識別不是新增 Task、權限或運行程序。

## D01｜Domain capability exports
本區是本 Definition 的唯一 Domain 能力供應宣告。local_capabilities 為本地具名能力的合取，不是另一套 CONFIG；modes 僅限定可供應之現有模式，實際採用、適用性與 primary 仍由 CONFIG 判定。既有方法及權威不變。

```json
{
  "domain_capability_exports": [
    {
      "capability_ref": "TWINMOD.v4|CAP.OUTCOME.DEFINITION|4.0.0-rc2.1",
      "local_capabilities": [
        "V4.OUTCOME.CAP.DEFINITION"
      ],
      "modes": [
        "Standard"
      ],
      "responsibility": "Aspect／Target／Criteria 及適用 Weight 的正式成果定義。",
      "applicability": "已採成果管理且有定義責任。"
    },
    {
      "capability_ref": "TWINMOD.v4|CAP.OUTCOME.TARGET_COVERAGE|4.0.0-rc2.1",
      "local_capabilities": [
        "V4.OUTCOME.CAP.COVERAGE"
      ],
      "modes": [
        "Standard"
      ],
      "responsibility": "正式 Target／Check Coverage 關係及原註冊義務；不改直接證據政策。",
      "applicability": "已採成果管理且有 Coverage 責任。"
    },
    {
      "capability_ref": "TWINMOD.v4|CAP.OUTCOME.ASSESSMENT|4.0.0-rc2.1",
      "local_capabilities": [
        "V4.OUTCOME.CAP.ASSESSMENT"
      ],
      "modes": [
        "Standard"
      ],
      "responsibility": "完整 Target Criteria、證據及成果達成評估；不等同 Task 驗收。",
      "applicability": "已採成果管理且有評估責任。"
    },
    {
      "capability_ref": "TWINMOD.v4|CAP.OUTCOME.PROGRESS|4.0.0-rc2.1",
      "local_capabilities": [
        "V4.OUTCOME.CAP.PROGRESS"
      ],
      "modes": [
        "Standard"
      ],
      "responsibility": "按有效成果定義及評估導出唯讀進度，不另存真值。",
      "applicability": "已採成果管理且有進度需求。"
    }
  ]
}
```
