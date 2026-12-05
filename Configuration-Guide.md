# 配置指南

TOML 让时长、布尔、列表和分组可读；按功能拆文件可让不同模块独立校验，也方便只部署所需组件。以下布局以 `web-only` 为基础，`services` 仅在注册出站 HTTP 模块时使用。

```text
configs/
├── base/
│   ├── app.toml
│   ├── logger.toml
│   └── server.toml
├── development/logger.toml
├── test/logger.toml
└── production/server.toml
```

```mermaid
flowchart LR
 A[模块默认值] --> B[base 领域文件] --> C[当前环境的同名文件] --> D[显式绑定环境变量] --> E[嵌套 Go Overrides] --> F[字段与跨段校验] --> G[发布只读快照]
```

`base/logger.toml` 的根表必须是 `[logger]`。Map 递归合并，数组整体替换。每层都严格解码，高层不能修复低层的错误类型或拼错的字段。Toolkit 必须显式传环境；Forge 默认读取 `FORGE_ENV`，无 `dev` 标签时必须明确使用 `test` 或 `production`；有 `dev` 标签且变量未设置时默认 development。空变量值仍是错误，生产不会退回到开发配置。`test` 应使用独立服务或测试替身。根目录需存在，只读取当前环境及 base，拒绝符号链接及非普通配置文件。

默认无 `${ENV}` 插值或 `.env` 文件读取。`FORGE_SERVER_ADDR` 等固定映射见[参考](Configuration-Reference)；业务自定义用 `WithBindings(config.EnvBinding{Name: "BILLING_TIMEOUT", Key: "billing.timeout"})`。空环境值不是未设置；数组可用 TOML 字面量。程序覆盖使用类似 `map[string]any{"server": map[string]any{"addr": "127.0.0.1:8081"}}` 的嵌套值。凭据从受控部署环境注入；不要把 `Value` / `Decode` 的原始值打印出来。

命名 HTTP 的专用优先级在 base 公共和环境公共之后各插入相应的 `services/<name>.toml`。启用 watcher 需要 `dev` 构建、development 环境和 `dev.Enable`；logger 阈值之外的内置组件设置通常需要重启。失败保留上一版，来源通过快照 `Source` 查询。`Toolkit` 的同步重载事务可独立调用。[独立配置](Toolkit-Config) · [开发重载](Development-Guide) · [HTTP 命名服务](Toolkit-HTTP-Client)
