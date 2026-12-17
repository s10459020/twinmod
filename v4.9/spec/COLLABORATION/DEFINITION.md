# Collaboration｜Definition

目的：使多方協作、責任與成果交付可理解可接續；不管理正式工作、成果資格或異常知識。

具名能力：V4.COLLABORATION.CAP.INTERACTION, V4.COLLABORATION.CAP.COOPERATION, V4.COLLABORATION.CAP.HANDOFF。

詳細責任由本目錄正文及 MODE-CATALOG 中同 owner 定義供應；能力識別不是新增 Task、權限或運行程序。

## R6 必要行為邊界
Interaction 為基本釐清與必要等待；Cooperative 增合法 scope/role；Delegated 增正式 Handoff。非採用外部合作方按原協議參與；不構成舊框架 provider。

## D01｜Domain capability exports
本區是本 Definition 的唯一 Domain 能力供應宣告。local_capabilities 為本地具名能力的合取，不是另一套 CONFIG；modes 僅限定可供應之現有模式，實際採用、適用性與 primary 仍由 CONFIG 判定。既有方法及權威不變。

```json
{
  "domain_capability_exports": [
    {
      "capability_ref": "TWINMOD.v4|CAP.COORDINATION.INTERACTION|4.0.0-rc2.1",
      "local_capabilities": [
        "V4.COLLABORATION.CAP.INTERACTION"
      ],
      "modes": [
        "Interaction",
        "Cooperative",
        "Delegated"
      ],
      "responsibility": "有界釐清、必要等待及回覆範圍確認。",
      "applicability": "需要他方釐清或必要等待。"
    },
    {
      "capability_ref": "TWINMOD.v4|CAP.COORDINATION.COOPERATION|4.0.0-rc2.1",
      "local_capabilities": [
        "V4.COLLABORATION.CAP.COOPERATION"
      ],
      "modes": [
        "Cooperative",
        "Delegated"
      ],
      "responsibility": "持續多方角色、共同 scope 與協作責任，不等同正式委派交接。",
      "applicability": "需要持續角色／共同 scope 協作。"
    },
    {
      "capability_ref": "TWINMOD.v4|CAP.COORDINATION.HANDOFF|4.0.0-rc2.1",
      "local_capabilities": [
        "V4.COLLABORATION.CAP.HANDOFF"
      ],
      "modes": [
        "Delegated"
      ],
      "responsibility": "正式委派、交付、接收、回傳及交接連續性。",
      "applicability": "存在正式交接或委派責任。"
    }
  ]
}
```
