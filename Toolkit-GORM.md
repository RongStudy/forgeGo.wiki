# Forge GORM 适配器

`github.com/RongStudy/forgeGo/forge/modules/gorm` 是稳定、可选的 Forge 模块。`go get github.com/RongStudy/forgeGo/forge/modules/gorm@v1.0.0`。安装不会替应用选数据库；Core、纯 SQL Toolkit 不依赖 GORM。

`New(opener, dialect)` 将方言绑定到已经按 `[database]` 配置的 `*sql.DB`。使用 MySQL 可注册 `forge/modules/gorm/mysql.New()`，其内置 opener 和方言共用一个池。SQLite 示例则显式引入独立方言并使用 `gormlite.OpenDB(pool)`。不要在方言里另用 DSN 创建池：`ErrPoolMismatch` 表示方言返回了不同池；`ErrMissingDialector` 表示没有提供方言。

以下业务包接线可单独编译。把 `Module()` 返回值放进 `forge.WithModules`，提供注入的 `FORGE_DATABASE_DSN`，并创建 `configs/base/database.toml`，写 `[database]` 和 `enabled=true`。

```go
package storage

import (
	"context"

	"github.com/RongStudy/forgeGo/forge"
	gormmodule "github.com/RongStudy/forgeGo/forge/modules/gorm"
	mysqlmodule "github.com/RongStudy/forgeGo/forge/modules/gorm/mysql"
)

func Module() *mysqlmodule.Module { return mysqlmodule.New() }

func PingQuery(ctx context.Context, app *forge.App) (int, error) {
	db, err := gormmodule.Get(app)
	if err != nil {
		return 0, err
	}
	var one int
	err = db.WithContext(ctx).Raw("SELECT 1").Scan(&one).Error
	return one, err
}
```

`gormmodule.SQLDB(app)` 访问原生池；`NewNamed` / `GetNamed` / `NamedSQLDB` 可注册并访问同一 App 下互相独立的连接。默认 GORM 和纯 SQL 不能同时占用 `database` 模块名；可通过纯 SQL 的访问器借用默认 GORM 池，也可另建 `database_reports` 纯 SQL 模块。`health_required` 控制 readiness，并不禁用启动 Ping。App 在逆序关停中关闭池，业务自己管理迁移和事务。SQLite 内存库通常需要保证连接复用，否则不同物理连接会看到不同数据库。

[SQL 与驱动](Toolkit-Database) · [配置参考](Configuration-Reference) · [SQLite 示例](https://github.com/RongStudy/forgeGo/tree/v1.0.0/examples/web-sqlite)
