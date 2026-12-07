# SuperAgent 学习计划（课程 16 节 · 客户端开发者版）

> 课程：《DeepSeek Super-agent 开发行动营》——从 Agent 执行到企业 AI 工作系统，4 周 16 节。
> 仓库：`adai041/SuperAgent`（上游 `oryx-labs/SuperAgent`）。
> 目标：按课程主线把仓库的「产品定位 → Worker 执行 → 平台控制面 → 企业场景」走一遍，每节都能落到具体类和一条可验证的链路。

## 读者画像与学习策略

这份计划假设：

- 你是**客户端开发**（iOS / Android / 前端 / 桌面），熟悉 HTTP、状态管理、异步、UI 和 API 契约；
- **Java / Spring 不熟**，不从语法书开始；
- 目标不是手写 Java，而是**读懂机制、判断设计、能改得动**；
- 认同前面的结论：写法细节可以交给 AI，机制细节必须自己掌握。

因此这份计划做了三件事：

1. **加一个第 0 周**：只补「读本仓库所需的 Java / Spring 最小集」，够用就停。
2. **标注可跳过的部分**：getter、DTO 映射、JDBC CRUD、重复 adapter 这类样板，看懂结构即可。
3. **用客户端经验做类比**：状态机、异步任务、权限弹窗、本地持久化、推送/流式，这些你其实已经会了，只是换了语言和名字。

产出以图、清单、`curl` 验证、跑测试、Markdown 笔记为主，**不要求从零写 Java**。

## 怎么用这份计划

1. 每节按「读入口 → 追一条链路 → 回答通关问题」三步走，不要按目录通读。
2. 结论附 `file:line` 证据；答不上通关问题就停在原地，别进下一节。
3. 大文件（`TaskService` 3170 行、`ChatService` 1334 行、`CodingHarness` 1071 行）只读被 endpoint 命中的方法窗口。
4. 每节完成后勾选复选框，并在旁边写一句自己的结论。
5. 遇到读不懂的 Java 语法，先查第 0 周的「最小集」；还看不懂就把它标成 `TODO(Java)`，不要卡住整节。

三条主链先记住：

| 入口 | 起点 | 执行者 | 结果 |
|---|---|---|---|
| Chat | `ChatController` 的 SSE | Agent 的 CLI 会话 | 回复、文件、可转 Task |
| Task | `TaskController` / `TaskMcpTools` | `TaskService` 调度 + Harness / CLI | 代码合并、PR、文档等交付物 |
| Inbox | `InboxService` / 飞书·钉钉连接器 | SuperAgent 判断 handling | 通知、待办、Task 或忽略 |

---

## 第 0 周：Java / Spring 最小读码能力（3–5 天）

> 目标：能独立打开一个 Java 文件，找到入口、实现、调用方和配置。**不要求会写。**

### 0.1 Java 语法最小集（半天）

只学这 9 个，够读本仓库 90% 的代码：

| 概念 | 客户端类比 | 本仓库例子 | 读到什么程度 |
|---|---|---|---|
| `class` / `interface` | Swift class/protocol、Kotlin interface、TS interface | `TaskHarness`（接口）+ `CodingHarness`（实现） | 知道「接口定义能力，实现类干活」 |
| `record` | Kotlin data class、Swift struct | `Task`、`InboxEvent`、`WorkType` | 知道字段 + 自动生成的 getter/equals |
| `enum` | enum / sealed class | `TaskStatus`、`EventPriority` | 能背出关键取值 |
| 泛型 `<T>` | 泛型 | `List<Task>`、`Optional<Task>` | 看到 `<...>` 不慌即可 |
| lambda / Stream | `map` / `filter` / 闭包 | `TriageRules` 里的 `stream().filter(...)` | 能读懂「对集合做筛选/转换」 |
| `Optional` | nullable / `Result` | `TaskModelRouter` 的返回值 | 知道它表示「可能没有」 |
| 异常 `throw` / `try` | `throws` / `Result.failure` | `TaskNotFoundException`、`GitException` | 知道错误会向上抛，由统一处理器接 |
| 注解 `@Xxx` | 装饰器 / attribute / 注册标记 | `@Service`、`@RestController`、`@Value` | 把注解当「装配说明」，先不深究原理 |
| `package` / `import` | module / import | `com.superagent.task...` | 知道包名对应模块和分层 |

**练习**：打开 `TaskStatus.java` 和 `InboxEvent.java`，不查资料说出每个字段/枚举值的含义。

### 0.2 Spring Boot 心智模型（1 天）

| Spring 概念 | 客户端类比 | 你只需要知道 |
|---|---|---|
| IoC / DI | 依赖注入、模块装配 | 对象不是 `new` 出来的，容器创建并注入 |
| `@Component` / `@Service` | 注册到全局容器 | 这个类会被 Spring 管理 |
| `@RestController` | API 层 / Router | 这个类接 HTTP 请求 |
| `@GetMapping` / `@PostMapping` | 路由声明 | URL → 方法 |
| 构造器注入 | 初始化时传依赖 | 看构造器参数就知道它依赖谁 |
| `@Value` / `application.yml` | 配置 / plist / env | 配置从哪来 |
| `@EventListener` / `SmartLifecycle` | App 生命周期 / 启动任务 | 启动、关闭时做什么 |
| `@Transactional` | 事务 | 一组数据库操作要么全成要么全败（本仓库没有用，见到能认即可） |

**练习**：打开 `GlossaryController`，顺着构造器找到它依赖的 Service，再找到 Store 接口和 JDBC 实现。画一条 `Controller → Service → Store → SQL` 的线。

### 0.3 Maven 多模块（半天）

- 根 `pom.xml` 是父工程，`<modules>` 列出 21 个模块；子模块继承版本和依赖管理。
- 依赖只能向下：`web → platform/task/... → core/api`，反过来不行（见 `AGENTS.md`）。
- 常用命令：`mvn -pl superagent-task -am test`（只测一个模块，并构建它依赖的模块）。

**练习**：在根 `pom.xml` 找到 `superagent-task` 的位置，说出它允许依赖哪些层。

### 0.4 客户端经验迁移表

| 你已经会的 | 本仓库对应 | 差异点 |
|---|---|---|
| API 契约 / DTO | `superagent-api`、Controller 的 Request/Response | 服务端还要做租户隔离和权限 |
| 状态管理 | `TaskStatus` + `TaskStore` | 状态要落库，进程重启不能丢 |
| 异步任务 / 队列 | `TaskScheduler`、`TaskSessionPool` | 并发上限、排队、去重更严格 |
| 本地持久化 | `superagent-storage` 的 JDBC | 多公司共享一套表，必须带 `company_id` |
| 推送 / 长连接 | SSE（Chat）、飞书/钉钉长连接 | 断线补流、重复投递幂等 |
| 权限弹窗 | `ProxyConfirmService`、`McpGrants` | 授权按「一次 run」而不是按「一次点击」 |
| 崩溃日志 / 埋点 | `AgentLog`、`timing`、micrometer | 还要做用量归因和成本 |
| 路由 / 页面切换 | `views.js`、`tasks.js` | 无框架、无构建，原生 JS |

