# 開發流程總覽手冊 (Development Workflow Cookbook) — RD Design Copilot

---

**文件版本 (Document Version):** `v1.0`
**最後更新 (Last Updated):** `2026-04-15`
**主要作者 (Lead Author):** RD Copilot Core Team
**狀態 (Status):** `活躍 (Active)`

> 本文件為 VibeCoding 模板 `01_development_workflow_cookbook.md` 的專案落地版，將「規劃 → 設計 → 開發 → 品質部署」四階段映射到本專案 5D 框架。
> 原始模板：[`rd_assistant_design_system/VibeCoding_Workflow_Templates/01_development_workflow_cookbook.md`](../../rd_assistant_design_system/VibeCoding_Workflow_Templates/01_development_workflow_cookbook.md)
> 配套手冊：[`workflow-manual.md`](workflow-manual.md)

---

## 目錄 (Table of Contents)

- [開發流程總覽手冊 (Development Workflow Cookbook)](#開發流程總覽手冊-development-workflow-cookbook)
  - [目錄 (Table of Contents)](#目錄-table-of-contents)
  - [Ⅰ. 核心理念：從商業價值到高品質程式碼](#ⅰ-核心理念從商業價值到高品質程式碼)
  - [Ⅱ. 開發階段與文件產出](#ⅱ-開發階段與文件產出)
    - [**第一階段：規劃 (Planning) - 定義「為何」與「什麼」**](#第一階段規劃-planning---定義為何與什麼)
    - [**第二階段：設計 (Design) - 定義「如何」的藍圖**](#第二階段設計-design---定義如何的藍圖)
    - [**第三階段：開發 (Development) - 精確實現**](#第三階段開發-development---精確實現)
    - [**第四階段：品質與部署 (Quality \& Deployment)**](#第四階段品質與部署-quality--deployment)
  - [Ⅲ. 支援文件](#ⅲ-支援文件)

---

## Ⅰ. 核心理念：從商業價值到高品質程式碼

**目的**：本手冊提供 RD Design Copilot 專案的頂層開發導航，把 BDD/DDD/Clean Architecture/TDD 融入 5D gate 體系。

本專案的「為何 → 什麼 → 如何」對應：
- **為何 (Why)**：解決 RD 在 TRIZ/SCAMPER/KT 方法論上的操作障礙——見 [`project-brief-and-prd`](../current/project-brief-and-prd.md) 與 [`user-journey-map`](../reference/user-journey-map.md)。
- **什麼 (What)**：使用者在 Forward TRIZ / Reverse Anti-Anchor / Pre-CAD 三場景取得可用解——見 [`system-interaction-flow`](../current/system-interaction-flow.md)。
- **如何 (How)**：以 BaaS-first（ADR-001）+ Server-side logic（ADR-002）+ LLM hardening（ADR-003）+ QA/DevOps（ADR-004）實現——見 [`current/adrs/`](../current/adrs/)。

**品質內建原則**：Pre-CAD Gate、MUST Rulebook、Evidence Matrix 三層 review，見 [`current/specs/review-templates/`](../README.md)。

**AI 輔助就緒**：reference/ 驅動 AI Agent（[methodology-scamper-triz](methodology-scamper-triz.md)、[methodology-kt-robust](methodology-kt-robust.md)、[systematic-decision-process](systematic-decision-process.md)、[system-spec](system-spec.md)）。

---

## Ⅱ. 開發階段與文件產出

本專案將 VibeCoding 四階段映射到 5D：Planning = DISCOVER、Design = DEFINE + DESIGN、Development = DEVELOP、Quality & Deployment = DELIVER。

### **第一階段：規劃 (Planning) - 定義「為何」與「什麼」**

**目標**：確保開發方向與 RD 研發方法論與企業用戶需求對齊。對應 5D DISCOVER（TR0–TR1）。

1.  **專案簡報與產品需求 (PRD)** → [`current/project-brief-and-prd.md`](../current/project-brief-and-prd.md) (v3.0, Approved)
    *   **狀態**：TR1 已通過。
    *   **周邊**：[`stakeholder-brief`](../reference/stakeholder-brief.md)、[`competitive-landscape`](../reference/competitive-landscape.md)、[`assumption-risk-register`](../reference/assumption-risk-register.md)、[`market-sizing`](../reference/market-sizing.md)（Draft）、[`user-research-synthesis`](../reference/user-research-synthesis.md)（Draft）、[`privacy-compliance-seed`](../reference/privacy-compliance-seed.md)（Seed）。
    *   **補強項**：market sizing 數據驗證、user research 訪談 — TBD — <owner TBD> by <YYYY-MM-DD TBD>。

2.  **行為驅動情境 (BDD Scenarios)**
    *   **專案落地**：E2E 手測腳本位於 [`current/e2e-manual-scripts/`](../current/e2e-manual-scripts/)。
    *   **Gherkin `.feature` 檔**：TBD — <owner TBD> by <YYYY-MM-DD TBD>（目前以手測腳本與 [`system-interaction-flow`](../current/system-interaction-flow.md) 3 scenarios 代替）。

### **第二階段：設計 (Design) - 定義「如何」的藍圖**

**目標**：把業務需求轉為可擴展技術藍圖。對應 5D DEFINE（TR2–TR3）+ DESIGN（TR4–TR5）。

3.  **架構與設計文檔 (SAD & SDD)** → 整合於 [`current/architecture.md`](../current/architecture.md) (Approved)
    *   **Appendices A–E**（已合併進 E3）：
        *   A · Forward Subsystem Discovery Architecture
        *   B · Forward TRIZ Solver Architecture
        *   C · Reverse Anti-Anchor Architecture
        *   D · State Machine
        *   E · TRIZ → SCAMPER Flow
    *   **SoW**：[`current/statement-of-work.md`](../current/statement-of-work.md) (Approved, TR2 passed)
    *   **架構決策記錄 (ADR)**：[`current/adrs/`](../current/adrs/)
        *   ADR-001 BaaS-First Architecture
        *   ADR-002 Server-Side Business Logic
        *   ADR-003 LLM Service Hardening
        *   ADR-004 QA/DevOps Infrastructure
        *   ADR-005 Scope Expansion
    *   **API 設計規格**：收斂於 [`current/system-design-overview.md`](../current/system-design-overview.md) §2-3 (Active, TR4 passed)
    *   **Schema Codegen Workflow**：[`current/schema-codegen-workflow.md`](../current/schema-codegen-workflow.md)（Pydantic → TS）

4.  **領域 Specs（TR5 進行中 `~`）**
    *   UX：[`current/specs/ux/create-ux-spec`](../current/specs/ux/create-ux-spec.md)（Tab ①–④）
    *   TRIZ：[`specs/triz/triz-layered-drilldown-optimization`](../current/specs/triz/triz-layered-drilldown-optimization.md)（L1/L2/L3）、[`triz-multi-solution-adoption-strategy`](../current/specs/triz/triz-multi-solution-adoption-strategy.md)（M1–M6）
    *   Explore：[`specs/explore/tc-to-multipc-type-alignment`](../current/specs/explore/tc-to-multipc-type-alignment.md)、[`subsystem-persistence-policy`](../current/specs/explore/subsystem-persistence-policy.md)、[`three-tier-tree-review-checklist`](../current/specs/explore/three-tier-tree-review-checklist.md)
    *   Review Templates：[`specs/review-templates/must-rulebook-template`](../current/specs/review-templates/must-rulebook-template.md)、[`pre-cad-review-template`](../current/specs/review-templates/pre-cad-review-template.md)、[`evidence-matrix-risk-register-template`](../current/specs/review-templates/evidence-matrix-risk-register-template.md)

    **待補**：E4 ERD（`current/diagrams/erd.md`）— Planned — TBD — <owner TBD> by <YYYY-MM-DD TBD>。

### **第三階段：開發 (Development) - 精確實現**

**目標**：透過契約設計與 schema codegen 保證模組精確實現。對應 5D DEVELOP（TR6–TR7，尚未啟動 `.`）。

5.  **模組規格與測試**
    *   **模組 Spec 位置**：[`current/specs/triz/`](../README.md) + [`specs/explore/`](../README.md)
    *   **WBS 任務分解（契約式開發的入口）**：
        *   主 WBS（release 軸）[`archive/wbs-v1-workstream-organization.md`](../archive/wbs-v1-workstream-organization.md) — WS-A API 對齊 / WS-B E2E 差距 / WS-C Mock→Live（2026-04-15 統整）
        *   Addendum（feature 軸）[`wbs-addendum-d-to-h`](../archive/wbs-addendum-d-to-h.md) — WS-D..H
            *   [WS-D TRIZ 分層開發](../current/wbs-workstreams/WS-D--triz-layered-drilldown-development.md)
            *   [WS-E 子系統介面](../current/wbs-workstreams/WS-E--subsystem-interface-development.md)
            *   [WS-F TC→多 PC 分解](../current/wbs-workstreams/WS-F--tc-to-multipc-decomposition.md)
            *   [WS-G L3 Su-Field 平行旁路](../current/wbs-workstreams/WS-G--l3-sf-parallel-check.md)
            *   [WS-H Playwright E2E 補測](../current/wbs-workstreams/WS-H--playwright-e2e-followup.md)
    *   **Migrations**：[`current/migrations/`](../README.md)（001 MUST criteria、002 KPI current value、003 evidence entries）
    *   **Gate Review 模板**：GR6 Code Complete / GR7 Integration — Template 狀態，待填寫 — TBD — <owner TBD> by <YYYY-MM-DD TBD>

### **第四階段：品質與部署 (Quality & Deployment)**

**目標**：安全、隱私與生產就緒。對應 5D DELIVER（TR8–TR10）。

6.  **安全與上線檢查清單**
    *   **專案對應**：`current/security-checklist` — **Planned**（尚未建立），種子來源 [`privacy-compliance-seed`](../reference/privacy-compliance-seed.md)
    *   **Owner / Due**：TBD — <owner TBD> by <YYYY-MM-DD TBD>

7.  **部署與運維**
    *   `current/deployment-guide` — Draft
    *   Runbooks：[`current/operations/runbook_pc_decomposition`](../current/operations/runbook_pc_decomposition.md)、[`TRIZ_Layered_Rollout_Runbook`](../current/operations/TRIZ_Layered_Rollout_Runbook.md)
    *   User Manual：[`current/user-manual`](../current/user-manual.md)
    *   GR10 GA Readiness — Template，待填 — TBD — <owner TBD> by <YYYY-MM-DD TBD>

---

## Ⅲ. 支援文件

*   **專案結構指南** → [`current/project-structure-guide.md`](../current/project-structure-guide.md)
*   **目錄入口**：頂層導航見 [`docs/README.md`](../README.md)；三大分區：
    *   [`current/`](../current/) — 做事會用到的規格與流程
    *   [`reference/`](../reference/) — 方法論、調研、背景知識
    *   [`archive/`](../archive/) — 已被取代的歷史版本
*   **Domain Knowledge**（驅動 AI Agent）：見 [`reference/`](../reference/) 裡的 `methodology-*`、`systematic-decision-process`、`system-spec`
*   **Superseded 歷史紀錄**：[`archive/superseded/`](../archive/superseded/)
*   **配套工作流手冊**：[`workflow-manual.md`](workflow-manual.md)

---

**Gate 狀態快照（2026-04-15）**：
```
DISCOVER   DEFINE     DESIGN     DEVELOP    DELIVER
TR0 TR1    TR2 TR3    TR4 TR5    TR6 TR7    TR8 TR9 TR10
 *   *      *   *      *   ~      .   .      ~   ~   .
```
`*` passed | `~` in progress | `.` not started
