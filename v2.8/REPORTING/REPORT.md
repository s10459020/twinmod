# TWINMOD-Reporting｜報告產生與結算

> TWINMOD v2.8｜以本版本 README 所載生效及採用範圍為準。

## 核心目的
建立正式報告與可比較的歷史基準。
責任邊界：不重定義成果事實、一般呈現方法、清算或工作安排。

依賴 Project 模組及 Presentation（Basic 或 Development；Core 為框架相依）。Planning、Scheduling 的資料有則引用，未啟用時不要求建立。

## 定位與觸發
報告為管理資訊的衍生呈現，不是工作狀態或成果判定來源。開始及結束報告依需要介紹或彙整成果；定期報告依配置與組內需求觸發，已結案 Project 退出常規定期報告，保留必要歷史基準及按需結束報告。三類報告皆不獨立列入工作排程、不追蹤報告工程進度或工時，不作工作開始／結案條件。規劃審查、清算或排程清點是管理維護，不屬正式報告。正式報告作用域、截止、比較母集及基準仍由本模組決定；依 [Presentation](../PRESENTATION/PRESENTATION.md) 的已採模式呈現內容，不自行縮減正式比較作用域，不因成品核可而自動結算。

## 一般呈現與正式報告的區隔
一般成果呈現的受眾、媒介、近期窗口、證據限制與明示需求優先由 [Presentation](../PRESENTATION/PRESENTATION.md) Basic 的唯一契約承載。Reporting 擁有正式作用域、截止、比較母集與基準，不重新定義一般呈現規則；Basic 不新增論述發展或前瞻義務。
以下四步限正式 Reporting，日常呈現不要求計算完整性、建立候選快照或報告節點。正式比較依已核可作用域、截止、當時有效證據及 BASELINE；近期選材只影響呈現，不縮減比較母集；草案、成品核可或本期新增研究不得自動更新或回填原截止。即使呈現精簡，應有的正式比較及必要快照仍按原契約完成。

## 產生與結算（四步）
1. 讀取：依配置選定報告範圍及截止日，讀取所需 Project RESEARCH（現行面向）、RECORD（已確認證據及判定）、REPORT（上期正式基準）；若已啟用 Planning 或 Scheduling，可引用其現行後續工作方向，否則依 TASKS、目的與有效證據推導，未知則明示。必要時才查閱相關 README、TASKS、交付與依賴；不重讀所有歷史計畫或重新驗收有效結案成果。
2. 推導與比較：由現行 OPEN 面向及 RECORD 的有效判定計算各 Aspect 和 Project 完整性，依相同 Project 下上期與本期 Target ID 集合辨識保留、新增、失效及未達預期。區分結構變更及實際成果變化；當期成果與問題引用 RECORD，從現行核可工作方向及證據條件推導下期合理預期，未能確認時保留未知，不虛構排程，不將預期當成成果面向設計或已達成。報告不呈現工時或以工作量推定成果。
3. 產生：呈現所需總覽、當期成果、問題及下期方向，同時形成最小比較基準。無上期基準時明示首次，不虛構比較；只有資料有疑義或成果失效時回研究／紀錄流程處理，不在報告中改判成果。
4. 正式結算：在各 Project 的授權及報告配置範圍內，經使用者核可結算或依實際定期報告保存各 Project REPORT 的最小快照，寫回後讀取確認；結算可與對外報告日期分開。草案不改基準。明確核可的成果結構重構可用原截止日證據重新建立基準，標示重構非新增成果；不要求保存無用途的舊判定。日常報告不得擅自重設基準。重疊報告範圍不因再次呈現而覆寫同一 Project 的正式比較基準；正式結算仍依該 Project 核可的比較基準及截止日。共同報告的草案及彙整不另建立成果權威。不修改 RESEARCH、TASKS、RECORD 或既有工作計畫；配置只有實際規則變更時才更新。

## 開始報告
Project 背景、目的、範圍與邊界、Aspect 主軸及候選成果；不展示細部任務路線或工時。無需保存開始報告狀態或比較基準。

## 定期報告
依受眾及正式範圍呈現當期成果、重要問題、上期預期回顧及下期方向；各案及 Aspect 比較按需要採圖表或等價表述。Task／Check 細節、完整 Target List、實作或實驗按實際用途呈現；無變化可省略。

## 結束報告
管理目的、最終 Aspect 成果、能力、重要發現、限制、結案原因及後續銜接；可非 100%。不需下一期預期成果或另存結束報告狀態。

比較基準與進度圖依 [BASELINE](BASELINE.md) 及 [VISUALIZATION](VISUALIZATION.md)。報告週期、範圍、對象及截止由單 Project 或共同報告配置；各 Project 獨立權重及比較基準，不強制共同完整性百分比；可僅按事件產出，不必採固定週期。


## 正式能力模式契約（v2.8）
Standard 是唯一正式報告與歷史比較能力。指定報告仍依用途、明示範圍與截止；periodic 是必明示的觸發配置，為 true 時必定位 report_period_ref、baseline_ref 並於核可正式窗口履行報告、截止、比較及符合正式條件的基準結算。為 false 仍可依法正式報告及更新基準，不能省略證據與比較契約。兩者均需 report_scope_ref，草案、一般整理、簡報核可、新版本不自動更新基準。Presentation 的至少 Basic（含更高模式）承載呈現方法；不新增 Planning 或 Scheduling。

**可選能力模式（唯一選一）**：Standard。採用／升級／重構時當次確定一個模式及其必要配置，保持原義務、歷史與在途條件。

以下為實際事件及必要行動索引。`axes.mode` 僅列本模組的能力模式；`config` 是另行明確設定的合法值域（如有）。`base` 為所有模式必要行動，`branches.when` 可匹配模式與配置條件，`params` 為必要可定位參數；正文中其他適用義務同樣成立。未觀測、無授權、缺資源或未有實際執行機會須保存未決與接續，不冒認完成。

```json module-contract
{
  "module": "Reporting",
  "requires": [
    "Project",
    "Presentation"
  ],
  "axes": {
    "mode": [
      "Standard"
    ]
  },
  "base": {
    "report_request": [
      "produce_requested_report"
    ],
    "formal_report_authorization": [
      "settle_report_baseline"
    ]
  },
  "branches": [
    {
      "when": {
        "periodic": true
      },
      "events": {
        "report_window": [
          "produce_periodic_report"
        ],
        "periodic_report_delivered": [
          "settle_report_baseline"
        ]
      }
    }
  ],
  "params": [
    {
      "when": {},
      "required": [
        "report_scope_ref"
      ]
    },
    {
      "when": {
        "periodic": true
      },
      "required": [
        "report_period_ref",
        "baseline_ref"
      ]
    }
  ],
  "config": {
    "periodic": [
      false,
      true
    ]
  }
}
```

## 原位資料與配置
按報告需求配置範圍、週期／事件與對象；正式比較時 report.md 保存最小快照，未建立正式快照不需虛構資料。

## 共同作用域接口
共同報告只引用各 Project 成果與各自正式比較基準，不生成共同成果權重或競爭基準；參與或退出保留原截止、歷史及實際交付事實。