### 0.5 读 Java 代码的 5 个习惯

1. **从接口找实现**：先看 `interface`，再 grep `implements Xxx` 找实现类。
2. **从注解看装配**：`@Service` / `@RestController` / `@Value` 是「这个类怎么被用」的线索。
3. **从调用方看用途**：不确定一个方法干嘛，grep 方法名看谁调它。
4. **忽略样板**：record 的 getter、builder、`equals/hashCode` 是自动生成的，不读。
5. **用测试当规格**：`src/test` 里的测试往往比注释更准；本仓库注释质量高，优先读类头部的 Javadoc。

### 0.6 这段可以先不学

- Spring Security 的完整过滤器链（知道 `SecurityConfig` 管登录和放行即可）
- JPA / Hibernate（本仓库用 JDBC）
- Maven 插件、生命周期、profile 细节
- Java 反射、字节码、复杂泛型
- 手写 CRUD（AI 生成 + 你 review）

### 0.7 第 0 周通关

- 能说出 `@RestController → @Service → Store 接口 → JDBC 实现` 的调用方向。
- 能在一个 Java 文件里找到：它实现的接口、它依赖的类、谁调用了它。
- 能跑通一个模块的测试。
- 看到 `record`、`Optional`、lambda、注解，不再被语法卡住。

- [ ] 第 0 周完成

---

## 第一周：定义产品，画清架构

> 课程目标：先明确系统服务谁、完成什么工作，再进入实现。

> **客户端视角**：把「控制面」想成 App 的全局状态层，把「Worker」想成后台任务/独立进程。本周只回答「谁持有状态、谁执行、谁验收」。
> **可跳过**：`pom.xml` 的插件细节、UI 的 CSS/布局、Spring 注解的底层原理。

### 1.1 透视系统：持续运行的 Agent

**课程要点**：个人助手、持续运行的 Agent、企业内部工作平台三者的能力变化；为什么不是「聊天框 + 工具」。

**仓库入口**：
- `README.md`、`AGENTS.md`、`CLAUDE.md`
- `docs/prd/superagent-architecture.html`、`superagent-core-thesis.html`、`superagent-product-thinking.html`
- `superagent-orchestrator/src/main/java/com/superagent/orchestrator/SuperAgentService.java`、`SuperAgentLoop.java`
- `superagent-agent/src/main/java/com/superagent/agent/AgentService.java`
- `superagent-task/src/main/java/com/superagent/task/TaskService.java`
- `superagent-event/src/main/java/com/superagent/event/InboxService.java`

**动手**：
- 跑起来（见附录 B），注册公司、建 agent、发一条消息。
- 列出 Chat / Task / Inbox 三类入口，写清各自的生命周期差异。

**通关问题**：
- 这个系统为什么不是「聊天框 + 工具」？
- 关掉网页后，是谁保证任务继续跑？
- SuperAgent（orchestrator）、Agent、Task 三者的职责边界是什么？

- [ ] 本节完成

### 1.2 锁定边界：业务场景与验收

**课程要点**：选定一个具体业务任务，划清责任、定义「做完」的标准。

**仓库入口**：
- `superagent-worktypes/src/main/java/com/superagent/worktypes/WorkType.java`（steps / standards / acceptance / deliverables）
- `superagent-worktypes/src/main/java/com/superagent/worktypes/WorkTypeService.java`
- `superagent-task/src/main/java/com/superagent/task/TaskKinds.java`（coding / subtitle / complex / worktype / general）
- `superagent-task/src/main/java/com/superagent/task/harness/worktype/WorkTypeHarness.java`
- `docs/prd/general-task-harness.md`、`docs/prd/subtitle-task.md`

**动手**：
- 挑一个内置 WorkType（如「写技术方案」），读出它的步骤、每步标准和最终验收项。
- 对照 `WorkTypeHarness` 看这些标准如何变成 prompt 和检查。

**通关问题**：
- 一个任务的「完成」由谁定义？
- 验收标准如何进入执行过程？
- coding 和内容类任务的验收差异在哪？

- [ ] 本节完成

### 1.3 设计工作台：员工与管理员

**课程要点**：员工视角与管理员视角的功能划分；多租户下「谁能看到什么」。

**仓库入口**：
- 员工侧 UI：`superagent-ui/src/main/resources/static/js/chat.js`、`tasks.js`、`projects.js`、`files.js`、`inbox.js`
- 管理员侧 UI：`settings.js`、`models.js`、`model-prices.js`、`integrations.js`、`usage.js`
- `superagent-web/src/main/java/com/superagent/web/org/OrgController.java`
- `superagent-web/src/main/java/com/superagent/web/user/UserController.java`、`DirectoryController.java`
- `superagent-web/src/main/java/com/superagent/web/auth/SecurityConfig.java`
- `superagent-core/src/main/java/com/superagent/core/tenant/TenantContext.java`

**动手**：
- 把 UI 页面按「员工 / 管理员」分两类，标出各自调用的 endpoint。
- 找一个只有管理员能调的接口，确认鉴权落在哪一层。

**通关问题**：
- 管理员能做什么、员工不能做什么？
- 公司之间的数据边界靠什么保证？
- 为什么只有 CLI 安装、价格目录、内置 MCP 地址是平台级设置？

- [ ] 本节完成

### 1.4 系统分层：控制面 · Worker

**课程要点**：控制面与执行面分离；Worker 可替换，任务身份不跟随会话。

**仓库入口**：
- `pom.xml` 的 21 个模块 + `AGENTS.md` 的分层表
- 控制面：`superagent-task/.../TaskService.java`、`TaskScheduler.java`、`superagent-core/.../task/TaskStore.java`、`superagent-storage/.../jdbc/AbstractJdbcTaskStore.java`
- 执行面：`superagent-task/.../harness/HarnessRun.java`、`superagent-runtime/.../cli/JsonLineCliRunner.java`、`coding/Workspace.java`
- 账本：`superagent-core` 的 records + Store 接口，`superagent-storage` 的 JDBC 实现

**动手**：
- 画一张图，标出「任务身份/状态」与「执行进程/工作区」的分界线。
- 找一个「执行失败但任务仍在」的场景，说明状态存在哪。

**通关问题**：
- 哪些数据属于控制面，哪些属于执行面？
- 任务失败后换一个执行器，为什么任务身份不丢？
- 新增一个模块时，如何判断它该放在哪一层？

