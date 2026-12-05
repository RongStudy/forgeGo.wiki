# 安装与版本管理

| 项目 | 发布基线 |
|---|---|
| GitHub Release / Tag | [v1.0.0](https://github.com/RongStudy/forgeGo/releases/tag/v1.0.0)，首个稳定版 |
| 发布时间 | 2026-12-04 06:53:48 UTC |
| Commit | `33ffc55fa81e61034be57f17761c9deb6ba12a50` |
| `main` | 本次核对时与标签指向同一提交，没有领先发布的远端提交 |
| Go | `go 1.26.0`；开发和发布验证 `go1.26.11` |
| 分发 | Go Module、GitHub 自动生成的源码归档；无单独上传的资产，无 Forge 二进制 |

在业务项目的 `go.mod` 所在目录执行：

```sh
go get github.com/RongStudy/forgeGo@v1.0.0
go mod tidy
go list -m github.com/RongStudy/forgeGo
```

本地联调可临时执行 `go mod edit -replace=github.com/RongStudy/forgeGo=../forgeGo`，正式发布前执行 `go mod edit -dropreplace=github.com/RongStudy/forgeGo`，再运行上面的固定版本命令和项目测试。提交业务模块的 `go.mod`、`go.sum`；示例是源码项目，无需将仓库的 lint、覆盖率等开发工具带进产品。

升级时将 `@v1.0.0` 换成实际已发布的目标 Tag，检查发布说明、Go 最低版本、配置预检和依赖变更；不要用文档中旧的 `Unreleased` 标题判断发布状态。首版说明未列面向早期正式稳定版的破坏项；从发布前源码迁移时仍需清理旧 `database.driver` 并换用显式 opener/方言。[兼容性与迁移](Compatibility-and-Stability)
