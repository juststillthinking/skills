---
name: dev-flow
description: 仅在用户手动调用 $dev-flow 时启动。串行执行系统需求、详细设计、实施计划与任务开发，每个阶段均可跳过。
---

# 串行开发流程

仅支持手动触发。串行执行下面的流程，在触发下一个流程前，都提供一个选项询问是否跳过（包括第一个节点）。

每次只问当前阶段「执行 / 跳过」，等待用户明确选择。跳过第一阶段时先按下方规则澄清需求，跳过第二、三阶段时直接询问下一阶段，第四阶段跳过即结束。需要前序产物时使用已有文档，缺失时向用户询问，不自动补做已跳过的阶段。

直接调用下列技能，沿用各自的原始提示词和模板。仅在与下述明确规则冲突时，按下述规则执行。

## 评审约束

- 所有评审由主 Agent 统一调度。调用 $requesting-code-review 时只准备评审请求，跳过其内部派发步骤。其他技能要求派发同一项评审时，保留检查要求，合并到本次评审中。
- 首次送审和复审时，主 Agent 只向评审方发送评审职责、必要上下文和待审材料。将角色指令与材料分开，不转发完整的 dev-flow 或其他角色的技能调用指令。
- 评审方只使用 $ponytail-review 进行评审，亲自检查并返回结论。不得修改交付物、另行发起评审或委派其他代理。同一交付物的复审复用原评审会话。
- 前三阶段由主 Agent 直接与用户交互，负责编写文档、送审和处理反馈，不创建任务 session。Claude 负责文档评审。初审通过时直接交付，跳过第 3、4 步。

## 一、系统需求文档

若选择「跳过」，仍须使用 $grill-with-docs 和用户澄清需求，每次只问一个问题，等待回答后再继续。澄清完成后，将达成共识的需求作为后续阶段的输入，直接询问第二阶段是否执行，跳过下列文档编写和评审步骤。

1. 使用 $written-requirement 制定系统需求文档。
2. 使用 $requesting-code-review 准备评审请求，唤醒 Claude，要求其使用 $ponytail-review 审核需求文档。
3. 收到评审意见后，使用 $receiving-code-review 评估并处理。
4. 将处理结果交给原 Claude 会话复审，重复第 3、4 步直到评审通过。
5. 交付通过评审的系统需求文档。

## 二、详细设计方案

1. 使用 $written-design 制定详细设计方案。
2. 使用 $requesting-code-review 准备评审请求，唤醒 Claude，要求其使用 $ponytail-review 审核设计方案。
3. 收到评审意见后，使用 $receiving-code-review 评估并处理。
4. 将处理结果交给原 Claude 会话复审，重复第 3、4 步直到评审通过。
5. 交付通过评审的详细设计方案。

## 三、实施计划

1. 使用 $writing-plans 制定实施计划，在原模板中按下方规则拆分任务并自查。
2. 使用 $requesting-code-review 准备评审请求，附上下方的任务拆分、单独派发和执行者视角评审要求。唤醒 Claude，要求其使用 $ponytail-review 审核整体计划，并以执行者身份逐个任务模拟执行。
3. 收到评审意见后，使用 $receiving-code-review 评估并处理。
4. 将处理结果交给原 Claude 会话复审，重复第 3、4 步直到评审通过。
5. 交付通过评审的实施计划。

### 按可独立验收的结果拆分

- 一个任务交付一个能单独验证、单独评审的结果。相关的配置、实现、测试放在同一任务内，简单改动保留一个任务。
- 先约定共用接口和数据格式，能各自实现和验证的任务并行开工。仅当本任务必须用到另一任务的实际产物才能实现或验证时，才把对方列为前置。任务编号、运行时调用顺序都不代表开发顺序。
- 同一处修改交给一个任务负责。同一文件中互不影响的函数或数据项可并行准备，按第四阶段的加锁规则合并。涉及跨任务协作时，明确由哪个任务负责接入和联调验收。

例如，登录请求、响应和错误码已约定，登录页和登录接口能分别验证时，两项任务均无前置。联调任务等这两项完成后，验证登录成功与密码错误两条路径。若两端都缺少编译必需的共用类型，且类型能单独验收，就先用一个任务交付类型，再让两端并行开发。

### 每个任务都能单独派发

假设执行 agent 看不到其他任务。先查现有代码，在每个任务里写清以下内容。

- **目标与前置**。在 `Task N` 标题下写明可观察的完成结果、适用的设计章节或约束、直接前置任务编号及各自提供的产物。没有前置就写“无”。
- **修改范围（Files）**。列出新增、修改和测试的准确路径，定位到函数、组件或数据项。标明可复用实现的位置和不能改动的部分。若发现实际接口不符或必须越界修改，要求执行者暂停受影响的步骤并报告差异。
- **输入输出（Interfaces）**。写清使用和提供的接口签名、字段类型、关键取值和失败行为。直接给出本任务需要的约定，不让执行者从其他任务推断。
- **步骤与验收**。每步写一个具体动作和可检查的结果。只有签名和测试仍不能说明算法时，补关键伪代码。遵守第四阶段的 Testing Policy，写明相关验证命令、关键断言和预期结果。需人工验证时给出操作和可观察结果。

自查和评审时，从无前置的任务开始，逐项检查完成后能启动哪些任务，排除缺失或循环的依赖、多余等待、修改冲突和遗漏的联调。主 Agent 自查时还要单独读每个任务，补齐需要执行者猜测的内容。

### 执行者视角评审

