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
| 加新 API 端點 | [E5 API Spec](../02-design/E5--api-design-specification.md) + 對應 module spec |
| 動 AI Agent 邏輯 | [E3 §11 Agent 詳細設計](../01-define/E3--architecture-and-design.md) + [specs/modules/](../02-design/specs/modules/) |
| 改 DB schema | [ADR-001 BaaS-First](../01-define/adrs/ADR-001-baas-first-architecture.md) + `supabase/migrations/` |
| 改狀態機 / Gate | [ADR-002 Server-side Logic](../01-define/adrs/ADR-002-server-side-business-logic.md) |
| 加 LLM 呼叫 | [ADR-003 LLM Hardening](../01-define/adrs/ADR-003-llm-service-hardening.md) |
| 動前端 | [E5x Frontend Architecture](../02-design/E5x--frontend-architecture.md) |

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

## 5D 階段對照

| 5D | 你在這階段會碰到的文件 |
|---|---|
| DISCOVER | [`00-discover/`](../00-discover/_MOC.md) — PRD、使用者研究 |
| DEFINE | [`01-define/`](../01-define/_MOC.md) — 架構、SoW、ADR、WBS |
| DESIGN | [`02-design/`](../02-design/_MOC.md) — API Spec、Module Spec、BDD |
| DEVELOP | [`03-develop/`](../03-develop/_MOC.md) — Code Complete、Integration |
| DELIVER | [`04-deliver/`](../04-deliver/_MOC.md) — Security、Deployment、GA |

## 想了解更多

- **完整 Workflow Manual**：[`_domain-knowledge/VC00--workflow-manual.md`](../_domain-knowledge/VC00--workflow-manual.md)
- **Cookbook**：[`_domain-knowledge/VC01--development-workflow-cookbook.md`](../_domain-knowledge/VC01--development-workflow-cookbook.md)
- **Code Review Guide**：[`03-develop/GR6x--code-review-guide.md`](../03-develop/GR6x--code-review-guide.md)
