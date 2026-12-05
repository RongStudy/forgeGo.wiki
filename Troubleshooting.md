# 排障手册

先核对实际二进制的 Go 版本、构建标签和所选配置环境；诊断时只输出来源和错误类别。

## Go 版本不兼容

### 可能原因

本机 Go 低于 1.26.0，或切错 toolchain。

### 检查方式

运行 `go version` 和 `go env GOTOOLCHAIN`。

### 解决方法

切换到 1.26.0 以上；项目开发用 1.26.11。

### 相关代码或配置

根 `go.mod`。

### 相关文档

[查看对应指南](Installation-and-Versioning)。

## Go Module 下载失败

### 可能原因

网络、代理、域名或版本错误。

### 检查方式

检查 `go env GOPROXY` 和 `go list -m github.com/RongStudy/forgeGo@v1.0.0`。

### 解决方法

用真实 Module 路径及已发布标签，修复受信代理或网络。

### 相关代码或配置

`go.mod` / `go.sum`。

### 相关文档

[查看对应指南](Installation-and-Versioning)。

## 配置文件找不到

### 可能原因

配置根目录不存在，环境或文件名与预期不同，或挂载为符号链接。

### 检查方式

检查工作目录、配置根、base/环境目录；用预检查键来源。

### 解决方法

传正确配置根，使用普通文件；单个缺省文件可由默认值覆盖。

### 相关代码或配置

`WithConfigDir` / `config.Error`。

### 相关文档

[查看对应指南](Configuration-Guide)。

## TOML 解析失败

### 可能原因

语法错误、类型不符或区域文件名和表名不一致。

### 检查方式

查看 `config.Error` 的 Source/Path；语法错误可能有行列。

### 解决方法

修复原配置层，即使更高层覆盖该值也必须合法。

### 相关代码或配置

`config.Loader`。

### 相关文档

[查看对应指南](Toolkit-Config)。

## 未知字段

### 可能原因

拼写错误、加载另一版本配置或用了旧 `database.driver`。

### 检查方式

检查 `errors.Is(err, config.ErrUnknownField)` 及字段路径。

### 解决方法

按照参考改字段；驱动在 Go 中选择。

### 相关代码或配置

配置 schema。

### 相关文档

[查看对应指南](Configuration-Reference)。

## 环境未指定

### 可能原因

无 dev 的构建未选环境，或变量为空。

### 检查方式

检查 `FORGE_ENV`、`WithEnvironment` 和选项顺序。

### 解决方法

显式设置 `test` 或 `production`。

### 相关代码或配置

`forge/options.go`。

### 相关文档

[查看对应指南](Forge-App)。

## 生产构建拒绝 development

### 可能原因

编译未加 `dev`，但选择了 development。

### 检查方式

确认构建参数和启动环境；在配置读取前就会拒绝。

### 解决方法

开发用 `-tags=dev`，生产选 production 并关闭 watcher。

### 相关代码或配置

`ErrDevelopmentFeatureUnavailable`。

### 相关文档

[查看对应指南](Development-Guide)。

## 模块未注册

### 可能原因

已启用但没有 `WithModules` 注册。

### 检查方式

预检看已注册模块，核查 `ErrModuleNotRegistered`。

### 解决方法

注册对应模块，或者移除配置并仅保留禁用占位。

### 相关代码或配置

`forge/config.go`。

### 相关文档

[查看对应指南](Module-System)。

## 模块被禁用

### 可能原因

配置关闭了已注册模块。

### 检查方式

检查 `ErrModuleDisabled` 和 `enabled` 来源。

### 解决方法

启用模块或让依赖方降级。

### 相关代码或配置

`ConfigSpec`。

### 相关文档

[查看对应指南](Module-System)。

## 模块初始化失败

### 可能原因

组件参数无效、资源不可创建或回调失败。

### 检查方式

检查返回错误包裹的模块名、脱敏错误类别。

### 解决方法

修复原因并新建 App，确保 `Stop` 能处理部分初始化。

### 相关代码或配置

`forge/lifecycle.go`。

### 相关文档

[查看对应指南](Lifecycle-and-Shutdown)。

## 模块依赖错误

### 可能原因

硬依赖缺失、禁用、循环或名称重复。

### 检查方式

检查 `ErrModuleDependencyMissing`、`ErrModuleCycle`、`ErrModuleDuplicate`。

### 解决方法

