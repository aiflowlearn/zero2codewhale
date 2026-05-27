# 2.1 Plan / Agent / YOLO 三种 TUI 模式 + Tab 切换

## 为什么学

Stage 1 你已经会启动 TUI；Stage 2 要学会给 AI 分配合适的权限。
同一个助手，读代码、改代码、自动跑脚本的风险完全不同。
**原则：先控风险，再提速度。**

## 十分钟设置，终身受益

三种模式就是三种驾驶挡位。
| 模式 | 能力 | 风险 | 适合 |
|---|---|---:|---|
| Plan | 只读分析，不写文件 | 低 | 陌生仓库、方案、review |
| Agent | 可修改，但逐项过闸 | 中 | 日常开发 |
| YOLO | 自动批准所有动作 | 高 | 可信小范围任务 |
**口诀：Plan 是望远镜，Agent 是方向盘，YOLO 是自动驾驶。**

## Plan：先看懂，不急着动手

Plan 模式只能读和分析，不能写文件。
它适合你刚进入陌生代码库，还不知道入口、依赖和风险点在哪里。
真实场景：用户说“学习页打不开”，你先让 TUI 找页面、API、状态流，而不是直接改。
❌ `修复学习页，直接改。`
✅ `用 Plan 模式只读分析学习页加载链路，列出可能原因，不要修改文件。`
Plan 的产出应该是地图、风险和下一步建议。

## Agent：日常开发默认挡

Agent 允许写文件和跑命令，但审批边界由 approval policy 决定：shell 命令和付费/高风险工具通常需要审批；文件写入是否触发审批，取决于当前 approval policy 设置。
这是多数真实开发最合适的模式：能动手，又不会完全失控。
| 场景 | 为什么用 Agent |
|---|---|
| 修改一个组件 | 可看路径和 diff 后批准 |
| 补测试 | 写文件、跑测试都可控 |
| 调配置 | 避免误改密钥或环境 |
❌ 一上来 YOLO：`把整个项目的 eslint 问题都修掉。`
✅ Agent：`只修 src/components/LoginForm.tsx 的类型错误；命令和高风险工具先让我审批，文件写入按当前 approval policy 执行。`
**原则：日常开发默认 Agent，除非你能说清为什么降到 Plan 或升到 YOLO。**

## YOLO：可信任务的高速通道

YOLO 自动批准所有动作。
它不是高级模式，而是高信任模式。
适合：临时目录脚本、playground demo、可删除重来的小任务。
不适合：生产仓库重构、数据库、部署、密钥、用户数据。
❌ `YOLO 模式下优化整个后端架构。`
✅ `YOLO 模式下在 playground/ 创建 hello-deepseek.sh 并运行。`
**口诀：范围越小，越能 YOLO；上下文越陌生，越要 Plan。**

## Tab：会话内渐进授权

DeepSeek TUI 支持在运行中用 **Tab** 切换 Plan / Agent / YOLO。
你不需要退出重开，可以在同一上下文里逐步放权。
典型流程：
1. Plan：只读分析问题。
2. Tab 到 Agent：按方案逐项修改。
3. Tab 到 YOLO：在可信目录里跑脚本。
这叫渐进授权：理解越深，权限才越大。

## Esc：随时刹车

| 当前状态 | Esc 行为 |
|---|---|
| 正在流式输出 | 取消当前 turn |
| 等待审批 | 跳过本次动作 |
| 输入框为空 | 退出 TUI |
如果模型理解错了，先 Esc，不要让错误继续滚大。

## `/trust`：信任模式

`/trust` 启用 trust mode，会放宽 workspace 边界，允许访问 workspace 外部文件。YOLO 会自动启用 trust mode，但 `/trust` 不等于 YOLO。
✅ `运行刚才创建的 scripts/check-config.sh，并总结输出。`
❌ `顺便把所有过时代码清理一下。`
**原则：/trust 只给短任务，不给模糊目标。**

## 别混淆：TUI 模式、审批、沙盒

| 维度 | 例子 | 控制什么 |
|---|---|---|
| TUI 模式 | Plan / Agent / YOLO | 工作姿态 |
| 审批模式 | suggest / auto / never | 动作前是否确认 |
| 沙盒模式 | read-only / workspace-write | 系统访问边界 |
TUI 模式决定“要做什么”，审批决定“问不问你”，沙盒决定“最多碰哪里”。

## 快速选择

| 情况 | 建议 |
|---|---|
| 第一次打开项目 | Plan |
| 已知 bug，范围明确 | Agent |
| 临时 demo | YOLO |
| 涉及密钥或部署 | Plan 或 Agent |
| 批量重构 | 先 Plan 后 Agent |
最终原则：先 Plan 看地图，再 Agent 控方向，只在可信小路段 YOLO。


