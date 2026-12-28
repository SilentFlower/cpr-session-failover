# v0.4.10

- 将 serde_json 升级到 1.0.157，修复 JSON 反序列化相关的安全问题
- 更新 DOMPurify、Vite、pnpm 和前端检查工具的依赖，修复安全审计发现的问题
- 适用于 CPR 3.70.0 的 RPC v9 和 middleware v7
- 与账号降智检测 v3.7.2 共用时，请关闭降智检测的“账号调度”绑定，由会话排队迁移保留原有调度范围

## 升级须知

CPR 3.69.0 请继续使用 [v0.4.8](https://github.com/SilentFlower/cpr-session-failover/releases/tag/v0.4.8)。按照[宿主升级说明](https://github.com/zyycn/codex-proxy-rs/releases/tag/v3.70.0)备份并停流升级。随后在原实例切换至本版，确认运行状态、设置及绑定再恢复流量

非流式 HTTP Responses 请求走 WebSocket 上游时，宿主在处理含空白的 JSON 事件时可能返回 500。受影响的 API Key 账号可改用 HTTP 上游，或由客户端使用流式响应

安装包面向 Linux x86_64，要求 glibc 2.34 或更高版本
