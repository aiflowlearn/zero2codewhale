# Task 5.1：用 Plan 模式产出 CLI TODO 实施方案
## 为什么做
Stage 5 练的是完整项目节奏。第一步不是写代码，而是让 CodeWhale 在 Plan 模式下把 CLI TODO 工具想清楚。
原则：Plan 阶段的成功标准不是“生成代码”，而是“方案值得进入实现”。
## 任务目标
设计一个 Python CLI TODO 工具：
| 能力 | 要求 |
|---|---|
| 添加 | `add "任务内容"` |
| 列表 | `list` 显示待办/已完成 |
| 完成 | `done <id>` |
| 删除 | `delete <id>` |
| 存储 | JSON 文件，建议 `~/.todo.json` |
| 帮助 | 支持 `--help` |
## 操作步骤
1. 启动 CodeWhale：
```bash
codewhale --model auto
```
2. 切换到 Plan 模式：
```text
> /mode plan
```
3. 输入目标与需求：
```text
> /goal 设计一个简洁实用的 Python CLI TODO 工具，只产出方案，不修改文件
> 设计 Python CLI TODO：add/list/done/delete；数据在 ~/.todo.json；
> list 显示 id、内容、状态；非法 id 给友好错误；输出文件结构、数据格式、命令设计、错误处理和验证步骤。
```
4. 审阅 Plan，不要急着实现。
## 完成标准
- 方案包含文件结构，并说明单文件或包结构的理由。
- 方案包含 `id/title/done/created_at` 等 JSON 字段。
- 方案覆盖 `add/list/done/delete/--help`。
- 方案说明至少 3 个边界情况。
- Plan 模式没有创建或修改任何文件。
- 你能解释：为什么现在还不该直接进入 YOLO。


# Task 5.2：在 Agent 模式逐项审批完成核心实现
## 为什么做
Plan 解决“想清楚”，Agent 解决“做出来”。这一关要练的不是让 AI 一口气写完，而是让 Agent 按方案逐项实现，并保留你的审批权。
原则：Agent 可以动手，但方向由你把关。
## 任务目标
基于 Task 5.1 的方案，实现可运行的 `todo.py`。
| 命令 | 预期行为 |
|---|---|
| `python todo.py add "learn CodeWhale"` | 添加任务 |
| `python todo.py list` | 显示列表 |
| `python todo.py done 1` | 标记完成 |
| `python todo.py delete 1` | 删除任务 |
| `python todo.py --help` | 显示帮助 |
## 操作步骤
1. 切换到 Agent 模式：
```text
> /mode agent
```
2. 让 Agent 按 Plan 实现：
```text
> 按刚才方案实现 CLI TODO。请先说明准备改哪些文件，再逐项提交变更供我审批。
```
3. 审批每个变更：
| 审批点 | 你要看什么 |
|---|---|
| 文件位置 | 是否符合 Plan |
| 命令解析 | 是否覆盖四个命令 |
| 数据读写 | JSON 路径和结构是否合理 |
| 错误处理 | 非法 id、空任务是否友好 |
4. 实现后运行冒烟验证：
```text
> 运行 --help、add、list、done、delete 的完整命令验证，并贴出真实输出。
```
## 完成标准
- `todo.py` 已按方案实现。
- 四个核心命令均能运行，并有真实输出。
- 数据能持久化到 JSON 文件。
- 错误输入不会直接崩溃成不可读 traceback。
- 每个文件变更都经过你审批。
- 你能说清 Agent 模式和 YOLO 模式的权限差别。


# Task 5.3：用 agent_open 派 verifier 子代理运行测试

## 为什么做

主 Agent 写完代码后，最容易出现“自己证明自己正确”的幻觉。

所以这一关引入 verifier 子代理：让另一个角色专门挑问题、跑测试、给证据。

原则：实现者负责交付，验证者负责不相信。

## 任务目标

使用 `agent_open` 派出 verifier，对 Task 5.2 的 CLI TODO 做功能测试。

| 类别 | 要验证什么 |
|---|---|
| 正常路径 | add/list/done/delete |
| 空状态 | 没有任务时 list 的输出 |
| 非法输入 | 不存在 id、空内容 |
| 持久化 | 重新运行后数据仍在 |

