为了在集成到你的系统后能正常运行，SDK 需要以下两个部分的配置：

- 商户配置。例如，商户 API 私钥、商户 API 证书序列号、APIv3Key 等。
- HTTP 配置。例如，超时时间、代理地址等。

## 商户配置

商户配置主要是商户的身份信息，用于构造请求的签名和验证应答的签名。

为了适配开发者不同的密钥基础设施，SDK 对商户配置做了抽象。

- 面向底层 HttpClient，将配置抽象成身份认证实体 `Credential` 和应答验证实体 `Validator`。

- 面向开发者，SDK 使用 `Config` 接受商户配置，并为 HTTP 客户端提供所需的 `Credential` 和 `Validator`。

如果你在你的服务内部署商户 API 私钥，只需使用 SDK 提供的 `Config` 实现类，基本的配置方法见下表。

| 方法       | 说明     |
| ------------ | ---------- |
| merchantId(String) | 商户号  |
| merchantSerialNumber(String) | 商户 API 证书的证书序列号 |
| privateKey(String) | 私钥字符串 |
| privateKey(PrivateKey) | 私钥对象 |
| privateKeyFromPath(String) | 本地私钥文件的路径字符串 |

### 使用 RSAAutoCertificateConfig

我们推荐使用 `RSAAutoCertificateConfig`，使用成本最低，效果更好。因为它提供的定时更新平台证书，消除了微信支付平台证书的人工维护。

除了一般的配置方法外，它新增的配置方法见下表。

| 方法       | 说明     |
| ------------ | ---------- |
| apiV3Key(String) | APIv3 密钥  |

```java
Config config =
    new RSAAutoCertificateConfig.Builder()
        .merchantId(merchantId)
        .privateKeyFromPath(privateKeyPath)
        .merchantSerialNumber(merchantSerialNumber)
        .apiV3Key(apiV3key)
        .build();

// 以JsapiService为例，使用 config 初始化 service
JsapiService service = new JsapiService.Builder().config(config).build();
```

`RSAAutoCertificateConfig` 通过 `RSAAutoCertificateProvider` 自动下载微信支付平台证书。
`RSAAutoCertificateProvider` 会启动一个后台线程，定时更新证书（目前设计为60分钟），以实现证书过期时的新老证书平滑切换。

构造 `RSAAutoCertificateConfig` 会执行首次下载。如果首次下载失败，构造将失败，并抛出异常。

如果在后续更新时下载失败，则不抛出异常，并继续使用之前的证书。

### 使用 RSAConfig

如果你不想使用 SDK 提供的定时更新平台证书，你可以使用 `RSAConfig` 加载本地证书。

除了一般的配置方法外，它新增的配置方法见下表。

| 方法       | 说明     |
| ------------ | ---------- |
| wechatPayCertificatesFromPath(String...) | 本地微信支付平台证书的路径，支持多个  |
| wechatPayCertificates(String...) | 微信支付平台证书字符串，支持多个  |

```java
Config config =
    new RSAConfig.Builder()
        .merchantId(merchantId)
        .privateKeyFromPath(privateKeyPath)
        .merchantSerialNumber(merchantSerialNumber)
        .wechatPayCertificatesFromPath(wechatPayCertificatePath)
        .build();

// 以JsapiService为例，使用 config 初始化 service
JsapiService service = new JsapiService.Builder().config(config).build();
```

## 网络配置

SDK 使用 [OkHttp](https://square.github.io/okhttp/) 作为底层的 HTTP 客户端。

### 使用 DefaultHttpClientBuilder

如果开发者不熟悉 OkHttp，推荐使用 SDK 封装的 DefaultHttpClientBuilder 来构造 HTTP 客户端。

目前支持的网络配置方法见下表。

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
