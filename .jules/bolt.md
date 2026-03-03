## 2026-03-03 - [TerminalLine memoization for WebSockets]
**Learning:** When displaying real-time streaming logs from WebSockets, any state update (e.g. streaming chunks) on the parent component can cause O(n) rendering overhead of all log items if the individual log line components are not wrapped in `React.memo`. This is a significant bottleneck causing UI lag for big streams.
**Action:** Always wrap list item components that perform calculations (regex matching, date parsing, ansi conversion) in `React.memo` when rendering large lists updated by websockets/intervals.
