# 出站 HTTP 模块

普通请求是稳定的可选组件；高级工具和扩展为实验性。安装 `go get github.com/RongStudy/forgeGo/toolkit/httpclient@v1.0.0`，不依赖 Forge。

`forge/modules/httpclient` 根据 TOML 创建命名客户端。每个服务拥有各自的 HTTP 策略与连接池。独立程序可直接使用 `toolkit/httpclient`。例如入站 Gin 可以通过名字取得 `catalog`，再使用当前请求 Context 调用下游。

## 配置命名服务

配置根下的 `base/httpclient.toml` 保存公共配置。在 Forge 注册 `httpmodule.New()` 并启用该段。

```toml
[httpclient]
enabled = true

[httpclient.defaults]
timeout = "10s"
stream_timeout = "2m"
stream_idle_timeout = "30s"

[httpclient.logging]
enabled = true
```

为 `catalog` 创建 `base/services/catalog.toml`。服务文件直接从根写字段和子表。

```toml
base_url = "https://catalog.example.com/v1/"
timeout = "3s"

[headers]
Accept = ["application/json"]

[retry]
enabled = true
max_attempts = 3
```

- `production/services/catalog.toml` 或其他当前环境的同名文件可覆盖该服务。覆盖顺序是 Toolkit 默认值 → base 公共 → base 服务 → 当前环境公共 → 当前环境服务 → 显式环境绑定 → 程序覆盖。
- `FORGE_HTTPCLIENT_TIMEOUT` 对应公共超时 `httpclient.defaults.timeout`。命名服务可用 `forge.WithBindings(config.EnvBinding{Name: "CATALOG_TIMEOUT", Key: "httpclient.services.catalog.timeout"})`。逻辑路径供绑定和诊断使用。
- 服务名用小写字母开头，后续可包含小写字母、数字、`_` 和 `-`。模块启用后会创建保留的 `default` 客户端。它从公共配置取值，没有基址，因此请求必须使用绝对 URL。普通 `trusted` 命名服务要求 `base_url`。
- 模块先检查所有服务和身份配置，再发布注册表。启动阶段不向下游发探测请求，运行态 readiness 也不包含 HTTP Client 下游。该配置变更需要重启。

## 调用和复用

```go
package catalog

import (
	"context"
	"net/http"

	"github.com/RongStudy/forgeGo/forge"
	httpmodule "github.com/RongStudy/forgeGo/forge/modules/httpclient"
	"github.com/RongStudy/forgeGo/toolkit/httpclient"
)

type Item struct {
	ID string `json:"id"`
}

func Load(ctx context.Context, app *forge.App, id string) (Item, error) {
	client, err := httpmodule.Get(app, "catalog")
	if err != nil {
		return Item{}, err
	}
	req, err := client.NewRequest(ctx, http.MethodGet, "items/{id}",
		httpclient.WithPathParams(map[string]string{"id": id}))
	if err != nil {
		return Item{}, err
	}
	var item Item
	_, err = client.DoJSON(req, &item, httpclient.WithRoute("catalog.item"))
	return item, err
}
```

实际项目可在业务模块 `Init` 或 Gin 路由回调中取一次客户端，注入业务服务。`RegistryFrom(app)` 返回 App 所有的注册表，支持 `Names()`、`Default()` 和 `Get(name)`。按准确名字查找，缺失返回 `httpclient.ErrClientNotFound`。App 关停时统一关闭客户端。

用 `NewRequest` 搭配 `WithPathParams`、`WithQuery(url.Values)`、`WithHeaders(http.Header)` 和 `WithBody`。相对目标需要非空的 `BaseURL`。例如使用 `https://catalog.example.com/v1/` 作为基址时，`items/42` 解析为 `https://catalog.example.com/v1/items/42`。要保留基址中的目录前缀，基址路径须以 `/` 结尾，目标不能以 `/` 开头。请求级的 `WithTimeout`、`WithResponseLimit`、`WithRoute`、`WithRetry` 等传给 `Do` 类执行方法。可用 `GetJSON`、`PostJSON` 缩短常规调用。

## 接口稳定性

首个稳定版优先承诺普通请求构造、JSON／字节／文本响应、命名客户端装配和关停，以及现有重试与目标校验规则。

