# Task 3.1：初始化 Skills 目录

## 为什么做

本任务让你先把 CodeWhale 的 skill 目录骨架建起来。目录正确，后面的自定义 skill 才能被发现。

## 目标

使用 `codewhale-tui setup --skills` 初始化 skill 目录，并在 TUI 中确认 `/skills` 可以看到发现结果。

## 操作步骤

1. 在你的项目根目录执行：

```bash
codewhale-tui setup --skills
```

2. 查看生成的目录。优先关注是否出现类似下面的结构：

```text
skills/
└── ...
```

3. 启动 CodeWhale TUI：

```bash
codewhale-tui
```

4. 在会话中输入：

```text
/skills
```

5. 观察当前发现了哪些 skills。

## 完成标准

你需要能说清楚三件事：

- 初始化命令创建了哪个 skill 目录。
- `/skills` 命令的作用是什么。
- 项目级 skill 和全局 skill 的区别是什么。

## 常见错误

❌ 手工创建一个随机目录，比如 `my-skills/`，然后期待 CodeWhale 自动发现。

✅ 先用官方初始化命令创建推荐结构，再按发现路径扩展。

## 提醒

本任务不要求你写 skill 内容，只要求把“存放位置”和“发现方式”跑通。


# Task 3.2：创建自定义代码风格检查 Skill

## 为什么做

真正有价值的 skill，通常来自你反复强调的工作习惯。本任务用一个“代码风格检查”skill，练习 `SKILL.md` 的最小可用写法。

## 目标

创建一个包含 frontmatter 的 `SKILL.md`，让 CodeWhale 能通过 `/skills` 发现它。

## 操作步骤

1. 创建目录：

```bash
mkdir -p skills/code-style-check
```

2. 创建文件：

```text
skills/code-style-check/SKILL.md
```

3. 写入内容：

```markdown
---
name: code-style-check
description: Review TypeScript and React code for naming consistency, duplicated logic, unnecessary abstraction, and missing verification steps. Use before committing changes or when the user asks for code style review.
---

请按以下标准检查代码：
1. 命名是否清晰一致。
2. 是否有重复逻辑可以用简单方式消除。
3. 是否引入了不必要的抽象。
4. 是否遗漏错误处理。
5. 是否提供了真实验证命令和结果。

输出时请按“问题 / 影响 / 建议修改”三段给出。
```

4. 重启或 reload TUI 后输入：

```text
/skills
```

## 完成标准

你需要确认：

- `/skills` 能看到 `code-style-check`。
- 你能解释 `name` 和 `description` 分别负责什么。
- 你能指出 description 为什么不能写成 “help with code”。

## 错误对比

❌ `description: Good helper.`

✅ `description` 写清楚任务类型、技术领域、触发场景。

## 提醒

一个 Skill 只做一件事。这个 skill 只检查代码风格，不负责自动修复、提交或部署。


# Task 3.3：初始化 MCP 并添加一个 Server

## 为什么做

MCP 配置跑通后，CodeWhale 才能连接外部工具。本任务先练习最基础的 init 和 add 流程。

## 目标

生成 `~/.codewhale/mcp.json`，并通过 `/mcp add` 添加一个 MCP server。

## 操作步骤

1. 初始化 MCP 配置：

```bash
codewhale-tui mcp init
```

2. 启动 TUI：

```bash
codewhale-tui
```

3. 在 TUI 中输入：

```text
/mcp add
```

4. 按提示添加一个 server。学习阶段建议先添加只读或示例 server。

5. 添加后执行：

```text
/mcp validate
```

6. 如配置已修改，执行：

```text
/mcp reload
```

## 完成标准

你需要能说明：

- MCP 配置文件的位置是 `~/.codewhale/mcp.json`。
- `/mcp add` 和 `/mcp validate` 分别做什么。
- stdio server 与 http server 的差异。

## 常见错误

❌ 直接手写 JSON，但少逗号或字段名错误，导致加载失败。

✅ 先用 `codewhale-tui mcp init` 生成配置，再用 `/mcp add` 添加。

## 提醒

第一次练习 MCP，优先选择只读 server。先验证连接，再考虑写入型工具。


# Task 3.4：在会话中调用 MCP 工具查询外部数据

## 为什么做

配置 MCP 只是第一步。真正的能力来自在对话中让 CodeWhale 调用工具，并理解工具返回的数据。

## 目标

在 TUI 会话中调用一个 MCP 工具，完成一次外部数据查询。

## 操作步骤

1. 确认 MCP server 已启用：

```text
/mcp validate
```

2. 查看可用工具。工具名通常类似：

```text
mcp_<server>_<tool>
```

3. 在会话中明确要求使用工具，例如：

