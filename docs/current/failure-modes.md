# Failure Modes

> 這個系統會怎麼壞？以及我們知道的單點故障清單。比任何 architecture.md 都重要。

## 已知單點故障（Day-1 就該擔心的）

### F1 · Claude API outage
**風險**：全部 16 AI 端點無法運作。使用者無法做 TRIZ/SCAMPER/Anti-Anchor 分析。
**緩解**：Kill Switch（見 [runbook-oncall.md §1.1](runbook-oncall.md)）→ 切規則引擎模式
**缺口**：目前無多 LLM provider 抽象層。Day 2 應加 OpenAI / Gemini fallback。

### F2 · Supabase 共用實例的 tenant bleed
**風險**：多租戶只靠 Row-Level Security。RLS policy 寫錯 = 跨客戶資料外洩。
**緩解**：每條 RLS policy 必須附 integration test；大客戶提供 self-hosted 選項。
**缺口**：目前無 RLS regression test suite。任何 `supabase/migrations/` 修改都可能破壞 isolation。

### F3 · Anti-Anchor 無限 regenerate 迴圈
**風險**：Anti-Anchor Sprint 設計為「強制產出 ≥3 個差異大的方案」。若 LLM 每次都產出類似答案，可能無限重試 → token 成本爆炸。
**緩解**：backend 層硬限制 `MAX_REGENERATE_ATTEMPTS=5`。超過直接回傳當前最佳 3 個，標記 `quality: low`。
**缺口**：目前限制在程式碼硬編碼，未暴露為 config。

### F4 · LangGraph state machine 死鎖
**風險**：7 Agent 互相 invoke，某條件分支沒設好會永遠等待。
**緩解**：每個 node 設 `timeout_seconds=60`，超時強制 return with `status: timeout`。
**缺口**：超時後的「可恢復性」未定義 —— 使用者會看到什麼？流程能繼續嗎？

### F5 · Prompt 脫敏層缺失
**風險**：使用者 Brief 中含客戶零件號 / PII，全文送進 Anthropic。
**緩解**：**目前沒有脫敏層**。大客戶必須簽 Anthropic DPA 並確認 zero-retention policy。
**缺口**：v1.1 計畫中，尚未實作。

### F6 · Evidence References 幻覺
**風險**：LLM 偽造論文編號、專利號、標準編號。使用者把假證據當真，導致決策錯誤。
**緩解**：Evidence 都必須走 Tavily Web Search 實際驗證（KB-/WEB- 標籤需有 URL），`REASONING-` 標籤要標示「此為推理，非外部來源」。Critic Agent 抽檢。
**缺口**：Critic Agent 的抽檢比例目前 = 100%，成本高。無採樣機制。

## 弱單點（Day-2 該擔心的）

### W1 · Token 成本線性增長 vs 定價固定
**症狀**：完整走完 8 Gate 流程單次約 $5 LLM 成本。若定價 $50/user/month，重度使用者會燒毀毛利。
**緩解**：Prompt Caching（Claude 原生）必開；Agent 結果快取（同 input→同 output）。
**缺口**：Prompt Caching 實裝狀態未驗證；無 per-user token budget 機制。

### W2 · `supabase/migrations/` 無 rollback 腳本
**症狀**：SQL migration 單向前進。寫壞的 RLS / Trigger 要人工 revert + 手動寫 down migration。
**緩解**：每個 migration 都必須配對 `_rollback.sql`。
**缺口**：目前 `migrations/001~010` 都沒有 rollback 配對。

### W3 · 前端 BaaS 直連的 schema drift
**症狀**：Supabase schema 改了，前端 `.ts` types 沒跟著重新生成 → runtime 爆炸。
**緩解**：CI 跑 `supabase gen types typescript` + diff 檢查。
**缺口**：目前 schema codegen 是人工觸發。

### W4 · WBS v1 vs v2 的認知落差
**症狀**：老員工仍用 v1（workstream 組織法）溝通進度，新員工看 v2（0→1 軸）。
**緩解**：已將 v1 放入 `archive/`，`current/wbs.md` = v2 唯一真相。
**缺口**：團隊口語可能仍混用，需要會議宣告正式切換。

### W5 · 無 Staging 環境
**症狀**：RLS / Trigger 變更直上 Production Supabase。
**缺解**：必須有 Staging Supabase 實例 + CI deployment pipeline 走 staging → prod。
**缺口**：目前只有 local dev + production 兩段。

## 已知的「設計上妥協」（不是 bug 是決策）

| 項目 | 現況 | 為什麼 | 何時該重新評估 |
|---|---|---|---|
| 單一 LLM provider | 只用 Claude | 單邊優化，Sonnet-4.6 長 context + JSON mode 領先 | 若 Anthropic 兩次以上 >4h outage |
| BaaS-first 無傳統 REST CRUD | 前端直連 Supabase | ADR-001；加速交付 | 若客戶要求完全 air-gapped 部署 |
| 方法論寫死 | TRIZ/KT/SCAMPER 硬編碼 | v1.0 scope 聚焦 | 若客戶產業不適用（需 Agile 或 Design Thinking） |
| LangGraph orchestration | vs Pydantic AI | 先行選型；ADR-006 正探索 Harness 用 Pydantic AI | v1.1 開始平行跑做對比 |
| v1.0 延後企業 RAG | 只有 Tavily Web Search | 趕 GA | Design Partner 抱怨證據品質時 |

## 尚未被討論的失敗模式（Socratic list）

**請持續補充。每次事件後至少加一條。**

- [ ] 如果使用者上傳 10MB 的 Brief PDF 會怎樣？
- [ ] 如果 Anthropic 改了 sonnet model 的行為（同名不同版本）會怎樣？
- [ ] 如果兩個 RD 同時在同一個 session 編輯 TRIZ 矩陣會怎樣？
- [ ] 如果使用者帳號被盜，session 中的設計資料有多敏感？
- [ ] 如果 `archive/` 的舊 ADR 被誤讀為現行決策會怎樣？

---

**這份文件的維護原則**：每次 incident postmortem 後必須更新。如果 90 天沒更新，代表團隊沒在學習。
