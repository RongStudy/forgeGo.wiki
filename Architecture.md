# 架构与依赖方向

```mermaid
flowchart TD
  B[Business Application] --> F[Forge Core: App、依赖图、配置、健康、生命周期]
  B --> A[Forge Adapters: Gin、Logger、SQL/GORM、Redis、HTTP]
  B --> T[Toolkit 独立包]
  A --> F
  A --> T
  A --> N[Gin、GORM、原生数据库驱动、Prometheus]
  F --> C[Toolkit Config / LogContext]
  T --> T1[标准库及组件所需第三方库]
  D[开发构建：forge/dev] --> F
```

| 层 | 从哪里看 |
|---|---|
| Business | `examples/web-only/cmd/server`：装配、入口、路由和 Controller 分开 |
| Forge Core | `forge/app.go`、`registry.go`、`config.go`、`lifecycle.go`、`health.go` |
| Adapters | `forge/modules/`；`gin/gintest` 是测试辅助，`gin/ginprometheus` 是可选指标扩展，均不是另一个 App |
| Toolkit | `toolkit/{config,logger,logcontext,database,redis,httpclient,collection}`；MySQL opener 和 HTTP resilience 是子包 |

配置先由模块声明 schema 和默认值，再由 Loader 严格合并并生成快照。App 根据快照筛选已启用模块并解析依赖；`NewContext` 不启动模块，`Start` 才建立资源。`Init` 中发布的原生句柄由业务借用。依赖方向指向资源拥有方，因此依赖方先停止。

```mermaid
flowchart LR
  N[NewContext] --> C[配置校验与启用筛选] --> O[拓扑排序] --> I[按序 Init 全部模块] --> S[按序 Start 全部模块] --> W[若已注册则启动 watcher] --> R[运行与就绪]
  I -->|失败| X[逆序回滚尝试初始化的模块]
  S -->|失败| X
  W -->|失败| X
```

```mermaid
flowchart LR
  Q[关停请求被接受] --> D[立即撤销就绪、取消重载] --> W[停止 watcher] --> M[逆序 Stop：排空依赖方、关闭所拥有资源] --> Z[聚合错误并关闭 Done]
```

参见 [生命周期](Lifecycle-and-Shutdown)、[配置合并](Configuration-Guide) 和 [模块契约](Module-System)。