# 2.2 审批模式与沙盒：suggest / auto / never + Seatbelt / Landlock / Job Object

## 为什么学

上一节讲 TUI 的工作姿态，这一节讲底层安全边界。
审批决定动作前要不要问你；沙盒决定系统最多允许它碰到哪里。
**原则：审批是刹车，沙盒是护栏。**

## 两个维度先分清

| 维度 | 值 | 解决什么 |
|---|---|---|
| approval_policy | on-request / untrusted / never | 执行前是否确认 |
| sandbox_mode | read-only / workspace-write / danger-full-access / external-sandbox | 文件和系统边界 |
闸门说能过，不代表围栏外也能去。
围栏很大，也不代表每次都不用问你。

## suggest：每步展示，等你 y/n

`suggest` 最保守，适合学习和陌生项目。
它会展示命令或写入动作，然后等你确认。
真实场景：TUI 想运行 `python scripts/update_config.py`，你先看脚本路径和目的。
❌ 一路 `y y y`，完全不看。
✅ 先问：`这个命令只会修改 .codewhale/config.toml 吗？如果会访问其他目录，请先解释。`
**原则：suggest 不是拖慢你，而是在训练风险判断。**

## auto：安全动作自动跑，关键动作再问

`auto` 会自动执行被判断为安全的动作，不确定时再停下来。
它适合熟悉项目后的日常开发。
| 情况 | 是否适合 auto |
|---|---|
| 个人项目、目录熟悉 | 适合 |
| 公司核心仓库、第一次接触 | 不建议 |
| 临时 demo 仓库 | 适合 |
| 生产环境命令 | 不建议 |
❌ `auto 会判断安全，所以我不用看。`
✅ `auto 省掉重复确认，但关键动作仍由我负责。`

## never：全部执行，只给可回滚范围

`never` 表示不再询问，所有动作直接执行。
它只适合临时目录、隔离容器、可删除重建的 playground。
不该用于数据库、部署、密钥、生产仓库、大范围重构。
❌ `approval_policy = "never"，清理整个项目没用文件。`
✅ `approval_policy = "never"，在 tmp/demo/ 生成一个脚本并运行。`
**原则：never 只能给小范围，不给模糊目标。**

## 沙盒模式：系统级边界

| sandbox_mode | 边界 | 适合 |
|---|---|---|
| read-only | 只能读 | 分析、审计、学习 |
| workspace-write | 可写工作区 | 日常开发 |
| danger-full-access | 几乎不限制 | 隔离环境 |
| external-sandbox | 外部沙盒 | 团队统一策略 |
学习阶段建议默认 `workspace-write`，陌生仓库用 `read-only`。

## 平台实现：不是靠自觉

| 平台 | 沙盒机制 | 记住什么 |
|---|---|---|
| macOS | Seatbelt | macOS 常见应用沙盒 |
| Linux | Landlock + seccomp，bwrap 可选 | 依赖内核和工具 |
| Windows | Job Object v1 | 管资源与进程 |
Linux 上 `DEEPSEEK_PREFER_BWRAP` 可影响是否偏好 bubblewrap。

## doctor --json：看事实再放权

不要猜沙盒是否可用，用体检命令确认。
```bash
codewhale doctor --json
```
重点看：
| 字段 | 含义 |
|---|---|
| sandbox_available | 沙盒是否可用 |
| sandbox_type | 实际沙盒类型 |
| bwrap_available | bwrap 是否可用 |
| cgroup_version | cgroup 版本 |
**原则：安全能力看 doctor 输出，不靠感觉。**

## 推荐组合

| 场景 | TUI 模式 | approval_policy | sandbox_mode |
|---|---|---|---|
| 陌生仓库调研 | Plan | suggest | read-only |
| 日常小修 | Agent | auto | workspace-write |
| 受控配置修改 | Agent | suggest | workspace-write |
| 临时脚本实验 | YOLO | never | workspace-write |
| 隔离容器批处理 | YOLO | never | danger-full-access |
最后一行只适合隔离环境，不适合真实主机里的生产项目。

## 环境变量临时覆盖

环境变量适合一次性实验，不适合长期团队策略。
```bash
DEEPSEEK_SANDBOX_MODE=read-only codewhale
DEEPSEEK_PREFER_BWRAP=1 codewhale doctor --json
```
❌ 团队安全策略全靠每个人 shell 环境变量。
✅ 稳定策略写项目 `.codewhale/config.toml`，临时调试才用环境变量。

## 小结

