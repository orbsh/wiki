# 身份认证与令牌选型

> **语言：** 中文（主文档，暂无英文版）

**核心论点**：认证体系里有两根可分离的轴——协议（身份如何跨信任域传递）与令牌（凭据用什么载体承载）。第三根轴是边界（在哪验、由谁验），它决定这两根轴该不该出现在内网，单独成篇：[安全架构](security-architecture.md)。

## 协议轴：每个标准解决哪一层

认证协议常被当成可互换的选项，实际上它们不回答同一个问题。拆开看只有两类问题：**身份数据存在哪、怎么被查询**，以及**身份如何被证明、跨不跨信任域**。

LDAP（轻量级目录访问协议）属于前者。它是面向目录数据的查询协议，典型载体是 Active Directory：应用直连目录服务器做账号校验、读组织架构，自托管软件与传统内网大量采用这个形态。OIDC（OpenID Connect）属于后者，是构建在 OAuth 2.0 之上的现代身份认证层，靠重定向加标准 Token（JWT）完成跨信任域登录与单点登录，服务对象是 Web、移动 App 与云原生应用。

两者并不互斥，常见形态是上下分层：外部应用对接 OIDC 网关，账号数据仍落在 LDAP 目录里。

| 协议 / 标准 | 核心定位 | 传输与数据格式 | 典型场景 |
|:--|:--|:--|:--|
| OIDC | 身份认证（我是谁） | JSON / JWT over HTTPS | 现代 Web、移动端、跨平台单点登录、第三方联合登录 |
| OAuth 2.0 / 2.1 | 资源访问授权（能干什么） | JSON / Token over HTTPS | API 网关鉴权、第三方平台接口授权 |
| SAML 2.0 | 企业级传统网页 SSO | XML over HTTPS | 大型传统企业、政府高校、B2B SaaS 对接企业客户 |
| SCIM 2.0 | 账号生命周期自动同步 | JSON / REST | 主身份库向下游应用同步员工的入、转、调、离 |
| FIDO2 / WebAuthn | 无密码认证（Passkey） | 加密挑战-响应 over HTTPS | 替代密码、防钓鱼的高安全登录（指纹 / 面容 / 硬件密钥） |
| Kerberos | 内网无感票据认证 | 二进制票据 TCP/UDP | Windows AD 域控环境、传统局域网服务器集群 |

OAuth 2.1 是 2.0 的收敛版（强制 PKCE、移除隐式流），把多年实践里被证明不安全的分支直接删掉，而不是留成可选项——这一点与下文对 JWT `alg` 协商的批评同源。

## 令牌轴：三类令牌与两种载体

OIDC 流程结束后发出的令牌不止一种，分工按「谁读、能拿去干什么」划：

- **ID Token（身份令牌）**：给客户端前端读，确认用户身份、展示基础信息。不能拿去请求后端业务 API。
- **Access Token（访问令牌）**：放进请求头（`Authorization: Bearer <token>`）访问受保护的后端接口。
- **Refresh Token（刷新令牌）**：Access Token 过期后静默换取新令牌。

Access Token 常用 JWT 作载体，而 JWT 有两种安全形态：

- **JWS（签名型）**：三段式 `Header.Payload.Signature`。防篡改但不保密——Payload 只是 Base64Url 编码，任何人可解。所以只放用户 ID、过期时间、基础角色，密码这类东西永远不进。
- **JWE（加密型）**：五段式。既防篡改又保密，用于跨不可信网络传输身份证号、金融隐私这类高敏信息。

「用 JWT」只是选了载体格式，没回答该不该用。载体本身的安全性另有账要算，见后文「令牌载体：无状态与状态」。

## 令牌载体：无状态与状态

网关用 OIDC 不等于后端要读 JWT。浏览器侧的用户会话仍可以是 Cookie Session，JWT 只在跨 host 传递身份时出现（Google 就是这么用的，而且有专门团队维护）。下面讨论的是**载体本身的取舍**，它不随协议选择而变。

### 无状态的本质

无状态认证的核心承诺是：**服务端不需要存储任何认证状态**。验证一个请求只需要请求本身携带的信息 + 服务端持有的密钥/公钥。

```
请求 → 服务端提取凭据 → 本地验证（签名/证书链） → 放行或拒绝
```

这消除了共享状态存储（Redis/数据库 session store）的依赖，在分布式系统中有天然优势：水平扩展不需要 sticky session，服务重启不丢失认证状态。

**但这个承诺有代价**：服务端无法主动撤销一个已签发的凭据（除非引入外部状态——这恰恰打破了无状态的前提）。

### JWT：一个被误用的标准

JWT（JSON Web Tokens）试图解决的问题是对的：用签名的 token 替代服务端 session。但它在设计上存在根本缺陷。

规范层面的问题：

