# RD Design Copilot — Documentation

> 新人從這裡開始：[START-HERE/](START-HERE/) — 3 份文件、15 分鐘搞懂專案。

## 目錄結構

```
docs/
├── START-HERE/      ← 新人 15 分鐘入口（3 份）
├── current/         ← 做事會用到的（8 份核心 + 子目錄）
├── reference/       ← 活躍的背景知識（2 份）
├── external/        ← 對外利害關係人文件（SoW / 合規 / 簡報）
└── archive/         ← 歷史版本與已停用文件
```

## 快速路徑

| 我是誰 / 我想幹嘛 | 讀這個 |
|---|---|
| 新進團隊成員 | [START-HERE/01 · 我們在做什麼](START-HERE/01-what-we-build.md) |
| 想了解系統怎麼運作 | [START-HERE/02 · 系統怎麼運作](START-HERE/02-how-it-works.md) |
| 要開始開發 | [START-HERE/03 · 怎麼開發](START-HERE/03-how-to-contribute.md) |
| 半夜三點 on-call | [current/runbook-oncall.md](current/runbook-oncall.md) |
| 這個系統會怎麼壞 | [current/failure-modes.md](current/failure-modes.md) |

## current/ — 做事會用到的（8 份）

| 檔案 | 用途 |
|---|---|
| [`project-brief-and-prd.md`](current/project-brief-and-prd.md) | 我們在做什麼、為誰做 |
| [`architecture.md`](current/architecture.md) | 系統架構 + C4 圖 + 附錄 A-E |
| [`api-spec.md`](current/api-spec.md) | 16 AI 端點規格 |
| [`frontend-architecture.md`](current/frontend-architecture.md) | 前端結構 |
| [`wbs.md`](current/wbs.md) | 工作分解與進度 |
| [`deployment-guide.md`](current/deployment-guide.md) | 部署流程 |
| [`runbook-oncall.md`](current/runbook-oncall.md) | On-call SOP |
| [`failure-modes.md`](current/failure-modes.md) | 已知失敗模式 |

**子目錄**：
- [`adrs/`](current/adrs/) — 7 份架構決策（時間膠囊，不要刪）
- [`diagrams/`](current/diagrams/) — ERD 等視覺化
- [`specs/`](current/specs/) — modules（7 Agent 介面）+ review-templates
- [`wbs-workstreams/`](current/wbs-workstreams/) — WS-D~H feature workstreams
- [`operations/`](current/operations/) — 2 份 rollout runbook
- [`migrations/`](current/migrations/) — SQL migrations（程式碼）
- [`e2e-manual-scripts/`](current/e2e-manual-scripts/) — 人工 E2E 測試腳本

## reference/ — 活躍背景知識（2 份）

| 檔案 | 用途 |
|---|---|
| [`methodology-overview.md`](reference/methodology-overview.md) | 8 步驟 E2E 整合流程（TRIZ+SCAMPER+KT 交織） |
| [`assumption-risk-register.md`](reference/assumption-risk-register.md) | 活躍風險追蹤（TR-xx / BR-xx / LOF-xx） |

## external/ — 對外利害關係人（這不是 RD 每天讀的）

| 對象 | 檔案 |
|---|---|
| 客戶 / 合約 | [`statement-of-work.md`](external/statement-of-work.md) · [`user-manual.md`](external/user-manual.md) |
| 合規 / 資安 | [`security-checklist.md`](external/security-checklist.md) · [`privacy-compliance-seed.md`](external/privacy-compliance-seed.md) |
| 投資人 / BD | [`market-sizing.md`](external/market-sizing.md) · [`competitive-landscape.md`](external/competitive-landscape.md) · [`stakeholder-brief.md`](external/stakeholder-brief.md) · [`presentations/`](external/presentations/) |

## archive/ — 歷史

| 類型 | 路徑 |
|---|---|
| WBS 舊版 | [`wbs-v1-workstream-organization.md`](archive/wbs-v1-workstream-organization.md) · [`wbs-addendum-d-to-h.md`](archive/wbs-addendum-d-to-h.md) |
| 2026-04-20 精簡時停用 | [`deprecated-2026-04-20/`](archive/deprecated-2026-04-20/) — Gate 模板、方法論教學、流程手冊、specs/triz/explore/ux 等，需要時再挖 |
| 更早已取代版本 | [`superseded/`](archive/superseded/) — 早期 PRD、狀態機、功能規格 |

## 文件治理原則

1. **當前即真相**：`current/` 裡的任何文件就是現行事實，不需要版本號比對
2. **歷史不刪，只隔離**：停用的文件搬到 `archive/`，用 git mv 保留歷史
3. **新人 15 分鐘**：進 `START-HERE/` 能答出「我們做什麼 / 怎麼做 / 我怎麼貢獻」就算過關
4. **不寫文件解釋文件**：方法論寫在程式碼裡，就別在 docs 重複一次
5. **Gate 應該是 CI 不是 Markdown**：`code-complete.md` / `integration.md` 這類 Gate 模板已停用，用自動化檢查取代
