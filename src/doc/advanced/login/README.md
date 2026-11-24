---
title: 登录体系
order: 3
category:
  - 开发进阶
tag:
  - 开发进阶
---

平台的登录体系解决的是「**你是谁**」的问题（认证），它与「你属于哪」（[用户和组织体系](../用户和组织体系.md)）、「你能做什么」（[权限体系](../菜单管理.md)）共同构成平台的账号底座。

登录体系覆盖四大功能块：**登录、注册、忘记密码、安全设置**，由 workbench 模块承载，前端入口为工作台的登录页与个人中心。

读完本章各篇，您应当能够：

- 说清账号密码、手机/邮箱验证码、双因素、第三方账号、指纹、微信小程序、SSO 等认证方式各自的链路与适用场景；
- 理解登录、注册、忘记密码、安全设置四块功能如何搭配成完整闭环；
- 以**运营者**身份调整全局登录安全策略（验证码开关、密码过期、错误锁定、双因素策略）；
- 以**开发者**身份扩展新的登录方式、社交渠道、双因素渠道，并定制登录页。

## 核心概念：认证方式与四个控制器

登录体系的匿名入口全部挂在 `/anyUser` 路径下（免登录），安全设置入口挂在 `/profile` 路径下（需登录），按职责拆成四组控制器：

| 控制器 | 路径 | 职责 |
| --- | --- | --- |
| `LoginController` | `/anyUser` | 账号登录、微信小程序登录、双因素二次验证、第三方登录、指纹登录 |
| `RegisterController` | `/anyUser` | 手机号/邮箱/用户名注册、第三方身份创建新账号 |
| `PasswordRecoveryController` | `/anyUser/auth` | 忘记密码（邮件 token 链接与验证码两种模式） |
| `CaptchaController` | `/anyUser/captcha` | 登录用图形验证码、短信/邮件验证码发送（带行为验证码校验） |
| `security` 包四个控制器 | `/profile/**` | 安全设置：账号信息、双因素、第三方绑定、指纹凭证 |

代码位置：`mdp-apps/md-workbench/workbench-web/src/main/java/top/mddata/workbench/controller/`。

## 认证方式全景

`AuthTypeEnum` 定义了平台支持的全部认证方式，登录日志按此枚举归类：

| 认证方式 | 枚举 | 触发双因素 | 说明 |
| --- | --- | --- | --- |
| 用户名密码 + 图形验证码 | `CAPTCHA` | 是 | 默认登录方式，验证码可用 `mdp.captcha.graphic.enabled` 关闭 |
| 用户名密码 | `USERNAME` | 是 | 关闭图形验证码后的形态 |
| 手机 + 短信验证码 | `PHONE` | 否 | 验证码本身已是「持有因素」 |
| 邮箱 + 验证码 | `EMAIL` | 否 | 同上 |
| 第三方账号（微信扫码/QQ/钉钉/Gitee） | `WECHAT_OPEN` 等 | 否 | 基于 JustAuth，已绑定直登、未绑定走引导流程 |
| 指纹（WebAuthn） | - | 否 | 需先在安全设置中录入凭证 |
| 微信小程序一键登录 | `WX_MA` | 否 | loginCode 换 openid，匹配不到自动注册 |
| SSO ticket / OAuth2 | `TICKET` / `OAUTH2` | 否 | 见[应用接入-单点登录](../../integration/单点登录/ticket模式.md) |

## 登录总链路

以最完整的「账号密码 + 双因素」路径为例，其余认证方式最终都汇入同一条会话颁发链路：

```mermaid
sequenceDiagram
    participant F as 前端 sso/login.vue
    participant C as LoginController
    participant A as AccountAuthenticator
    participant S as LoginStrategy（按类型分派）
    participant T as TwoFactorAuthService
    participant Auth as AuthServiceImpl
    participant ST as Sa-Token

    F->>C: POST /anyUser/auth/login（LoginDto）
    C->>A: authenticate(login)
    A->>S: checkParam → getUser → checkUserPassword → checkUserState
    Note over S: 密码错误计数/锁定、密码过期、禁用状态校验<br/>失败发布 LoginEvent 记登录日志
    S-->>C: 认证通过的 User
    C->>T: shouldTrigger(user)（仅密码类登录评估）
    alt 命中双因素策略
        T-->>F: LoginVo.status=TWO_FACTOR + 一次性票据（不建会话）
        F->>C: /auth/twoFactor/send → /auth/twoFactor/verify
        C->>Auth: verifyTwoFactorLogin（复核账号状态后签发会话）
    else 未命中
        C->>Auth: loginAuthenticated
    end
    Auth->>ST: StpUtil.login(userId, deviceId/deviceType)
    Auth->>ST: fillTokenSession：写入公司/部门/性质等组织上下文
    Auth-->>F: LoginVo（token + refreshToken + status=TOKEN）
    Auth->>Auth: 发布 LoginEvent → 落 mdw_login_log
```

几个关键设计决策：

