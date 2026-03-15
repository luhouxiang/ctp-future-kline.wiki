# CTP 实盘交易查询与手工下单子系统落地方案

## Summary
在现有 `Go 行情/K线/Web` 系统上新增一套独立的 Trader 实盘子系统，首期范围固定为：

- 实盘查询：订单、成交、持仓、资金
- 手工交易：限价下单、撤单
- 回报处理：报单回报、成交回报、撤单回报、拒单回报
- 风控：基础校验 + 资金/持仓约束
- 存储：全量 MySQL 持久化
- 账户模型：单账户运行，但所有接口、表结构、内存索引都按 `account_id` 预留多账户键
- 策略自动交易不纳入 v1；策略层仍只能输出信号，不直接走真实执行

目标架构是：在 `internal/trader` 旁新增独立的交易执行与查询层，由 Go 主进程统一持有 Trader API 会话、查询快照、订单状态机、风险检查和审计；Web 暴露交易 API 与面板；bus 继续用于订单命令/状态事件与 replay 防护。

## Key Changes
### 1. 新增 Trader 交易会话与执行层
新增一个与现有 `md_session/md_spi` 分离的交易子系统，建议形态为 `internal/trade` 或 `internal/execution`。

固定职责：
- 建立并维护 CTP Trader 会话
- 启动时完成：
  - 前置连接
  - 认证
  - 登录
  - 结算单确认
- 提供同步查询入口：
  - `QryOrder`
  - `QryTrade`
  - `QryInvestorPosition`
  - `QryTradingAccount`
- 提供交易指令入口：
  - `ReqOrderInsert`
  - `ReqOrderAction`
- 处理异步回报：
  - `OnRspOrderInsert`
  - `OnErrRtnOrderInsert`
  - `OnRspOrderAction`
  - `OnErrRtnOrderAction`
  - `OnRtnOrder`
  - `OnRtnTrade`

会话模型固定为：
- 单账户单会话运行
- 内部所有实体都带 `account_id`
- `account_id` v1 固定来自配置，可默认设为 `default`

执行入口固定分两层：
- `TradeGateway`
  - 只负责把 Go 请求映射成 CTP 原生报单/撤单调用
- `TradeService`
  - 负责风控、状态机、命令幂等、持久化、查询聚合、事件广播

### 2. 订单/成交/持仓/资金领域模型
新增统一领域模型，不直接把 CTP 原始结构暴露给 Web。

对外固定实体：
- `TradingAccountSnapshot`
  - `account_id`
  - `balance`
  - `available`
  - `margin`
  - `frozen_cash`
  - `commission`
  - `close_profit`
  - `position_profit`
  - `updated_at`
- `PositionSnapshot`
  - `account_id`
  - `symbol`
  - `exchange`
  - `direction`
  - `hedge_flag`
  - `yd_position`
  - `today_position`
  - `position`
  - `open_cost`
  - `position_cost`
  - `use_margin`
  - `updated_at`
- `OrderRecord`
  - `account_id`
  - `command_id`
  - `order_ref`
  - `front_id`
  - `session_id`
  - `exchange_id`
  - `order_sys_id`
  - `symbol`
  - `direction`
  - `offset_flag`
  - `limit_price`
  - `volume_total_original`
  - `volume_traded`
  - `volume_canceled`
  - `order_status`
  - `submit_status`
  - `status_msg`
  - `inserted_at`
  - `updated_at`
- `TradeRecord`
  - `account_id`
  - `trade_id`
  - `order_ref`
  - `order_sys_id`
  - `exchange_id`
  - `symbol`
  - `direction`
  - `offset_flag`
  - `price`
  - `volume`
  - `trade_time`
  - `trading_day`
  - `received_at`

内部状态机固定按“订单主表 + 成交明细表”维护：
- `OrderRecord` 是唯一订单真相表
- `TradeRecord` 只追加、不覆盖
- 持仓和资金快照由查询结果刷新，也允许按成交增量更新内存镜像
- Web 查询默认读 MySQL，最近状态可结合内存缓存补实时性

### 3. 下单与撤单能力
手工交易 v1 只支持限价单与撤单，不支持市价、FAK/FOK、条件单。

下单命令 contract 固定为：
- `account_id`
- `symbol`
- `exchange_id`
- `direction`
- `offset_flag`
- `price_type = limit`
- `limit_price`
- `volume`
- `time_condition = GFD`
- `volume_condition = AV`
- `client_tag`
- `reason = manual`

撤单命令 contract 固定为：
- `account_id`
- `command_id`
- `order_ref`
- `exchange_id`
- `order_sys_id`
- `front_id`
- `session_id`
- `reason = manual_cancel`

命令流固定为：
1. Web 发手工下单/撤单请求
2. `TradeService` 生成 `command_id`
3. 风控校验
4. 校验通过才调用 CTP
5. 无论成功与否都写审计和状态表
6. 异步回报继续更新订单状态并广播

撤单标识规则固定：
- 优先用 `exchange_id + order_sys_id`
- 若尚未拿到 `order_sys_id`，回退 `front_id + session_id + order_ref`
- 重复撤单要幂等拦截

### 4. 风控方案
v1 固定启用“基础风控 + 资金/持仓约束”。

风控检查顺序固定为：
1. replay 上下文阻断
2. Trader 会话在线校验
3. 合约白名单校验
4. 价格/手数/方向/开平参数合法性校验
5. 最大单笔手数限制
6. 账户可用资金检查
7. 平仓量不得超过可平量
8. 净仓/方向限制
9. 重复撤单与终态订单撤单保护

