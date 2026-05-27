# 5.1 端到端工作流：Plan → Agent → YOLO
## 为什么学
前四个阶段，你已经学会了 CodeWhale 的基本操作、上下文、工具和子代理。Stage 5 要练的是完整工程闭环：从一个想法，走到可运行、可验证的小项目。
真实开发不是“问一句，拿一段代码”，而是三步：先分析清楚，避免写错方向；再逐步实现，关键变更由你审批；最后自动验证，拿真实输出当证据。
本节项目是 CLI TODO：`add/list/done/delete`，数据保存到 JSON 文件。它足够小，也足够真实：有命令接口、状态持久化、错误处理和测试验证。
记住一句话：先让 AI 想清楚，再让 AI 动手，最后让 AI 自证。
## ROI 框架
很多人会直接输入：
```text
> 帮我写一个 TODO CLI 工具
```
这看似快，但会把需求不清、边界不清、测试不清的问题推到后面。
| 做法 | 短期收益 | 长期成本 |
|---|---|---|
| 直接让 AI 写 | 立刻有代码 | 返工多，难审查 |
| 先 Plan | 多花几分钟 | 方向清楚 |
| Agent 审批实现 | 稍慢 | 可控、可回退 |
| YOLO 验证 | 多一步 | 提前发现问题 |
Stage 5 的 ROI 不是省 5 分钟编码，而是少掉 2 小时返工。
## 三种模式的边界
Plan、Agent、YOLO 不是三个按钮，而是三种信任等级。
| 阶段 | 权限 | 适合做什么 | 不适合做什么 |
|---|---|---|---|
| Plan | 只读 | 拆需求、定方案、识别风险 | 改文件 |
| Agent | 审批后修改 | 按计划实现 | 无人看管大改 |
| YOLO | 自动执行 | 测试、lint、格式化 | 需求未定时开发 |
边界原则：不确定用 Plan，需要落地用 Agent，方向明确后再 YOLO。权限随信任递增。
## ❌/✅ 对比
❌ 新手做法：
```text
> 写一个 todo.py，支持增删改查，顺便测试一下
```
问题是“增删改查”太模糊：数据放哪？id 怎么生成？删除不存在的任务怎么办？
✅ 熟手做法：
```text
> /mode plan
> 设计 Python CLI TODO：add/list/done/delete，数据在 ~/.todo.json。
> list 显示状态；非法 id 给友好错误；只输出方案，不修改文件。
```
AI 最怕的不是任务难，而是边界不清。
## 第一步：Plan 模式产出方案
Plan 的价值是“先审方案，不审代码”。
```text
> /mode plan
> /goal 设计一个简洁实用的 Python CLI TODO 工具
```
一个合格 Plan 至少回答这些问题：
| 问题 | 应看到的答案 |
|---|---|
| 文件怎么组织 | 单文件 `todo.py` 或小包结构 |
| 数据怎么存 | JSON 字段清楚 |
| 命令怎么解析 | argparse 或等价方案 |
| 错误怎么处理 | 空内容、非法 id、文件不存在 |
| 如何验证 | 每个命令的测试步骤 |
Plan 不追求代码漂亮，追求方案可执行。如果方案没讲清楚，就不要进入 Agent。
## 第二步：Agent 模式逐项实现
方案明确后，再切 Agent：
```text
> /mode agent
> 按刚才方案实现 CLI TODO，逐步提交变更供我审批
```
Agent 可以写文件、改代码、运行命令，但你仍然负责判断方向。
| 审批点 | 你要看什么 |
|---|---|
| 新建文件 | 位置和命名是否符合方案 |
| 数据结构 | 是否有 id/title/done/created_at |
| 命令实现 | add/list/done/delete 是否覆盖 |
| 错误提示 | 用户是否看得懂 |
| 持久化 | JSON 读写是否可靠 |
审批不是点“同意”，而是确认方向没有偏。
## 第三步：YOLO 模式自动验证
当实现完成、方向确认后，进入 YOLO：
```text
> /mode yolo
> 运行 todo.py 的完整验证：help、add、list、done、delete，并检查边界情况
```
YOLO 适合跑测试、格式化、重复命令验证和生成证据。YOLO 不适合在需求未定时直接开发，也不适合无人审批的大规模重构。
一句话：YOLO 的前提是边界清楚。
## 真实场景映射
CLI TODO 虽小，但覆盖真实工程四类问题。
| 工程问题 | TODO 项目里的体现 |
|---|---|
| 输入接口 | 命令行参数和帮助信息 |
| 状态管理 | JSON 文件、任务 id、完成状态 |
| 错误处理 | 空任务、非法 id、文件损坏 |
| 验证闭环 | 手动命令、子代理测试、HTTP 调用 |
你学的不是 TODO，而是让 Agent 从需求走到可验证产物的节奏。
## 成本与上下文
端到端任务会产生多轮对话，要养成两个习惯：
```text
> /cost
> /context
```
| 命令 | 作用 |
|---|---|
| `/cost` | 查看费用和调用消耗 |
| `/context` | 查看上下文窗口使用情况 |
| `/relay` | 写交接信息 |
| `/restore` | 回到 side-git 快照 |
会用 Agent 的人，不是一直加 prompt，而是知道什么时候收束。
## 速查表
| 阶段 | 一句话目标 | 完成标准 |
|---|---|---|
| Plan | 让 AI 想清楚 | 方案可执行，且没改文件 |
| Agent | 让 AI 按方案动手 | 功能实现，变更经过审批 |
| YOLO | 让 AI 自证 | 有真实命令输出 |
最终肌肉记忆：Plan 定方向，Agent 做实现，YOLO 拿证据。


