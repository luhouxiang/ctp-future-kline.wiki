# K 线时间语义统一整改计划

## Summary
统一修正 1m K 线的时间语义：

- `DataTime` 和 `AdjustedTime` 的时间部分保持一致，都是“原始桶分钟 + 1 分钟”的标签时间。
- 二者唯一差别是日期：
  - `DataTime` 的日期取 `TradingDay`
  - `AdjustedTime` 的日期取实际发生日
- 全部交易时段都使用同一套“按时段首尾边界吞并 + 标签分钟后移一格”的规则。
- 前端显示继续用 `DataTime`。
- 取数、排序、去重继续用 `AdjustedTime`。
- `Volume` 规则修正为：本桶最后一笔成交量减上一有效桶最后一笔成交量。
- 历史数据不自动回灌，只修未来生成逻辑，并用 `e:\tick数据.csv` 做验证。

## Key Changes
### 1. 固定 1m 时间映射规则
新增统一的会话分钟映射逻辑，供实时、回放、导入、L9、多周期聚合共用。

规则固定为：

- 先按 tick 的原始分钟落到“原始桶分钟”。
- 再把该桶映射成“标签分钟 = 原始桶分钟 + 1 分钟”。
- 每个交易时段都做首尾边界吞并：
  - 时段开始前的少量 tick 归入该时段第一根 K 线
  - 时段开始分钟本身也归入第一根 K 线
  - 时段结束分钟前一桶归入最后一根 K 线
  - 时段结束分钟本身也归入最后一根 K 线
- 输出两个时间：
  - `DataTime = TradingDay 日期 + 标签分钟`
  - `AdjustedTime = 实际交易日期 + 标签分钟`

### 2. 改造 tick -> 1m 聚合链路
在 [internal/trader/md_spi.go](/e:/work/go/ctp-future-kline/internal/trader/md_spi.go) 中把当前分钟归属逻辑改为会话驱动的标签分钟逻辑。

实现要求：

- 每个 tick 先计算：
  - `actual_bucket_day`
  - `trading_day`
  - `label_hhmm`
- bar 落库字段固定为：
  - `DataTime = trading_day + label_hhmm`
  - `AdjustedTime = actual_bucket_day + label_hhmm`
- 聚合主键继续围绕 `AdjustedTime` 建立。
- OHLC / 持仓规则固定为：
  - `Open` = 桶内第一笔价格
  - `High` = 桶内最高价
  - `Low` = 桶内最低价
  - `Close` = 桶内最后一笔价格
  - `OpenInterest` = 桶内最后一笔持仓量
- `Volume` 规则固定为：
  - `Volume = 本桶最后一笔成交量 - 上一有效桶最后一笔成交量`
  - 这里的“成交量”指 tick 的 `volume` 字段当前值，不使用桶内增量累加
  - 若没有上一有效桶基准，则该桶 `Volume = 0`
  - 若出现回退或异常负值，按数据异常处理并记录日志，默认不写负数
- replay 路径与实时路径必须共用同一套映射逻辑，不允许 replay 再走特殊分支。

### 3. 同步修正查询、显示和多周期聚合
保证整个系统对两种时间字段的语义一致。

- [internal/klinequery/service.go](/e:/work/go/ctp-future-kline/internal/klinequery/service.go)
  - 查询过滤、排序、游标继续使用 `AdjustedTime`
  - 对外返回同时保留 `data_time` 和 `adjusted_time`
- [web/src/chart/PriceChartPane.vue](/e:/work/go/ctp-future-kline/web/src/chart/PriceChartPane.vue)
  - 所有显示、十字光标、时间轴、覆盖层继续显示 `data_time`
  - 分页、加载更多、去重键继续使用 `adjusted_time`
- [internal/klinequery/aggregator.go](/e:/work/go/ctp-future-kline/internal/klinequery/aggregator.go)
  - 多周期聚合继续按 `DataTime` 分桶
  - 禁止再次做额外分钟偏移
- `L9/mm` 重建链路必须消费新的 1m 时间语义，不再自行偏移时间，也不重算 `Volume` 语义。

### 4. 增加原始 tick CSV 验证入口
新增一个专门的验证命令，而不是依赖当前带 `adjusted_tick_time` 的 replay CSV 格式。

要求：

- 新增一个验证命令，例如 `cmd/validate_tick_bars`
- 输入：
  - 原始 tick CSV 路径
  - 品种或会话定义
  - 目标时间段
- 输出：
  - 按新算法生成的 1m K 线
  - 指定分钟样本明细
  - 如提供数据库连接，则输出与现有 1m 的 diff
- 验证命令必须复用正式聚合逻辑

