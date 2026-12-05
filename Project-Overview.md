# 项目概览

业务服务通常需要在监听端口前完成配置检查、组件初始化和依赖接线；退出时还要先排空请求，再释放资源。Forge 把这些约定集中到应用装配层。Toolkit 把配置、日志、数据源、出站 HTTP 和集合操作拆成可直接导入的包。两者随同一个 Go Module 发布，应用可以只导入一部分。

| 场景 | 建议 |
|---|---|
| 已有服务，只需严格配置、日志或 HTTP 客户端 | 直接使用 Toolkit；由现有应用拥有并关闭资源 |
| 新 Gin 服务，需要模块依赖、探针和关停 | 用 Forge 装配 Logger、Gin，按需添加数据库、Redis 或出站 HTTP |
| 已有自己的 `http.Server` | 使用 `WithoutListener` 和 `HTTPHandler`，由宿主负责监听和排空 |
| 使用原生 `pgxpool` 或未内置的客户端 | 编写业务 `Module`，通过 `Provide` 发布资源 |

项目采用显式注册和普通 Go 接口，不提供微服务注册发现、反射式自动注入、应用生成器或 Forge CLI。数据库驱动在 Go 装配中选择，迁移由业务负责；Redis 内置路径仅支持单节点。Gin 路由和中间件、GORM ORM、Zap 等原生能力由对应上游库提供。

## v1.0.0 实现与早期设计的差异

| 早期设计或草案 | 发布版本 |
|---|---|
| 规划 Validator、Cron 等独立组件 | 当前 Toolkit 提供 Config、Logger、LogContext、Database/MySQL、Redis、HTTP Client/Resilience 与 Collection。没有独立 Validator 或 Cron 包 |
| 在 App 上调用 `EnableDevConfigWatch` | 入口是实验性的 `dev.Enable(app, opts)`，需同时满足 dev 构建和 development 环境 |
| Redis 示例默认保留 5 个空闲连接 | `min_idle_conns` 默认是 `0`，以实际 `DefaultConfig` 为准 |
| `CHANGELOG.md` 的 `Unreleased` | GitHub 已发布 `v1.0.0`，标签与核对时的 `main` 一致 |

下一步：[架构](Architecture) · [快速开始](Getting-Started) · [支持范围](Compatibility-and-Stability)