```text
请使用 mcp_docs_search 查询“缓存策略”，总结最相关的 3 条结果。
```

4. 观察 CodeWhale 是否调用了 MCP 工具。

5. 阅读返回结果，并让 CodeWhale基于结果继续总结或分析。

## 完成标准

你需要能证明：

- 工具被成功调用。
- 返回结果来自 MCP，而不是模型凭空回答。
- 你能说出工具名里 server 和 tool 分别是哪部分。

## 错误对比

❌ 只说：“帮我查一下。”

✅ 明确说：“请使用 `mcp_<server>_<tool>` 查询某个关键词。”

## 提醒

MCP 的价值是获取真实上下文。遇到事实性、时效性或私有数据问题，优先考虑工具查询，而不是让模型猜。


# Task 3.5：开启 Memory 并用 # 写入偏好

## 为什么做

Memory 让 CodeWhale 跨会话记住你的长期偏好。本任务练习最短路径：开启 memory，然后用 `#` 前缀写入一条偏好。

## 目标

通过 `DEEPSEEK_MEMORY=on` 开启 memory，并写入一条可复用偏好。

## 操作步骤

1. 用环境变量启动：

```bash
DEEPSEEK_MEMORY=on codewhale-tui
```

2. 在会话中输入一条偏好：

```text
# 回答我时默认使用中文，并优先给出可执行步骤
```

3. 查看当前 memory：

```text
/memory show
```

4. 确认偏好已经写入。

## 完成标准

你需要能说明：

- Memory 默认需要显式开启。
- `#` 前缀适合快速写入长期偏好。
- `~/.codewhale/memory.md` 是 memory 文件位置。

## 常见错误

❌ 把临时任务写入 memory：

```text
# 明天提醒我改按钮颜色
```

✅ 写入长期稳定偏好：

```text
# 前端视觉改动完成后需要截图验证
```

## 提醒

Memory 不是待办清单。只写那些你希望未来很多次会话都生效的规则。


# Task 3.6：用 /memory edit 和 remember 管理持久记忆

## 为什么做

Memory 写入容易，维护更重要。过期、重复、含糊的记忆会让 agent 行为变差。

## 目标

使用 `/memory edit` 整理 memory，并理解 `remember` 工具适合保存什么。

## 操作步骤

1. 启动已开启 memory 的 TUI：

```bash
DEEPSEEK_MEMORY=on codewhale-tui
```

2. 查看当前记忆：

```text
/memory show
```

3. 打开编辑：

```text
/memory edit
```

4. 做一次整理：删除重复项、改写含糊项、保留长期规则。

5. 在会话中表达一个长期偏好，例如：

```text
以后解释命令时，先说明目的，再给命令，最后说明如何判断成功。
```

6. 观察 CodeWhale 是否使用 `remember` 工具保存该偏好。

## 完成标准

你需要能区分：

- `/memory show` 是查看。
- `/memory edit` 是手动整理。
- `remember` 工具适合保存长期偏好。

## 错误对比

❌ 让 memory 越写越长，从不清理。

✅ 定期把 memory 保持为短、准、稳定的协作规则。

## 提醒

一句原则：Memory 记“长期协作契约”，不记“今天要做什么”。


# Task 3.7：切换到 Ollama 本地 Provider 跑离线对话

## 为什么做

本地 provider 的价值是离线、低成本、可控。它不一定比云端模型更强，但适合隐私敏感、网络不稳定或练习环境。

## 目标

使用 Ollama provider 启动 CodeWhale，并完成一次本地模型对话。

## 前置条件

确保本机已启动 Ollama，并且兼容 OpenAI 风格接口：

```bash
OLLAMA_BASE_URL=http://localhost:11434/v1
```

## 操作步骤

1. 确认 Ollama 服务运行中。

2. 使用 provider 参数启动：

```bash
codewhale --provider ollama --model codewhale-coder:1.3b
```

3. 发起一个简单离线对话：

```text
请用三句话解释什么是 MCP。
```

4. 如果要写入配置，设置 Ollama 的 `base_url` 和 `default_text_model`。

5. 再次启动，确认默认模型已切换。

## 完成标准

你需要能证明：

- 当前使用的是 Ollama provider。
- 模型是 `codewhale-coder:1.3b` 或你配置的本地模型。
- 在没有依赖云端 provider 的情况下完成了一次对话。

## 常见错误

❌ 只配置了模型名，但 Ollama 服务没有启动。

✅ 先确认 `http://localhost:11434/v1` 可用，再切 provider。

## 提醒

本地小模型适合练习、草稿和低风险任务；复杂架构设计、深度调试仍建议使用更强的云端模型。

