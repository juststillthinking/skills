# 工作流与设备任务排障

## 节点没有继续执行

协作平台的工作流后端在 `cs-collaborate/server`。网页和桌面端共用的执行视图在同一仓库的 `packages/views/issues/components/execution/`，请求封装在 `packages/core/api/client.ts`。界面和接口状态不一致时，先对照同一个节点运行 ID。

以下 Go 文件相对 `cs-collaborate/server/internal/service/`。HTTP 路由在 `server/cmd/server/router.go`，SQL 在 `server/pkg/db/queries/`。

| 现象或操作 | 代码入口 | 能区分原因的信息 |
| --- | --- | --- |
| 执行者已提交，卡片仍显示审核中 | `workflow.go` 的 `ReviewNodeRun`、`workflow_completion.go` 的 `reviewNodeRunOutcome` | 有审核环节时，提交产物后仍可能处于 `awaiting_critic` 或 `critic_reviewing`。核对 `POST /api/node-runs/{nodeRunId}/review` 的结果和节点最终状态 |
| 上游完成，下游未启动 | `workflow_dispatch.go` 的 `activateNodeRunIfReady`、`workflow_dispatch.sql` 的 `AdvancePendingWorkflowNodeRun` | 普通依赖要求所有上游均已完成或跳过，自动推进只更新 `pending` 节点。还要核对整条运行是否仍为 `running` |
| 下游显示 `cancelled`、`workflow_failed`，没有开始时间 | `workflow_runtime_selection.go` 的 `failWorkflowFromNode`、`workflow_node_run.sql` | 部分版本在某节点失败时调用 `CancelWorkflowNodeRuns`，将其他未完成节点一起取消。查同一次运行中最早失败的节点和取消时间。没有任务记录时，先查服务端是否已在派发前取消 |
| 点击“继续执行”或“重新执行” | `workflow.go` 的 `retryNodeRunWithQueries` | 两个按钮都调用 `POST /api/node-runs/{nodeRunId}/retry`，模式分别为 `resume` 和 `fresh`。重派目标节点后，单独核对下游是否仍为 `cancelled` |
| 通过原会话恢复失败任务 | `workflow_resume.go` 的 `ResumeNodeRunTask` | 设备走 `POST /api/daemon/tasks/{taskId}/resume-begin`，按任务 ID 和会话关联。与卡片上的节点重试分属不同入口 |

**版本差异**　可用 `COS-2964` 搜索取消行为的变更。修复后的失败处理只停止失败节点自己的任务。历史上已经被连带取消的节点，手动重试上游时仍可能保持取消。可在 `workflow_failure_test.go` 和 `workflow_dispatch_integration_test.go` 对照目标分支的预期。

## 设备有没有收到任务

| 环节 | 仓库和入口 | 关键信息 |
| --- | --- | --- |
| 选择运行时、创建任务 | `cs-collaborate/server/internal/service/workflow_runtime_selection.go` 的 `dispatchAgentTask` | 核对分配的运行时和生成的任务 ID |
| 向设备推送 | `cs-collaborate/server/internal/service/task_cscloud_push.go` | `MarkAgentTaskDispatched` 先写入 `dispatched`，再发送 `POST /device/{deviceID}/proxy/api/v1/workflow/tasks/{taskId}/run`。核对目标设备和代理响应 |
| 转发到设备 | `costrict-web/gateway/internal/router.go` 的 `DeviceProxyHandler` | Cloud Gateway 按设备 ID 找到隧道，将请求转给设备 |
| 接收并执行 | `cs-cloud/internal/localserver/workflow_handler.go` 的 `handleWorkflowTaskRun` → `cs-cloud/internal/workflowrunner/` | 设备返回 `status: accepted` 表示已接收请求，任务异步执行，结果另行回报 |
| 回报和处理结果 | `cs-cloud/internal/workflowrunner/client.go` 的 `PostTaskFact` → `cs-collaborate/server/internal/service/task_facts.go` | `POST /api/daemon/tasks/{taskId}/facts`。设备已完成、平台状态没变时，对照设备发送记录、服务端回执和节点审核状态 |

若记录中出现 `POST /api/daemon/runtimes/{runtimeId}/tasks/claim`，对应设备主动领取任务的路径。此时按运行时 ID 和任务 ID 核对领取结果，无需期待同一任务出现网关推送记录。

## 设备已提交，平台状态没变

在 `cs-cloud/internal/workflowrunner/completion.go` 核对完成结果是否写入本地待发送队列（outbox），在 `deliver.go` 核对后续重发。工作流后端在 `cs-collaborate/server/internal/handler/daemon.go` 的 `ApplyTaskFact` 中返回处理结果。

即使 `/facts` 返回 HTTP 200，也可能有 `applied: false`。查看 `outcome`、`code` 和 `message` 区分结果被拒绝、被忽略或任务已过期，再用 `status` 核对任务当前状态。任务完成后若节点仍在审核，转查审核环节。

## 如何对上同一次运行

| 想查什么 | 关联字段 |
| --- | --- |
| 同一次工作流运行的全部节点 | `multica_workflow_run.id` → `multica_workflow_node_run.workflow_run_id` |
| 某个节点的派发记录 | `multica_workflow_node_run.id` → `multica_workflow_node_run_dispatch_job.workflow_node_run_id`，用 `phase` 和 `generation` 区分阶段和派发轮次 |
| 某个节点的设备任务 | `multica_workflow_node_run.id` → `multica_agent_task_queue.workflow_node_run_id`，用任务表的 `id` 对照设备推送和结果回报 |

同一个节点可能先后产生执行、审核和重试任务。节点的完成时间也可能是取消写入的时间，不能单凭这个时间判断设备执行过。
