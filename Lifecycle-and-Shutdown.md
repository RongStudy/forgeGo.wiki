# 生命周期与优雅关停

```mermaid
sequenceDiagram
  participant Main as 业务入口
  participant App as Forge App
  participant DB as 日志与数据依赖
  participant Gin as 托管 Gin
  Main->>App: NewContext（校验配置与模块图）
  Main->>App: RunContext / Start
  App->>DB: Init / 发布原生资源
  App->>Gin: Init / 注册路由
  App->>DB: Start
  App->>Gin: Start / 绑定监听
  Note over App: 启动成功后 readiness 可为 true
  Main->>App: 信号、取消、失败或 Shutdown
  Note over App: 受理时撤销就绪并取消重载
  App->>Gin: Stop / 排空普通请求、运行升级连接 hook
  App->>DB: 逆序 Stop / 关闭池和日志
  App-->>Main: 汇总错误并关闭 Done
```

上图假设 Gin 声明所需数据库依赖。App 启动状态从 `New` 经 `Initializing`、`Initialized` 到 `Running`。启动失败时回滚所有**尝试过 Init** 的模块，部分初始化也需能安全停止。成功启动后 `RunContext` 等待 SIGINT、SIGTERM、根 Context 取消或关键服务故障。传给 `Start` 的 Context 在整个服务运行期间有效，不应在启动返回后立即取消。

调用 `Shutdown(ctx)` 时，若 `ctx` 已取消或超时，直接返回 `ctx.Err()`，不提交关停请求。关停请求一经受理，App 立即撤销 readiness、取消配置重载。如果仍在初始化或启动，也会取消启动 Context 以触发回滚。

调用方 Context 限制等待清理结果的时间。即使调用方在 App 等待生命周期锁时超时，已受理的关停也会继续。取得锁后，App 才开始计算独立的 `app.shutdown_timeout`，先停止 watcher，再逆序清理模块。如果启动回滚已完成，则沿用其清理结果。回滚与关停都使用不受服务 Context 取消影响的清理 Context，模块应遵守其预算。重复调用等待同一次清理，`Done()` 在清理完成后关闭。

托管 Gin 停接普通请求并尝试 `http.Server.Shutdown`；超时强制关闭连接，再用 App 剩余预算等待已接纳 handler。升级或被劫持连接不属于标准库排空范围：注册 `WithShutdownHook` 自行关闭，hook 与普通排空并行。外部 `http.Server` 由宿主跟踪请求和升级连接，先排空，再叫 App 释放依赖；参考[外部服务示例](Examples-and-Templates)。

App 关闭由它创建的连接池、命名 HTTP 客户端和日志；业务关闭 `Rows`、事务、普通 `Do` 响应体和自有后台任务。一个回调或系统 I/O 不响应取消时，超时不是强制终止所有 Go 工作的承诺。避免持有资源锁调用 Shutdown；日志文件清理和部分驱动关闭可能在等待超时后才结束。

[探针与 Gin](Gin-HTTP-Server) · [部署](Deployment-Guide) · [排障](Troubleshooting)
