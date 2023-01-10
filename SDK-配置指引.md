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

### 自主初始化 OkHttpClient

### 代理配置