1. **策略模式分派认证**：`AccountAuthenticator` 从 Spring 容器中按 `AuthTypeEnum.name()` 取出对应 `LoginStrategy` Bean（用户名/手机/邮箱/验证码四个实现），新增登录方式 = 新增一个策略 Bean，见[二次开发与扩展](二次开发与扩展.md)。
2. **双因素只拦密码类登录**：手机/邮箱验证码登录本身已持有一次性验证码，不再叠加二次验证；命中策略时第一步只发**票据**不发会话，第二步验证通过后才 `StpUtil.login`。
3. **会话与组织上下文同源**：所有认证方式（含 SSO ticket）最终都调用 `loginAuthenticated` → `fillTokenSession`，把当前公司/部门/组织性质写入 TokenSession，业务代码通过 `ContextUtil` 读取，保证各登录方式的数据权限等价。
4. **登录日志事件化**：成功与失败（密码错误、锁定、禁用）都通过 Spring 事件 `LoginEvent` 异步落库 `mdw_login_log`，不阻塞登录主链路。

## 四大功能如何搭配

```mermaid
flowchart LR
    subgraph 匿名区["匿名（/anyUser）"]
        R["注册<br/>三种方式 + 第三方注册"]
        L["登录<br/>密码/验证码/第三方/指纹"]
        F["忘记密码<br/>邮件token / 验证码重置"]
    end
    subgraph 登录区["登录后（/profile）"]
        P["安全设置<br/>账号信息/双因素/第三方绑定/指纹"]
    end
    R -->|"注册成功 → 跳转登录页"| L
    F -->|"重置成功 → 跳转登录页"| L
    L -->|"颁发 token"| P
    P -->|"开通双因素/录入指纹/绑定第三方"| L
    P -->|"忘记原密码无法修改"| F
    R -.->|"依赖短信/邮件模板"| M["消息体系"]
    F -.->|"依赖短信/邮件模板"| M
    L -.->|"短信/邮件验证码"| M
```

- **注册与登录**：注册只建账号不建会话，成功后回登录页；微信小程序登录例外（匹配不到用户自动注册并直接登录）。
- **安全设置与登录**：安全设置中开通的双因素、录入的指纹、绑定的第三方账号，都会成为下一次登录的认证因子——这是「登录方式可扩展」的用户侧入口。
- **忘记密码与安全设置**：登录态改密走安全设置（需验证原密码/旧手机/旧邮箱），匿名找回走忘记密码（需行为验证码 + 短信/邮件验证码），两条路径互补。
- **消息体系是基础设施**：注册验证码、登录验证码、找回邮件/短信、双因素 OTP 全部经由 `MsgFacade` 按模板发送，渠道配置见[消息体系](../message/README.md)。

## 配置分层速览

| 层级 | 位置 | 管什么 | 生效方式 |
| --- | --- | --- | --- |
| 部署层 | yml / Nacos（`mdp.system`、`mdp.social`、`sa-token`） | 是否校验密码/验证码（开发用）、找回密码链接、社交渠道密钥、token 有效期 | 重启或 `@RefreshScope` 刷新 |
| 全局业务层 | `mdc_config`（控制台-系统配置） | 图形验证码开关、密码过期/错误锁定、双因素全局策略 | 保存即生效 |
| 个人层 | 工作台-安全设置 | 个人双因素开关与渠道、指纹凭证、第三方绑定 | 即时生效 |

详见[全局配置与个人配置](全局配置与个人配置.md)。

## 篇目导航

| 篇目 | 内容 | 关键收获 |
| --- | --- | --- |
| [登录](登录.md) | 四种基础登录、账号密码安全策略、双因素配置与两步流程、第三方账号登录、指纹与小程序登录、登录日志 | 各认证方式链路与双因素的配置搭配 |
| [注册](注册.md) | 三种注册方式、身份选择、内置组织/角色绑定、第三方注册 | 注册后用户落在哪、绑了什么角色 |
| [忘记密码](忘记密码.md) | 邮件 token 链接与验证码两种找回模式、行为验证码防轰炸 | 两种模式的接口时序与配置项 |
| [安全设置](安全设置.md) | 账号信息修改、双因素管理、第三方绑定/解绑/转移、指纹凭证管理 | 个人级认证因子的维护入口 |
| [全局配置与个人配置](全局配置与个人配置.md) | 三层配置模型、登录安全参数清单、组织级覆盖 | 运营者调参的完整清单 |
| [二次开发与扩展](二次开发与扩展.md) | 新增登录方式、社交/双因素渠道扩展、登录事件监听、前端定制 | 扩展点位置与标准步骤 |

## 与其他章节的关系

- **用户和组织体系**：注册时的身份选择（普通用户/开发者）、内置组织与角色绑定规则见[用户和组织体系](../用户和组织体系.md)第 5 节；登录时写入 TokenSession 的组织上下文字段含义见其第 3 节。
- **权限体系**：登录只解决认证，接口与菜单的鉴权在权限体系，token 解析与上下文传递见[重要配置项详解](../../../config/重要配置项详解.md)。
- **消息体系**：所有验证码与找回邮件的发送都依赖消息模板与渠道，配置方法见[消息体系](../message/README.md)。
- **应用接入-单点登录**：SSO ticket / OAuth2 是 MDP 作为认证中心向第三方应用签发凭证的能力，与本章「用户登录 MDP 自身」是两个方向，见[单点登录](../../integration/单点登录/ticket模式.md)。