- [ ] 本节完成

**本周产出**：一页架构图 + 一页「课程概念 → 仓库类」对照表。

---

## 第二周：运行真实 Worker

> 课程目标：让一个 Coding Agent 在受控工作区独立完成任务。

> **客户端视角**：这一周相当于「网络层 + 本地任务队列 + 崩溃恢复 + 权限弹窗」，概念你都熟，只是执行者从 App 换成了 CLI 子进程。
> **可跳过**：各家 CLI 的启动参数拼接、stream parser 的逐字段映射、`AbstractJdbc*` 的 CRUD 样板。重点看状态、恢复、授权和隔离。

### 2.1 Agent Runtime：Loop 或原生 CLI

**课程要点**：自己实现 Agent Loop，还是接原生 CLI；适配器如何统一不同协议。

**仓库入口**：
- `superagent-runtime/src/main/java/com/superagent/runtime/cli/JsonLineCliRunner.java`（公共骨架）
- `ClaudeCliAgentRunner.java`、`CodexCliAgentRunner.java`、`GeminiCliAgentRunner.java`、`DeepSeekCliAgentRunner.java`、`QwenCliAgentRunner.java` 等 10+ 适配器
- `ClaudeStreamParser.java`、`CodexStreamParser.java`、`GeminiStreamParser.java`、`McodeStreamParser.java`
- `ClaudeWarmSessions.java`、`CliProcesses.java`、`CliPaths.java`
- `superagent-runtime/src/main/java/com/superagent/runtime/acp/AcpClient.java`（Grok 的 ACP 分支）

**动手**：
- 对比 Claude 和 Codex 两个适配器，列出启动参数、流格式、session 复用、停止方式的差异。
- 触发一次工具调用，看 stdout 如何被解析成事件。

**通关问题**：
- 新增一个 CLI 适配器要改哪些点？
- Loop 和原生 CLI 各自的取舍是什么？
- 「停止」和「超时」分别在哪一层生效？

- [ ] 本节完成

### 2.2 持续运行：状态 · Watchdog

**课程要点**：运行状态持久化、故障观察、断点恢复。

**仓库入口**：
- `superagent-core/src/main/java/com/superagent/core/task/TaskStatus.java`
- `superagent-task/src/main/java/com/superagent/task/TaskService.java`、`TaskSessionPool.java`
- `TaskWatchdog.java`、`TaskRecovery.java`、`TaskShutdown.java`
- `superagent-core/.../task/TaskPhaseStore.java`、`TaskRunStateStore.java`

**动手**：
- 跑一个 coding task，中途杀进程，再重启，观察 watchdog/recovery 的日志。
- 找到任务恢复时读取的持久化字段。

**通关问题**：
- 重启时哪些 task 会被恢复？
- 「停滞」如何判定？多久算停滞？
- 恢复后如何避免重复执行外部动作？

- [ ] 本节完成

### 2.3 模型路由：成本 · 用量归因

**课程要点**：按任务难度选模型；成本、用量如何归因到任务和公司。

**仓库入口**：
- `superagent-cost/src/main/java/com/superagent/cost/routing/TaskModelRouter.java`（easy/medium/hard → basic/standard/advanced，失败升档）
- `ModelPriceService.java`、`ModelCatalog.java`、`ModelCapabilityService.java`
- `superagent-task/.../TaskController` 的 `/model-choices`
- `superagent-core/src/main/java/com/superagent/core/usage/UsageContext.java`、`RunMeter.java`、`UsageRecorder.java`
- `superagent-runtime/.../cli/ClaudeUsageLedger.java`
- `superagent-cost/.../usage/UsageAnalysis.java`

**动手**：
- 跑一个 task，找到它的 model choice 记录和 token 记录，手算一次成本。
- 看管理员固定模型时路由如何跳过判断。

**通关问题**：
- 路由失败的降级路径是什么？
- 用量如何归因到 task / agent / company？
- 为什么价格目录是平台级设置？

- [ ] 本节完成

### 2.4 执行边界：工作区 · 授权

**课程要点**：受控工作区与授权边界；Agent 能做什么、不能做什么。

**仓库入口**：
- `superagent.agent.workspace-dir`（`application.yml`）
- `superagent-task/.../harness/coding/Workspace.java`（git worktree、本地分支、squash merge、用户 checkout 不动）
- `superagent-runtime/.../mcp/McpGrants.java`（每 turn 一次性 token、CHAT/TASK/SUPER 三种范围）
- `McpToolProvider.java`、`McpTools.java`、`superagent-web/.../mcp/McpController.java`
- `application.yml` 的 `superagent.task.allowed-tools`、`skip-permissions`
- `superagent-orchestrator/.../ProxyConfirmService.java`
- `superagent-core/.../tenant/TenantContext.java`

**动手**：
- 跑一个 coding task，观察 worktree 的创建与清理。
- 跟一次 MCP 工具调用，确认 grant 的 kind 和 owner。

**通关问题**：
- 隔离的边界是文件、进程、网络还是权限？
- 哪些操作必须人工确认？
- 一次性 token 比长期 token 好在哪、代价是什么？

- [ ] 本节完成

**本周产出**：一张 Worker 执行链路图 + 一份「状态/恢复/路由/授权」问题清单。

---

## 第三周：搭建平台控制面

> 课程目标：让员工目标进入后台，成为可恢复、可验收的工作任务。

> **客户端视角**：这周是「后端 API + 状态同步 + 定时任务」，可以对照你熟悉的 BFF、App 启动恢复和后台刷新。
> **可跳过**：Spring Security 过滤器链细节、JDBC 的 `ResultSet` 映射、前端模板字符串。重点看请求怎么进来、状态怎么落库、断线后怎么续上。

### 3.1 Spring 控制面：服务 · 存储 · 日志

**课程要点**：Spring 应用的分层、存储抽象、日志与可观测性。

**仓库入口**：
- `superagent-server/src/main/java/com/superagent/server/SuperAgentServerApplication.java`
- `superagent-server/src/main/resources/application.yml`
- `superagent-web/src/main/java/com/superagent/web/**/*Controller.java`
- `superagent-core` 的 Store 接口 + `superagent-storage/src/main/java/com/superagent/storage/jdbc/AbstractJdbc*.java`
- `superagent-web/src/main/java/com/superagent/web/GlobalExceptionHandler.java`
- `superagent-agent/.../log/AgentLogService.java`、`superagent-core/.../timing`、micrometer

**动手**：
- 追一个 endpoint 走完 controller → service → store → SQL。
- 新增一张表时，列出要动的文件（record、Store 接口、AbstractJdbc、Mysql 实现、建表）。
- 触发一个异常，确认 `GlobalExceptionHandler` 的返回。

