# SDK 配置指引

为了 SDK 集成到你的系统后能正常运行，它需要以下两个部分的配置：

- 商户配置。例如，商户 API 私钥、商户 API 证书序列号、APIv3Key 等。
- HTTP 配置。例如，超时时间、代理地址等。

## 商户配置

商户配置主要是商户的身份信息。SDK 使用 `Config` 并提供所需信息。

### RSAAutoCertificateConfig

### RSAConfig

最后提醒广大开发者：商户 API 私钥是非常敏感的信息，请妥善保管，一定要避免泄漏！

## 网络配置

SDK 使用 [OkHttp](https://square.github.io/okhttp/) 作为底层的 HTTP 客户端。

### DefaultHttpClientBuilder

如果开发者不熟悉 OkHttp，推荐使用 SDK 封装的 DefaultHttpClientBuilder 来构造 HTTP 客户端。

目前支持的网络配置项见下表。

|  方法            | 说明    | 默认值 | OkHttp 文档 |
|------------------|--------|----------|--------|
| readTimeoutMs    |        |  10秒10*1000）        | [OkHttpClient/Builder/readTimeout](https://square.github.io/okhttp/4.x/okhttp/okhttp3/-ok-http-client/-builder/read-timeout/)       |
| writeTimeoutMs   |        | 10秒(10*1000)         | [OkHttpClient/Builder/writeTimeout](https://square.github.io/okhttp/4.x/okhttp/okhttp3/-ok-http-client/-builder/write-timeout/) |
| connectTimeoutMs |        | 10秒10*1000）         | [OkHttpClient/Builder/connectTimeout](https://square.github.io/okhttp/4.x/okhttp/okhttp3/-ok-http-client/-builder/connect-timeout/)       |
| proxy            |        | 无         | [OkHttpClient/Builder/proxy](https://square.github.io/okhttp/4.x/okhttp/okhttp3/-ok-http-client/-builder/proxy/)       |

下面的示例演示了如何使用 OkHttpClient 初始化某个具体的业务 Service。

```java
HttpClient httpClient =
    new DefaultHttpClientBuilder()
        .config(config)
        .connectTimeoutMs(500)
        .build();

// 以JsapiService为例，使用 httpclient 初始化 service
JsapiService service = new JsapiService.Builder().httpclient(httpClient).build();
```

### 使用自定义 OkHttpClient

SDK 支持使用方自定义 OkHttpClient。这样开发者可以直接从底层配置 HTTP 的行为，例如：超时、重试、[HTTP 拦截器](https://square.github.io/okhttp/features/interceptors/)。

### 代理配置
