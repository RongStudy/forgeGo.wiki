# v1.0.0 配置参考

路径相对于配置根，常用写法为 `base/<文件>.toml` 和 `<环境>/<同名文件>.toml`。表中的「时长」是 TOML 字符串，按 Go 时长解析；`—` 表示没有内置环境绑定。表中的值是**注册相应适配器后**生效的默认值，示例文件有自己的覆盖。普通配置适用于 test、production 和 dev 构建的 development；除明示的动态字段外，变更需重启。`FORGE_ENV` 选择加载目录，不是 TOML 字段。

## app.toml · [app]

| 字段 | 类型 | 默认值 | 必填 | 说明 | 环境变量 |
|---|---|---|---|---|---|
| `name` | 字符串 | `forge-app` | 非空 | 服务标识 | — |
| `version` | 字符串 | 空 | 否 | 业务版本 | — |
| `shutdown_timeout` | 时长 | `15s` | 正值 | 逆序清理预算。正常关停取得生命周期锁后开始计时，不含等锁时间，也不控制 `Shutdown(ctx)` 调用方的等待期限。启动失败回滚使用独立的同长预算。见[关停](Lifecycle-and-Shutdown) | — |
| `health_timeout` | 时长 | `2s` | 正值 | 单个探针预算 | — |
| `health_total_timeout` | 时长 | `5s` | 正值或空回退 | 单次 readiness 总预算 | — |
| `config_watch` | 布尔 | `false` | 否 | 实验、仅 dev/development，须注册 watcher | — |

## server.toml · [server]

| 字段 | 类型 | 默认值 | 必填 | 说明 | 环境变量 |
|---|---|---|---|---|---|
| `enabled` | 布尔 | `true` | 否 | 注册后启用 | — |
| `network` | 字符串 | `tcp` | 否 | `tcp` / `tcp4` / `tcp6` | — |
| `addr` | 字符串 | `127.0.0.1:8080` | 有效地址 | `host:port` | `FORGE_SERVER_ADDR` |
| `mode` | 字符串 | 空 | 否 | 非空须与 Gin 进程模式匹配 | `GIN_MODE` 影响 Gin 进程，不覆盖该字段 |
| `read_timeout` | 时长 | `10s` | 正值 | 读预算 | — |
| `read_header_timeout` | 时长 | `5s` | 正值 | 请求头读预算 | — |
| `write_timeout` | 时长 | `30s` | 正值 | 写预算 | — |
| `idle_timeout` | 时长 | `60s` | 正值 | keep-alive 闲置预算 | — |
| `max_header_bytes` | 整数 | `1048576` | 正值 | 请求头上限 | — |
| `shutdown_timeout` | 时长 | `15s` | 正值 | HTTP 排空预算，也受 App 预算约束 | — |
| `trusted_proxies` | 字符串数组 | 空 | 否 | 信任代理 IP/CIDR | — |
| `trust_request_id` | 布尔 | `false` | 否 | 信任来自已声明代理的请求 ID | — |
| `live_path` | 字符串 | `/health/live` | 否 | 空禁用，两个探针路径不可相同 | — |
| `ready_path` | 字符串 | `/health/ready` | 否 | 空禁用 | — |
| `cors.origins` | 字符串数组 | 空 | 否 | 空关闭 CORS；源须精确匹配或无凭据通配 | — |
| `cors.methods` | 字符串数组 | 空；中间件回退 GET/HEAD/POST/OPTIONS | 否 | 预检允许方法 | — |
| `cors.headers` | 字符串数组 | 空 | 否 | 预检允许头 | — |
| `cors.credentials` | 布尔 | `false` | 否 | 不可与通配 origin 组合 | — |

## logger.toml · [logger]