**通关问题**：
- 为什么业务逻辑不能写在 web 层？
- 新表的建表语句为什么在 JDBC 实现里而不是 schema.sql？
- 日志、指标、审计分别存在哪？

- [ ] 本节完成

### 3.2 Chat：接收并澄清目标

**课程要点**：Chat 作为入口，接收目标并在必要时澄清，然后转成 Task。

**仓库入口**：
- `superagent-web/src/main/java/com/superagent/web/chat/ChatController.java`（SSE、`/live/stream`）
- `superagent-agent/src/main/java/com/superagent/agent/chat/ChatService.java`
- `TaskConfirmPrompt.java`（参数表 + `proxy_confirm_params`）、`MaterialPrompt.java`、`AgentTurnCustomizer.java`
- `ChatHistoryMcpTools.java`、`superagent-agent/.../memory/*`

**动手**：
- 在聊天里让 agent 建一个 task，观察确认表、`NEEDS_CONFIRMATION`、恢复 `RUNNING` 的过程。
- 看 SSE 的事件类型和断线后的 `/live` 补流。

**通关问题**：
- Chat 和 Task 的边界在哪？
- 什么时候必须让用户确认？
- 确认信息如何持久化、断线后如何恢复？

- [ ] 本节完成

### 3.3 Task：执行与交付分离

**课程要点**：Task 是可恢复、可验收的工作单元；执行与交付分开。

**仓库入口**：
- `superagent-web/.../task/TaskController.java`（status/messages/events/timing/diff/stop/run-now）
- `superagent-task/.../TaskService.java`、`TaskScheduler.java`、`TaskDependencies.java`
- `superagent-task/.../harness/TaskHarness.java`、`HarnessRun.java`、`HarnessState.java`、`HarnessHost.java`
- `TaskSessionPool.java`
- `superagent-task/.../harness/coding/*`、`article/*`、`subtitle/*`

**动手**：
- 跟踪一个 coding task 的完整状态序列（`TaskStatus`）。
- 看 `diff` 和 `events` 分别返回什么，交付物存在哪。

**通关问题**：
- 状态机有哪些转换？哪些是持久化的？
- 交付物如何产生、如何验收？
- 父子任务和依赖关系怎么处理？

- [ ] 本节完成

### 3.4 Automation：定时与规则触发

**课程要点**：定时任务与规则触发的统一调度。

**仓库入口**：
- `superagent-task/src/main/java/com/superagent/task/automation/AutomationScheduler.java`、`AutomationService.java`、`AutomationTasks.java`
- `superagent-core/.../automation/Automation.java`、`AutomationRun.java`、`AutomationSchedule.java`、`AutomationType.java`（RECURRING / ONCE / API）、`OverlapPolicy.java`
- `superagent-web/.../automation/AutomationController.java`（`POST /{id}/trigger` + `X-Automation-Token`）
- `TaskController` 的 `/{id}/run-now`

**动手**：
- 建一个 recurring automation，跑一次，看 run 记录。
- 用 curl 调一次 API 触发，带 `X-Automation-Token`。

**通关问题**：
- 定时和 API 触发共用哪条执行链？
- `OverlapPolicy` 解决什么问题？
- 失败如何重试、如何留痕？

- [ ] 本节完成

**本周产出**：一张「Chat → Task → Automation」的控制面时序图。

---

## 第四周：接入企业工作场景

> 课程目标：让事件成为任务，并用研发与内容两条路径验收系统。

> **客户端视角**：这周是「推送/深链 + 规则引擎 + 能力网关」，对应客户端的 push、路由分发、权限与埋点。
> **可跳过**：飞书/钉钉 SDK 的协议细节、OAuth 的完整跳转流程、各 `*Checks` 的正则实现。重点看事件如何归一化、如何去重、如何变成 Task，以及工具如何按 run 授权。

### 4.1 事件入口：IM · Webhook

**课程要点**：外部事件如何进入系统；IM 与 Webhook 的取舍。

**仓库入口**：
- `superagent-event/src/main/java/com/superagent/event/feishu/FeishuConnector.java`（EventDispatcher 长连接、autoReconnect）
- `superagent-event/src/main/java/com/superagent/event/dingtalk/DingTalkConnector.java`（WebSocket）
- `superagent-event/src/main/java/com/superagent/event/InboxService.java`（SmartLifecycle）
- Connector / OAuth：`superagent-platform` 的 connector 相关类、`superagent-web/.../connector/*`

**注意**：仓库没有通用 Webhook 入口；IM 走长连接。外部系统触发靠 Automation 的 `POST /api/v1/automations/{id}/trigger` + token。

**动手**：
- 读两个 connector 的 receive 路径，列出事件字段到 `InboxEvent` 的映射。
- 用 curl 调一次 automation trigger，观察 run 记录。

**通关问题**：
- 长连接和 Webhook 各自的取舍？
- 重复投递如何做幂等？
- 凭据如何存储、如何按公司隔离？

- [ ] 本节完成

### 4.2 事件转 Task：聚合 · 过滤

**课程要点**：事件远多于任务；先过滤再建任务，Fast Path / Slow Path 分工。

**仓库入口**：
- `superagent-core/src/main/java/com/superagent/core/inbox/InboxEvent.java`（`source+externalId` 去重、`threadId`、`mentionsMe`）
- `superagent-event/src/main/java/com/superagent/event/TriageRules.java`（P0/P1/P2 + 一行理由）
- `InboxService.java`（P0 即时 / P1 每小时 / P2 每日摘要）
- `superagent-core/.../inbox/InboxProcessor.java`（SuperAgent 决定 handling）
- `superagent-orchestrator/.../SuperAgentInboxProcessor.java`
- `InboxTodo.java`、`UserInboxService.java`
- handling 取值：`delivered/notified/todo/task/read/ignored`

**动手**：
- 跑 `TriageRules` 的现有测试，构造几条消息看优先级。
- 追踪一条消息变成 task 的路径。

**通关问题**：
- Fast Path 和 Slow Path 各做什么？
- 为什么规则只定「节奏」不定「行动」？
- 事件去重、审计、线程关联分别靠哪些字段？

- [ ] 本节完成

### 4.3 企业 MCP：工具 · 知识 · 权限

**课程要点**：企业工具、知识、权限如何统一暴露给 Agent。

**仓库入口**：
- `superagent-runtime/.../mcp/McpToolProvider.java`、`McpTools.java`、`McpGrants.java`
- `superagent-web/.../mcp/McpController.java`
- 各模块工具：`TaskMcpTools`、`AutomationMcpTools`、`InboxMcpTools`、`AgentMemoryMcpTools`、`AgentSkillMcpTools`、`AgentCollabMcpTools`、`ChatHistoryMcpTools`、`WorkTypeMcpTools`
- 知识：`superagent-skills`、`superagent-glossary`、`superagent-handover`、`superagent-agent/.../memory/*`、`superagent-docs`
- 权限：per-turn grant、工具白名单、租户隔离、`ProxyConfirmService`