- **实验性流式接口。** `Stream`、`Replayable`、`Multipart`、`Download`、`DownloadFile`、`OpenSSE` 和 `ReceiveSSE`。配置中的 `stream_timeout`、`stream_idle_timeout`、`max_stream_body_bytes`、`max_download_body_bytes`、`max_multipart_parts` 和 `max_multipart_metadata_bytes` 也属于实验范围。
- **实验性扩展接口。** 自定义 Transport、`RoundTripper` 和 `UnsafeHTTPClient` 原生访问、认证和签名扩展、Cookie Jar、请求钩子、观察者、自定义解码器和 `toolkit/httpclient/resilience`。Forge 的 `WithClientOptions`、`WithCredentialBinding` 和 TOML `credential_binding` 同属实验范围。

实验接口或配置变更将在版本说明中列出，包含受影响的调用方式和迁移步骤。 [版本和兼容性](Compatibility-and-Stability)

## 请求类型和响应所有权

| 调用 | 行为 |
|---|---|
| `GetJSON`、`PostJSON`、`DoJSON` | 检查状态码，校验 JSON 类型并解码，内部关闭响应体 |
| `DoBytes`、`DoText`、`DoDecode` | 检查状态码，带上限地消费响应体，内部关闭。`DoDecode` 接受自定义解码器 |
| `Do`、`Stream` | 返回 `*http.Response`。调用方检查状态码并关闭 `Body`。使用 `Stream` 时按流配置执行 |
| `Multipart` | 搭配 `WithBody` 构造 multipart。`FilePart.Open` 每次请求尝试打开文件，适合可回放源。`FilePart.Reader` 为单次读取 |
| `Download` | 校验最终 HTTP `200` 后流式写入业务提供的 `io.Writer` |
| `DownloadFile` | 写同目录临时文件，检查完成后原子发布。默认不覆盖。`Replace` 在 Unix 使用原子替换 |
| `OpenSSE`、`ReceiveSSE` | `OpenSSE` 返回由调用方关闭的流，同一流由一个 goroutine 调用 `Next`。`ReceiveSSE` 使用回调接收事件，可显式启用有限重连 |

普通 `JSON`、`Form`、`Text` 和 `Bytes` 正文可重放。`Reader` 为一次性流，`Replayable` 通过工厂提供每次尝试的新 Reader。上传、下载和 SSE 都应传入可取消的 Context。SSE 用 `DefaultSSEOptions` 开始，支持行/事件上限、心跳超时、重连次数和退避。HTTP `204` 表示上游停止订阅。下游是否补发断线期间的事件取决于服务端协议。

## 超时、重试和访问目标

| 配置 | 主要默认值与行为 |
|---|---|
| 普通请求 `timeout` | `10s`，包括等待和消费响应，实际还受调用方 Context 限制 |
| `stream_timeout`、`stream_idle_timeout` | `2m`、`30s`，用于流的时间与读空闲预算 |
| `[transport]` | 拨号 `3s`，TLS 握手 `5s`，等待响应头 `8s`，总空闲连接 `100`、每主机空闲 `10`、每主机连接 `50`。启用 HTTP/2，`auto_gzip` |
| `[transport.proxy]` | 默认 `direct`，可信客户端也可显式选择 `environment` 或 `fixed` |
| `[limits]` | 请求体与普通响应体 `10 MiB`，流 `100 MiB`，下载 `1 GiB`，错误预览 `4 KiB` |
| `[retry]` | 应用重试默认关闭。启用后的默认总尝试数为 `3`，初始间隔 `200ms`、最大 `2s`，默认考虑 `408/429/502/503/504` 及部分暂时网络错误 |
| `[redirect]` | 默认 `same_origin`，最多 `5` 跳。跨源跳转必须设置 `redirect.mode = "allowlist"`，并将目标 HTTPS 源同时加入 `redirect.allowed_origins` 和 `target.allowed_origins` |
| `[target]` | 默认 `trusted` 且要求 HTTPS。可能由不可信输入决定的目标用独立的 `public_only` 客户端，并按业务限制允许的 origins 或 ports |

`target.allowed_origins` 非空时也约束首个请求。若设置了 `base_url`，该列表须同时包含它的源，例如 `https://catalog.example.com`，无需把该源加到 `redirect.allowed_origins` 才能发起首个请求。

