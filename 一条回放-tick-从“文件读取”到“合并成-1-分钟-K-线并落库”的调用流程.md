## 主流程

1. 读取 tick 文件
在 [tick_csv.go (line 55)](https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/luhou/.vscode/extensions/openai.chatgpt-26.304.20706-win32-x64/webview/#) 的 runTickDir(...)。
它会先调用 [tick_csv.go (line 141)](https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/luhou/.vscode/extensions/openai.chatgpt-26.304.20706-win32-x64/webview/#) 的 loadTickCSVEvents(...)，扫描 tick_dir 下所有 CSV。

2. 逐行解析成回放事件
每个文件在 [tick_csv.go (line 209)](https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/luhou/.vscode/extensions/openai.chatgpt-26.304.20706-win32-x64/webview/#) 的 loadTickCSVFile(...) 中读取。
每一行通过 [tick_csv.go (line 309)](https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/luhou/.vscode/extensions/openai.chatgpt-26.304.20706-win32-x64/webview/#) 的 parseTickCSVRecord(...) 解析成 tickPayload，再包装成 bus.BusEvent。

3. 回放服务逐条分发
runTickDir(...) 里对 result.Events 做循环，在 [tick_csv.go (line 106)](https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/luhou/.vscode/extensions/openai.chatgpt-26.304.20706-win32-x64/webview/#) 调用 s.dispatch(ctx, replayEvent)。
真正分发逻辑在 [service.go (line 317)](https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/luhou/.vscode/extensions/openai.chatgpt-26.304.20706-win32-x64/webview/#) 的 dispatch(...)。

4. 分发给 replay sink
consumer 注册发生在 [server.go (line 98)](https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/luhou/.vscode/extensions/openai.chatgpt-26.304.20706-win32-x64/webview/#)。
这里把 trader.replay_sink 注册到 replay service，所以 tick 会进入 [replay_sink.go (line 37)](https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/luhou/.vscode/extensions/openai.chatgpt-26.304.20706-win32-x64/webview/#) 的 ConsumeBusEvent(...)。

5. 反序列化并交给 mdSpi
ConsumeBusEvent(...) 先把 ev.Payload 反序列化成 tickEvent，然后在 [replay_sink.go (line 63)](https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/luhou/.vscode/extensions/openai.chatgpt-26.304.20706-win32-x64/webview/#) 调用 s.spi.ProcessReplayTick(tick)。

6. 进入统一 tick 处理逻辑
[md_spi.go (line 273)](https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/luhou/.vscode/extensions/openai.chatgpt-26.304.20706-win32-x64/webview/#) 的 ProcessReplayTick(...) 会转调到 [md_spi.go (line 292)](https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/luhou/.vscode/extensions/openai.chatgpt-26.304.20706-win32-x64/webview/#) 的 processTick(...)。

* 这里完成核心处理：
> 解析时间 resolveTickTimes(...)
> 过滤非法价格
> 重复 tick 去重
> 计算增量成交量
> 聚合到当前分钟 bar
> 聚合与落库

7. 当前分钟 bar 初始化或更新
在 [md_spi.go (line 424)](https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/luhou/.vscode/extensions/openai.chatgpt-26.304.20706-win32-x64/webview/#) 开始：

8. 如果该合约还没有分钟状态，创建第一根 bar
如果还是同一分钟，更新 High/Low/Close/Volume/OpenInterest
如果分钟切换，先封口上一根 bar，再创建新分钟 bar
分钟切换时落库
当检测到分钟变化，在 [md_spi.go (line 446)](https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/luhou/.vscode/extensions/openai.chatgpt-26.304.20706-win32-x64/webview/#) 调用 flushEndedBar(...)。
flushEndedBar(...) 在 [md_spi.go (line 589)](https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/luhou/.vscode/extensions/openai.chatgpt-26.304.20706-win32-x64/webview/#)。

9. 真正写入数据库
在 flushEndedBar(...) 里，先调用 [md_spi.go (line 590)](https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/luhou/.vscode/extensions/openai.chatgpt-26.304.20706-win32-x64/webview/#) 的 p.store.UpsertMinuteBar(endedBar)。
这就是 1 分钟 K 线落库入口。store 的实现是 [kline_store.go](https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/luhou/.vscode/extensions/openai.chatgpt-26.304.20706-win32-x64/webview/#)。

10. 落库后触发多周期重建
同一个 flushEndedBar(...) 里，紧接着调用 [md_spi.go (line 593)](https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/luhou/.vscode/extensions/openai.chatgpt-26.304.20706-win32-x64/webview/#) 的 mmkline.RebuildAndUpsert(...)，把该合约相关多周期数据一起更新。

11. 回放结束时补落最后一根未封口 bar
回放任务结束后，hook 会调用 [replay_sink.go (line 47)](https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/luhou/.vscode/extensions/openai.chatgpt-26.304.20706-win32-x64/webview/#) 的 OnTaskFinished(...)，再执行 [replay_sink.go (line 55)](https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/luhou/.vscode/extensions/openai.chatgpt-26.304.20706-win32-x64/webview/#) 的 s.spi.Flush()。
Flush() 在 [md_spi.go (line 553)](https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/luhou/.vscode/extensions/openai.chatgpt-26.304.20706-win32-x64/webview/#)，它会把各合约最后一根还没因分钟切换而落库的 bar 强制写入数据库。

一句话概括
链路就是：

tick CSV -> parseTickCSVRecord -> BusEvent -> replay.dispatch -> ReplaySink.ConsumeBusEvent -> mdSpi.ProcessReplayTick/processTick -> 分钟聚合 -> UpsertMinuteBar -> mmkline.RebuildAndUpsert -> Flush补尾