| 字段 | 类型 | 默认值 | 必填 | 说明 | 环境变量 |
|---|---|---|---|---|---|
| `enabled` | 布尔 | `true` | 否 | 注册后启用 | — |
| `min_level` | 字符串 | `info` | 否 | 日志阈值；开发期可热更新 | `FORGE_LOGGER_MIN_LEVEL` |
| `format` | 字符串 | `json` | 否 | `json` / `console` | — |
| `output` | 字符串 | `stdout` | 否 | `stdout` / `stderr` / `file` / `both` | `FORGE_LOGGER_OUTPUT` |
| `caller` | 布尔 | `false` | 否 | 记录调用点 | — |
| `stacktrace_level` | 字符串 | `error` | 否 | 栈阈值，空或 `none` 禁用 | — |
| `time_format` | 字符串 | RFC3339Nano 布局 | 否 | Go 时间布局 | — |
| `timezone` | 字符串 | `UTC` | 否 | 日志时间戳时区 | — |
| `file.filename` | 字符串 | 空 | `file` / `both` 时必填 | 可含日期模板 | `FORGE_LOGGER_FILENAME` |
| `file.max_size_mb` | 整数 | `100` | 否 | 大小上限，日历模板可用 `0` 仅按时间 | — |
| `file.max_backups` | 整数 | `10` | 否 | 历史文件计数；`0` 不限制 | — |
| `file.max_age_days` | 整数 | `7` | 否 | 保留天数；`0` 不限制 | — |
| `file.compress` | 布尔 | `false` | 否 | 同步 gzip | — |
| `file.local_time` | 布尔 | `false` | 否 | 用本机时区切分文件，不控制时间戳显示 | — |

## database.toml · [database]

也可用 `database_<name>.toml` 对应命名连接。内置变量中 `DATABASE` 相应改为 `DATABASE_<NAME>`（大写）。

| 字段 | 类型 | 默认值 | 必填 | 说明 | 环境变量 |
|---|---|---|---|---|---|
| `enabled` | 布尔 | `false` | 否 | 启用时打开池 | — |
| `dsn` | 字符串 | 空 | 由 opener 决定 | 驱动连接参数；敏感 | `FORGE_DATABASE_DSN` |
| `max_open_conns` | 整数 | `100` | 正值 | 最大连接数 | `FORGE_DATABASE_MAX_OPEN_CONNS` |
| `max_idle_conns` | 整数 | `10` | 否 | `0` 到最大连接数 | — |
| `conn_max_lifetime` | 时长 | `1h` | 否 | 连接最大寿命，`0s` 不限 | — |
| `conn_max_idle_time` | 时长 | `10m` | 否 | 空闲寿命，`0s` 不限 | — |
| `connect_timeout` | 时长 | `5s` | 正值 | 打开和启动 Ping 预算 | — |
| `ping_on_start` | 布尔 | `true` | 否 | 失败时回滚 | — |
| `health_required` | 布尔 | `true` | 否 | Forge readiness 必要性 | — |

## redis.toml · [redis]

| 字段 | 类型 | 默认值 | 必填 | 说明 | 环境变量 |
|---|---|---|---|---|---|
| `enabled` | 布尔 | `false` | 否 | 启用时初始化原生客户端 | — |
| `mode` | 字符串 | `single` | 否 | 唯一内置模式 | — |
| `addr` | 字符串 | `127.0.0.1:6379` | 有效地址 | `host:port` | `FORGE_REDIS_ADDR` |
| `username` | 字符串 | 空 | 视服务 | ACL 用户 | `FORGE_REDIS_USERNAME` |
| `password` | 字符串 | 空 | 视服务 | 密码 | `FORGE_REDIS_PASSWORD` |
| `db` | 整数 | `0` | 否 | 非负库编号 | — |
| `pool_size` | 整数 | `20` | 正值 | 池大小 | — |
| `min_idle_conns` | 整数 | `0` | 否 | 最小空闲数，不超过池大小 | — |
| `dial_timeout` | 时长 | `3s` | 正值 | 拨号预算 | — |
| `read_timeout` | 时长 | `2s` | 正值 | 读预算 | — |
| `write_timeout` | 时长 | `2s` | 正值 | 写预算 | — |
| `pool_timeout` | 时长 | `4s` | 正值 | 获取池连接等待预算 | — |
| `connect_timeout` | 时长 | `5s` | 正值 | 拨号包装及探活相关预算 | — |
| `max_retries` | 整数 | `2` | 否 | `0` 关闭，最大 10 | — |
| `ping_on_start` | 布尔 | `true` | 否 | 启动时 Ping | — |
| `health_required` | 布尔 | `true` | 否 | 应用就绪是否依赖 Redis | — |

