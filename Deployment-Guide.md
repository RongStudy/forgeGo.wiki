# 部署指南

部署自己的业务二进制。生产显式设 `FORGE_ENV=production`，使用不带 `dev` 的构建，随产物提供 base 与 production 配置、所需证书和适用的许可文件。`app.config_watch` 不应在生产启用。数据库、Redis 凭据应由部署平台注入；在入口处使用 `GIN_MODE=release`，配置了 `server.mode` 时确保两者一致。

## 宿主机与容器

在复制出的 `web-only` 目录可执行 `make build`，运行 `FORGE_ENV=production GIN_MODE=release ./bin/server`。`server.addr` 默认 loopback；需要被反代或端口映射访问时才改监听地址。容器建议记录 JSON 到 stdout，由平台负责收集和轮转。

仓库唯一提供的 Dockerfile 是 [web-only/Dockerfile](https://github.com/RongStudy/forgeGo/blob/v1.0.0/examples/web-only/Dockerfile)。在发布标签对应的仓库根目录，用 Docker 与 Go 1.26.11 执行：

```sh
sh scripts/docker-example.sh forge-web-example:local
docker run --rm --name forge-web -p 127.0.0.1:8080:8080 forge-web-example:local
```

在另一个终端验证 `curl -fsS http://127.0.0.1:8080/health/live`、`curl -fsS http://127.0.0.1:8080/health/ready`，用 `docker stop forge-web` 验证 SIGTERM。该脚本按 Docker 架构构建 Linux amd64 或 arm64、不使用 CGO，并暂存二进制、必要配置及许可。`scratch` 以非 root 用户运行，exec 入口直接接收信号；`/app/LICENSE` 是项目许可，`/app/licenses/` 是生产依赖和工具链通知。外连 HTTPS、系统时区数据或工具依赖应按业务需要补齐镜像内容。其他示例没有独立的 Docker 发布模板：SQL/Redis 由部署环境提供，SQLite 示例内置内存引擎，自托管 HTTP 示例由外部 Server 负责排空。

探针将 `/health/live` 用于进程存活、`/health/ready` 用于流量调度。设置平台的强制终止窗口时，应为流量摘除、启动或重载响应取消、HTTP 排空和模块清理预留时间。业务负责长连接清理。默认端口未监听、数据库就绪失败等处理见排障手册。 [排障](Troubleshooting)

[生命周期](Lifecycle-and-Shutdown) · [配置](Configuration-Reference) · [测试与质量](Testing-and-Quality) · [许可证](Dependencies-and-Security)
