# forgeGo 中文技术手册

forgeGo 帮助 Go 后端服务统一配置、组件装配、运行和关停。**Forge** 是基于 Gin 的应用库，管理模块、依赖和资源生命周期；**Toolkit** 是可独立使用的基础设施包。业务通过 Go Modules 引入需要的包，构建自己的程序，无需 Forge CLI 或独立 Forge 二进制。

```mermaid
flowchart TD
  B[业务应用] --> F[Forge App]
  B --> T[Toolkit 独立组件]
  F --> M[按需注册的适配模块]
  M --> T
  M --> N[Gin、GORM、Prometheus 等原生能力]
```

本文以 **[v1.0.0](https://github.com/RongStudy/forgeGo/releases/tag/v1.0.0)** 为基线。这是 2026 年 12 月 4 日发布的首个稳定版；最低 Go **1.26.0**，项目开发与发布工具链 **1.26.11**。

| 你要做什么 | 从这里开始 |
|---|---|
| 创建可运行的 Web 服务 | [快速开始](Getting-Started)、[安装与版本](Installation-and-Versioning) |
| 了解框架适用范围 | [项目概览](Project-Overview)、[架构](Architecture) |
| 装配模块、接入 Gin、优雅关停 | [App](Forge-App)、[模块](Module-System)、[Gin](Gin-HTTP-Server)、[生命周期](Lifecycle-and-Shutdown) |
| 只使用基础组件 | [配置](Toolkit-Config)、[日志](Toolkit-Logger)、[关联 ID](Toolkit-LogContext)、[SQL](Toolkit-Database)、[GORM](Toolkit-GORM)、[Redis](Toolkit-Redis)、[HTTP](Toolkit-HTTP-Client)、[限流与熔断](Toolkit-HTTP-Resilience)、[集合](Toolkit-Collection) |
| 配置环境、开发、验证或上线 | [配置指南](Configuration-Guide)、[字段参考](Configuration-Reference)、[开发](Development-Guide)、[测试](Testing-and-Quality)、[部署](Deployment-Guide)、[示例](Examples-and-Templates) |
| 排障、升级和维护 | [排障](Troubleshooting)、[FAQ](FAQ)、[兼容性](Compatibility-and-Stability)、[依赖与安全](Dependencies-and-Security)、[术语](Glossary) |
