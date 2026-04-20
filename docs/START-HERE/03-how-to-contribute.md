# 03 · 怎麼開發

> 5 分鐘上手貢獻流程。

## 倉庫結構（只看這些就夠）

```
design-copilot-blueprint/
├── backend/              # FastAPI + LangGraph 後端
│   ├── app/
│   │   ├── routers/     # 16 AI 端點
│   │   ├── agents/      # 7 個 AI Agent
│   │   ├── services/    # LLMService、Evidence、TRIZ KB
│   │   └── tools/       # 矛盾樹、分離原理等規則引擎
│   └── tests/           # pytest（34+ 模組）
│
├── src/                  # React 前端
│   ├── pages/           # 18+ 頁面
│   ├── components/
│   └── hooks/           # 20+ 對應 AI 端點的 hooks
│
├── supabase/migrations/  # SQL migrations 000-010
└── docs/                 # 你在這裡
```

## 動手前先讀

| 場景 | 讀什麼 |
|---|---|
| 加新 API 端點 | [E5 API Spec](../current/api-spec.md) + 對應 module spec |
| 動 AI Agent 邏輯 | [E3 §11 Agent 詳細設計](../current/architecture.md) + [specs/modules/](../current/specs/modules/) |
| 改 DB schema | [ADR-001 BaaS-First](../current/adrs/ADR-001-baas-first-architecture.md) + `supabase/migrations/` |
| 改狀態機 / Gate | [ADR-002 Server-side Logic](../current/adrs/ADR-002-server-side-business-logic.md) |
| 加 LLM 呼叫 | [ADR-003 LLM Hardening](../current/adrs/ADR-003-llm-service-hardening.md) |
| 動前端 | [E5x Frontend Architecture](../current/frontend-architecture.md) |

## 開發流程

1. **開分支**：`git checkout -b <type>/<short-description>`（禁止在 main 或 feature 分支上直接改）
2. **動工前**：看一眼相關 ADR，理解為什麼這樣設計
3. **寫測試**：後端 pytest、前端 Vitest，功能必須附測試
4. **Commit**：Subject 祈使句、< 72 字元；Body 必含 **WHY / WHAT / IMPACT** 三段
5. **PR 前**：測試通過、self-review diff、無 debug 殘留、diff < 400 行
6. **PR Body**：Background / Changes / Impact / Test Plan 四段

## 環境啟動

```bash
# 後端
cd backend
uv sync                                 # 或 pip install -e .
uvicorn app.main:app --reload

# 前端
npm install
npm run dev

# Supabase local（可選）
supabase start
```

## 測試

```bash
# 後端
cd backend && pytest

# 前端
npm run test

# E2E（計畫中，Playwright）
# 關鍵路徑：W17 前完成 smoke 測試
```

## 文件在哪裡

| 你要什麼 | 去哪裡找 |
|---|---|
| 做事會直接用到的規格與流程 | [`current/`](../current/) — PRD、架構、API、ADR、WBS、部署、GA |
| 背景知識、方法論、調研結論 | [`reference/`](../reference/) — TRIZ/SCAMPER/KT、市場、使用者研究、pitch deck |
| 已被取代的歷史版本 | [`archive/`](../archive/) — 除非在做考古，否則不用讀 |

## 想了解更多

- **完整 Workflow Manual**：[`reference/workflow-manual.md`](../reference/workflow-manual.md)
- **Cookbook**：[`reference/development-workflow-cookbook.md`](../reference/development-workflow-cookbook.md)
- **Code Review Guide**：[`current/code-review-guide.md`](../current/code-review-guide.md)