suggest：学习和陌生项目。
auto：熟悉项目的日常效率。
never：高信任、可回滚小范围。
read-only：只读分析。
workspace-write：日常开发推荐。
danger-full-access：只给隔离环境。
最终原则：高手不是永远踩刹车，而是知道什么时候可以放权。


# 2.3 config.toml 配置体系：全局 + 项目 overlay + 环境变量

## 为什么学

每次启动都手动指定模型、审批、沙盒，很快会出错。
配置体系把稳定偏好写下来，把临时变化留给命令行或环境变量。
**原则：个人偏好放全局，项目约束放项目，临时实验放环境变量。**

## 三层配置

| 层级 | 路径或形式 | 适合放什么 |
|---|---|---|
| 全局配置 | `~/.codewhale/config.toml` | 个人默认模型、审批偏好 |
| 项目 overlay | `<workspace>/.codewhale/config.toml` | 项目要求的模型、沙盒、安全策略 |
| 环境变量 | `DEEPSEEK_*` | 临时覆盖、CI、调试 |
配置不是炫技，而是让默认行为稳定可预期。

## 全局配置：你的默认驾驶习惯

全局文件位于 `~/.codewhale/config.toml`。
示例：
```toml
default_text_model = "deepseek-v4-flash"
approval_policy = "untrusted"
sandbox_mode = "workspace-write"
reasoning_effort = "medium"
```
适合写个人常用模型、默认审批偏好、推理强度。
不适合写某个项目的特殊策略。
❌ 全局默认 `danger-full-access`。
✅ 全局默认 `workspace-write + untrusted`。

## 项目 overlay：仓库自己的规则

项目文件位于 `<workspace>/.codewhale/config.toml`。
它覆盖全局配置中的相关项，只写项目差异，不复制全部全局内容。
示例：
```toml
default_text_model = "deepseek-v4-pro"
approval_policy = "on-request"
sandbox_mode = "workspace-write"
reasoning_effort = "high"
```
真实场景：生产相关仓库要求逐项审批，就放项目 overlay，而不是改你的全局偏好。

## overlay 的边界

| 应写项目 overlay | 不该写项目 overlay |
|---|---|
| 仓库必须使用的模型 | 你个人临时想试的模型 |
| 团队约定审批模式 | 今天心情决定的推理强度 |
| 项目沙盒策略 | 只在本机有效的绝对路径 |
| 项目 profiles | 一次性实验 |
**原则：项目配置写共识，不写心情。**

## 四个核心键

| key | 作用 | 常见值 |
|---|---|---|
| default_text_model | 默认文本模型 | deepseek-v4-flash / deepseek-v4-pro |
| sandbox_mode | 沙盒策略 | read-only / workspace-write / danger-full-access / external-sandbox |
| approval_policy | 审批策略 | on-request / untrusted / never |
| reasoning_effort | 推理强度 | low / medium / high |

> 旧模型名 `deepseek-chat` / `deepseek-reasoner` 是 legacy aliases，新配置建议使用 `deepseek-v4-flash` / `deepseek-v4-pro`。
小任务不必 high；复杂架构分析再提高 reasoning_effort。
陌生仓库可 read-only，日常开发用 workspace-write。

## Profiles：给工作流起名字

Profiles 是命名配置段，可用 `--profile` 选择。
```toml
[profiles.audit]
approval_policy = "on-request"
sandbox_mode = "read-only"
reasoning_effort = "high"

[profiles.fast-demo]
approval_policy = "never"
sandbox_mode = "workspace-write"
reasoning_effort = "low"
```
启动：
```bash
codewhale --profile audit
```
**原则：重复三次的启动参数，就值得做成 profile。**

## 环境变量：临时覆盖，不改文件

环境变量适合一次性实验和 CI。
```bash
DEEPSEEK_SANDBOX_MODE=read-only codewhale
DEEPSEEK_PREFER_BWRAP=1 codewhale doctor --json
```
优点是快；缺点是容易忘、不可见、难共享。
❌ 团队策略靠每个人 shell 设置。
✅ 团队策略写项目配置，临时调试才用环境变量。

## 推荐起点

如果不知道怎么配，从这套开始：
```toml
default_text_model = "deepseek-v4-flash"
approval_policy = "untrusted"
sandbox_mode = "workspace-write"
reasoning_effort = "medium"
```
高风险项目再加 overlay：
```toml
default_text_model = "deepseek-v4-pro"
approval_policy = "on-request"
sandbox_mode = "workspace-write"
reasoning_effort = "high"
```

## 小结

全局配置是个人默认。
项目 overlay 是仓库约束。
环境变量是一次性覆盖。
profiles 是命名工作流。
最终原则：默认值让你省心，overlay 让项目安全，环境变量让实验可逆。

