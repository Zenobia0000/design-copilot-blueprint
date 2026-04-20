# On-Call Runbook

> 半夜三點 server 壞掉時看這份。不是時候看別的。

## 0. 先做這 3 件事（5 分鐘內）

1. **看狀態**：打開 Anthropic status page、Supabase status page、Tavily status page
2. **看日誌**：`backend/logs/` 或部署平台日誌，抓最近 5 分鐘 `ERROR` / `CRITICAL`
3. **判斷分級**：
   - 🔴 **P0**：全站 down、資料丟失、安全事件 → 立刻執行緊急降級（§1）
   - 🟡 **P1**：部分功能壞、延遲爆高、AI 端點 5xx → 執行功能降級（§2）
   - 🟢 **P2**：單一使用者回報、非即時功能 → 記票、明天處理

## 1. 緊急降級（P0）

### 1.1 LLM 服務全掛（Anthropic outage）

**症狀**：AI 端點全部 5xx，logs 出現 `AnthropicAPIError` / `RateLimitError`

**動作**：
```bash
# 切到規則引擎模式（不呼叫 LLM）
export LLM_KILL_SWITCH=true
systemctl restart rd-copilot-backend   # 或 docker-compose restart backend
```

**驗證**：`GET /api/v1/health` 回 `{"llm_mode": "rule_engine_only"}`

**使用者影響**：TRIZ/SCAMPER/KT 的 AI 語意層關閉，仍可用純規則匹配（39 矩陣 / 40 原理 lookup）。Anti-Anchor 會完全無法使用。

### 1.2 Supabase 寫入壞掉（RLS / Trigger bug）

**症狀**：使用者說「按存檔沒反應」，logs 出現 `PGRST204` / `permission denied for table`

**動作**：
```bash
# 切到唯讀模式，避免資料寫髒
curl -X POST $SUPABASE_URL/rest/v1/rpc/enable_read_only_mode \
  -H "apikey: $SUPABASE_SERVICE_ROLE_KEY"
```

**驗證**：前端顯示維護中 banner（透過 Supabase `system_status` 表控制）

**復原**：查 `migrations/` 最近 commits，可能某條 Trigger / RLS policy 誤傷正常路徑。`git revert` 該 migration → `supabase db push`。

### 1.3 Token 成本爆炸（燒錢警報）

**症狀**：Anthropic billing alert、單小時 token 超過預算 3x

**動作**：
```bash
# 停掉耗 token 最多的 Agent（通常是 Analyst 或 TRIZ Solver）
# 透過環境變數關掉特定 Agent
export DISABLE_AGENTS="analyst,triz_solver"
systemctl restart rd-copilot-backend
```

**徹查**：查 `backend/app/observability/metrics.py` 的 token counter，找是哪個使用者的某個流程失控（通常是 Anti-Anchor 無限 regenerate）。

## 2. 功能降級（P1）

| 症狀 | 降級動作 |
|---|---|
| 特定 AI 端點高延遲 | 把該端點的 LLM 從 sonnet-4.6 切 haiku-4.5：改 `backend/app/services/llm_service.py:DEFAULT_MODEL` |
| 前端 BaaS 直連慢 | 檢查 Supabase dashboard 是否有 connection pool 耗盡，升級 plan 或 restart |
| Tavily Web Search 失敗 | 設 `TAVILY_ENABLED=false`，證據檢索降級為純 KB |

## 3. 常用診斷指令

```bash
# 看最近 100 筆 LLM 呼叫的 token / latency
python -m backend.scripts.query_llm_metrics --last=100

# 檢查 LangGraph state machine 是否卡死
curl $API_URL/api/v1/debug/langgraph-state?session_id=XXX

# Supabase 連線測試
supabase status

# 壓力測試單一端點（回歸用）
cd backend && pytest tests/test_health.py -v
```

## 4. 聯絡鏈

| 事件 | 誰負責 | 備用 |
|---|---|---|
| LLM / AI 流程 | TBD Backend Lead | Tech Lead |
| 資料庫 / RLS | TBD DB Owner | Tech Lead |
| 前端 / UX | TBD Frontend Lead | Tech Lead |
| 客戶溝通 | TBD Customer Success | PM |
| 法遵 / 資安事件 | TBD Security | 外部法務 |

> Owner TBD — 上線前需 fill in by 2026-04-16

## 5. 事件回報

事件處理完後 24h 內寫 incident postmortem，格式：
- 發生時間 / 偵測時間 / 復原時間
- 根因（技術層 + 流程層）
- 影響範圍（多少使用者 / 多少資料）
- 預防措施（code change / monitoring / process）

放在 `docs/archive/incidents/YYYY-MM-DD-xxx.md`（資料夾尚未建立，發生第一起時再建）。
