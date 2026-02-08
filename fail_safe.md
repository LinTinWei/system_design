若 PGOOD timeout 或 FAULT_REG：

RST_N=0

EN_REG=0

log：ERR_PGOOD_TIMEOUT 或 ERR_REG_FAULT

等 500ms 後 retry（最多 3 次）

仍失敗 → 進入 SAFE_MODE（只保留 UART 回報）
