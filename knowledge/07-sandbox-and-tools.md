# 沙盒与工具体系
CodeWhale / DeepSeek-TUI 的安全边界由两部分组成：跨平台沙盒限制 AI 能做什么，结构化工具表面规定 AI 如何读写文件、搜索、执行命令、管理任务、操作 GitHub、调用 sub-agent 和 RLM。
## 1. 沙盒目标
| 风险 | 沙盒缓解方式 |
|---|---|
| 误删系统文件 | 限制可写路径 |
| 执行危险系统调用 | Linux 使用 seccomp BPF 等限制 syscall |
| 子进程失控 | 进程树 containment 和资源限制 |
| 工具越权 | 根据 sandbox mode 控制权限 |
沙盒是护栏，不是绝对安全证明。高风险操作仍需要人工判断。
## 2. 四种 sandbox mode
| 模式 | 含义 | 适合场景 |
|---|---|---|
| `read-only` | 只读，不能写工作区 | 阅读代码、审查配置 |
| `workspace-write` | 可写工作区 | 日常开发 |
| `danger-full-access` | 高权限，基本放开限制 | 明确授权的本机维护 |
| `external-sandbox` | 交给外部沙盒系统 | 企业自定义隔离 |
教学建议：只读审查用 `read-only`，日常开发用 `workspace-write`，不要默认使用 `danger-full-access`。
## 3. 环境变量覆盖
| 环境变量 | 作用 |
|---|---|
| `DEEPSEEK_SANDBOX_MODE` | 覆盖 sandbox mode |
| `DEEPSEEK_PREFER_BWRAP` | Linux 上优先使用 bwrap namespace 隔离 |
示例：
```bash
DEEPSEEK_SANDBOX_MODE=read-only codewhale
DEEPSEEK_SANDBOX_MODE=workspace-write DEEPSEEK_PREFER_BWRAP=1 codewhale
```
环境变量适合临时覆盖；长期偏好更适合写入配置。
## 4. 各平台沙盒实现
| 平台 | 机制 | 重点能力 |
|---|---|---|
| macOS | Seatbelt / sandbox-exec | 文件和系统资源限制 |
| Linux | Landlock + seccomp BPF + prctl + optional bwrap | 文件系统、syscall、进程加固、namespace 隔离 |
| Windows | Job Object v1 | 进程树 containment、memory cap、restricted token |
Linux 多层机制的意义是：即使某一层能力有限，其他层仍能提供额外约束。Windows 的 Job Object 与 Unix-like 沙盒不同，不要直接套用 macOS/Linux 命令。
## 5. File 工具
| 工具 | 作用 |
|---|---|
| `read_file` | 读取文件 |
| `list_dir` | 列目录 |
| `write_file` | 写文件 |
| `edit_file` | 编辑文件 |
| `apply_patch` | 应用补丁 |
| `retrieve_tool_result` | 获取异步工具结果 |
| `handle_read` | 处理读取结果 |
文件工具受 sandbox mode 约束。`read-only` 下通常不能写；`workspace-write` 下写入应限制在工作区。
## 6. Search 工具
| 工具 | 作用 |
|---|---|
| `grep_files` | 搜索文件内容 |
| `file_search` | 搜索文件名或路径 |
| `web_search` | 搜索互联网资料 |
| `fetch_url` | 抓取指定 URL |
代码库问题应先本地搜索，再联网；先用具体关键词，再扩大范围。
## 7. Shell 工具
| 工具 | 作用 |
|---|---|
| `exec_shell` | 执行 shell 命令 |
| `exec_shell_wait` | 等待命令完成 |
| `exec_shell_interact` | 与交互式进程交互 |
| `exec_shell_cancel` | 取消命令 |
| `task_shell_start` | 启动长任务 shell |
| `task_shell_wait` | 等待长任务状态 |
Shell 是高风险工具面。即使有沙盒，也应避免无必要的 destructive command，例如删除目录、重置仓库或清空数据库。
## 8. Git 与诊断工具
| 工具 | 作用 |
|---|---|
| `git_status` | 查看工作区状态 |
| `git_diff` | 查看差异 |
| `diagnostics` | 获取诊断信息 |
| `run_tests` | 运行测试 |
工程代理不应只改文件，还应通过诊断和测试确认变更有效。
## 9. 任务管理工具
| 工具 | 作用 |
|---|---|
| `task_create` / `task_list` / `task_read` / `task_cancel` | 管理任务 |
| `checklist_write` / `checklist_add` / `checklist_update` / `checklist_list` | 管理检查清单 |
| `todo_*` | todo 系列操作 |
复杂任务不要只靠记忆。多步骤实现、测试、评审时，checklist 能减少漏项。
## 10. GitHub 与 PR 工具
| 工具 | 作用 |
|---|---|
| `github_issue_context` | 获取 issue 上下文 |
| `github_pr_context` | 获取 PR 上下文 |
| `github_comment` | 发表评论 |
| `github_close_issue` / `github_close_pr` | 关闭 issue / PR |
| `pr_attempt_record` / `pr_attempt_list` / `pr_attempt_read` | 管理 PR 尝试记录 |
| `pr_preflight` | PR 前置检查 |
评论和关闭远程对象会影响协作状态，应明确上下文和意图。`pr_preflight` 适合提交或发 PR 前检查。
## 11. Automation 工具
| 工具 | 作用 |
|---|---|
| `automation_create` | 创建自动化 |
| `automation_list` / `automation_read` | 查看自动化 |
| `automation_update` | 更新自动化 |
| `automation_pause` / `automation_resume` | 暂停 / 恢复 |
| `automation_delete` | 删除自动化 |
| `automation_run` | 手动运行 |
自动化适合重复任务，但也会放大错误。创建前应确认触发条件、权限边界和失败处理。
## 12. Sub-agent 与 RLM 工具
| 类别 | 工具 | 定位 |
|---|---|---|
| Sub-agent | `agent_open` / `agent_eval` / `agent_close` | 并行工程代理任务 |
| RLM | `rlm_open` / `rlm_eval` / `rlm_configure` / `rlm_close` | 持久 Python REPL、数据分析、批量小查询 |
Sub-agent 适合探索、实现、评审、验证。RLM 适合数据分析和 `sub_query_batch` 这类 16 并发 one-shot 小任务。两者不要混用。
## 13. Session relay
| 命令 | 作用 |
|---|---|
| `/relay` | 发起或管理会话接力 |
| `/batonpass` | 交棒给后续会话 |
| `/接力` | 中文接力入口 |
Session relay 的价值是保留工作状态，让长任务跨会话延续。它不是普通聊天摘要，而是面向继续执行的上下文交接。
## 14. 工具选择速查
| 需求 | 优先工具 |
|---|---|
| 看文件 | `read_file` |
| 找内容 | `grep_files` |
| 找路径 | `file_search` |
| 修改文件 | `edit_file` / `apply_patch` |
| 跑命令 | `exec_shell` |
| 长任务 | `task_shell_start` + `task_shell_wait` |
| 看 git | `git_status` / `git_diff` |
| 验证 | `run_tests` |
| 并行工程 | `agent_open` |
| 批量小查询 | `rlm_eval` + `sub_query_batch` |
| 会话接力 | `/relay` / `/batonpass` |
## 15. 常见误区
| 误区 | 正确理解 |
|---|---|
| 沙盒开了就绝对安全 | 沙盒是护栏，不是证明 |
| 默认用 `danger-full-access` | 只在明确授权和必要时使用 |
| Shell 能做所有事所以都用 Shell | 结构化工具更可控、更可审计 |
| Sub-agent 和 RLM 都是并发 | 一个是工程代理，一个是 REPL/批量小查询 |
| 自动化越多越好 | 自动化会放大错误，需要边界 |
## 16. 教练引用要点
回答“CodeWhale 是否安全”时，分三层：
1. sandbox mode：`read-only`、`workspace-write`、`danger-full-access`、`external-sandbox`。
2. 平台实现：macOS Seatbelt；Linux Landlock + seccomp BPF + prctl + optional bwrap；Windows Job Object v1。
3. 工具表面：File、Search、Shell、Git、GitHub、PR、Automation、Sub-agent、RLM、Relay 都是结构化能力。
回答“该用哪个工具”时，要按任务选择，而不是笼统说“用工具”。
