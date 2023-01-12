为了在集成到你的系统后能正常运行，SDK 需要以下两个部分的配置：

- 商户配置。例如，商户 API 私钥、商户 API 证书序列号、APIv3Key 等。
- HTTP 配置。例如，超时时间、代理地址等。

## 商户配置

### 设计

商户配置主要是商户的身份信息，用于构造请求的签名和验证应答的签名。

由于该部分信息非常敏感，不同商户有着处理方式。常见的方案有以下几种：

- （不推荐）私钥部署到业务服务器。
- 私钥部署在配置系统中，并允许业务服务器访问。
- （推荐）私钥存储在密钥管理系统中，仅允许中心化的签名服务访问。签名服务为业务服务提供签名、验签服务。

> **Note**
>
> 商户 API 私钥是非常敏感的信息，请妥善保管，一定要避免泄漏！

为了适配开发者不同的密钥基础设施，SDK 对商户配置做了抽象。

面向开发者，SDK 使用 `Config` 接受商户配置，并为 HTTP 客户端提供所需信息。

面向底层，将配置抽象成身份认证实体 `Credential` 和应答验证实体 `Validator`。

### 使用 RSAAutoCertificateConfig

### 使用 RSAConfig

## 网络配置

### 设计

SDK 使用 [OkHttp](https://square.github.io/okhttp/) 作为底层的 HTTP 客户端。

### 使用 DefaultHttpClientBuilder

如果开发者不熟悉 OkHttp，推荐使用 SDK 封装的 DefaultHttpClientBuilder 来构造 HTTP 客户端。

目前支持的网络配置项见下表。

|  方法            | 说明    | 默认值 | 更多信息 |
|------------------|--------|----------|--------|
| `readTimeoutMs()`    |   设置新连接的默认读超时     |  10*1000(10秒）        | [OkHttpClient/Builder/readTimeout](https://square.github.io/okhttp/4.x/okhttp/okhttp3/-ok-http-client/-builder/read-timeout/)       |
| `writeTimeoutMs()`   |   设置新连接的默认写超时     | 10*1000(10秒)         | [OkHttpClient/Builder/writeTimeout](https://square.github.io/okhttp/4.x/okhttp/okhttp3/-ok-http-client/-builder/write-timeout/) |
| `connectTimeoutMs()` |   设置新连接的默认连接超时     | 10*1000(10秒）         | [OkHttpClient/Builder/connectTimeout](https://square.github.io/okhttp/4.x/okhttp/okhttp3/-ok-http-client/-builder/connect-timeout/)       |
| `proxy()`            |    设置客户端创建的连接时使用的 HTTP 代理    | 无         | [OkHttpClient/Builder/proxy](https://square.github.io/okhttp/4.x/okhttp/okhttp3/-ok-http-client/-builder/proxy/)       |

下面的示例演示了如何使用 DefaultHttpClientBuilder 初始化某个具体的业务 Service。

```java
HttpClient httpClient =
    new DefaultHttpClientBuilder()
        .config(config)
        .connectTimeoutMs(500)
        .build();

// 以JsapiService为例，使用 httpclient 初始化 service
JsapiService service = new JsapiService.Builder().httpclient(httpClient).build();
```

### 使用自定义 OkHttpClient.Builder

SDK 支持使用方自定义 OkHttpClient。这样开发者可以直接从底层更丰富地配置 HTTP 的行为，例如：超时、重试、[HTTP 拦截器](https://square.github.io/okhttp/features/interceptors/)。

下面的示例演示了如何使用 OkHttpClient.Builder 初始化。更多配置，请直接查阅 [OkHttpClient.Builder 的文档](https://square.github.io/okhttp/3.x/okhttp/okhttp3/OkHttpClient.Builder.html)。

```java
// 以设置 OkHttpClient 的超时为例
OkHttpClient client = new OkHttpClient.Builder()
    .connectTimeout(10, TimeUnit.SECONDS)
    .writeTimeout(10, TimeUnit.SECONDS)
    .readTimeout(30, TimeUnit.SECONDS)
    .build();

// 使用 okHttpClient() 设置自定义 OkHttpClient
HttpClient httpClient =
    new DefaultHttpClientBuilder()
        .config(config)
        .okHttpClient(client)
        .build();

使用 httpclient 初始化 service
JsapiService service = new JsapiService.Builder().httpclient(httpClient).build();
```

### 代理配置
