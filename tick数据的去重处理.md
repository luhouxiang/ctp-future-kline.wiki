```go
// shouldCheckTickDrift 控制是否执行时间漂移检测。
// 只对日期接近的时间做比较，避免跨日夜盘天然产生巨大偏差。
// buildTickDedupFingerprint 统一定义 tick 短窗口去重所依据的唯一性字段。
// 这里显式包含 UpdateMillisec，避免同一秒内只差毫秒的多笔正常 tick 被错误折叠。
func buildTickDedupFingerprint(in tickInputData, price float64, currentVol int, openInterest float64) string {
	return fmt.Sprintf(
		"%s|%s|%s|%03d|%.8f|%d|%.8f",
		strings.TrimSpace(in.TradingDay),
		strings.TrimSpace(in.ActionDay),
		strings.TrimSpace(in.UpdateTime),
		in.UpdateMillisec,
		price,
		currentVol,
		openInterest,
	)
}
```