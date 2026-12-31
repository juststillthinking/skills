# CoStrict 登录流程与排障

## 先确定这次请求到了哪个服务

同一台设备可以使用不同版本的登录协议。先看实际请求路径，再看 APISIX 命中的路由、改写后的路径和目标服务。当前部署中，`oidc-auth` 只为 `quota-manager` 提供服务，不参与用户登录。

| 请求路径 | 服务与流程 |
| --- | --- |
| `/login-service/api/v1/web/login` | Login Service 网页登录 |
| `/login-service/api/v1/device/login/transactions` | Login Service 设备登录，需要浏览器确认 |
| `/oidc-auth/api/v1/plugin/login` | 旧插件协议，由 `costrict-login-service` 兼容处理 |
| `/api/auth/login`、`/api/auth/callback` | Cloud 网页登录。若目标是 Cloud API，从 `costrict-web/server/internal/handlers/handlers.go` 的 `Login`、`AuthCallback` 追到 cs-user |

以下 Login Service 代码路径相对 `costrict-login-service` 仓库，核对版本为 `79f489f`。新版接口省略共同前缀 `/login-service/api/v1`。

## 浏览器如何取得登录身份

1. **查询会话**　直接打开 `/login-service/ui/` 或无参数的 `/login-service/ui/login` 时，页面先调用 `GET /session`。匿名用户点击登录后才进入 `GET /web/login`。服务验证回跳地址并创建登录事务。
2. **判断能否复用身份**　页面调用 `POST /login/transactions/:id/authenticate`。已有有效业务 Cookie 时可复用身份。否则浏览器跳转到 Casdoor 的 `/login/oauth/authorize`。配置了 `casdoor.provider_hint` 时，授权地址会带上该提示。是否继续跳转到 NUC 取决于身份源配置。
3. **回调和换票**　浏览器携带授权码和状态参数访问 `GET /login/callback`。Login Service 校验事务、浏览器绑定和状态参数，再带上 PKCE 校验材料调用 Casdoor 的 `POST /api/login/oauth/access_token`。
4. **签发业务凭证**　验证 Casdoor 令牌后，Login Service 调用 cs-user 的 `POST /api/internal/users/reissue-token`。用户身份取已验证的 cs-user 令牌的 `sub`。回调结果提交成功后，服务将业务令牌写入 `zgsmAdminToken` Cookie。
5. **返回业务页面**　浏览器回到事务页。网页流程在 `READY` 时继续完成交付，进入 `DELIVERED` 后按允许的地址跳转。设备流程还需要用户确认。

## 设备如何领取凭证

| 阶段 | 谁做什么 | 成功信号 |
| --- | --- | --- |
| 创建 | 设备调用 `POST /device/login/transactions`，保存 `transaction_id` 和 `claim_secret`，用 `login_url` 打开浏览器 | 设备与浏览器关联到同一笔事务 |
| 登录 | 浏览器绑定登录票据，复用会话或完成认证。可用 `GET /login/transactions/:id` 查看当前事务 | `AWAITING_APPROVAL` 表示等待用户确认设备 |
| 确认 | 用户点击确认，浏览器调用 `POST /login/transactions/:id/approve`。Login Service 取出浏览器 `zgsmAdminToken` Cookie 中的 JWT，调用 cs-user 的 `POST /api/internal/auth/refresh` 换取设备凭证并建立设备会话 | `READY` 表示设备可以领取 |
| 领取 | 设备携带领取密钥调用 `POST /device/login/transactions/:id/result`。等待期间按服务返回的间隔轮询 | 服务交付 `cs_user_cookie` 和 `refresh_token`，事务进入 `DELIVERED` |
| 续签 | 设备调用 `POST /token/refresh`。Login Service 校验刷新会话，调用 cs-user 的 `POST /api/internal/auth/refresh` | 设备保存新一组凭证，正常续签无需再次通过 Casdoor 登录 |

### 旧插件协议

旧入口的共同前缀为 `/oidc-auth/api/v1/plugin`。CSC 的 `csc auth login` 也使用这套旧插件兼容登录协议，领取的凭证保存在 `~/.costrict/share/auth.json`。

- **Login Service 兼容入口**　`GET /login` 进入共用设备授权流程，浏览器使用新版回调 `/login-service/api/v1/login/callback`。`GET /login/token` 可凭旧协议的 `state` 领取结果，也可用刷新令牌续签。`GET /login/status` 验证已有的 Bearer 令牌，不能用它判断尚未领取的设备授权是否完成。旧协议的 `state` 与新版的 `claim_secret` 不可互换。

## 按现象定位

先对齐同一环境、时间段和同一笔事务。只记录脱敏的关联标记、路径、状态和错误码。不要粘贴完整跳转 URL、Cookie、授权码、领取密钥或令牌。

**身份异常**　优先检查报错客户端实际使用的 Token。排查 CSC 时，先在本地查看 `~/.costrict/share/auth.json` 的 `access_token`，与本次授权所用浏览器的 `zgsmAdminToken` 对比 `sub`、`universal_id` 和 `aud`。即使 `sub` 相同，也要单独核对 `universal_id`。

| 用户看到的现象 | 先区分哪一步 | 代码入口 |
| --- | --- | --- |
| 打开页面没有自动跳转 | 无参数入口只展示会话。点击登录后看是否发出 `web/login` 和 `authenticate`，已有会话可跳过 Casdoor | `web/src/pages/controller.ts`、`internal/service/browser.go` |
| 登录跳到了意外的身份源 | 对比 Casdoor 授权请求是否带了预期的 `provider_hint`，再确认 Casdoor 实际选择的身份源 | `internal/upstream/casdoor/client.go` |
| 在 Casdoor 登录后又回到登录页 | 分开看回调是否到达、授权码是否兑换成功、cs-user 是否签发业务令牌。若已写入 Cookie，再看后续 `/session` 请求是否携带它以及域名、路径是否匹配 | `internal/service/callback.go`、`internal/upstream/csuser/client.go`、`internal/httpapi/middleware/browser.go` |
| 网页已登录，设备仍在等 | `AWAITING_APPROVAL` 时看用户是否确认及 `approve` 的结果。`READY` 时看设备有没有请求 `result`。`DELIVERED` 只表明服务端已交付，还需确认客户端收到并保存 | `internal/httpapi/v1/device.go`、`internal/service/device.go` |
| 设备领取报错 | `invalid_claim` 时核对事务与领取密钥是否配对。`result_superseded` 表示会话已刷新，最初的领取结果已被替代 | `internal/service/device.go` 的 `result` |
| 旧插件一直转圈 | 核对旧登录入口、新回调和旧领取接口是否都转发到了 Login Service。兼容入口下检查插件是否调用 `/login/token`，只查 `/login/status` 不能领取凭证 | `internal/httpapi/legacy/browser.go`、`internal/httpapi/legacy/protocol.go` |
| 能登录，过一段时间就失效 | 区分业务令牌过期和刷新失败。`refresh_in_progress` 时查并发刷新，`refresh_token_replayed` 时查是否仍在使用旧凭证。`refresh_outcome_unknown` 时先核对会话记录，避免重复提交 | `internal/service/refresh.go`、`internal/upstream/csuser/client.go` |

补充新案例时，写清适用的登录入口、可观察的现象、能区分原因的证据和对应代码。环境特有的结论注明适用版本或部署范围。