用 `e:\tick数据.csv` 的固定验证项：

- `21:13:00` 到 `21:13:59` 这一桶生成结果应为：
  - `DataTime = 2026-03-11 21:14:00`
  - `AdjustedTime = 2026-03-10 21:14:00`
  - `Open = 22847`
  - `High = 22863`
  - `Low = 22839`
  - `Close = 22863`
  - `OpenInterest` = 该桶最后一笔持仓量
  - `Volume = 该桶最后一笔成交量 - 上一有效桶最后一笔成交量`
- 另补 3 类样本：
  - 会话第一根
  - 会话最后一根
  - 跨午夜样本

## Public Interfaces / Types
需要统一的类型语义如下：

- `minuteBar`
  - `MinuteTime` 语义调整为标签分钟时间，和 `DataTime` 一致
  - `AdjustedTime` 语义为实际交易日期下的标签分钟
  - `Volume` 语义为“相对上一有效桶最后一笔成交量的差值”
- `KlineBar`
  - `data_time` = `TradingDay` 日期下的标签分钟
  - `adjusted_time` = 实际交易日期下的同一标签分钟

## Test Plan
必须补齐以下验证：

- 单元测试
  - 普通分钟：`21:13:xx` -> 标签时间 `21:14`
  - 开盘边界：时段开始前碎 tick 和开始分钟归第一根
  - 收盘边界：时段结束分钟归最后一根
  - 白盘与夜盘都适用同一规则
  - 跨午夜时：
    - `DataTime` 日期取 `TradingDay`
    - `AdjustedTime` 日期取实际交易日期
    - 二者时间部分一致
- 聚合测试
  - OHLC、`Volume`、`OpenInterest` 按你定义的规则验证
  - `Volume` 明确验证“最后一笔成交量差值”，不是桶内增量求和
  - replay 与实时输入同一批 tick 时产出完全一致
- 查询/前端测试
  - API 返回中 `data_time` 和 `adjusted_time` 同时正确
  - 前端显示 `data_time`
  - 排序、去重、翻页继续按 `adjusted_time`
- 上传文件验证
  - 用 `e:\tick数据.csv` 生成验证报告
  - 至少输出普通分钟、首根、末根、跨午夜四类样本
  - 明确列出新旧结果差异字段

## Assumptions
- 这次规则适用于全部交易时段，不只夜盘。
- `DataTime` 与 `AdjustedTime` 的时间部分完全一致，都是标签分钟。
- 两者唯一差别是日期来源不同。
- 前端继续显示 `DataTime`，不新增第三个显示时间字段。
- 历史已落库数据本次不自动回灌，只修未来数据。
- 原始 tick CSV 验证通过新增验证命令完成，不强行兼容到现有 replay CSV 格式。



# Tick 输入链路统一重构计划

## Summary
把 tick 输入链路统一成“只传原始交易字段 + `ReceivedAt`”，不再在 tick 数据中存 `local_service_time` 和 `adjusted_tick_time`。

整改后的固定语义：

- `ReceivedAt` 是唯一保留的本地服务器接收时间。
  - 实时行情：在进入处理链路时按当前逻辑使用 `time.Now()` 生成。
  - 本地模拟/回放：直接使用 tick 数据中的 `ReceivedAt`。
  - 这两个时间语义必须完全一致；回放里的 `ReceivedAt` 就是当时实时链路里的 `time.Now()`。
- `adjusted_tick_time` 不再落盘、不再出现在 tick CSV、不再作为 replay payload 字段。
- `local_service_time` 不再落盘、不再出现在 tick CSV、不再出现在内部 tick 结构中。
- 1 分钟聚合所需的业务时间全部在 `mdSpi.processTick` 内根据 `trading_day/action_day/update_time/update_millisec` 现算。
- replay 的事件排序与推进时间统一使用 `ReceivedAt`。
- 旧格式 tick CSV 不兼容；本次只支持新格式。

## Key Changes
### 1. 收缩 tick 输入契约
统一内部 tick 输入结构，只保留原始行情字段和 `ReceivedAt`。

需要修改的契约：

- `tickEvent`
  - 删除 `LocalServiceTime`
  - 删除 `AdjustedTickTime`
  - 保留 `ReceivedAt`
- `tickInputData`
  - 删除 `LocalServiceTime`
  - 删除 `AdjustedTickTime`
  - 保留 `ReceivedAt`
- 相关注释、导出类型、测试辅助都同步更新，避免继续出现“录制时预计算业务时间”的语义。

实现要求：