**动手**：
- 列一轮 chat 的 grant kind 和可见工具集。
- 写一个只读 MCP 工具小实验（注册 → 授权 → 调用）。

**通关问题**：
- 工具如何按 run 授权？
- 知识如何进入上下文？
- 权限模型的最坏情况是什么？

- [ ] 本节完成

### 4.4 验收与作品：演示 · 设计取舍

**课程要点**：研发与内容两条路径验收同一底座；能讲清设计取舍。

**仓库入口**：
- coding：`superagent-task/.../harness/coding/VerifyCommands.java`、`ReviewLoop.java`、`MergeGuard.java`、`MergeRecovery.java`、`PullRequests.java`、`Workspace.java`
- article：`superagent-task/.../harness/article/ArticleChecks.java`、`TechChecks.java`、`MermaidCheck.java`、`LinkProbe.java`、`ReviewMerge.java`
- subtitle：`superagent-task/.../harness/subtitle/SubtitleChecks.java`、`Calibration.java`、`SlideMatcher.java`
- WorkType：`superagent-worktypes/.../WorkType.java` 的 `CHECKS` / `REVIEWERS`
- 交付展示：`TaskController` 的 `diff`、`events`、`timing`；UI 的 `tasks.js`、`task-harness.js`

**动手**：
- 同一底座跑一个 coding task 和一个 article/subtitle task，列「复用能力 vs 场景专属」表。
- 准备一段 5 分钟演示：问题 → 架构 → 执行 → 交付 → 取舍。

**通关问题**：
- 两类任务复用了哪些控制面能力？
- 哪些是场景专属、哪些可迁移？
- 换一个业务，改哪里、不改哪里？
- 如果重做一次，你会保留什么、放弃什么？

- [ ] 本节完成

**本周产出**：一份「研发 + 内容」验收报告 + 一段演示脚本。

---

## 读码优先级：哪些必须读到执行点

你是客户端开发，不需要把每个 Java 文件都读一遍。按下面这张表分配注意力：

| 可以只看签名 / 结构 | 必须读到执行点 |
|---|---|
| `superagent-api` 的 DTO、Controller 的参数搬运 | `TaskStatus` 的状态转换、`TaskService` 的状态写入点 |
| `AbstractJdbc*` 的 CRUD 样板、字段映射 | `TaskWatchdog` / `TaskRecovery` 的恢复判定 |
| 各家 CLI adapter 的参数拼接 | `McpGrants` 的 token 生命周期和授权范围 |
| UI 的 `fetch` 封装、DOM 操作 | `TaskModelRouter` 的选模、失败升档、降级 |
| record 的 getter、builder、`equals/hashCode` | `TriageRules` 的优先级规则、`InboxService` 的去重 |
| 日志文案、异常 message | `coding/Workspace` 的 worktree 创建、合并、清理 |

一个简单判据：

> 如果这段代码明天被 AI 重写，你能判断它有没有改变行为吗？不能，就得读。

---

## 用 AI 读码的正确姿势

AI 应该是你的「翻译 + 检索 + 架构讲解」，不是「代写答案」。

**好问题**：

- 「从 `ChatController.sendMessage` 到 CLI 子进程，列出调用链，每步给 `file:line`。」
- 「这个方法有哪些失败路径？分别怎么处理？」
- 「`TaskStatus` 的每个状态由谁写入？列出所有写入点。」
- 「用客户端概念解释这段代码，不要逐行翻译。」
- 「这段代码有哪些隐含假设？如果并发、重启、重复调用会怎样？」
- 「这个类和它实现的接口，契约是什么？实现里有没有违反契约的地方？」

**坏问题**：

- 「这个文件是干嘛的」——太宽，容易得到泛泛总结。
- 「帮我改一下」——在没理解机制前，改了也判断不了对错。

**验证规则**：

1. 关键结论必须附 `file:line`。
2. 能跑就跑：`curl`、单测、日志、UI。
3. AI 说的和代码冲突时，以代码为准。
4. 每周至少让 AI 出一次「反例」：这段代码在什么输入下会坏？

---

## 不要求写 Java 的验收方式

每节的「动手」优先选这些：

- 画一张时序图或状态机图。
- 用 `curl` 调一个 endpoint，观察返回和日志。
- 跑现有测试：`mvn -pl <module> test -Dtest=<Class>`。
- 读日志，找出一次 turn / task 的完整事件序列。
- 写一段 Markdown 笔记，包含「结论 + file:line + 没弄懂的问题」。
- 最后（可选）：让 AI 生成一个小改动，你负责 review、跑测试、判断行为是否变化。

---

## 三处「课程概念 ≠ 仓库实现」

这三处建议在 1.4 和 4.4 重点讨论，也是面试/作品集里最能体现设计判断的部分。

| 课程概念 | 本仓库实现 | 差异与讨论点 |
|---|---|---|
| Router / Worker | `SuperAgent`（orchestrator）+ `Agent` + `Task` | SuperAgent 不只路由，还能对话、派活、处理收件箱；Worker 是外部 CLI 子进程，不是内部模型循环 |
| Ticket / Mandate | `Task` + 状态 + 租户/权限 | 没有独立的、不可变的授权对象；`TaskConfirmPrompt` + `ProxyConfirmService` + `McpGrants` 分担了授权职责，但比 DSH 原型弱 |
| Trigger / Thread / 订阅直通 | `InboxEvent`（`threadId`、`source+externalId` 去重） | 没有「Thread 订阅 → 事件直达 Worker」机制；事件仍要经 `InboxProcessor`（SuperAgent）决策 |

另外两处产品增量：

- **多租户 + 管理台**：仓库比研究原型多了公司隔离、管理员设置、模型价格、用量分析、连接器等产品能力。
- **内容生产路径**：`WorkType` + article/subtitle harness 是仓库特有，正好对应课程第四周的「研发 + 内容两条路径」。

---

## 建议节奏

| 版本 | 安排 | 适合 |
|---|---|---|
| **5 周标准版（推荐）** | 第 0 周 3–5 天补 Java/Spring 最小集；之后每周 4 节，8–12 小时 | 客户端背景、Java 不熟、想系统补齐 |
| **2 周快速入门** | 每天 2.5 小时，只走两条主链 + 控制面核心；见附录 D | 想先建立骨架、时间紧 |
| 4 周压缩版 | 第 0 周用两个晚上过 0.1–0.2；之后每周 4 节，10–12 小时 | 时间紧、能边读边补 |
| 核心路径 | 第 0 周 + W1 + W2 + 3.3 + 4.2 | 只理解执行内核与任务模型 |

学习节奏建议：

