# 常见问题

**Forge 和 Toolkit 有什么区别？能否只用 Toolkit？** 可以。Toolkit 提供独立组件；Forge 管理应用级装配和运行。[项目概览](Project-Overview)

**一定要用 Gin、GORM、Redis、Docker 或 Forge CLI 吗？** 不需要。Gin、GORM、Redis 都是按需注册的模块，应用可以只注册自己的 Module 或只有 Logger。可直接部署业务二进制；没有 Forge CLI。[模块系统](Module-System) · [部署](Deployment-Guide)

**能注册多个数据库吗？怎么用自己的驱动？** `NewNamed` 给独立 SQL/GORM 池分配配置和探针；在 Go 代码传入 opener 和可选方言。其他客户端可用自定义模块。[Database](Toolkit-Database) · [GORM](Toolkit-GORM)

**怎么访问底层对象？** 用适配器的 `Get`；在依赖就绪后获取，业务不负责关闭 App 所有的资源。[App](Forge-App)

**生产怎么禁用开发功能？如何重载？** 不带 `dev` 构建并明确选择 production。开发文件监听需要 `dev.Enable` 且仅支持文档所列动态配置；独立 Toolkit 可主动执行同步重载。[开发](Development-Guide) · [配置](Toolkit-Config)

**优雅关停还要做什么？** `RunContext` 接管信号和逆序停止，但业务仍负责释放自己创建的资源，外部 HTTP Server 和升级连接必须由所有者排空。[关停](Lifecycle-and-Shutdown)

**升级如何验证？** 固定发布 Tag，核对兼容范围、预检和业务测试，再以真实部署参数演练。[安装](Installation-and-Versioning) · [兼容性](Compatibility-and-Stability)