同一评审方必须逐个任务从第一步模拟到验收，全程只读，不修改代码。每次只依据该任务实际派发的内容、随附的公共约束和当前仓库。前置任务尚未实现时，只能依据本任务中写明的交付约定。即使读过完整计划，也不得用其他任务、先前对话或对作者意图的猜测补齐缺失信息。

模拟时逐步检查以下问题。

1. 要交付什么？能改哪些文件和函数？哪些地方不能动？
2. 开工所需的输入和前置产物是否明确？每一步能否确定在哪里做、做什么、复用什么？
3. 是否有多种合理做法，却仍需自己决定业务规则、技术方案、接口、数据结构或异常处理？局部变量命名、等价的循环写法等编码细节可由执行者决定。
4. 哪一步必须查看未随任务提供的上下文或询问主 Agent 才能继续？
5. 能否独立完成验证，并根据预期结果判断是否通过？

**评审方必须逐个任务回答**

> 如果现在把这个任务单独派给你，你能否在不询问主 Agent、不自行补充关键决策的情况下，完成开发并独立验收？

评审结论须覆盖所有任务编号。可独立完成的任务可合并列出编号。对无法独立完成的任务，逐项指出卡在哪一步、缺少什么信息或决策、建议在计划中补充什么。主 Agent 将确认缺失的内容补进计划，原评审方重新模拟受影响的任务。所有任务都能独立完成并验收后，计划才可通过评审。

## 四、执行计划

调用 $subagent-driven-development 执行计划

执行时遵循以下规则：

### 任务执行
- 仅在任务执行阶段，用"唤醒 claude"代替创建新 subagent；其他场景仍使用原生 subagent。
- 每个任务使用独立的 session；同一任务的后续修改复用同一 session；仅当 session 上下文过大时，才新建 session 接续。
- 每个任务必须遵循 $test-driven-development，并严格遵守下方的 Testing Policy。
- 每次向 subagent 委派任务时，必须将下方 Testing Policy 全文原封不动地嵌入其 prompt 中，禁止省略、概括或仅通过引用传递。

### 并发与加锁
- **任务并行与依赖**。独立任务并行执行，实施与评审独立并行，交付一个补充一个。有依赖的任务须等待上游完成开发、评审、修复和测试后再启动。默认实施最多 9 个（含返工，返工优先），只读评审 3 个。
- **加锁策略**。不同文件并行修改，同一文件的不同函数或数据项并行准备、增量合并，同一处修改串行处理。仅在写回和提交时短暂独占，遇到冲突停止写入，禁止覆盖其他进程的修改。

### Code Review 闭环

#### 主 Agent

- 为每个任务维护任务 session 与专用原生评审 subagent 的对应关系。
- 只负责调度和原样转发双方消息，不加载评审相关技能，不总结、不加工、不裁决，不参与具体评审或修改。

#### 任务 session

- 完成任务后，使用 $requesting-code-review 准备评审请求，只将面向评审方的完整请求返回给主 Agent，不自行派发评审。
- 收到反馈后，使用 $receiving-code-review 评估并处理，将修改及验证结果或异议依据连同复审材料返回给主 Agent。

#### 评审 subagent

- 使用 $ponytail-review 进行首次评审和复审，检查交付成果、修复结果和异议依据，明确返回评审通过或仍需处理的问题。

#### 执行流程

1. 首次收到任务的评审请求时，主 Agent 创建该任务专用的评审 subagent，原样转发请求。
2. 主 Agent 将评审结论原样转发给原任务 session。若评审通过，该任务的评审结束。
3. 若仍有问题，主 Agent 将任务 session 返回的处理结果和复审材料原样转发给原评审 subagent，重复第 2、3 步。
4. 双方出现无法解决的分歧时，主 Agent 将双方意见原样提交用户决定。

### 过程控制
- 各阶段的 Claude 和 subagent 调用均采用阻塞式等待，禁止轮询。并发时先派发可启动的任务，再阻塞等待任一任务返回。
- 每个任务返回后，若执行时间过长，分析并说明具体原因。
- 若某个任务多次尝试仍无法解决，要求原任务 session 分析原因、调整实施方案并继续执行。需要用户决策时，由主 Agent 原样转达。
- 每次委派前，检查实际发送给子 agent 的 prompt 是否包含完整的 Testing Policy；若未包含，必须补全后才能发起调用。

### Testing Policy
- 采用“最小充分测试”，不为极端并发、异常 catalog、理论竞态保留大量测试
- Always prefer reusing or extending existing tests over creating new ones.
- Add new tests only when existing tests cannot reasonably cover the target behavior.
- Add regression tests only for meaningful behavioral
  changes or non-trivial bug fixes.
- Test observable behavior, not implementation details.
- Do not write tests for trivial getters, setters,
  constants, simple delegation, or unchanged behavior.
- Do not create tests merely to verify that code,
  files, or symbols have been removed.
- Do not create redundant tests that cover behavior
  already covered by existing tests.
- Do not introduce new test files, fixtures, mocks,
  harnesses, or test infrastructure unless necessary.
- Prefer the smallest meaningful set of test cases.
- Run only directly relevant existing tests by default.
- Do not run the full test suite unless explicitly
  requested or justified by the scope of the change.
- Stop once the requested behavior is implemented
  and sufficiently verified.


## Claude 会话衔接

前三阶段指定的 Claude 文档评审和第四阶段的任务实施均通过 $cli-agent 唤醒 claude-code。每份文档、每个任务各用独立的 RunKey，后续对话复用同一工作区和对应的 RunKey。记录任务 session 与原生评审 subagent 的对应关系。
