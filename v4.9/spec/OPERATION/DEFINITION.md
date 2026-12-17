# Operation｜Definition

目的：在有效授權/條件下執行與接續，保全真實效果；不決定正式工作範圍、品質/Target、研究方向或專業權威。

具名能力：V4.OPERATION.CAP.EXECUTE, V4.OPERATION.CAP.EFFECT, V4.OPERATION.CAP.CONTINUE, V4.OPERATION.CAP.CHANGE_SUFFICIENCY。

詳細責任由本目錄正文及 MODE-CATALOG 中同 owner 定義供應；能力識別不是新增 Task、權限或運行程序。

## R6 必要行為邊界
Outcome-led 的 outcome 是有效核可的交付/成果主張，非強制 Outcome/Target。Goal-led 不自行改 Goal，Project-led 不自行擴展已核可跨 Goal 路線。已採 Outcome 才消費其具名主張；各 Mode 必要停止與可行獨立接續保持。

## D01｜Domain capability exports
本區是本 Definition 的唯一 Domain 能力供應宣告。local_capabilities 為本地具名能力的合取，不是另一套 CONFIG；modes 僅限定可供應之現有模式，實際採用、適用性與 primary 仍由 CONFIG 判定。既有方法及權威不變。

```json
{
  "domain_capability_exports": [
    {
      "capability_ref": "TWINMOD.v4|CAP.WORK.ACTUAL_EXECUTION|4.0.0-rc2.1",
      "local_capabilities": [
        "V4.OPERATION.CAP.EXECUTE",
        "V4.OPERATION.CAP.EFFECT",
        "V4.OPERATION.CAP.CONTINUE"
      ],
      "modes": [
        "Standard",
        "Outcome-led",
        "Goal-led",
        "Project-led"
      ],
      "responsibility": "授權內實際操作、效果、讀回與接續；不裁決 Task 完成。",
      "applicability": "Task 需要實際操作。"
    },
    {
      "capability_ref": "TWINMOD.v4|CAP.ASSURANCE.BASIC_SAFE_OPERATION|4.0.0-rc2.1",
      "local_capabilities": [
        "V4.OPERATION.CAP.EXECUTE",
        "V4.OPERATION.CAP.EFFECT",
        "V4.OPERATION.CAP.CHANGE_SUFFICIENCY"
      ],
      "modes": [
        "Standard",
        "Outcome-led",
        "Goal-led",
        "Project-led"
      ],
      "responsibility": "合法授權、操作安全、止損及未知效果核對；不因 Reliability Off 而免除。",
      "applicability": "所有實際操作。"
    }
  ]
}
```


## v4.6-R6 候選｜基本安全重試與擴充恢復分離
Operation 的基本重試決策須先獨立核對上次寫入 Effect 及必要 Readback、授權範圍、重複副作用風險與寫入冪等性；任何未知或不可證實安全的效應禁止盲重送。這些基本義務在 Reliability Off 時仍生效。Reliability 已合法採用時，可額外提供 KnownRecovery 方法與診斷建議，但不構成 Operation 基本安全決策的必要 provider；不能以選用方法取代實際權限或讀回。此處並未證明實際 Host 提供交易性重試。
