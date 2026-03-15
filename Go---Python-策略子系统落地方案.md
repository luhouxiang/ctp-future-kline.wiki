# Go + Python 策略子系统落地方案

## Summary
在现有 `Go 行情/K线/Web` 基础上，引入一个由 Go 托管启动的 Python gRPC 策略服务，形成：

- Go 主进程：行情订阅、tick/bar 聚合、账户状态、风控、订单执行、订单回报、审计日志、策略编排
- Python 策略服务：策略脚本执行、指标计算、目标仓位输出、回测与参数优化
- Vue 管理页：策略配置、实例开关、实时信号、模拟/实盘状态、回测结果

v1 范围按你锁定的方向执行：
- 通信固定用 gRPC
- Python 输出固定为“目标仓位”
- Go 托管 Python 服务生命周期
- 首期不仅接入策略子系统，还补齐交易执行骨架
- 策略配置入 MySQL，回测产物落文件并在库中登记索引

## Key Changes
### 1. Go 侧新增策略与执行子系统
新增一个独立的策略编排层，挂在现有 runtime 内，而不是塞进 `mdSpi`。

核心职责：
- 订阅内部 tick/bar 事件，向 Python 服务发起 `OnTick` / `OnBar` / `OnReplayBar` / `RunBacktest`
- 维护策略实例状态：已加载、运行中、暂停、错误、最近信号时间、最近目标仓位
- 将 Python 返回的目标仓位交给 Go 的执行层转换成订单意图
- 执行前统一经过 Go 风控：账户可用、合约白名单、最大仓位、单笔限制、频率限制、回放保护
- 执行后统一记录订单命令、订单状态、风控拒绝、策略解释、审计日志

执行骨架按两层实现：
- `execution` 层：真实下单/撤单、报单回报、成交回报、持仓/资金状态维护
- `strategy_runtime` 层：把“目标仓位”映射成调仓计划，不允许 Python 直接触碰交易网关

目标仓位 contract 固定为：
- 输入：策略实例 ID、合约、时间、行情快照、当前仓位、账户快照、运行模式
- 输出：目标净仓、置信度、原因/解释、可选标签
- Go 根据“当前净仓 -> 目标净仓”的差值生成调仓动作

### 2. Python 策略服务与 gRPC 接口
Python 服务由 Go 主进程拉起、探活、重连；默认本机 `127.0.0.1` gRPC，不做远程部署模式。

gRPC v1 固定定义这些接口：
- `Health/Ping`
- `StrategyRegistry/ListStrategies`
- `StrategyRuntime/LoadStrategy`
- `StrategyRuntime/StartInstance`
- `StrategyRuntime/StopInstance`
- `StrategyRuntime/OnTick`
- `StrategyRuntime/OnBar`
- `StrategyRuntime/OnReplayBar`
- `BacktestService/RunBacktest`
- `BacktestService/GetBacktestResult`
- `OptimizerService/RunParameterSweep`

协议约束：
- Python 只返回目标仓位、解释和指标快照
- 禁止 Python 发起下单、撤单、风控绕过、账户写操作
- 回测与实时共用同一策略 API 和同一份参数模型，禁止维护两套策略入口
- 策略脚本加载失败、超时、panic、gRPC 断连都只影响对应实例，不允许拖死 Go 主进程

Python 运行模型固定为：
- 一个 Python 服务进程，内部可加载多策略实例
- 每个实例绑定一个策略脚本 + 参数 + 合约集合 + 模式（实时/回放/回测）
- Go 负责实例生命周期和健康状态，不在 v1 做多 Python worker 池

### 3. 配置、存储与审计
配置新增一组 `strategy` 顶层配置，而不是塞进 `ctp`：

- `strategy.enabled`
- `strategy.grpc_addr`
- `strategy.auto_start`
- `strategy.python_entry`
- `strategy.python_workdir`
- `strategy.healthcheck_interval_ms`
- `strategy.request_timeout_ms`
- `strategy.backtest_output_dir`

MySQL 持久化固定新增这些实体：
- `strategy_definitions`
  - 策略代码标识、显示名、入口脚本、版本、默认参数 schema