只有在服务端明确支持去重时才对非幂等方法启用 `allow_keyed_non_idempotent`，并通过 `WithIdempotencyKey` 发送 key。请求有正文时需要可回放。`MaxAttempts` 包括第一次 Toolkit 尝试。即使应用层重试关闭，Go Transport 仍可能根据幂等头及连接状态重放无正文请求，所以服务端收到的次数可能多于 Toolkit 的尝试数。业务去重由服务端负责。[全部 TOML 字段和请求契约](https://github.com/RongStudy/forgeGo/blob/v1.0.0/docs/toolkit/httpclient-api-design.md)

## 身份与扩展

- 用 `WithCredentialBinding("catalog-reader", binding)` 注册凭据。`binding` 需要允许的 origins 和认证器或签名器。服务文件写 `credential_binding = "catalog-reader"`。`forge.Preflight` 可检查绑定名是否已注册。请求执行时，`Bearer(TokenFunc)` 从业务密钥源取得 token。工具包也提供 `Basic`、`HeaderAPIKey`、`QueryAPIKey` 以及签名接口。
- 客户端证书和私钥使用绝对路径，并在同一配置层成对配置。证书身份应限制到明确的 origin。自定义 CA 使用 `root_ca_file`。
- `WithClientOptions(name, ...)` 为已有客户端添加 `WithObserver`、`WithAttemptMiddleware` 或其它 Toolkit 选项。日志默认关闭。Forge 在启用日志时接入 `app.Log`，优先使用有界的业务标签并避免记录正文、凭据或完整 URL。[应用扩展和 TLS 配置](https://github.com/RongStudy/forgeGo/blob/v1.0.0/docs/toolkit/httpclient-implementation.md) · [HTTP 限速与熔断](Toolkit-HTTP-Resilience)
- `redact_headers` 和 `redact_query` 已弃用，可从现有 TOML 配置中移除。HTTP 日志本身会省略请求头、响应头和 URL 查询参数。

## 独立使用

用 `httpclient.DefaultConfig()` 后调整 BaseURL、连接预算和策略，再 `httpclient.New(cfg, options...)`。构造阶段不发送网络请求。并发复用同一个服务的客户端，应用结束后由拥有者调用 `Shutdown(ctx)`。独立管理多客户端时可用 `NewRegistry` 转移所有权，交给注册表统一关闭。`WithTransport` 克隆一个自有池，`WithRoundTripper` 借用调用方池。原生逃生接口绕开托管策略和在途追踪，`public_only` 模式禁止使用这些接口。关停开始后，从 Client 获取的原生入口会拒绝新请求，调用方应自行在关停前结束已发起的原生调用。[独立客户端完整示例](https://github.com/RongStudy/forgeGo/blob/v1.0.0/toolkit/httpclient/README.md)

## 排障与验证

- 用 `errors.As` 取 `*httpclient.Error`，查看 `Kind()`、`Meta().StatusCode` 和 `Attempts()`。`Preview()`、`Headers()` 及解包的原始错误可能含敏感信息，应先提取必要字段再记录。
- `KindPolicy` 常见于 HTTPS、目标或跳转限制。`KindAuth` 检查凭据绑定和允许 origin。`ErrResponseTooLarge` 检查当前 API 对应的正文上限。
- 服务查不到时检查 `WithModules`、模块 `enabled`、配置目录和命名文件。测试本地明文 HTTP 时为专用测试客户端显式下调 HTTPS 限制，生产保持 HTTPS 默认值。

```sh
go test ./toolkit/httpclient/... ./forge/modules/httpclient
go test -tags=dev ./forge/modules/httpclient
```

[首页](Home) · [配置字段](Configuration-Reference) · [稳定性](Compatibility-and-Stability)

## 可编译示例：独立调用与单次重试策略

将下列函数放在业务包中。`Search` 的 `baseURL` 和传给 `Create` 的客户端的 `BaseURL` 都需是非空的 HTTPS 服务地址，例如 `https://catalog.example.com/v1/`。保留末尾 `/` 才能将相对目标 `items` 解析到 `/v1/items`。常驻服务应复用一个 `*Client`。`GetJSON` 的参数是请求构造选项，需要执行选项时改用 `NewRequest` + `DoJSON`。

```go
package outgoing

import (
	"context"
	"errors"
	"net/http"
	"net/url"
	"time"

	"github.com/RongStudy/forgeGo/toolkit/httpclient"
)

func Search(ctx context.Context, baseURL string) (items []string, err error) {
	cfg := httpclient.DefaultConfig()
	cfg.BaseURL = baseURL
	client, err := httpclient.New(cfg)
	if err != nil {
		return nil, err
	}
	defer func() {
		stop, cancel := context.WithTimeout(context.WithoutCancel(ctx), 2*time.Second)
		defer cancel()
		err = errors.Join(err, client.Shutdown(stop))
	}()
	retry := httpclient.DefaultRetryPolicy()
	retry.Enabled = true
	req, err := client.NewRequest(ctx, http.MethodGet, "items",
		httpclient.WithHeaders(http.Header{"Accept": {"application/json"}}),
		httpclient.WithQuery(url.Values{"limit": {"10"}}))
	if err != nil {
		return nil, err
	}
	_, err = client.DoJSON(req, &items, httpclient.WithTimeout(3*time.Second), httpclient.WithRetry(retry))
	if err != nil {
		return nil, err
	}
	return items, nil
}

func Create(ctx context.Context, client *httpclient.Client, name string) (string, error) {
	var item struct {
		ID string `json:"id"`
	}
	_, err := client.PostJSON(ctx, "items", map[string]string{"name": name}, &item)
	if err != nil {
		return "", err
	}
	return item.ID, nil
}
```

## 可编译示例：实验性传输辅助

以下传输函数需要业务 Context，以及配置了非空 `BaseURL` 的客户端，例如 `https://catalog.example.com/v1/`。这些函数使用相对路径，不能直接传入没有基址的 `default` 客户端。`CopyStream` 出错时目标可能已经收到部分字节。`Save` 默认不覆盖文件。`Upload` 在发送尝试中才打开文件，业务应保证文件在重试间保持一致。该示例不主动开启 POST 重试。`Events` 处理一条事件后关闭流。持续订阅时可在同一 goroutine 循环 `Next`，或改用 `ReceiveSSE`。

```go
package transfer

import (
	"context"
	"errors"
	"fmt"
	"io"
	"net/http"
	"os"
	"path/filepath"

	"github.com/RongStudy/forgeGo/toolkit/httpclient"
)

func CopyStream(ctx context.Context, client *httpclient.Client, dst io.Writer) (err error) {
	req, err := client.NewRequest(ctx, http.MethodGet, "stream")
	if err != nil {
		return err
	}
	res, err := client.Stream(req)
	if err != nil {
		return err
	}
	defer func() { err = errors.Join(err, res.Body.Close()) }()
	if res.StatusCode != http.StatusOK {
		return fmt.Errorf("unexpected status: %d", res.StatusCode)
	}
	_, err = io.Copy(dst, res.Body)
	return err
}

func Save(ctx context.Context, client *httpclient.Client, dst string) error {
	req, err := client.NewRequest(ctx, http.MethodGet, "archive")
	if err != nil {
		return err
	}
	_, err = client.DownloadFile(req, dst, httpclient.DownloadOptions{})
	return err
}

func Upload(ctx context.Context, client *httpclient.Client, path string) ([]byte, error) {
	body := httpclient.Multipart(httpclient.MultipartSpec{Files: []httpclient.FilePart{{
		Field: "file", Filename: filepath.Base(path), Size: -1,
		Open: func(ctx context.Context) (io.ReadCloser, error) {
			if err := ctx.Err(); err != nil {
				return nil, err
			}
			return os.Open(path)
		},
	}}})
	req, err := client.NewRequest(ctx, http.MethodPost, "uploads", httpclient.WithBody(body))
	if err != nil {
		return nil, err
	}
	data, _, err := client.DoBytes(req)
	return data, err
}

func Events(ctx context.Context, client *httpclient.Client) (event httpclient.Event, err error) {
	req, err := client.NewRequest(ctx, http.MethodGet, "events")
	if err != nil {
		return event, err
	}
	stream, err := client.OpenSSE(req, httpclient.DefaultSSEOptions())
	if err != nil {
		return event, err
	}
	defer func() { err = errors.Join(err, stream.Close()) }()
	return stream.Next()
}

func WithObserver(observe httpclient.Observer) (*httpclient.Client, error) {
	return httpclient.New(httpclient.DefaultConfig(), httpclient.WithObserver(observe))
}
```

最后一个构造函数演示可选的观测扩展，成功时调用方拥有返回实例。`WithBeforeRequest` 操作逻辑请求，`WithBeforeAttempt` 作用于尝试，`WithAfterHeaders` 可检查已收到的头，`WithBeforeDecode` 针对解码前阶段。回调须遵守 Context、并发安全和有界耗时，不要将敏感字段或原始响应内容当作标签。熔断统计按中间件包裹的尝试处理，见 [HTTP Resilience](Toolkit-HTTP-Resilience)。
