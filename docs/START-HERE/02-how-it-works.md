# 02 · 系統怎麼運作

> 5 分鐘看懂架構全貌。

## 技術棧

| 層 | 技術 |
|---|---|
| 前端 | React 18 + Vite + TypeScript + shadcn/ui + TanStack Query（19 頁面） |
| 後端 | FastAPI + Python 3.10+ + LangGraph（16 AI 端點、多 Agent 編排） |
| 資料庫 | Supabase PostgreSQL（29 表、RLS、Trigger、RPC） |
| LLM | Anthropic Claude sonnet-4.6（主）+ haiku-4.5（輕量） |
| 輔助 | Tavily Web Search、Docker Compose |

## 關鍵架構決策（看懂這 5 條就懂 80%）

1. **BaaS-First**（ADR-001）：前端用 Supabase JS Client 直連 CRUD。後端只做 AI 編排，**沒有傳統 REST CRUD**。
2. **Server-side guardrails**（ADR-002）：狀態機轉換、Gate 檢查由 PostgreSQL Trigger/RPC 強制。業務邏輯**不在前端**。
3. **Multi-Agent + LangGraph**：7 個 Agent（Analyst / TRIZ Solver / Evaluator / Knowledge / SCAMPER Feedback / TRIZ Critic / Knowledge Writeback）用 StateGraph 編排。
4. **Evidence-first**（ADR-005）：所有 AI 輸出附 `EvidenceReference`（`KB-` / `WEB-` / `DOC-` / `REASONING-` 四種來源標籤）。
5. **雙層狀態機**：工作流層（Define → Decide 8 Steps）× 工件生命週期層（Draft → Reviewed → Verified → Baseline）。

## 資料流（簡化）

```
使用者提交 Brief
    ↓
前端 Supabase Client → 寫入 PostgreSQL
    ↓
前端觸發 AI 端點（FastAPI）
    ↓
LangGraph Orchestrator → 分派 Agent → Claude LLM
    ↓
Agent 輸出（帶 Evidence）→ 寫回 Supabase
    ↓
DB Trigger 檢查 Gate 條件 → 狀態轉換
    ↓
前端 TanStack Query 即時更新
```

## 後端模組邊界

- **Routers**（10 組）：`brief / socratic / cld / anti_anchor / triz / scamper / risk / action / convergence / must`
- **Agents**（7 個）：見上
- **Services**：LLMService（重試/Pydantic 驗證）、Evidence Retrieval（Tavily）、TRIZ Knowledge Base（39 參數/40 原理/76 標準解）

## 前端頁面結構

- **18+ 頁面**，Tab 化組織（Tab ① TRIZ / Tab ② Subsystem / Pre-CAD / Decide）
- **20+ custom hooks** 對應 AI 端點呼叫
- 狀態機視覺化：`@xyflow/react` + `@dagrejs/dagre`

## 想了解更多

- **完整架構（含 C4 圖、Appendix A-E）**：[01-define/E3--architecture-and-design.md](../01-define/E3--architecture-and-design.md)
- **API 規格**：[02-design/E5--api-design-specification.md](../02-design/E5--api-design-specification.md)
- **ADR 全集**：[01-define/adrs/](../01-define/adrs/)
- **下一步**：[03-how-to-contribute.md](03-how-to-contribute.md) 看怎麼動手開發