- 每个学习日 2–2.5 小时：40 分钟读入口，50 分钟追链路，30 分钟写结论/画图。
- 每周留 2 小时做整周串联，回答「本周通关」。
- 第 0 周不要追求学完 Java，够读即可；读 16 节时遇到语法再回来查。

每节产出一句话结论 + 一个 `file:line` 证据，最后汇总成自己的「16 节读码笔记」。

---

## 附录 A：模块速查

| 层 | 模块 | 职责 |
|---|---|---|
| L6 | `superagent-server` | 启动入口，`@ComponentScan("com.superagent")` |
| L5 | `superagent-web` | Controller、MCP 端点、鉴权 |
| L5 | `superagent-ui` | 纯静态前端（无构建） |
| L4 | `superagent-orchestrator` | SuperAgent：对话、派活、收件箱处理 |
| L4 | `superagent-event` | 飞书/钉钉收件箱、triage |
| L4 | `superagent-handover` | 交接 |
| L3 | `superagent-task` | 任务、自动化、Harness |
| L3 | `superagent-agent` | Agent、聊天、记忆、协作 |
| L3 | `superagent-docs`、`superagent-media`、`superagent-cost` | 文档、语音、模型档位与成本 |
| L2 | `superagent-platform` | 用户、组织、设置、供应商、连接器 |
| L2 | `superagent-skills`、`superagent-worktypes`、`superagent-files`、`superagent-project`、`superagent-glossary` | 资产类模块 |
| L1 | `superagent-storage`、`superagent-runtime` | JDBC、Agent CLI / MCP / 附件 |
| L0 | `superagent-core`、`superagent-api` | 领域模型、Store 接口、错误基类；DTO |

> 注：`AGENTS.md` 的分层表尚未收录 `superagent-glossary` 和 `superagent-handover`，读到时以 `pom.xml` 为准。

## 附录 B：常用命令

```bash
# 构建（首次）
mvn -T 1C clean install -DskipTests

# 本地运行（需要本地 MySQL 8），默认 :18080
scripts/run-local.sh

# 跳过构建，运行上一份 jar
SKIP_BUILD=1 scripts/run-local.sh

# 单模块测试
mvn -pl superagent-task -am test

# 单个测试类
mvn -pl superagent-task test -Dtest=TaskServiceTest

# 增量打包给部署方（本地操作，不推送远端）
scripts/diff_build.sh <commit-id> -m "message"
```

启动后打开 `http://localhost:18080`，选择「注册组织」。UI 直接服务 `superagent-ui/src/main/resources/static/`，前端改动刷新即可，后端改动需要重跑脚本。

## 附录 C：通关问题总表

| 周 | 必须能回答 |
|---|---|
| W1 | 为什么不是聊天框 + 工具？控制面/执行面分界在哪？任务身份为什么不跟随会话？ |
| W2 | 重启恢复哪些任务、依据是什么？模型路由如何降级？隔离边界覆盖到哪？ |
| W3 | Chat/Task 边界？状态机怎么转？定时/API 触发共用哪条链？ |
| W4 | Fast/Slow Path 分工？事件如何去重和审计？工具如何按 run 授权？换业务改哪里？ |

## 附录 D：两周快速入门计划

> 目标不是学完 16 节，而是**用两条主链把系统跑通、讲清、改一处**。默认每天 2.5 小时，两周约 35 小时；每天 4–5 小时可以把「跳过项」补上。

### D.1 两周目标

结束时应该能：

- 画出 Chat / Task / Inbox 三条链路，讲清控制面和执行面的分界；
- 解释任务状态、重启恢复、模型路由、MCP 授权这四件事；
- 独立跑起来、看日志、定位一次失败；
- 完成一个 ≤50 行的小改动（UI / 测试 / 文档任选），并能解释每一行。

**不追求**：读完全部 21 个模块、搞懂所有 harness 检查、精通 Spring、从零写 Java。

### D.2 每天固定节奏（2.5 小时）

| 时间 | 做什么 |
|---|---|
| 30 min | 读当天入口：类头注释 + 1 个 endpoint + 1 个接口 |
| 60 min | 追一条链路，记下 `file:line` |
| 30 min | 画图或写 5 行结论 |
| 30 min | 用 AI 提问、跑测试/curl 验证 |

如果某天只有 1 小时：只读一个类头 + 追一个方法，保持连续性，别断。

### D.3 第 1 周：跑通 + 两条主链

| Day | 主题 | 读 / 做 | 完成标准 |
|---|---|---|---|
| **1** | 跑起来 | `README.md` 80–170、`scripts/run-local.sh`、`application.yml`；`mvn -T 1C clean install -DskipTests` + `scripts/run-local.sh` | 能注册公司、建 agent、发消息；知道端口/MySQL/数据目录/日志位置 |
| **2** | 架构地图 | `pom.xml` 模块列表、`AGENTS.md` 分层表、`SuperAgentServerApplication` | 画出四块：Web/UI、控制面、执行面、数据层；标出 Chat/Task/Inbox 三个入口 |
| **3** | Chat 入口 | `ChatController`（SSE 端点）、`ChatService`、`AgentService` | 发一条消息，抓 SSE 事件；说清「用户消息 → 一次 turn → 历史落库」 |
| **4** | CLI 执行 | `JsonLineCliRunner`、`ClaudeCliAgentRunner`、`ClaudeStreamParser`、`CliProcesses` | 开 DEBUG 日志看子进程启动和 stdout 解析；按一次停止；说清 stop/timeout 路径 |
| **5** | Task 入口 | `TaskController`、`TaskService` 的 public 方法、`TaskStatus` | 建一个 general/coding task，记录状态变化；画出状态机 |
| **6** | 调度与恢复 | `TaskScheduler`、`TaskSessionPool`、`TaskWatchdog`、`TaskRecovery` | 跑 task → 杀服务 → 重启，观察恢复日志；说清哪些任务会恢复、依据是什么 |
| **7** | 周复盘 + 交付 | `TaskController` 的 `diff/events/timing`、`TaskHarness`/`HarnessRun`、`coding/Workspace` 只看 worktree 生命周期 | 产出两张图（Chat、Task）；回答「D.5 十问」前 5 问 |

**第 1 周跳过**：`CodingHarness` 全文、各 `*Checks` 正则、其他 CLI adapter 的参数拼接、UI 布局。

### D.4 第 2 周：控制面 + 边界 + 动手

