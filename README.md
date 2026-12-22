# cb-matrix

每日矩阵名单（前一交易日收盘后生成，供 QMT 每日 09:35 调仓读取）。

- matrix_latest.json：最新名单（date 字段为矩阵对应交易日）
- matrix_YYYY-MM-DD.json：按日存档

字段：`{"date","codes","names","count"}`。
