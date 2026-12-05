# 测试与质量

在 `v1.0.0` 仓库根目录运行。主工具链 Go 1.26.11；切换到真正的 Go 1.26.0 后单独运行最低版本检查。

| 目的 | 命令与范围 |
|---|---|
| 格式、lint 与 vet | `make fmt-check lint vet`；lint 有默认和 dev 两套配置 |
| 单元与 build-tag 路径 | `make test test-dev`；覆盖配置、模块、池、HTTP、watcher |
| Race Detector | `make race race-dev`；检查并发资源、重载、生命周期 |
| 二进制和导入边界 | `make build build-dev audit-builds`；审计生产 watcher 隔离、基础 Gin 的按需依赖 |
| 完整日常基线 | `make check` |
| 最低 Go 版本 | `GOTOOLCHAIN=local make check-min-go`，要求 PATH 的 Go 是 1.26.0，检查两个 tag 的 build/test/vet |
| 覆盖率 | `make coverage`，按关键包门槛验证；watcher 的 macOS/Linux 门槛不同 |
| 真实组件 | `make integration`，脚本用 Docker 提供 MySQL、Redis，SQLite 使用嵌入式引擎 |
| 业务启动、退出与开发入口 | `sh scripts/smoke.sh`、`sh scripts/smoke-air.sh` |
| Docker 镜像 | `sh scripts/smoke-docker.sh`，检查实际镜像、许可文件、探针与 SIGTERM |
| 模块校验 | `go mod verify` |

[Fuzz 与跨平台 CI](https://github.com/RongStudy/forgeGo/blob/v1.0.0/.github/workflows/ci.yml) 有配置合并、URL 路径参数的限时 fuzz，另有 macOS、Windows 的默认/dev 验证和 Windows 特定文件与流生命周期用例。配置里定义了任务，不代表每个平台上的任意业务项目都经过验证。Release 记录的[候选提交 CI](https://github.com/RongStudy/forgeGo/actions/runs/47278283132/attempts/2)是该次发布证据。

HTTP 功能测试推荐 `gintest.Start` 或 `WithoutListener` 配合 `httptest`，复用业务路由装配而不抢占端口；独立应用用探针和退出码验收真实部署。 [Gin 测试](Gin-HTTP-Server) · [使用示例](Examples-and-Templates) · [依赖审计](Dependencies-and-Security)