| Day | 主题 | 读 / 做 | 完成标准 |
|---|---|---|---|
| **8** | 多租户与存储 | `SecurityConfig`、`TenantFilter`、`TenantContext`；用 `GlossaryController → MysqlGlossaryStore` 追一条最小链路 | 说清 company_id 在哪注入；知道加一张表要动哪些文件 |
| **9** | 模型路由与成本 | `TaskModelRouter`、`ModelPriceService`、`RunMeter`/`UsageRecorder` | 找到某个 task 的 model choice 和 token 记录，手算一次成本；说清失败升档/降级 |
| **10** | MCP 与授权 | `McpController`、`McpGrants`、`McpToolProvider`、`ProxyConfirmService` | 列出一次 chat 可见的工具集；说清 per-run token、CHAT/TASK/SUPER 范围和最坏情况 |
| **11** | 事件与自动化 | `InboxEvent`、`TriageRules`、`InboxService`、`InboxProcessor`；`AutomationScheduler` + `AutomationController#trigger` | 跑 `TriageRules` 测试；curl 调一次 trigger；说清 Fast/Slow Path 和去重 |
| **12** | 小改动 | 三选一：① UI 加一个标签/提示（`tasks.js`）② 给 `TriageRules` 加一个测试 ③ 补 `AGENTS.md` 的 glossary/handover | 用 AI 生成 → 你 review → 跑测试 → 本地 commit；能解释每一行 |
| **13** | 设计取舍 | 读「三处课程概念 ≠ 仓库实现」；对照 `SuperAgent`/`Agent`/`Task`、`McpGrants`、`InboxEvent` | 写一页「为什么这样设计」，每条带 `file:line`；回答「D.5 十问」后 5 问 |
| **14** | 演示与复盘 | 准备 5 分钟演示：问题 → 架构 → Chat → Task → 事件 → 取舍 | 录一遍/讲一遍；更新笔记；列出下一阶段想深入的 2 个点 |

**第 2 周跳过**：飞书/钉钉 SDK 细节、OAuth 全流程、`ArticleChecks`/`SubtitleChecks` 的具体实现、Spring Security 过滤器链。

### D.5 十个验收问题

第 1 周结束前 5 问，第 2 周结束后 5 问：

1. 为什么这个系统不是「聊天框 + 工具」？
2. 控制面和执行面的分界线在哪几个类之间？
3. 一次 Chat turn 从 SSE 到 CLI 子进程，中间经过哪些类？
4. 任务状态有哪些？哪些转换会落库？
5. 服务重启后，哪些任务会被恢复？「停滞」怎么判定？
6. 一个任务怎么选模型？失败后怎么升档/降级？
7. 一次 MCP 工具调用的授权范围是什么？token 什么时候失效？
8. 事件如何从 IM 进来、如何去重、如何变成 Task？
9. 研发任务和内容任务复用了哪些控制面能力？
10. 如果让你加一个新任务类型，你会改哪些文件、不动哪些文件？

能答出 8 个以上，两周目标就达到了。

### D.6 10 小时极限版

只做这 5 天：

1. 跑起来 + 架构地图（Day 1–2）
2. Chat 链路（Day 3）
3. Task 状态 + 恢复（Day 5–6）
4. 多租户 + MCP 授权（Day 8 + 10）
5. 画两张图 + 回答十问（Day 14）

适合先建立骨架，之后再按 16 节补细节。

---

## 附录 E：成本分层——强规划、便宜执行、强验收

> 目标：强模型负责「想清楚」和「验得准」，便宜模型负责「干得多」；每一笔模型选择都能解释、能升级、能停止。

### E.1 四种角色

| 角色 | 用什么模型 | 做什么 | 什么时候用 |
|---|---|---|---|
| **Planner** | 强模型（默认/最强） | 读需求、拆任务、定验收标准、选仓和 commit 顺序 | 复杂任务、高风险变更、跨仓任务 |
| **Worker** | 便宜的够用模型（如 DeepSeek V4.1 Flash） | 按 commit 写代码、跑构建、产出 diff | 普通执行 |
| **Verifier** | 强模型，尽量与 Worker 不同 vendor | 看 diff + 验收标准 + 检查结果，决定 pass / rework / escalate | 代码审查、最终验收 |
| **Checker** | 最便宜的其他模型 | 普通输出、摘要、格式、低风险检查 | 低风险、非代码产物 |

关键不是「Router 永远强、Worker 永远便宜」，而是：

- **复杂任务**（拆子任务、最后汇总、决定整体质量）不省钱，直接上强模型；
- **普通任务**先选「该难度档位里最便宜且够用」的模型；
- **失败才升档**，不是一开始就用贵的；
- **验收分两档**：代码审查用强模型，普通检查用便宜模型。

### E.2 SuperAgent 已经实现的部分

| 能力 | 实现 | 证据 |
|---|---|---|
| 强模型做复杂任务的规划/汇总 | `strongest()`；复杂任务主任务优先用它 | `superagent-task/.../TaskService.java:1242`、`superagent-cost/.../TaskModelRouter.java:128` |
| 便宜模型做执行 | `choose()` 选该档位最便宜且够用的模型 | `TaskModelRouter.java:70` |
| 失败升档 | `escalate()` 向上一档；管理员固定模型时按固定集合升 | `TaskModelRouter.java:100` |
| 强模型验收 | `reviewer(REVIEW)` 选最强模型，尽量跨 vendor | `TaskModelRouter.java:145`、`harness/coding/CodingHarness.java:583`、`harness/worktype/WorkTypeHarness.java:524` |
| 便宜模型做轻检查 | `checker()` 选最便宜的另一个模型 | `TaskModelSelector.java`、`TaskService.java:2255` |
| 选择可审计 | `TaskModelChoice` 记录 `by/difficulty/tier/model/judge/reasoning` | `superagent-core/.../task/TaskModelChoice.java` |
| 验证不失控 | `ReviewLimits`（最大轮数/最大花费）+ `ReviewLoop.STUCK=2` | `ReviewLoop.java`、`TaskService` 的 `reviewLimits()` |

两个值得抄的细节：

1. **reviewer 不能和 doer 是同一个模型**：`TaskModelChoice.BY_REVIEWER` 的注释写明「另一个模型，最好不同 vendor」。同源模型容易一起犯同样的错。
2. **review 有预算和停损**：同一问题连续 2 轮不解决、或轮数不降，就停下来交给人，不无限烧钱。

### E.3 一个任务的推荐流程

```
plan（强）
  → work（便宜，逐 commit）
  → 确定性检查（xcodebuild / 测试 / sim fixture）
  → verify（强，只看：计划 + 验收标准 + diff 摘要 + 检查结果 + 风险文件）
  → pass / rework（回 worker）/ escalate（升档）/ human（人工确认）
```

**确定性检查放在强模型之前**：构建、测试、lint、fixture 能挡掉的，不要浪费强模型。强 verifier 只处理「机器判断不了」的部分。

### E.4 省钱的关键

