# Reliability｜Definition

目的：風險預防、錯誤診斷、可恢復性及可靠性知識；不接管 Operation 的安全操作、Project 的證據或 Feedback 裁決。

具名能力：V4.RELIABILITY.CAP.KNOWN_RECOVERY, V4.RELIABILITY.CAP.DIAGNOSE, V4.RELIABILITY.CAP.KNOWLEDGE, V4.RELIABILITY.CAP.OBSERVE。

詳細責任由本目錄正文及 MODE-CATALOG 中同 owner 定義供應；能力識別不是新增 Task、權限或運行程序。

## R6 必要行為邊界
Recovery 不供應未採用的進階內容；Reactive 增診斷/經驗；Instrumented 增具 scope/signal 的按需觀測，不承諾背景監控。Operation 保全實際效果，Project 維護正式事實。

## D01｜Domain capability exports
本區是本 Definition 的唯一 Domain 能力供應宣告。local_capabilities 為本地具名能力的合取，不是另一套 CONFIG；modes 僅限定可供應之現有模式，實際採用、適用性與 primary 仍由 CONFIG 判定。既有方法及權威不變。

```json
{
  "domain_capability_exports": [
    {
      "capability_ref": "TWINMOD.v4|CAP.ASSURANCE.ANOMALY_RECOVERY|4.0.0-rc2.1",
      "local_capabilities": [
        "V4.RELIABILITY.CAP.KNOWN_RECOVERY"
      ],
      "modes": [
        "Recovery",
        "Reactive",
        "Instrumented"
      ],
      "responsibility": "已知風險及有界恢復方法供應；實際恢復執行仍屬 Operation。",
      "applicability": "需要已知風險處理或有界恢復方法。"
    },
    {
      "capability_ref": "TWINMOD.v4|CAP.ASSURANCE.ANOMALY_DIAGNOSIS|4.0.0-rc2.1",
      "local_capabilities": [
        "V4.RELIABILITY.CAP.DIAGNOSE"
      ],
      "modes": [
        "Reactive",
        "Instrumented"
      ],
      "responsibility": "未知異常診斷及根因／進階風險方法；不宣稱 Recovery Mode 已供應；KNOWLEDGE、OBSERVE 仍依原局部責任。",
      "applicability": "需要未知異常診斷或進階風險方法。"
    }
  ]
}
```


## v4.6-R6 候選｜單父依賴定位
Reliability 必須以 Operation 為直接且唯一父模組；Operation 仍依 Project→Core 運作。Reliability 的 ResourceRecovery 可依祖先 Operation 已授權 ResourceEvent 使用所需資源，不能越權執行或接管 Project 驗收。Operation 的基本安全與停止義務不得因 Reliability Off 失效；Reliability 未採用時不可解析其進階 KnownRecovery 內文或方法。舊版獨立採用 Reliability 的配置如實存在，須驗證是否可合法移轉，不將資料歷史當作新配置已生效。