- `strategy_instances`
  - 实例 ID、策略定义、运行模式、启停状态、绑定账户、绑定合约、参数、目标 timeframe
- `strategy_signals`
  - 每次策略输出的目标仓位、解释、触发时间、来源 bar/tick、模式
- `strategy_runs`
  - 实时/回放/回测任务记录、开始结束时间、状态、错误
- `order_audit_logs`
  - 策略输出、风控结果、生成订单意图、最终下单结果、回报摘要

混合存储规则固定为：
- 策略配置、实例、运行记录、信号摘要、审计索引入 MySQL
- 回测明细结果、权益曲线、逐笔成交明细、参数扫描产物落文件
- MySQL 只保存回测元数据和文件路径，不保存大体积回测明细 blob

### 4. Web 管理页与 API
当前前端是单页控制台，v1 继续沿用单页结构，在现有界面中新增“策略管理”分区，不先做前端路由系统重构。

新增 API 分组：
- `GET /api/strategy/status`
- `GET /api/strategy/definitions`
- `GET /api/strategy/instances`
- `POST /api/strategy/instances`
- `PUT /api/strategy/instances/:id`
- `POST /api/strategy/instances/:id/start`
- `POST /api/strategy/instances/:id/stop`
- `GET /api/strategy/signals`
- `POST /api/strategy/backtests`
- `GET /api/strategy/backtests`
- `GET /api/strategy/backtests/:id`
- `POST /api/strategy/optimize`
- `GET /api/orders/status`
- `GET /api/orders/audit`

WebSocket 新增事件：
- `strategy_status_update`
- `strategy_signal`
- `strategy_backtest_progress`
- `strategy_backtest_done`
- `order_audit_update`

前端页面内容固定包含：
- 策略开关与实例列表
- 参数编辑
- 绑定合约/周期/账户
- 实时目标仓位、最近信号解释、最近风控拒绝原因
- 回测任务提交、进度、结果列表、结果详情入口
- 模拟/实盘执行状态面板

## Public Interfaces / Types
需要新增或固定的对外接口语义：

- gRPC `SignalDecision`
  - `instance_id`
  - `symbol`
  - `event_time`
  - `target_position`
  - `confidence`
  - `reason`
  - `metrics`
- Go 内部 `StrategyInstance`
  - 策略定义、实例参数、运行模式、状态、订阅标的、绑定账户
- Go 内部 `ExecutionPlan`
  - 当前仓位、目标仓位、计划买卖量、风控结果、生成订单命令
- Go 内部 `OrderAuditRecord`
  - 策略信号、风控判定、执行计划、报单结果、成交回报摘要
- 配置新增 `strategy` 顶层块；`ctp` 保持只负责柜台与行情

## Test Plan
必须覆盖以下场景：

- gRPC 与进程管理
  - Go 能拉起 Python 服务、探活、异常退出后标记错误
  - Python 超时/断连不会拖死 Go runtime
- 策略运行
  - `OnBar` 输入相同数据时，实时与 replay 输出一致
  - Python 输出目标仓位后，Go 正确生成调仓计划
  - Python 无法直接触发下单接口
- 交易执行骨架
  - 风控通过时生成订单命令
  - 风控拒绝时只落审计，不下单
  - replay 模式默认阻断真实下单
- 存储
  - 策略配置入库
  - 回测结果文件落盘且数据库索引可查询
  - 审计日志可按实例、时间、合约检索
- Web/API
  - 策略实例增删改查
  - 启停实例
  - 回测任务提交与进度刷新
  - 实时信号和审计事件能通过 WebSocket 推送
- 回归
  - 现有行情采集、K 线聚合、replay、图表查询不因策略子系统接入而回归

## Assumptions
- v1 默认单机部署，Python 服务只支持 Go 托管启动，不额外支持外部独立部署模式
- Python 策略服务只输出目标仓位，不输出订单对象
- 真实交易执行骨架纳入 v1，但策略层始终不直接访问 CTP trader API
- 前端继续基于当前单页控制台扩展，不先引入新的前端路由/微前端结构
- 回测和实时使用同一策略入口与参数模型，避免两套实现漂移
