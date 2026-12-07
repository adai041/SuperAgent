# Spine 第一版设计

> 面向 `ape-uni-ios` 多仓 iOS 工作流的确定性编排层。
> 这份文档是设计种子；正式代码在独立仓 `~/Fenbi/adai041-spine`（GitHub private），不写进公司仓库。

## 1. 定位

Spine 不是第 8 个 Claude 插件，也不是新的 Agent Loop。它是一个**外部 CLI**，负责：

- 一个迭代 = 一个 Task，状态持久化；
- 把现有工具（iteration / cartfile-bump / sim-fixture-loop / gitlab-mr / Jenkins）串成一条链；
- 回答「现在在哪、在等谁、下一步是什么、门禁过没过」；
- 记录每次模型选择（planner / worker / verifier / checker）和花费。

### 非目标

- 不重写 `.claude/skills/iteration`；
- 不自动合并、不自动打包、不自动改公司仓库；
- 不做多租户、通用 Agent 平台；
- 不把 spine 做成 skill / plugin（避免上下文膨胀和 prompt 依赖）。

## 2. 架构

```
                 ┌─────────────────────────────┐
   TAPD/企微 ───▶│                             │
   GitLab MR ───▶│        Spine CLI            │
   Jenkins   ───▶│  task ledger + event bus    │──▶ status / next / digest
   本地 git  ───▶│  gates + model roles        │
   iteration ───▶│                             │──▶ 调现有工具
                 └─────────────────────────────┘
```

三层：

1. **Task Ledger**：持久化任务状态（SQLite 或 JSON）。
2. **Capability Registry**：阶段 → 该调哪个现有工具。
3. **Event Bus**：GitLab / Jenkins / 本地 git / iteration 文件变化。

## 3. 状态机

| 阶段 | 做什么 | 退出条件 | 门禁 |
|---|---|---|---|
| `materials` | 收 PRD / UI / 接口 / 用例 | 材料表已读，或明确记为「用接口假设」 | — |
| `research` | 读工程地图、查组件、定涉及的仓 | `repos[]` 填好，plan 清单预填 | — |
| `plan` | 按界面/仓出 plan | plan 已批准并落到迭代目录 | `plan_approved`（人） |
| `code` | 按 commit 写代码、跑构建 | plan 清单完成，编译通过 | `commit_review`（便宜 reviewer） |
| `fixture` | sim-fixture-loop 回归 | 该迭代全部 fixture 场景通过 | — |
| `testcase` | 用例对照代码 | 不一致/未实现修完或用户已定 | — |
| `presubmit` | simplify + code review + 全量回归 | 修复单独 commit，回归通过 | `pre_mr`（确定性 + 强 reviewer） |
| `build` | cartfile-bump + Jenkins | 构建成功，拿到分发链接 | `bump_build`（人） |
| `selftest` | 用户真机自测 | 自测清单通过 | `selftest`（人） |
| `mr` | 创建/评审/合并 MR | 所有涉及仓的 MR 合入 | `mr_approved`（人） |
| `archive` | 归档迭代 | 迭代目录移到 `归档/` | — |

状态转换只由 Spine 写；`进度.md` 仍是人类视图，Spine 读取它、不覆盖它。

## 4. 模型角色与成本分层

| 角色 | 模型 | 职责 | 触发 |
|---|---|---|---|
| Planner | 强模型 | 拆任务、定验收标准、选仓和 commit 顺序 | 复杂/高风险/跨仓任务 |
| Worker | 便宜模型（如 DeepSeek V4.1 Flash） | 按 commit 写代码、跑构建 | 普通执行 |
| Verifier | 强模型，尽量跨 vendor | 看 diff + 验收 + 检查结果，决定 pass / rework / escalate | 代码审查、最终验收 |
| Checker | 最便宜的其他模型 | 普通输出、摘要、格式检查 | 低风险 |

流程：

```
plan（强）
  → work（便宜，逐 commit）
  → 确定性检查（xcodebuild / 测试 / sim fixture）
  → verify（强，只看计划 + 验收 + diff 摘要 + 检查结果 + 风险文件）
  → pass / rework / escalate / human
```

设计依据（SuperAgent）：

- `TaskModelSelector.choose/escalate/strongest/reviewer/checker`
- `TaskModelRouter.java:70/100/128/145`
- `TaskService.java:1242`（复杂任务用 strongest）
- `CodingHarness.java:583`、`WorkTypeHarness.java:524`（reviewer）
- `TaskModelChoice`（审计）、`ReviewLoop`（停损）

## 5. 数据模型

