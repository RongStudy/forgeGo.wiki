# 依赖与安全

根模块 `go.mod` 固定版本、`go.sum` 记录校验和。用 `go list -m all` 查看所选模块图，用 `go list -deps` 查看具体命令实际引用的包，用 `go mod verify` 核验本机下载缓存。两类图含义不同：模块出现在版本图中并不说明应用调用了它。

| 直接依赖示例 | v1.0.0 锁定版本 | 角色 |
|---|---|---|
| Gin / Zap / TOML | `v1.12.0` / `v1.27.0` / `v2.2.4` | 入站、日志、配置 |
| GORM / MySQL GORM 方言 / MySQL SQL 驱动 | `v1.25.12` / `v1.5.7` / `v1.7.0` | 显式选择的数据适配 |
| go-redis / Prometheus / fsnotify | `v9.7.3` / `v1.25.0` / `v1.9.0` | 可选 Redis、入站指标、仅开发 watcher |
| ncruces SQLite / gormlite | 均为 `v0.24.0` | SQLite 示例和相关测试 |

[2026-12-04 发布前依赖记录](https://github.com/RongStudy/forgeGo/blob/v1.0.0/docs/DEPENDENCIES.md)基于提交 `8a4a874`。用 govulncheck 核查 macOS/arm64 的默认和 dev（含测试）及 Linux/amd64、Linux/arm64 `web-only` 生产路径，当次报告未发现命中已导入包或可达符号的公告；OSV 对完整模块图查到 5 条公告，记录区分了未导入包和模块图命中。该结论是当时特定提交、平台、标签和数据库快照的记录；部署产物应再运行 `govulncheck ./...` 和适合本部署的二进制检查，不能据此推定今日安全状态。

项目为 [MIT](https://github.com/RongStudy/forgeGo/blob/v1.0.0/LICENSE)。第三方许可及通知看准确模块版本和实际产物；发布脚本为 `web-only` 暂存并核对许可证。若另外发布含 SQLite/WASM 的二进制须按该产物核查。依赖更新应记录最低 Go 兼容性、公告、许可和范围，验证后才发布。

密钥用显式环境变量或业务密钥源注入；诊断只发布配置来源、脱敏快照、错误类别及必要元数据。日志已知键的脱敏不覆盖业务随意拼接的消息。详见[部署](Deployment-Guide)、[配置安全](Toolkit-Config)、[HTTP 目标与凭据](Toolkit-HTTP-Client)。