## httpclient.toml 与 services/<name>.toml

公共文件使用 `[httpclient]`；服务文件从根写字段，省去 `httpclient.` 前缀。`services.<name>` 是逻辑键路径，服务由相应目录中的文件定义。表中默认值为未受父配置覆盖时的有效值。「实验」字段随高级接口，可在支持的环境使用，但需要重启，且不受稳定承诺保障。普通请求、命名装配和重试/目标规则见[兼容性](Compatibility-and-Stability)。仅 `defaults.timeout` 有内置变量；服务字段可显式绑定，见[出站 HTTP](Toolkit-HTTP-Client)。

| 字段 | 类型 | 默认值 | 必填 | 说明 | 环境变量 |
|---|---|---|---|---|---|---|
| `enabled` | bool | `false` | 否 | 模块开关，仅公共 | — |
| `base_url` | string | `空` | 可信命名服务 | 普通可信命名服务；服务文件独有 | — |
| `credential_binding` | string | `空` | 否 | 实验；服务独有，引用 Go 注册的绑定 | — |
| `[defaults.]timeout` | 时长 | `10s` | 否 | 普通请求总预算，公共有 defaults 前缀 | `FORGE_HTTPCLIENT_TIMEOUT`（公共） |
| `[defaults.]stream_timeout` | 时长 | `2m` | 否 | 实验；流总预算 | — |
| `[defaults.]stream_idle_timeout` | 时长 | `30s` | 否 | 实验；流读取空闲预算 | — |
| `headers` | 表：字符串到字符串数组 | `空` | 否 | 普通非敏感请求头，按头键合并 | — |
| `transport.dial_timeout` | 时长 | `3s` | 否 | 连接拨号预算 | — |
| `transport.tcp_keep_alive` | 时长 | `30s` | 否 | TCP 保活；0 使用 Go 默认，-1s 禁用 | — |
| `transport.max_idle_conns` | int | `100` | 否 | 空闲连接总数；0 不限 | — |
| `transport.max_idle_conns_per_host` | int | `10` | 否 | 每主机空闲连接；0 使用 Go 默认 | — |
| `transport.max_conns_per_host` | int | `50` | 否 | 每主机连接总数；0 不限 | — |
| `transport.idle_conn_timeout` | 时长 | `90s` | 否 | 池中空闲连接生存期 | — |
| `transport.tls_handshake_timeout` | 时长 | `5s` | 否 | TLS 握手预算 | — |
| `transport.response_header_timeout` | 时长 | `8s` | 否 | 等待响应头预算 | — |
| `transport.expect_continue_timeout` | 时长 | `1s` | 否 | 等待 100 Continue 的预算，0 不等 | — |
| `transport.max_response_header_bytes` | int64 | `65536` | 否 | 响应头字节上限 | — |
| `transport.http2` | bool | `true` | 否 | 允许 TLS HTTP/2 | — |
| `transport.compression` | string | `auto_gzip` | 否 | 或 identity | — |
| `transport.proxy.mode` | string | `direct` | 否 | 也可显式 environment 或 fixed | — |
| `transport.proxy.url` | string | `空` | fixed 模式 | fixed 时必填；不得含用户信息 | — |
| `transport.tls.min_version` | string | `1.2` | 否 | 允许 1.2/1.3 | — |
| `transport.tls.root_ca_file` | string | `空` | 否 | 绝对路径，附加受信根 | — |
| `transport.tls.server_name` | string | `空` | 否 | 仅服务；显式 SNI，需要身份 origin | — |
| `transport.tls.client_cert_file` | string | `空` | 与 key 同时配置 | 仅服务；绝对路径，与 key 同层成对 | — |
| `transport.tls.client_key_file` | string | `空` | 与 cert 同时配置 | 仅服务；绝对路径，与 cert 同层成对 | — |
| `transport.tls.identity_origins` | string[] | `空` | 配置身份时 | 仅服务；证书身份/覆盖 SNI 的精确 HTTPS origin | — |
| `limits.max_request_body_bytes` | int64 | `10485760` | 否 | 请求体上限 | — |
| `limits.max_response_body_bytes` | int64 | `10485760` | 否 | 普通响应体上限 | — |
| `limits.max_stream_body_bytes` | int64 | `104857600` | 否 | 实验；流上限 | — |
| `limits.max_download_body_bytes` | int64 | `1073741824` | 否 | 实验；下载上限 | — |
| `limits.max_error_preview_bytes` | int64 | `4096` | 否 | 错误预览上限，内容可能敏感 | — |
| `limits.max_multipart_parts` | int | `128` | 否 | 实验；上传部件计数 | — |
| `limits.max_multipart_metadata_bytes` | int64 | `65536` | 否 | 实验；上传元数据上限 | — |
| `retry.enabled` | bool | `false` | 否 | Toolkit 应用层重试开关 | — |
| `retry.max_attempts` | int | `3` | 否 | 含首尝试，1 到 10 | — |
| `retry.initial_interval` | 时长 | `200ms` | 否 | 起始退避 | — |
| `retry.max_interval` | 时长 | `2s` | 否 | 退避上限 | — |
| `retry.multiplier` | 浮点 | `2` | 否 | 退避乘数 | — |
| `retry.jitter` | bool | `true` | 否 | 退避抖动 | — |
| `retry.statuses` | int[] | `408、429、502、503、504` | 否 | 触发重试的响应状态，空数组可清空 | — |
| `retry.transient_network_errors` | bool | `true` | 否 | 暂时性网络错误重试 | — |
| `retry.respect_retry_after` | bool | `true` | 否 | 考虑 Retry-After | — |
| `retry.allow_keyed_non_idempotent` | bool | `false` | 否 | 有幂等键且服务端明确去重时可开启 | — |
| `redirect.mode` | string | `same_origin` | 否 | 也可 `none` 或 `allowlist`。跨源重定向必须用 `allowlist` | — |
| `redirect.max_hops` | int | `5` | 否 | 跳转上限 | — |
| `redirect.allowed_origins` | string[] | `空` | `allowlist` 模式 | 仅服务。跨源跳转的 HTTPS 源还必须列在 `target.allowed_origins` 中 | — |
| `target.mode` | string | `trusted` | 否 | 也可 public_only | — |
| `target.require_https` | bool | `true` | 否 | 限制明文；敏感凭据仍要求 HTTPS | — |
| `target.allowed_ports` | int[] | `空` | 否 | 按模式应用，再限制目标端口 | — |
| `target.denied_cidrs` | string[] | `空` | 否 | 附加拒绝目标网段 | — |
| `target.allowed_origins` | string[] | `空` | 跨源重定向 | 仅服务。非空时限制首个请求和后续跳转，须包含已配置的 `base_url` 的源及要访问的跳转目标源 | — |
| `logging.enabled` | bool | `false` | 否 | 实验观测配置；是否输出日志 | — |
| `logging.log_request` | bool | `true` | 否 | 请求日志，受总开关控制 | — |
| `logging.log_response` | bool | `true` | 否 | 响应日志，受总开关控制 | — |
| `logging.log_body` | bool | `false` | 否 | 正文始终受允许列表和脱敏约束 | — |
| `logging.max_body_log_bytes` | int64 | `2048` | 否 | 正文字节预算 | — |
| `logging.redact_headers` | string[] | `空` | 否 | 已弃用；不记录 header 值 | — |
| `logging.redact_query` | string[] | `空` | 否 | 已弃用；不记录 query 值 | — |
| `logging.redact_json_paths` | string[] | `空` | 否 | 额外脱敏 JSON 路径 | — |
| `logging.body_json_allow_paths` | string[] | `空` | 否 | 日志正文只记录允许的 JSON 路径 | — |

[合并顺序](Configuration-Guide) · [Gin](Gin-HTTP-Server) · [Logger](Toolkit-Logger) · [Database](Toolkit-Database) · [Redis](Toolkit-Redis) · [HTTP Client](Toolkit-HTTP-Client)
