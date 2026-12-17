# Project｜Definition

目的：正式專案定義、工作與事實權威；不制定專業方法、實際操作、時間或報告。

具名能力：V4.PROJECT.CAP.GOVERNANCE, V4.PROJECT.CAP.TASK, V4.PROJECT.CAP.FLOW, V4.PROJECT.CAP.ACCEPT, V4.PROJECT.CAP.LIFECYCLE。

詳細責任由本目錄正文及 MODE-CATALOG 中同 owner 定義供應；能力識別不是新增 Task、權限或運行程序。

## D01｜Domain capability exports
本區是本 Definition 的唯一 Domain 能力供應宣告。local_capabilities 為本地具名能力的合取，不是另一套 CONFIG；modes 僅限定可供應之現有模式，實際採用、適用性與 primary 仍由 CONFIG 判定。既有方法及權威不變。

```json
{
  "domain_capability_exports": [
    {
      "capability_ref": "TWINMOD.v4|CAP.GOVERNANCE.PROJECT_AUTHORITY|4.0.0-rc2.1",
      "local_capabilities": [
        "V4.PROJECT.CAP.GOVERNANCE",
        "V4.PROJECT.CAP.LIFECYCLE"
      ],
      "modes": [
        "Standard"
      ],
      "responsibility": "正式 Project 身分、Goal、範圍、承諾、核可與 Project 生命週期決策；不含研究建議或 Task 驗收。",
      "applicability": "任何 Project。"
    },
    {
      "capability_ref": "TWINMOD.v4|CAP.WORK.TASK_FLOW_DEFINITION|4.0.0-rc2.1",
      "local_capabilities": [
        "V4.PROJECT.CAP.TASK",
        "V4.PROJECT.CAP.FLOW"
      ],
      "modes": [
        "Standard"
      ],
      "responsibility": "正式 Task／Flow／Dependency／Check 定義，不執行或驗收。",
      "applicability": "存在正式 Task。"
    },
    {
      "capability_ref": "TWINMOD.v4|CAP.REVIEW.TASK_ACCEPTANCE|4.0.0-rc2.1",
      "local_capabilities": [
        "V4.PROJECT.CAP.ACCEPT"
      ],
      "modes": [
        "Standard"
      ],
      "responsibility": "依正式 Task／Check 判準裁決完成、結案及未決；不作 Project 方向或生命週期決策。",
      "applicability": "存在正式 Task 驗收責任。"
    },
    {
      "capability_ref": "TWINMOD.v4|CAP.ASSURANCE.EVIDENCE_INTEGRITY|4.0.0-rc2.1",
      "local_capabilities": [
        "V4.PROJECT.CAP.TASK",
        "V4.PROJECT.CAP.ACCEPT"
      ],
      "modes": [
        "Standard"
      ],
      "responsibility": "正式工作事實、證據來源、版本、限制、有效性與保存；不代替 Task 驗收決策。",
      "applicability": "所有正式工作事實及證據。"
    }
  ]
}
```
