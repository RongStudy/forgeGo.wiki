# 模块系统

模块实现 `Name() string`、`DependsOn() []string`、`Init(context.Context, *forge.App) error`、`Start(context.Context) error`、`Stop(context.Context) error`。用 `forge.WithModules` 注册独立实例；模块名小写 snake case 且唯一。没有 `ConfiguredModule` 的模块注册即启用；实现接口时以 `ConfigSpec.Section` 对应配置，schema 须有 `enabled`。未注册的内置模块只接受 `enabled=false` 占位。

硬依赖缺失或禁用、重复名称/配置段、依赖成环都阻止启动；`OptionalDependsOn` 只对已注册且启用的模块排序。同深度保留注册顺序。数据库、Redis、出站 HTTP 等可在 Logger 已启用时排在它之后；Gin 需要业务资源时用 `WithDependencies` 显式声明。不要从 `Init`、`Start` 或 `Stop` 重入 App 生命周期。

以下完整业务包把自有服务发布到 App，并借用前置日志模块；传入 `forge.WithModules(logmodule.New(), &catalog.Module{})`。模块实例仅属于一个 App。

```go
package catalog

import (
	"context"

	"github.com/RongStudy/forgeGo/forge"
	logmodule "github.com/RongStudy/forgeGo/forge/modules/logger"
	"github.com/RongStudy/forgeGo/toolkit/logger"
)

type Service struct{ log *logger.Logger }

type Module struct{}

var _ forge.Module = (*Module)(nil)

func (*Module) Name() string        { return "catalog" }
func (*Module) DependsOn() []string { return []string{"logger"} }
func (m *Module) Init(_ context.Context, app *forge.App) error {
	log, err := logmodule.Get(app)
	if err != nil {
		return err
	}
	return app.Provide(m.Name(), &Service{log: log})
}
func (*Module) Start(context.Context) error { return nil }
func (*Module) Stop(context.Context) error  { return nil }
func Get(app *forge.App) (*Service, error)  { return forge.Get[*Service](app, "catalog") }
```

示例没有自有连接；真正拥有资源的模块要能清理部分 `Init`，可在 `Stop(ctx)` 收尾并限制等待。`HealthModule` 的 `HealthRequired` 决定探针是否影响聚合就绪；`PreflightModule` 只能检查配置和注册选项，不应产生外部 I/O。后台关键任务失败用 `app.Fail` 通知应用。`StartedNotifier` 在生命周期锁外同步运行，可能与关停并行，适合诊断。

参见 [App](Forge-App)、[Gin](Gin-HTTP-Server)、[SQL](Toolkit-Database)、[Redis](Toolkit-Redis)、[HTTP](Toolkit-HTTP-Client)。
