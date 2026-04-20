# RD Design Copilot — Documentation

> 新人從這裡開始：[START-HERE/](START-HERE/) — 3 份文件、15 分鐘搞懂專案。

## 目錄結構

```
docs/
├── START-HERE/      ← 新人 15 分鐘入口（3 份）
├── current/         ← 做事會用到的規格與流程
├── reference/       ← 方法論、調研、背景知識
└── archive/         ← 已被取代的歷史版本
```

## 快速路徑

| 我是誰 / 我想幹嘛 | 讀這個 |
|---|---|
| 新進團隊成員 | [START-HERE/01 · 我們在做什麼](START-HERE/01-what-we-build.md) |
| 想了解系統怎麼運作 | [START-HERE/02 · 系統怎麼運作](START-HERE/02-how-it-works.md) |
| 要開始開發 | [START-HERE/03 · 怎麼開發](START-HERE/03-how-to-contribute.md) |
| 找某份規格/ADR | 進 [`current/`](current/) |
| 查 TRIZ / SCAMPER / KT 方法論 | 進 [`reference/`](reference/) |
| 投資人 / BD 簡報 | [`reference/presentations/`](reference/presentations/) |

## current/ 主要文件

| 類別 | 文件 |
|---|---|
| 產品 | [`project-brief-and-prd.md`](current/project-brief-and-prd.md) · [`statement-of-work.md`](current/statement-of-work.md) |
| 架構 | [`architecture.md`](current/architecture.md) · [`system-interaction-flow.md`](current/system-interaction-flow.md) · [`adrs/`](current/adrs/) · [`diagrams/`](current/diagrams/) |
| 規劃 | [`wbs.md`](current/wbs.md) · [`wbs-workstreams/`](current/wbs-workstreams/) |
| 設計 | [`api-spec.md`](current/api-spec.md) · [`system-design-overview.md`](current/system-design-overview.md) · [`bdd-scenarios.md`](current/bdd-scenarios.md) · [`specs/`](current/specs/) |
| 前端 | [`frontend-architecture.md`](current/frontend-architecture.md) · [`frontend-information-architecture.md`](current/frontend-information-architecture.md) |
| 開發 | [`code-complete.md`](current/code-complete.md) · [`code-review-guide.md`](current/code-review-guide.md) · [`integration.md`](current/integration.md) · [`project-structure-guide.md`](current/project-structure-guide.md) · [`schema-codegen-workflow.md`](current/schema-codegen-workflow.md) |
| 交付 | [`security-checklist.md`](current/security-checklist.md) · [`deployment-guide.md`](current/deployment-guide.md) · [`documentation-guide.md`](current/documentation-guide.md) · [`user-manual.md`](current/user-manual.md) · [`ga-readiness.md`](current/ga-readiness.md) · [`operations/`](current/operations/) · [`migrations/`](current/migrations/) · [`e2e-manual-scripts/`](current/e2e-manual-scripts/) |

## reference/ 背景知識

| 類別 | 文件 |
|---|---|
| 開發流程手冊 | [`workflow-manual.md`](reference/workflow-manual.md) · [`development-workflow-cookbook.md`](reference/development-workflow-cookbook.md) |
| 方法論 | [`methodology-overview.md`](reference/methodology-overview.md) · [`methodology-scamper-triz.md`](reference/methodology-scamper-triz.md) · [`methodology-kt-robust.md`](reference/methodology-kt-robust.md) · [`systematic-decision-process.md`](reference/systematic-decision-process.md) · [`system-spec.md`](reference/system-spec.md) |
| 使用者與市場 | [`user-journey-map.md`](reference/user-journey-map.md) · [`user-research-synthesis.md`](reference/user-research-synthesis.md) · [`market-sizing.md`](reference/market-sizing.md) · [`competitive-landscape.md`](reference/competitive-landscape.md) · [`stakeholder-brief.md`](reference/stakeholder-brief.md) |
| 風險與合規 | [`assumption-risk-register.md`](reference/assumption-risk-register.md) · [`privacy-compliance-seed.md`](reference/privacy-compliance-seed.md) |
| 第一性原理 | [`first-principles-analysis.md`](reference/first-principles-analysis.md) |
| 對外簡報 | [`presentations/`](reference/presentations/) |

## archive/ 歷史版本

| 文件 | 被取代於 |
|---|---|
| [`wbs-v1-workstream-organization.md`](archive/wbs-v1-workstream-organization.md) | v2（`current/wbs.md`，2026-04-15） |
| [`wbs-addendum-d-to-h.md`](archive/wbs-addendum-d-to-h.md) | 內容併入 `current/wbs.md` Appendix |
| [`superseded/`](archive/superseded/) | 早期 PRD、狀態機、功能規格等前期版本 |

## 文件狀態約定

- **當前即真相**：`current/` 裡的任何文件就是現行事實，不需要版本號比對
- **歷史不刪，只隔離**：取代的版本搬到 `archive/`，不從 git 刪除
- **新人 15 分鐘**：進 `START-HERE/` 三份文件能答出「我們做什麼 / 怎麼做 / 我怎麼貢獻」就算過關
