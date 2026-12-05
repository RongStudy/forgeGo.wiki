# 从零创建 HTTP 服务

准备 Go ≥ 1.26.0（建议使用项目验证过的 1.26.11）。以下项目只接入 Logger 和 Gin，用独立 Module 构建，不需要 MySQL、Redis 或 Docker。

```sh
mkdir -p hello-forge/configs/base
cd hello-forge
go mod init example.com/hello-forge
go get github.com/RongStudy/forgeGo@v1.0.0
```

保存为 `main.go`：

```go
package main

import (
	"context"
	"log"
	"net/http"
	"os"

	"github.com/RongStudy/forgeGo/forge"
	ginmodule "github.com/RongStudy/forgeGo/forge/modules/gin"
	logmodule "github.com/RongStudy/forgeGo/forge/modules/logger"
	"github.com/gin-gonic/gin"
)

func run(ctx context.Context) error {
	app, err := forge.NewContext(ctx,
		forge.WithConfigDir("configs"),
		forge.WithModules(logmodule.New(), ginmodule.New(ginmodule.WithRoutes(
			func(app *forge.App, engine *gin.Engine) error {
				engine.GET("/hello", ginmodule.Handler(app, func(ctx forge.Context, c *gin.Context) {
					ctx.Info("hello")
					c.JSON(http.StatusOK, gin.H{"message": "hello, forgeGo"})
				}))
				return nil
			},
		))),
	)
	if err != nil {
		return err
	}
	return app.RunContext(ctx)
}

func main() {
	if err := run(context.Background()); err != nil {
		log.Print(err)
		os.Exit(1)
	}
}
```

`configs/base/app.toml`：

```toml
[app]
name = "hello-forge"
```

`configs/base/logger.toml`：

```toml
[logger]
enabled = true
format = "json"
output = "stdout"
min_level = "info"
```

`configs/base/server.toml`：

```toml
[server]
enabled = true
addr = "127.0.0.1:8080"
```

```sh
go mod tidy
go build -o hello-forge .
FORGE_ENV=production GIN_MODE=release ./hello-forge
```

在另一个终端执行：

```sh
curl -fsS http://127.0.0.1:8080/hello
curl -fsS http://127.0.0.1:8080/health/live
curl -fsS http://127.0.0.1:8080/health/ready
```

第一个请求返回 `{"message":"hello, forgeGo"}`；健康接口在启动完成后返回 HTTP 200。回到服务终端按 `Ctrl+C`，或者向**业务二进制**发送 SIGTERM；`RunContext` 管理排空和模块清理。端口冲突时可设置 `FORGE_SERVER_ADDR=127.0.0.1:8081`，相应修改 `curl` 地址。

## 从维护中的模板起步

有意沿用项目布局时，从 [v1.0.0 web-only](https://github.com/RongStudy/forgeGo/tree/v1.0.0/examples/web-only) 复制整个目录到源码树之外，在目标目录执行 `go mod init`、固定上述版本、`go mod tidy`，再 `make run`。模板另含配置预检、路由测试、`watch_dev.go` / `watch_prod.go`。模板 Makefile 的开发工具通过独立的版本化命令调用，不需要复制根仓库 `go.mod` 或全部适配器。使用过本地 `replace` 时，参照[版本说明](Installation-and-Versioning)切换。

继续阅读：[Forge App](Forge-App) · [Gin](Gin-HTTP-Server) · [配置](Configuration-Guide) · [模板和示例](Examples-and-Templates)
