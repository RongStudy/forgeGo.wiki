# Forge App

`github.com/RongStudy/forgeGo/forge` 提供 App 装配和生命周期。每个 App 拥有自己的模块实例、资源表和配置快照。业务入口传递根 Context，而 HTTP handler 继续传递请求自己的 Context。

| 阶段 | 接口 |
|---|---|
| 装配 | `New(opts...)` / `NewContext(ctx, opts...)` 读取配置并检查模块图；尚未发布资源 |
| 离线预检 | `Preflight(ctx, keys, opts...)` 报告环境、模块开关、启动顺序、键是否存在及来源；不绑定端口、不连接后端 |
| 手动启动 | `Start(ctx)` 在内部先调用所有 `Init`，再调用所有 `Start`；没有独立的公开 App.Init |
| 手动等待 | `Wait(ctx)` 等待失败、取消或停止；手动装配方负责 `Shutdown(ctx)` |
| 托管运行 | `Run()` / `RunContext(ctx)` 管理启动、退出信号、错误和清理 |
| 状态与健康 | `State()`、`Done()`、`Live()`、`Readiness(ctx)` |

`WithConfigDir` 默认 `configs`；`WithEnvironment` 显式选择环境，`WithEnvironmentFromEnv` 改为读取指定变量，选项顺序决定最终行为。用 `WithModules` 注册本 App 的实例；`WithSchemas`、`WithValidators`、`WithBindings`、`WithOverrides`、`WithSensitiveKeys` 扩展配置。`WithFallbackLogger` 可替换无 Logger 模块时的 JSON/stderr 日志；`WithDynamicSections` 用于开发期业务配置。

完整 HTTP 程序见[快速开始](Getting-Started)。以下手动生命周期示例需要一个空的 `configs` 目录。它只忽略 `Wait` 直接返回的 `ctx.Err()`，保留包装了取消错误的关键故障。需要完整处理并发故障时使用 `RunContext(ctx)`，它会在关停结束后再次检查关键故障，覆盖 `Wait` 返回和关停受理之间的竞态。

```go
package main

import (
	"context"
	"errors"
	"log"
	"os"
	"os/signal"
	"syscall"
	"time"

	"github.com/RongStudy/forgeGo/forge"
	"github.com/RongStudy/forgeGo/toolkit/config"
)

func run() error {
	ctx, cancel := signal.NotifyContext(context.Background(), os.Interrupt, syscall.SIGTERM)
	defer cancel()
	app, err := forge.NewContext(ctx, forge.WithEnvironment(config.Production))
	if err != nil {
		return err
	}
	if err := app.Start(ctx); err != nil {
		return err
	}
	app.Context(ctx).Info("service started")
	waitErr := app.Wait(ctx)
	if waitErr == ctx.Err() {
		waitErr = nil
	}
	stop, release := context.WithTimeout(context.WithoutCancel(ctx), 20*time.Second)
	defer release()
	return errors.Join(waitErr, app.Shutdown(stop))
}

func main() {
	if err := run(); err != nil {
		log.Print(err)
		os.Exit(1)
	}
}
```

`Settings()` 是静态 App 配置；`Config()` 读取当前快照。用 `Source` 排查覆盖，用 `Redacted` 输出诊断。`app.Context(parent)` 显式绑定 App，`forge.FromContext(parent).App()` 在无绑定时返回 nil。用适配器的 `Get` 在依赖初始化后借用原生句柄；状态进入终态后建新 App，勿复用旧模块。通过 `errors.Is` 区分 `ErrModuleNotRegistered`、`ErrModuleDisabled`、`ErrResourceUnavailable` 等，通过 `errors.As` 检查配置错误来源。

参见 [模块系统](Module-System) · [关停](Lifecycle-and-Shutdown) · [配置参考](Configuration-Reference)。
