# CoStrict 架构与流量路径

CoStrict 的云端服务处理登录、聊天、配额和任务调度。用户设备上的 `cs-bridge` 与云端保持连接，收到任务后可以启动本地执行器 `csc`。一次聊天由云端调用模型，一次设备任务则由云端下发、设备执行。

## 服务部署在哪里

| 部署位置 | 主要组件 | 职责 |
| --- | --- | --- |
| 用户设备 | IDE 插件、浏览器、`cs-bridge`、`csc` | 发起请求、展示结果、连接云端和执行本地任务 |
| Kubernetes 集群的请求入口 | APISIX | 按请求路径选择后端，执行相应的鉴权和转发规则 |
| 集群内的 CoStrict Cloud | Portal、API、Gateway、cs-user、Worker | 分别提供网页、业务接口、设备长连接、用户身份处理和后台任务 |
| 集群内的对话与模型服务 | chat-rag、model-proxy 或 Higress | 组织对话请求，选择模型，控制额度并转发给推理服务 |
| 登录与认证 | Login Service、Casdoor | 管理登录流程和身份认证 |
| 配额与订单 | Quota Manager、Quota Order Manager、oidc-auth | 管理配额和订单。当前部署中，`oidc-auth` 只为 `quota-manager` 提供服务 |
| 工作流与数据服务 | costrict-workflow、User Indicator、部门同步、效率看板 | 调度任务、采集指标、同步组织结构和展示统计结果 |
| 独立服务 | Gitea、Client Manager | Gitea 可部署在独立虚拟机上，存放插件、技能和产物。Client Manager 收集客户端日志 |
| 外部或共享服务 | nginx 或 Kong、NUC、模型推理服务、部门数据源 | 提供外层流量入口、企业身份、模型推理和组织数据 |
| 数据与配置服务 | PostgreSQL、Redis、S3、Elasticsearch、Nacos | 分别承担持久化、缓存与运行时额度、文件存储、指标检索、配置与服务发现 |

## 请求从哪里进入

典型路径为 `浏览器或客户端 → nginx / Kong → APISIX → 目标服务`。有些环境直接接入 APISIX。下文用“入口”代表这部分路径。

三个名称相近的服务分别处理不同的流量。

- **APISIX** 接收外部请求，把登录、聊天、设备连接等请求分发给各自的服务。
- **Cloud Gateway** 维护设备长连接，把云端指令送到指定设备。
- **模型代理** 接收模型调用，执行权限和配额规则，再把请求转给推理服务。可选用 model-proxy 或 Higress。

## 主要流量路径

箭头表示请求或数据传递的方向。普通接口的响应沿请求路径返回。浏览器登录跳转、设备指令和异步上报单独说明。

### 1. 打开门户与读取数据

- **加载网页**　`浏览器 → 入口 → Portal`。Portal 返回页面和静态资源。
- **读取业务数据**　`浏览器或 cs-bridge → 入口 → Cloud API`。API 返回用户、设备、插件等业务数据。

### 2. 登录与身份认证

- **Login Service 网页登录**　`浏览器 → 入口 → costrict-login-service`。已有有效会话时可复用身份。需要认证时，浏览器跳转到 Casdoor，按配置可再跳转到 NUC。回调后，Login Service 用授权码换取 Casdoor 令牌，再向 cs-user 换取业务令牌，写入浏览器 Cookie。
- **设备登录**　设备向 Login Service 创建登录事务。用户在浏览器完成登录并确认授权，设备再凭事务 ID 和领取密钥获取业务令牌和刷新令牌。
- **旧插件登录**　`插件 → 入口 → costrict-login-service`。Login Service 保留旧插件接口，复用设备授权流程。
- **Cloud 网页登录**　`浏览器 → 入口 → Cloud API`。Cloud API 引导浏览器跳转到 Casdoor。登录完成后浏览器回到 Cloud API，API 调用 cs-user 解析身份并建立会话。

Login Service 在 PostgreSQL 保存登录事务和设备会话。Casdoor 可使用 PostgreSQL 保存身份数据，并使用 Redis 缓存。各入口、回调和授权状态见[登录流程与排障](login.md)。

### 3. 发送聊天消息

`IDE 插件或 csc → 入口 → chat-rag → 模型代理 → 模型推理服务`

chat-rag 组织对话内容，模型代理按配置选择推理端点并执行额度规则。推理结果经模型代理、chat-rag 和入口返回客户端。流式响应会把生成的内容分段送回。聊天指标由 chat-rag 另行异步上报。

### 4. 增加和消耗配额

- **增加配额**　`管理端 → 入口 → 订单服务 → Quota Manager`。Quota Manager 将配额变更记入 PostgreSQL，并同步可用余额。直接调整配额时，管理端也可以通过入口调用 Quota Manager。
- **同步余额**　有的部署由 Quota Manager 直接更新 Redis，有的通过模型代理的管理接口刷新 Redis 中的余额。
- **消耗配额**　`模型代理 → Redis`。使用 model-proxy 时，代理可在转发前预留额度，收到推理服务的响应头后再按规则扣减或释放预留额度。

### 5. 设备上线与任务下发

建立连接和发送指令的方向相反。

- **设备上线**　`cs-bridge → 入口 → Cloud Gateway`。设备主动建立 WebSocket 长连接。
- **任务下发**　`控制台 → 入口 → costrict-workflow → Cloud Gateway → cs-bridge`。Gateway 利用已建立的连接把任务送到设备。
- **本地执行**　`cs-bridge → csc`。使用 csc 执行时，桥接进程在设备上启动它。任务状态和结果再由设备回报云端。

### 6. Gitea、能力下发与产物提交

Gitea 集成和能力下发的代码统一在 `costrict-web` 仓库中。可下发的能力包括技能（Skills）、子代理、命令、MCP 和插件。设备端由 `cs-cloud` 负责接收、安装和执行。

- **云端管理**　`Cloud API → Gitea`。API 管理插件和技能的版本，Worker 在后台执行同步、扫描等任务。
- **设备获取**　`cs-bridge → Gitea`。设备主动拉取插件和技能。部分插件也可以通过 `cs-bridge → 入口 → Cloud API` 下载。
- **产物提交**　`cs-bridge → Gitea`。设备将任务产物提交到仓库。

### 7. 指标、看板与客户端日志

- **工作流效能看板**　`workflow-efficiency` 按需求关联工作流执行记录、模型 Token 用量和交付产物，展示每项需求经过了哪些节点、消耗了多少 Token、交付了什么。

- **指标写入**　`设备 → 入口 → User Indicator`，或 `chat-rag → User Indicator`。指标可写入 PostgreSQL 或 Elasticsearch，文件类数据可存入 S3。
- **组织同步**　`外部部门数据源 → 部门同步服务 → Cloud API 和效率看板`。部门同步服务主动拉取组织数据，供其他服务按部门组织和展示信息。
- **查看看板**　`管理端 → 入口 → 看板服务`。看板服务从配置的数据源聚合指标，也可从 S3 读取扫描数据，再将统计结果返回给页面。
- **日志采集**　`客户端 → Client Manager`。客户端运行日志由独立服务收集，业务指标则发往 User Indicator。