- **别把整个 worker 会话喂给 verifier**：只给计划、验收标准、diff 摘要、检查结果、风险文件清单。
- **按里程碑验**：commit 级用便宜 reviewer，MR/交付级才用强 verifier；不要每一步都上强模型。
- **设置预算**：最大 review 轮数、最大 review 花费、每个 commit 最大重试次数。
- **跨 vendor 验证**：worker 用 DeepSeek，verifier 用 Claude/GPT；同 vendor 容易共享盲区。
- **失败升级而不是重跑**：便宜模型失败一次就升档，别用同一个模型反复试。

### E.5 四个反模式

1. **强 verifier 被便宜 worker 骗过**：便宜模型最擅长写「看起来合理」的代码。verifier 必须拿到可执行证据（build/test/diff），不能只读代码。
2. **验证成本超过执行**：大 diff 全量喂强模型，可能比 worker 还贵。用摘要 + 风险点，不要全文。
3. **同 vendor 互审**：同一个模型家族容易一起错。尽量跨 vendor。
4. **所有任务都强规划**：普通任务让强模型做 plan 是浪费；只有复杂/高风险/跨仓任务才用 `strongest`。

### E.6 落到 spine 的配置

第一版设计见：

- `docs/spine/README.md`：状态机、角色、事件、门禁、MVP 拆分
- `docs/spine/spine.config.yaml`：`planner / worker / verifier / checker` 四角色、预算、升级顺序、检查命令
- 代码仓：`~/Fenbi/adai041-spine`（GitHub private，MVP 0 已落地）

### E.7 通关问题

- `strongest`、`choose`、`escalate`、`reviewer`、`checker` 分别在什么时候用？
- 为什么 reviewer 要尽量和 doer 不同 vendor？
- 如何防止「验证成本超过执行成本」？
- 哪些检查必须放在强模型之前？
- 什么情况下应该停下来交给人，而不是继续重试？

---

## 附录 F：和 spine 并行的学习路径

> 本附录是**当前执行顺序**；前面的 16 节周表是完整课程地图。计划当参考手册，不当打卡清单。
> 代码仓：`~/Fenbi/adai041-spine`。

### F.1 核心原则

1. **写到哪，读到哪**：spine 做到哪个功能，就回 SuperAgent 读对应那一节，不提前通读。
2. **每次只读 1–2 个类**：类头注释、public 方法签名、状态写入点；跳过 getter、JDBC 样板、Spring 细节。
3. **三栏笔记**：每个功能写一篇 `docs/notes/<topic>.md`，三栏缺一不可：
   - SuperAgent 怎么做的（`file:line`）
   - 我怎么做的（`file:line`）
   - 差异与原因（简化了什么、漏了什么、为什么）
4. **不搬代码**：SuperAgent 是 Java + 多租户 + 企业产品；只借模式，不搬实现。

### F.2 Spine 里程碑 ↔ SuperAgent 阅读

| Spine 里程碑 | 回 SuperAgent 读什么 | 产出 |
|---|---|---|
| **MVP 1：task ledger + next + gate** | `TaskStatus`、`TaskService` 的状态写入点、`TaskController`、`TaskWatchdog`/`TaskRecovery`、`McpGrants`/`ProxyConfirm` | `task.json`、状态机、`spine next`、`spine gate` |
| **MVP 1：事件接入** | `TriageRules`、`InboxService`、`AutomationScheduler`、`TaskController` 的 status/events | GitLab/Jenkins 事件、去重、`waitingOn` |
| **MVP 2：模型角色** | 附录 E + `TaskModelSelector`、`TaskModelRouter`、`TaskModelChoice`、`RunMeter` | `planner/worker/verifier/checker`、预算、选择日志 |
| **MVP 2：跨仓图** | `coding/Workspace`、`TaskHarness`/`HarnessRun`、`TaskController` 的 `diff` | 涉及仓、分支、MR、bump 顺序 |
| **之后：Agent Loop** | DSH 原文 + 自己手写的最小 loop | 再决定要不要替换 CLI |

### F.3 一个 4 周并行节奏

- **Week 1**：spine MVP 1（task ledger + next + gate）；读 `TaskStatus`、`TaskWatchdog`、`TaskController`。
- **Week 2**：spine 事件接入（GitLab/Jenkins/本地 git）；读 `TriageRules`、`InboxService`、`AutomationScheduler`。
- **Week 3**：spine 模型角色 + 跨仓图；读附录 E、`TaskModelRouter`、`McpGrants`、`Workspace`。
- **Week 4**：spine 联调 + 用真实迭代跑一遍；然后花 3–5 天手写最小 Agent Loop，再读 DSH。

### F.4 现在可以跳过

- W1 的产品定位、员工/管理员工作台
- W2L1 各家 CLI 的参数拼接细节
- article / subtitle harness、UI、多租户、飞书/钉钉连接器
- Spring Security 过滤器链、Maven 插件细节

等 spine 用到时再回来查。

### F.5 对照笔记模板

建议放在 `~/Fenbi/adai041-spine/docs/notes/<topic>.md`：

```md
# <topic>

## SuperAgent 怎么做的
- file:line：
- 机制：
- 为什么这样：

## 我怎么做的
- file:line：
- 简化了什么：

## 差异与原因
- 场景差异：
- 我漏了什么：
- 如果失败 / 重启 / 重复调用会怎样：

## 待验证
- [ ] ...
```

### F.6 完成判据

每做完一个 spine 功能，必须能回答：

1. SuperAgent 为什么这样做？
2. 我简化了什么？
3. 我漏了什么？
4. 如果失败、重启、重复调用，会怎样？
5. 这笔模型调用值不值？

答不上来，就回去读对应那一节，不要继续往下堆功能。

### F.7 和 16 节的关系

- W2L2 + W3L3 → MVP 1 的状态与恢复
- W4L2 + W3L4 → MVP 1 的事件与自动化
- W2L3 + W2L4 + 附录 E → MVP 2 的模型角色与授权
- 4.4 + W1 → 以后做验收/作品时再读
- Agent Loop → spine 稳定后单独学，不要混在 MVP 里

### F.8 每完成一个功能的提醒协议

每个 spine 功能做完，先停，不要直接开下一个：

1. 写 `~/Fenbi/adai041-spine/docs/notes/<feature>.md`；
2. 回答 5 个问题：
   - SuperAgent 为什么这样做？
   - 我简化了什么？
   - 我漏了什么？
   - 如果失败 / 重启 / 重复调用，会怎样？
   - 这笔模型调用（或这个设计）值不值？
3. 任一题答不上 → 按 `~/Fenbi/adai041-spine/docs/learning-gate.md` 里的「功能 ↔ 必读清单」回 SuperAgent 读对应类；
4. 全部回答后，笔记标 `GATE: PASS`，再开下一个功能。

功能清单、必读类、提醒模板都在 `docs/learning-gate.md`，不靠会话记忆。
