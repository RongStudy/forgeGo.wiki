# 兼容性与稳定性

以 **v1.0.0** 和该标签的 [OPERATIONS.md](https://github.com/RongStudy/forgeGo/blob/v1.0.0/docs/OPERATIONS.md#版本和兼容性) 为准。`CHANGELOG.md` 仍有按旧提交整理的 `Unreleased`，不是发布状态。最低 Go 1.26.0，开发和发布验证 1.26.11。

| 分类 | 范围 |
|---|---|
| Stable | Forge App 生命周期、模块、健康探针；Gin 与 gintest、Logger、纯 SQL、GORM/MySQL；Toolkit Config、Logger、LogContext、Database/MySQL；文档所列相应 TOML 契约 |
| Stable、Optional | Redis、Collection；命名 HTTP 的装配和所有权，普通 HTTP 请求，JSON/字节/文本，现有重试及目标校验规则 |
| Experimental、Development Only | `forge/dev`、`app.config_watch`、`App.ReloadConfig`、`App.RegisterConfigWatcher` 与 `ConfigWatchStarter` |
| Experimental、Optional | HTTP Stream、Replayable、Multipart、下载、SSE、自定义/原生传输、凭据绑定、认证签名、钩子、观测和 resilience；参见[出站 HTTP](Toolkit-HTTP-Client) |
| Optional，独立兼容承诺未列明 | `gin/ginprometheus` 为显式可选集成；OPERATIONS 的稳定表未单列该扩展 |
| Not Supported | Forge CLI、服务发现、反射注入、内置 Redis Cluster/Sentinel、生产配置 watcher、托管出站 HTTP/3 |

稳定契约包括已公开支持的 Go API，以及已文档化 TOML 字段、类型、默认、语义和覆盖顺序。补丁用于兼容修复，次版本用于兼容新增和弃用；Go 弃用使用 `Deprecated:`，配置标明迁移。移除稳定接口或破坏配置兼容需改主版本并遵守 Go Modules 路径规则。上游原生对象按各自规则演进；`internal`、示例和实验接口不受同等保证。旧 `redact_headers` / `redact_query` 可移除，出站日志不记录 header 或 query 值。旧数据库 `driver` 应移除并用显式 opener 或 MySQL 适配器。

[安装与固定版本](Installation-and-Versioning) · [验证命令](Testing-and-Quality) · [数据库迁移](Toolkit-Database)