- `OnRtnDepthMarketData` 进入实时链路时，直接把当前本地时间写入 `ReceivedAt`
- `ProcessReplayTick` 直接使用传入的 `ev.ReceivedAt`
- `processTick` 只从 `ReceivedAt` 取得接收时间
  - 实时链路若未显式传入，继续按当前逻辑兜底 `time.Now()`
  - replay 链路不再做任何 `ReceivedAt` 回退或替换
- `adjustedTickTime` 始终在 `resolveTickTimes` / `parseTickTimesWithMillis` 里计算，不允许由外部注入

### 2. 重构 tick CSV 录制与回放格式
把 tick CSV 变成只承载原始行情 + `received_at` 的新格式。

新格式表头固定为：

- `received_at`
- `instrument_id`
- `exchange_id`
- `trading_day`
- `action_day`
- `update_time`
- `last_price`
- `volume`
- `open_interest`
- `settlement_price`
- `bid_price1`
- `ask_price1`
- `update_millisec`

需要修改的行为：

- [internal/trader/tick_csv_recorder.go](/e:/work/go/ctp-future-kline/internal/trader/tick_csv_recorder.go)
  - 删除 `adjusted_tick_time` 列
  - 删除 `local_service_time` 列
  - 只写新格式 CSV
- [internal/replay/tick_csv.go](/e:/work/go/ctp-future-kline/internal/replay/tick_csv.go)
  - `tickPayload` 删除 `LocalServiceTime` 和 `AdjustedTickTime`
  - `parseTickCSVRecord` 只解析新格式
  - 不再兼容旧 CSV 的附加列
  - `OccurredAt` / `ProducedAt` / `tickCSVEvent.Time` 全部使用 `payload.ReceivedAt`
- replay 读取时不再依赖 `adjusted_tick_time` 做排序或推进

### 3. 统一业务时间计算入口
把“业务时间修正”和“标签分钟/AdjustedTime 计算”完全收敛到 `mdSpi` 聚合入口。

要求：

- `processTick` 中调用 `resolveTickTimes(...)` 时，输入只来自：
  - `trading_day`
  - `action_day`
  - `update_time`
  - `update_millisec`
  - 品种会话配置
  - 交易日历
- `resolveTickTimes` 不再保留“如果传了 `AdjustedTickTime` 就走回放特例”的分支
- replay 与实时路径必须走完全相同的时间推导代码
- 漂移检测继续比较：
  - `ReceivedAt`
  - 内部现算出来的 `adjustedTickTime`
- `onTick` 观察回调、日志字段、ReplaySink 日志都不再提及 `local_service_time` / `adjusted_tick_time`

### 4. 同步修正测试、验证和文档
所有依赖旧 tick 契约的测试与说明都要统一到新模型。

需要覆盖：

- `tests/internal/trader/md_spi_test.go`
  - 构造 replay tick 时只传 `ReceivedAt`
  - 不再传 `AdjustedTickTime`
  - 断言聚合结果由系统内部现算
- `tests/internal/replay/service_test.go`
  - tick CSV 样本改成新表头与新列顺序
  - 回放顺序断言按 `received_at`
- README 或相关接口说明
  - replay/tick CSV 格式说明改成新格式
  - 明确说明：`adjusted_tick_time` 不再存储，而是在聚合时计算
- 若 `cmd/validate_tick_bars` 需要消费录制出来的 tick CSV，则确认它能读取新格式；若它只读原始行情 CSV，则无需改契约，只补说明

## Test Plan
必须完成以下验证：

- 结构与格式
  - tick recorder 产出的 CSV 表头不再包含 `adjusted_tick_time` / `local_service_time`
  - replay parser 对新格式可正常解析
  - replay parser 对旧格式直接报格式错误，不做兼容
- 处理链路一致性
  - 实时路径和 replay 路径对同一组 tick 产出相同的 1m K 线
  - `ReceivedAt` 作为 replay 推进时间时，事件顺序稳定
- 时间计算
  - `adjusted_tick_time` 不从外部输入读取，全部由 `resolveTickTimes` 内部计算
  - 漂移检测仍然可用，且比较对象是 `ReceivedAt` vs 内部现算业务时间
- 回归验证
  - 现有 `DataTime` / `AdjustedTime` 标签分钟规则不被这次契约收缩破坏
  - 用上传的 `e:\tick数据.csv` 再跑一遍验证命令，确认 1m 聚合结果不变

## Assumptions
- 不兼容旧 tick CSV；只支持新格式。
- replay 的排序与推进时间统一使用 `ReceivedAt`。
- `ReceivedAt` 是 tick 录制与回放中唯一保留的本地时间字段。
- `adjusted_tick_time` 只允许作为聚合过程中的内部计算结果存在，不落盘、不入 CSV、不入 replay payload。
- `local_service_time` 完全移除，不保留兼容字段。