风控配置新增 `trade` 顶层块：
- `trade.enabled`
- `trade.account_id`
- `trade.auto_confirm_settlement`
- `trade.max_order_volume`
- `trade.allowed_symbols`
- `trade.block_strategy_live_order`
- `trade.query_poll_interval_ms`
- `trade.position_sync_interval_ms`

默认策略：
- 策略自动实盘下单在 v1 一律阻断
- 只有 `reason=manual` 的 Web 手工单可以进入真实执行
- replay 模式下任何真实下单/撤单一律阻断

### 5. MySQL 持久化
新增并固定这些表：

- `trade_accounts`
  - 账户配置索引，v1 只用一条
- `trade_account_snapshots`
  - 资金快照历史或最新快照
- `trade_positions`
  - 持仓最新快照
- `trade_orders`
  - 订单主表
- `trade_trades`
  - 成交明细
- `trade_command_audits`
  - 下单/撤单命令审计
- `trade_query_audits`
  - 主动查询记录与异常
- `trade_session_state`
  - front/session/order_ref 序列、登录态、结算确认态

持久化规则固定：
- 订单、成交、撤单、拒单、查询异常全部入库
- 订单按主键/唯一键 upsert
- 成交按 `account_id + trade_id + exchange_id` 去重追加
- 持仓表保存最新快照；若需要历史，另建 `trade_position_snapshots`
- 资金表至少保留最新快照和查询时间

### 6. API 与 WebSocket
新增 API 分组，建议统一走 `/api/trade/*`，不要继续混在策略或 replay 路径下。

固定接口：
- `GET /api/trade/status`
- `GET /api/trade/account`
- `GET /api/trade/positions`
- `GET /api/trade/orders`
- `GET /api/trade/orders/:command_id`
- `GET /api/trade/trades`
- `POST /api/trade/query/refresh`
- `POST /api/trade/orders`
- `POST /api/trade/orders/:command_id/cancel`

WebSocket 事件固定新增：
- `trade_status_update`
- `trade_account_update`
- `trade_position_update`
- `trade_order_update`
- `trade_trade_update`
- `trade_command_audit`

前端固定新增一个“实盘交易”分区：
- Trader 连接状态、结算确认状态
- 资金面板
- 持仓面板
- 订单列表
- 成交列表
- 手工限价下单表单
- 手工撤单入口
- 风控拒绝/柜台拒绝提示
- 最近审计事件

### 7. 与现有 bus / replay / strategy 的边界
边界固定如下：
- 交易命令与订单状态写 bus：
  - `TopicOrderCommand`
  - `TopicOrderStatus`
- replay 继续通过 `order.EnsureReplaySafe` 阻断真实执行
- strategy 子系统保留现状：
  - 只能输出信号/目标仓位
  - v1 不允许调用真实交易 API
- 手工交易入口独立于策略入口，不复用当前 `strategy` API 路径

## Public Interfaces / Types
需要新增或固定的主要接口语义：

- `TradeStatus`
  - Trader 前置、登录、结算确认、最后错误、最后查询时间
- `SubmitOrderRequest`
  - `account_id`, `symbol`, `exchange_id`, `direction`, `offset_flag`, `limit_price`, `volume`
- `CancelOrderRequest`
  - `account_id`, `command_id`, `exchange_id`, `order_sys_id`, `front_id`, `session_id`, `order_ref`
- `OrderCommandAudit`
  - 命令请求、风控结果、CTP 返回、最终订单状态
- `TradeService`
  - `RefreshAccount()`
  - `RefreshPositions()`
  - `RefreshOrders()`
  - `RefreshTrades()`
  - `SubmitOrder()`
  - `CancelOrder()`
- 配置新增 `trade` 顶层块；`ctp` 保持连接柜台基础参数，`trade` 负责执行与风控策略

## Test Plan
必须覆盖以下场景：

- Trader 会话
  - 前置连接、登录、结算确认状态流转
  - 查询超时、断线重连、错误回报不致使进程崩溃
- 查询能力
  - 订单/成交/持仓/资金查询结果能正确映射并落库
  - 查询异常能写审计
- 手工下单
  - 合法限价单能通过风控并生成 CTP 请求
  - 非法价格、非法手数、非白名单合约被拒绝
  - 资金不足、可平不足会被拦截
- 手工撤单
  - 正常撤单成功
  - 已成交/已撤/已拒单重复撤单被幂等拒绝
  - 无 `order_sys_id` 时回退主键撤单路径可用
- 回报处理
  - `OnRtnOrder` 正确推进订单状态
  - `OnRtnTrade` 正确追加成交并更新订单剩余量
  - 拒单回报落订单错误信息和审计
- Replay/安全
  - replay 上下文真实下单被阻断
  - strategy 入口不能调用真实执行
- Web/API
  - 查询接口返回结构稳定
  - 手工下单/撤单 API 可用
  - WebSocket 能推送订单/成交/持仓/资金变化
- 回归
  - 现有行情采集、K 线聚合、replay、策略管理页不因新增 Trader 子系统回归

## Assumptions
- v1 只支持一个真实交易账户运行，但所有表和 API 都保留 `account_id`
- v1 只开放手工限价单与撤单
- v1 全量持久化订单、成交、持仓、资金与审计到 MySQL
- v1 策略自动实盘下单继续禁用
- 结算单确认在 Trader 启动流程中自动完成，不要求前端手动确认
