# 术语表

| 术语 | 含义 |
|---|---|
| Forge / Toolkit | 应用装配和生命周期库 / 可独立导入的基础设施包 |
| App | Forge 的应用实例，拥有一组模块、资源和配置 |
| Module / Adapter | 管理生命周期的注册单元 / 将原生库接入 App 的模块或 opener |
| Dependency Graph | 由模块依赖构成的有向图，用于前向初始化和逆序清理 |
| Native Object | 借用的原生句柄，如 `*sql.DB`、`*gin.Engine` |
| Config Snapshot / Reload | 验证后的只读配置视图 / 重新加载并按事务替换配置 |
| Build Tag | Go 编译时筛选；`dev` 决定是否包含开发 watcher |
| Liveness / Readiness | 是否存活 / 是否可接收流量，前者不依赖数据库连通 |
| Graceful Shutdown | 先停止接单和排空，再反向关闭拥有资源 |
| Resilience / Rate Limiting | 按负载保护出站请求的可选策略 / 限制请求速率 |
| Concurrency Gate / Circuit Breaker | 限制同时在途的尝试 / 达到失败条件时暂时拒绝后续尝试 |
| Replayable | 可以为重试建立新的请求体输入流 |

[架构](Architecture) · [生命周期](Lifecycle-and-Shutdown) · [HTTP 韧性](Toolkit-HTTP-Resilience)
