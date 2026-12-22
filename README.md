# cb-matrix

每日矩阵名单（前一交易日收盘后生成，供 QMT 矩阵策略每日 09:35 调仓读取）。

- `matrix_latest.json`：最新名单（`date` 字段为矩阵对应交易日）
- `matrix_YYYY-MM-DD.json`：按日存档
- 字段：`{"date", "codes", "names", "count"}`

生成链路：Mac 每日 21:00 工作台 → `review-<date>.md` 共识标的 → 22:00 推送到本仓库。

## 策略代码

QMT 策略代码与说明见：https://github.com/henryforever2022/qmt-strategies

- 矩阵策略：`qmt_strategy_matrix.py`（读取本仓库 `matrix_latest.json`）
- 网格选债策略：`qmt_strategy_grid.py`