1. **仅设计用于极短生命周期**（~5 分钟或更短）。JWT 规范明确说 token 应该很快过期。但实际用法几乎全是长生命周期 session token——这不在规范的设计意图内。
2. **算法协商是安全灾难**。JWT 的 `alg` 头允许客户端指定验证算法。攻击者可以把 `alg` 改成 `none`（无签名）或 `HS256`（用公开的 HMAC 密钥签名），服务器如果不做严格校验就会接受伪造的 token。[Paragonie 的分析](https://paragonie.com/blog/2017/03/jwt-json-web-tokens-is-bad-standard-that-everyone-should-avoid)详述了这个问题。
3. **payload 可读不可改**。JWT 的 payload 是 base64 编码而非加密。任何人都能解码看到内容。虽然签名保证了完整性，但**信息泄露**是另一个维度的风险。

「无状态」是个谎言。JWT 号称无状态，但安全地使用 JWT 必须引入状态：

| 场景 | 无状态？ | 实际需要 |
|:--|:--|:--|
| Token 吊销（用户登出/密码泄露） | ❌ | 黑名单（Redis/DB） |
| Token 刷新 | ❌ | Refresh token 存储 |
| 权限变更 | ❌ | 重新签发 or 查库验证 |
| 并发登录控制 | ❌ | 服务端 session 记录 |

**结论**：JWT 在理论上是无状态的，在实践中不得不引入状态来弥补安全缺陷。既然必须有状态存储，不如直接用 session-based 方案——更简单、更安全、更灵活。

### PASETO：JWT 的正确替代

PASETO（Platform-Accountable Security Tokens）是为了解决 JWT 的设计缺陷而诞生的。

| 特性 | JWT | PASETO |
|:--|:--|:--|
| 算法选择 | 客户端指定（`alg` 头） | 服务端决定（版本号隐含） |
| 签名算法 | 多种，含不安全选项 | 仅安全算法（Ed25519, RSA-PSS, AES-Poly1305） |
| Header | 可自定义（攻击面） | 固定结构（零攻击面） |
| 过期管理 | 可选 claim | 强制本地过期字段 |

PASETO 的哲学是：**不给开发者犯错的机会**。没有 `alg` 协商，没有可选的不安全算法，没有自定义 header。

局限在于它仍然是 token-based 认证，没有解决根本问题：服务端无法主动撤销（除非引入状态）。适用场景是短期 token（API 请求签名、临时授权码）与跨服务 token 传递。

### 证书认证：天然的无状态

证书认证（Certificate-based Authentication）是真正意义上的无状态——验证只需要证书链 + CA 公钥，不需要任何外部状态。

mTLS（双向 TLS）让客户端和服务器互相验证证书，常见于服务间通信（service mesh，如 Istio/Linkerd）、API 认证、Kubernetes API Server 认证：

```
客户端出示证书 → 服务端验证证书链 → 服务端出示自己的证书 → 双向信任建立
```

验证过程完全是密码学的，不需要查库、不需要 session、不需要 token 存储。证书的吊销通过 CRL（Certificate Revocation List）或 OCSP 处理——这是在 CA 层面引入状态，而非认证层面。

SSH 证书（不是 SSH key）是另一个被低估的方案：CA 签发短期证书（几小时到几天），`ssh-keygen -s ca_key -I user_id -V +8h user_key.pub`，服务端只需在 `TrustedUserCAKeys` 里信任 CA 公钥，证书过期自动失效，不需要吊销列表。传统 SSH key 无法过期、无法吊销（除非改 authorized_keys）、多人共享时无法审计，证书把这几个问题一起解决。

证书认证适合基础设施层（SSH、服务间通信）、高安全要求的 API、用证书有效期天然约束生命周期的短期授权；不适合浏览器端用户认证（体验差、要装证书）与快速迭代的应用（轮换的运维成本）。

### 何时该用有状态方案

无状态不是万能的。以下场景 **session-based 认证更合适**：

- **需要服务端控制力**：强制登出、并发登录限制、权限实时变更
- **浏览器用户 session**：cookie session 的浏览器支持最成熟（CsrfToken、Secure、HttpOnly、SameSite）
- **简单应用**：不需要分布式 token 验证，一台服务器搞定

**session 不等于 cookie**。session 是认证状态的概念，cookie 只是传输载体。session ID 可以通过 cookie、Authorization header、hidden field 等多种方式传递。选择 session-based 方案时，transport 是独立的实现决策。

### 选型矩阵

| 方案 | 无状态 | 服务端控制力 | 复杂度 | 适用场景 |
|:--|:--|:--|:--|:--|
| Cookie Session | ❌ | ✅ 完全 | 低 | 浏览器应用（默认选择） |
| JWT | ⚠️ 理论上 | ❌ 极差 | 高（安全陷阱多） | **不推荐** |
| PASETO | ⚠️ 理论上 | ❌ 极差 | 中 | 短期 token、跨服务传递 |
| mTLS | ✅ | ❌ | 高 | 服务间通信、高安全 API |
| SSH 证书 | ✅ | ✅（CA 签发控制） | 中 | 基础设施访问 |
| API Key + HMAC | ✅ | ❌ | 低 | 机器对机器、webhook |

### 实践建议

1. **浏览器用户登录**：用 cookie session，不要用 JWT。简单、安全、浏览器原生支持。
2. **服务间认证**：用 mTLS 或 PASETO。无状态，水平扩展友好。
3. **基础设施访问**：用 SSH 证书替代 SSH key。短期有效，自动过期，可审计。
4. **临时授权**：用 PASETO token。比 JWT 安全，比证书轻量。
5. **Webhook 验证**：用 HMAC 签名。简单、无状态、双方都可验证。

**不要因为「现代」或「流行」而选择 JWT。** 选择方案的标准是：它是否解决了你的具体问题，而不是它在 GitHub 上有多少 star。

---

## 交叉引用表

| 文档 | 关联 |
|:--|:--|
| [安全架构](security-architecture.md) | 边界轴：只在边界上验一次；两层边界与公开面 |
| [权限系统的设计](permission-system-design.md) | 认证回答「能不能进来」，权限回答「进来以后看见什么」 |
| [架构选择](architecture-choices.md) | 认证是架构选型的一部分 |
| [AI 友好基础设施](ai-friendly-infrastructure.md) | 声明式配置与证书管理 |