## 操作步骤

1. 在 Agent 模式中发起 verifier：

```text
> 用 verifier 子代理测试 todo.py。
> 覆盖 add/list/done/delete、空列表、非法 id、空内容和持久化。
> 请输出 EVIDENCE 和 RISKS 两段。
```

2. 观察是否出现 `agent_open` 调用和 `agent_id`。

3. 等待子代理完成：

```text
<codewhale:subagent.done>
```

4. 阅读结论：EVIDENCE 看真实命令和输出；RISKS 看边界问题。

5. 如果发现问题，让主 Agent 修复后重跑 verifier。

## 完成标准

- verifier 子代理成功启动并完成。
- EVIDENCE 包含四个核心命令的测试输出。
- RISKS 至少覆盖一个边界情况判断。
- 如果测试失败，已经修复并重新验证。
- 你能解释：为什么 verifier 比“让实现者自己说通过”更可靠。


# Task 5.4：用 codewhale serve --http 启动 HTTP/SSE API
## 为什么做
前面三个任务都在 TUI 内完成。但真实自动化不会坐在终端里等你输入命令。它需要 HTTP API，被脚本、CI 或 Web 页面调用。
这一关就是把 CodeWhale 从“人操作的工具”变成“程序可调用的服务”。
## 任务目标
启动 CodeWhale HTTP/SSE Runtime，并用 curl 验证基础端点。你要确认：服务启动、健康检查可用、线程接口可访问。
## 操作步骤
1. 在新终端启动 HTTP 服务：
```bash
codewhale serve --http --host 127.0.0.1 --port 7878 --workers 2
```
2. 健康检查：
```bash
curl http://localhost:7878/health
```
预期看到 `ok` 或类似 JSON 状态。
3. 列出线程：
```bash
curl http://localhost:7878/v1/threads
```
4. 查看用量接口：
```bash
curl 'http://localhost:7878/v1/usage?group_by=day'
```
5. 保持服务运行，Task 5.5 会继续使用。
## 完成标准
- `codewhale serve --http` 成功监听 `127.0.0.1:7878`。
- `/health` 返回健康状态。
- `/v1/threads` 可以访问，没有连接失败。
- `/v1/usage?group_by=day` 返回用量结构或空统计。
- 你能说明：HTTP API 适合 CI，SSE 适合实时观察过程。


# Task 5.5：用 curl POST /v1/threads 模拟 CI 调用
## 为什么做
最后一关要把 Stage 5 串起来：CLI TODO 是项目，HTTP API 是入口，CI 调用是实际业务场景。
你要模拟自动化系统调用 CodeWhale：创建线程、发送审查 prompt、订阅事件流、查看用量。
原则：能被 curl 调用，才真正能接进流水线。
## 任务目标
通过 HTTP API 完成最小 CI 集成流程：
```text
Create Thread → Send Turn → Stream Events → Check Usage
```
## 操作步骤
1. 确认 Task 5.4 的服务仍在运行。
2. 创建线程：
```bash
curl -X POST http://localhost:7878/v1/threads \
  -H 'Content-Type: application/json' \
  -d '{"title":"CI review todo.py","mode":"plan","model":"auto"}'
```
记录返回里的 thread id。
3. 发送 CI 审查 prompt：
```bash
curl -X POST http://localhost:7878/v1/threads/{thread_id}/turns \
  -H 'Content-Type: application/json' \
  -d '{"message":"review todo.py for bugs, check missing error handling, output PASS or FAIL with evidence"}'
```
4. 订阅 SSE 事件：
```bash
curl -N 'http://localhost:7878/v1/threads/{thread_id}/events?since_seq=0'
```
观察 `turn.started`、`item.delta`、`item.completed`。
5. 查询用量：
```bash
curl 'http://localhost:7878/v1/usage?group_by=thread'
```
## 完成标准
- `POST /v1/threads` 成功返回 thread id。
- `POST /v1/threads/{id}/turns` 成功创建 turn。
- SSE 流中能看到过程事件，而不是只看到最终文本。
- 用量接口可以按 thread 查询。
- 你能解释：这个流程如何放进 CI 脚本里。

