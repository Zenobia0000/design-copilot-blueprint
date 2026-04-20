# Feature-Axis Workstreams（WS-D ~ WS-H）

> 本目錄追蹤 **功能軸** 的 workstream，與主 [`current/wbs.md`](../wbs.md)（release / 0→1 軸）互補。
> 主 WBS 管里程碑（M1–M6）；本目錄管具體 feature 的分解與交付進度。

## 狀態一覽（2026-04-20 對齊後）

| WS | 主題 | 狀態 | 完成度 | Back-compat 風險 |
|----|------|------|--------|------|
| **WS-D** | [TRIZ 分層 Drill-Down](WS-D--triz-layered-drilldown-development.md) | **Active v1.6** · FE 舊 UI 已移除 | 已上線 | 🟡 後端保留 3 條 primitive 路徑 |
| **WS-E** | [子系統介面契約](WS-E--subsystem-interface-development.md) | Draft · 部分進行中 | - | 🟢 無 legacy |
| **WS-F** | [Explore TC→多 PC 分解](WS-F--tc-to-multipc-decomposition.md) | **Partial** · L1 critic + 分解 agent 已實作 | 部分 shipped | 🟡 PC/SF 舊欄位仍在 schema |
| **WS-G** | [L3 Su-Field 平行旁路](WS-G--l3-sf-parallel-check.md) | **Partial** · Legacy 在跑、結構化 L3 未建 | - | 🔴 Legacy `analyze_sufield()` 是唯一解 |
| **WS-H** | [Playwright E2E 補測](WS-H--playwright-e2e-followup.md) | Skeleton · 待排程 | - | 🟢 還沒開始 |

## 技術債總表（待 Step 2 處理）

| 項目 | 所屬 WS | 移除目標版本 | 動作 |
|---|---|---|---|
| `POST /triz/solve` 舊端點 | WS-D | v1.1 加 Deprecation/Sunset header → v1.3 硬移除 | code 改動 |
| `_solve_tc/_pc/_sf` primitive solvers | WS-D | v1.3 | code 改動 |
| `physical_contradiction` / `pc_attribute_*` / `sf_*` schema 欄位 | WS-D, WS-F | v1.2 改 Pydantic `deprecated=True` → v1.3 硬刪 | code 改動 |
| `analyze_sufield()` legacy SF path | WS-G | 先實作 `_solve_sf_structural_check` → 加 feature flag → 才談移除 | code 改動 |

**先決條件**：Tech Lead 拍板 v1.1/1.2/1.3 的具體日期。

## 與主 WBS 的關係

- 主 WBS（[`current/wbs.md`](../wbs.md)）**release 軸**：M1–M6 里程碑
- 本目錄 **功能軸**：具體 feature 的分解實作
- 兩邊**都指向同一份 codebase**；本目錄完成的 feature 會在主 WBS 對應里程碑打勾

## 歷史

v1.0 時此目錄分散於 `docs/02-design/specs/`，2026-04-15 重構時集中至 `docs/01-define/wbs-workstreams/`，2026-04-20 docs 重組後移至目前位置（`docs/current/wbs-workstreams/`）。舊 addendum 索引檔保存在 [`archive/wbs-addendum-d-to-h.md`](../../archive/wbs-addendum-d-to-h.md)。