# 5.2 codewhale serve：HTTP/SSE 与 MCP 集成
## 为什么学
TUI 适合人和 CodeWhale 对话，但真实工程还需要程序调用 CodeWhale。比如 CI 自动审查代码、内部平台触发 Agent、Web 页面实时展示输出、其他客户端复用工具能力。
这些场景不能靠你手动打开终端输入命令。它们需要 API。
CodeWhale 提供三种服务模式：
| 模式 | 命令 | 场景 |
|---|---|---|
| HTTP/SSE | `codewhale serve --http` | Web、CI、脚本 |
| MCP | `codewhale mcp-server`（dispatcher）或 `codewhale-tui serve --mcp`（runtime） | MCP 客户端 |
| ACP | `codewhale serve --acp` | ACP 编辑器 |
本节重点是 HTTP/SSE，因为它最适合 Stage 5 的 CI 调用练习。
## ROI 框架
只在终端里用 AI，收益是个人效率。把 AI 暴露成 API，收益会进入团队流程。
| 层级 | 使用方式 | ROI |
|---|---|---|
| 个人 | TUI 手动对话 | 少写代码 |
| 项目 | HTTP API 自动调用 | 接入检查、审查、生成流程 |
| 平台 | MCP/ACP 集成 | 多个工具共享 Agent 能力 |
一句话：TUI 解决“我现在要做什么”，API 解决“系统什么时候自动做”。
## 启动 HTTP/SSE Runtime
最小命令：
```bash
codewhale serve --http
```
常用写法：
```bash
codewhale serve --http --host 127.0.0.1 --port 7878 --workers 2
```
默认值：
| 参数 | 默认值 | 说明 |
|---|---|---|
| `--host` | `127.0.0.1` | 只监听本机 |
| `--port` | `7878` | HTTP 端口 |
| `--workers` | `2` | worker 数，限制在 1-8 |
| `--auth-token` | 无 | 可选 Bearer Token |
也可以用环境变量认证：
```bash
DEEPSEEK_RUNTIME_TOKEN=your-token codewhale serve --http
```
开发阶段默认 localhost 是好事：先本地跑通，再考虑暴露。
## 边界框定：HTTP、SSE、MCP
这三个词容易混。
| 能力 | 解决什么 | 类比 |
|---|---|---|
| HTTP | 创建线程、发送 prompt | 下单 |
| SSE | 持续接收事件流 | 看物流 |
| MCP | 把工具暴露给其他 AI 客户端 | 借工具箱 |
❌ 错误理解：HTTP API 只是 TUI 的远程版。
✅ 正确理解：HTTP API 是可持久化、可流式、可集成的 Runtime。
它不是简单的 `prompt -> answer`，而是 Thread、Turn、Item 模型。
## 数据模型：Thread / Turn / Item
```text
Thread（会话）
  └── Turn（一轮请求）
        └── Item（消息、工具调用、结果、增量）
```
| 层级 | 含义 | 例子 |
|---|---|---|
| Thread | 长期会话 | “审查 todo.py” |
| Turn | 一次请求 | “检查错误处理” |
| Item | 细粒度事件 | 文本片段、工具调用、审批请求 |
这个模型的价值是持久化：CI 失败后能查线程，Web 断线后能按事件序号续接，用量也能按 thread 聚合。
## 核心端点速查
| 端点 | 方法 | 用途 |
|---|---|---|
| `/health` | GET | 健康检查 |
| `/v1/threads` | GET/POST | 列出或创建会话 |
| `/v1/threads/{id}` | PATCH | 更新会话配置 |
| `/v1/threads/{id}/turns` | POST | 发送 prompt |
| `/v1/threads/{id}/events` | GET | 订阅 SSE |
| `/v1/tasks` | GET/POST | 后台任务 |
| `/v1/automations` | GET/POST | 定时任务 |
| `/v1/usage` | GET | 用量统计 |
| `/v1/skills` | GET | 可用技能 |
Thread 可 PATCH：
```json
{"mode":"plan","model":"auto","allow_shell":true,"auto_approve":false,"title":"CI review todo.py"}
```
这些字段决定这个线程里的行为边界。
## SSE 事件流
订阅事件：
```bash
curl -N 'http://localhost:7878/v1/threads/{id}/events?since_seq=0'
```
常见事件：
| 事件 | 含义 | 处理方式 |
|---|---|---|
| `thread.started` | 会话开始 | 初始化日志 |
| `turn.started` | 新一轮开始 | 标记运行中 |
| `item.delta` | 文本增量 | 追加输出 |
| `item.completed` | item 完成 | 固化结果 |
| `approval.required` | 需要审批 | 转人工或失败 |
| `sandbox.denied` | 沙箱拒绝 | 提示权限问题 |
自动化 Agent 的关键不是只看最后文本，而是看过程中发生了什么。
## CI 集成闭环
最小流程：
```text
POST /v1/threads
POST /v1/threads/{id}/turns
GET  /v1/threads/{id}/events?since_seq=0
GET  /v1/usage?group_by=thread
```
prompt 可以写成：
```text
review todo.py for bugs, check missing error handling, output PASS/FAIL with evidence
```
CI 不需要打开 TUI，只需要把“审查任务”变成 HTTP 调用。
## MCP 与 ACP
如果你要自己写脚本、Web 服务或 CI，选 HTTP。如果要让其他 AI 客户端调用 CodeWhale 工具，选 MCP：
```bash
codewhale mcp-server
# 或运行时命令：codewhale-tui serve --mcp
```
MCP 走 stdio transport。如果要接入 ACP 编辑器，选 ACP：
```bash
codewhale serve --acp
```
ACP 是 JSON-RPC 2.0 over stdio，支持 `initialize`、`session/new`、`session/prompt`、`session/cancel`。
原则：自动化选 HTTP，AI 客户端选 MCP，ACP 编辑器选 ACP。
## 安全边界
HTTP Runtime 默认适合本地开发。内置开发 origins 包括 `localhost:3000`、`localhost:1420`、`tauri://localhost`。
| 场景 | 建议 |
|---|---|
| 本地练习 | `127.0.0.1:7878` |
| 团队内网 | 配置 `--auth-token` |
| CI 调用 | 使用 Bearer Token |
| 公网暴露 | 不建议裸露 Runtime |
一句话：能本地就本地，必须远程就加认证。
## 本节心法
CodeWhale 可以从“人操作的 TUI”升级为“系统调用的 Runtime”。
| 能力 | 你能做什么 |
|---|---|
| Plan/Agent/YOLO | 完成小工具 |
| HTTP/SSE | 接入自动化流程 |
| MCP/ACP | 交给其他客户端 |
| Usage API | 观察成本与使用 |
掌握这一层，你就能把 CodeWhale 放进真实工程系统。