```ts
type Task = {
  id: string;
  tapdId?: string;
  name: string;
  iterationDir: string;
  stage: Stage;
  repos: RepoState[];
  gates: Gate[];
  waitingOn: "human" | "ci" | "backend" | "design" | "test" | "none";
  artifacts: {
    prd?: string; ui?: string; api?: string; testcase?: string;
    plans: string[]; fixtures: string[]; checklist?: string;
  };
  modelChoices: ModelChoice[];
  events: Event[];
};

type RepoState = {
  name: string;
  path: string;
  branch: string;
  head: string;
  dirty: boolean;
  mr?: string;
  bumpSha?: string;
};

type Gate = {
  name: "plan_approved" | "commit_review" | "pre_mr" | "bump_build" | "mr_approved" | "selftest";
  status: "pending" | "passed" | "failed" | "waived";
  approvedBy?: string;
  evidence?: string;
  at?: string;
};

type ModelChoice = {
  role: "planner" | "worker" | "verifier" | "checker";
  model: string;
  vendor: string;
  tier: "basic" | "standard" | "advanced";
  by: "judge" | "escalation" | "reviewer" | "user" | "default";
  difficulty?: "easy" | "medium" | "hard";
  reasoning: string;
  costUsd?: number;
  at: string;
};
```

## 6. 命令

```bash
spine new <tapdId> --name <iteration>   # 建 task + 迭代骨架
spine status                            # 当前阶段/仓/MR/构建/等待/下一步
spine next                              # 只输出下一步动作
spine gate <name> approve|reject        # 记录门禁
spine verify                            # 调 verifier，带预算和输入裁剪
spine digest                            # 每日摘要
spine doctor                            # 检查 token、CLI、仓库、Jenkins 连通性
```

## 7. 事件源

| 来源 | 方式 | 用途 |
|---|---|---|
| 本地 git | 轮询 `git -C <repo> status/log` | 分支、HEAD、未提交改动 |
| GitLab | `glab` 或 REST API | MR 状态、pipeline、review 评论 |
| Jenkins | 构建 API / 回调 | 构建号、结果、分发链接 |
| iteration 文件 | 读 `进度.md` / `plans/` / `fixtures/` / `自测清单.md` | 阶段、产物、卡点 |
| TAPD / 企微 | 先手动链接，后接 API/webhook | 需求与材料 |

## 8. 与现有工具的接口

| 阶段 | 调用的工具 | Spine 只做 |
|---|---|---|
| 材料 | `wecom-doc`、swagger MCP、Figma MCP | 记录材料状态 |
| 调研 | `component-lookup`、`oc-impact`、`docs/repos` | 记录涉及的仓 |
| plan | `review-plan`、`decision-argument` / `expert-panel` | 记录批准 |
| 编码 | `adai041-ios-oc`、`xcodeproj-file-manager`、`commit-gate-reviewer` | 记录 commit 和门禁 |
| 页面验证 | `sim-fixture-loop` | 记录场景结果 |
| 测试用例 | `testcase-review` | 记录对照结果 |
| 提测前 | `simplify`、`code-review`、`pre-mr-check` | 记录门禁 |
| 打包 | `cartfile-bump`、`bump-build`、`jenkins-build` | 记录 bump 和构建 |
| MR | `gitlab-mr`、`gitlab-mr-reviewer` | 记录 MR 状态 |
| 线上问题 | `tapd-bug`、`bugly-issue`、`aliyun-log` | 关联到 task |

## 9. MVP 拆分

### MVP 0（1 天）：只读 status

- 读当前迭代目录 + 主仓/子仓 git + GitLab MR + Jenkins 最近构建 + `cartfile-bump check`。
- 输出一张表：阶段 / 仓 / 分支 / MR / 构建 / 卡点 / 下一步。
- 不改任何文件；用 `comment_reply-20261117` 做样本。

### MVP 1（3–5 天）：task ledger + gates

- `spine new` 建 `task.json`；
- `spine next` 算下一步；
- `spine gate` 记录批准；
- GitLab/Jenkins 轮询更新事件；
- 生成 `SPINE.md` 摘要，不改 `进度.md`。

### MVP 2（1 周）：跨仓图 + digest + 模型角色

- changed files → 涉及仓 → MR/bump 顺序；
- `spine verify` 接 verifier 预算；
- `spine digest` 每日摘要；
- 可选喂给 `trafficlight`。

## 10. 安全与边界

- Token 放环境变量或 Keychain，不写进 `spine.config.yaml`。
- 不自动 push / merge / package；这些仍走人工门禁。
- 不修改公司仓库的入库文件；Spine 数据和日志放独立目录。
- 高风险变更（支付、权限、数据迁移）强制人工确认，不因便宜模型通过就放行。

## 11. 待定

- 正式代码已放 `~/Fenbi/adai041-spine`（GitHub private，MVP 0）；后续再决定是否拆更多工具。
- GitLab 用 `glab` 还是 REST API；
- Jenkins 是否有稳定的构建查询 API；
- 是否需要把 `进度.md` 的 stage 表生成交给 Spine（建议先只读）。
