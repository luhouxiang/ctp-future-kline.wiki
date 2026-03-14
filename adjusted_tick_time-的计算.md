adjusted_tick_time 的计算分两种情况。

回放数据里已经有 AdjustedTickTime
在回放链路中，CSV 每行会直接读出这个字段，在 [tick_csv.go (line 318)](https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/luhou/.vscode/extensions/openai.chatgpt-26.304.20706-win32-x64/webview/#) 解析。
随后它被放进 tickPayload.AdjustedTickTime，再一路传到 [md_spi.go (line 516)](https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/luhou/.vscode/extensions/openai.chatgpt-26.304.20706-win32-x64/webview/#) 的 resolveTickTimes(...)。
如果这个值非空，代码直接使用它，不再重新计算：

[md_spi.go (line 517)](https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/luhou/.vscode/extensions/openai.chatgpt-26.304.20706-win32-x64/webview/#)
这里会返回：

minute = AdjustedTickTime.Truncate(time.Minute)
adjustedTime = minute
adjustedTickTime = 原始 AdjustedTickTime
也就是说，回放时 adjusted_tick_time 通常是“录制时就已经算好的值”。

实时行情没有 AdjustedTickTime
实时 CTP 回调走 [md_spi.go (line 252)](https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/luhou/.vscode/extensions/openai.chatgpt-26.304.20706-win32-x64/webview/#) 的 OnRtnDepthMarketData(...)，这里并不会传入 AdjustedTickTime。
这时 resolveTickTimes(...) 会调用 [md_spi.go (line 626)](https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/luhou/.vscode/extensions/openai.chatgpt-26.304.20706-win32-x64/webview/#) 的 parseTickTimes(...) 重新计算。
计算过程是：

先取交易日
在 [md_spi.go (line 629)](https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/luhou/.vscode/extensions/openai.chatgpt-26.304.20706-win32-x64/webview/#)：
优先用 TradingDay
如果不合法，再退回 ActionDay
解析 UpdateTime
在 [md_spi.go (line 640)](https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/luhou/.vscode/extensions/openai.chatgpt-26.304.20706-win32-x64/webview/#)：
把 HH:MM:SS 解析成当天的时分秒
结合交易日历修正分钟归属
在 [md_spi.go (line 648)](https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/luhou/.vscode/extensions/openai.chatgpt-26.304.20706-win32-x64/webview/#)：
先把时间转成 hhmm
调用 klineclock.BuildBarTimes(day, hhmm, clock)
这个 BuildBarTimes(...) 会根据交易日历和夜盘规则，算出：

base
adjusted
这里的关键是“夜盘跨日修正”。
例如交易所报的时间可能是夜盘 21:05:xx，但这个分钟到底应该归到哪个自然日/交易日，要靠交易日历来修正。

生成 adjusted_tick_time
最后在 [md_spi.go (line 653)](https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/luhou/.vscode/extensions/openai.chatgpt-26.304.20706-win32-x64/webview/#) 到 [md_spi.go (line 655)](https://file+.vscode-resource.vscode-cdn.net/c%3A/Users/luhou/.vscode/extensions/openai.chatgpt-26.304.20706-win32-x64/webview/#)：
adjustedMinute = adjusted.Truncate(time.Minute)
adjustedTick = time.Date(adjusted.Year(), adjusted.Month(), adjusted.Day(), clockTime.Hour(), clockTime.Minute(), clockTime.Second(), 0, time.Local)
这一步的含义是：

日期部分取“修正后的交易归属日” adjusted
时分秒部分取原始 tick 的 UpdateTime
所以 adjusted_tick_time 不是简单的“TradingDay + UpdateTime”，而是：

修正后的归属日期 + 原始 tick 的时分秒

为什么要这样算
因为夜盘会跨自然日。
比如某笔 tick 的业务时间是 21:05:12，如果直接拿当天自然日去拼，可能会落到错误日期；而 adjusted_tick_time 会先通过交易日历判断这笔 tick 实际归属哪一天，再保留原始的秒级时间。

一句话
adjusted_tick_time 的本质是：

回放时：优先直接使用文件里已经保存好的修正时间
实时时：用 TradingDay/ActionDay + UpdateTime + 交易日历夜盘规则 计算出的“修正后秒级 tick 时间”