修正 `DependsOn`、注册及开关；可选依赖只排序已启用模块。

### 相关代码或配置

`forge/registry.go`。

### 相关文档

[查看对应指南](Module-System)。

## 数据库连接失败

### 可能原因

DSN、驱动、网络或 Startup Ping 失败。

### 检查方式

检查脱敏来源、服务连通、池上限、Ping deadline。

### 解决方法

选择正确 opener；通过变量注入有效 DSN，不打印原值。

### 相关代码或配置

`database.toml`。

### 相关文档

[查看对应指南](Toolkit-Database)。

## Redis 连接失败

### 可能原因

地址、认证、DB 或预算不正确。

### 检查方式

核对 `FORGE_REDIS_ADDR` 和认证注入；区分 `redis.Nil`。

### 解决方法

修复单节点连接参数，按业务控制启动探活与缓存降级。

### 相关代码或配置

`redis.toml`。

### 相关文档

[查看对应指南](Toolkit-Redis)。

## HTTP 请求超时

### 可能原因

根 Context 或总预算、DNS/拨号、等待响应头或消费体太短。

### 检查方式

查看 `httpclient.Error.Kind()`、尝试摘要和上游指标。

### 解决方法

先定位慢阶段，再调客户端预算；流使用相应流预算。

### 相关代码或配置

`timeout` / `transport`。

### 相关文档

[查看对应指南](Toolkit-HTTP-Client)。

## HTTP Retry 失败

### 可能原因

重试关闭、方法/正文不可回放、预算已耗尽或错误不可重试。

### 检查方式

检查 `Attempts()` 和 `errors.Is` 的 Context 错误。

### 解决方法

将尝试数和退避放进总预算；非幂等请求仅在上游有去重契约时启用。

### 相关代码或配置

`retry` / `WithRetry`。

### 相关文档

[查看对应指南](Toolkit-HTTP-Client)。

## 配置热加载不生效

### 可能原因

缺 tag、环境、dev.Enable，改动在未监听目录、被高层覆盖或包含静态字段。

### 检查方式

比较快照 `Version` / `Source`，并查看重载错误。

### 解决方法

只改允许的动态参数；静态参数用重启。

### 相关代码或配置

`app.config_watch` / `ErrRestartRequired`。

### 相关文档

[查看对应指南](Development-Guide)。

## 日志文件无法写入

### 可能原因

目录权限、同路径竞争、轮转保留冲突或空间不足。

### 检查方式

核对工作目录和日志 Close 返回错误。

### 解决方法

配置单一拥有者、可写路径；容器可输出 stdout。

### 相关代码或配置

`logger.file.filename`。

### 相关文档

[查看对应指南](Toolkit-Logger)。

## HTTP Server 无法启动

### 可能原因

模式不匹配、配置校验或 listener 绑定失败。

### 检查方式

检查 `server.mode` 与 `GIN_MODE`，预检后观察实际 Start 错误。

### 解决方法

修正模式、地址和监听权限；新建 App 重试。

### 相关代码或配置

`server.toml`。

### 相关文档

[查看对应指南](Gin-HTTP-Server)。

## 端口被占用

### 可能原因

另一个进程已绑定相同地址。

### 检查方式

检查本机监听者与 `FORGE_SERVER_ADDR`。

### 解决方法

更换地址或按部署流程关闭原监听；不要复用失败的 App。

### 相关代码或配置

`server.addr`。

### 相关文档

[查看对应指南](Gin-HTTP-Server)。

## 健康检查失败

### 可能原因

应用未运行/开始关停，或必需探针失败/超时。

### 检查方式

先请求 live，再看 ready 的 components、required 与 status。

### 解决方法

修复必需资源和预算；仅可降级资源设可选。

### 相关代码或配置

`app.health_timeout` / `health_total_timeout`。

### 相关文档

[查看对应指南](Lifecycle-and-Shutdown)。

## Shutdown Timeout

### 可能原因

在途请求/升级连接、模块回调或 I/O 超过预算。

### 检查方式

区分等待 Context 与 App 总预算；追踪 Stop、排空及 Done。

### 解决方法

让回调响应取消，把升级连接交给 hook，并给容器留出充足终止窗口。

### 相关代码或配置

`app.shutdown_timeout` / `server.shutdown_timeout`。

### 相关文档

[查看对应指南](Lifecycle-and-Shutdown)。
