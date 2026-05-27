# 3.1 Skills 系统：把经验变成可复用能力

## 为什么学

当你开始频繁使用 CodeWhale TUI，真正消耗时间的不是“让模型回答”，而是一次次重复解释你的工作方式：代码风格、审查标准、文档口吻、测试流程。

Skills 的价值，就是把这些重复经验固化成可迁移、可版本控制、可自动触发的能力。记住一句话：**临时提示解决一次问题，Skill 解决一类问题。**

## ROI：为什么值得现在学

| 投入 | 回报 |
|------|------|
| 10 分钟创建一个 `SKILL.md` | 后续每次同类任务少解释 2-5 分钟 |
| 1 次整理团队规范 | 多个项目、多个成员共享同一套标准 |
| 1 个清晰 description | CodeWhale 能自动判断何时调用 |

如果你每天只用一次 TUI，Skill 不是刚需；如果你每天都让 agent 做审查、改代码、写总结、跑流程，Skill 很快就会回本。

## 如果你用过 Claude Code 的 SKILL.md

好消息：**CodeWhale 的 Skills 系统兼容 Claude Code 的 `SKILL.md` 格式。**

你不需要重新学习一套新语法。已有的 Claude skill 目录，通常可以直接迁移到 CodeWhale。你真正需要关注的是 CodeWhale 的三个差异点：

1. **发现路径更多**：CodeWhale 会沿 5 级路径搜索 skills。
2. **初始化命令不同**：使用 `codewhale-tui setup --skills` 创建目录。
3. **TUI 查看方式不同**：在会话中用 `/skills` 查看已发现的 skills。

一句话：**会写 Claude Skill，就已经会写 80% 的 CodeWhale Skill。**

## 如果你第一次接触 Skills

Skill 可以理解为“给 agent 的专项工作说明书”。它不是普通 prompt，也不是 shell 命令，而是一份在特定场景下被加载的操作规范。

一个最小 skill 通常长这样：

```text
skills/code-style-check/
└── SKILL.md
```

`SKILL.md` 里包含两部分：

```markdown
---
name: code-style-check
description: Check TypeScript code style, naming consistency, and project conventions. Use when reviewing code or before committing changes.
---

请按以下标准检查代码：
1. 命名是否统一
2. 是否符合项目目录约定
3. 是否有不必要的抽象
4. 是否缺少验证步骤
```

`name` 是技能名，`description` 是触发说明，正文是执行规则。

## 最重要的是 description

很多人写 skill 的第一个错误，是把正文写得很详细，但 description 写得很虚。

❌ 不好的写法：

```yaml
description: Help with code.
```

这个描述太泛，CodeWhale 很难判断什么时候该用。

✅ 更好的写法：

```yaml
description: Review TypeScript and React code for naming consistency, duplicated logic, missing error handling, and project style violations. Use before commits or when the user asks for code review.
```

这段描述包含了任务类型、技术领域、触发场景。CodeWhale 才能稳定发现它。

记住：**description 不是简介，是触发器。**

## 五级发现路径

CodeWhale 会从当前项目到全局目录逐级搜索 skills：

| 优先级 | 路径 | 适合放什么 |
|--------|------|------------|
| 1 | `skills/` | 当前项目最直接的团队 skill |
| 2 | `.codewhale/skills/` | DeepSeek / CodeWhale 专属项目 skill |
| 3 | `.agents/skills/` | 多 agent 工具共享 skill |
| 4 | `.opencode/skills/` | 兼容 OpenCode 生态的 skill |
| 5 | `.claude/skills/` | 兼容 Claude Code 的已有 skill |
| 全局 | `~/.codewhale/skills/` | 个人跨项目通用 skill |

这就是“知识迁移”的关键：你原来放在 `.claude/skills/` 的内容，CodeWhale 也能发现。

## 项目级 vs 全局级

| 类型 | 示例路径 | 适合场景 |
|------|----------|----------|
| 项目级 | `./skills/api-review/SKILL.md` | 团队规范、项目架构、业务约定 |
| 全局级 | `~/.codewhale/skills/write-summary/SKILL.md` | 个人写作偏好、通用审查习惯 |

项目级 skill 应该能提交到仓库，让团队共享；全局级 skill 是你的个人习惯，不应该强加给别人。

原则：**团队共识放项目，个人偏好放全局。**

## Lazy loading：为什么可以装很多 Skills

CodeWhale 不会一上来把所有 `SKILL.md` 全文塞进上下文。

它的加载方式是：

1. 启动时读取 `name` 和 `description`。
2. 根据用户请求判断可能需要哪个 skill。
3. 真正调用时，才加载完整正文。

这叫 lazy loading。好处是你可以维护很多 skills，而不会让上下文被无关规则淹没。

所以不要害怕建立多个小 skill。比起一个“万能工作流 skill”，更推荐多个边界清晰的小 skill。

## 一个 Skill 只做一件事

这是写 skill 的第一原则。

❌ 错误方向：

```text
fullstack-helper：既审代码、又写测试、又生成文档、又做部署检查。
```

它看起来强大，实际很难稳定触发，也很难判断执行结果。

✅ 正确方向：

```text
api-contract-review：只检查 API 字段、状态码、错误结构是否一致。
commit-message：只生成符合项目风格的提交信息。
react-page-qa：只检查页面交互与视觉回归风险。
```

一句口诀：**Skill 越窄，命中越准；边界越清，复用越稳。**

## 什么时候用 Skill

适合用 Skill 的场景：

| 场景 | 原因 |
|------|------|
| 重复出现的任务 | 能省掉反复解释 |
| 有明确标准的任务 | 能让输出稳定 |
| 团队共享流程 | 能减少口口相传 |
| 容易漏步骤的流程 | 能把检查项固化 |

例如：代码审查、发布前检查、课程内容改写、API 兼容性检查、技术文章润色。

## 什么时候不要用 Skill

不适合用 Skill 的场景：

| 场景 | 更好的方式 |
|------|------------|
| 一次性需求 | 直接在对话里说明 |
| 还没想清楚的流程 | 先手动跑几次，稳定后再沉淀 |
| 需要频繁变化的临时策略 | 用普通 prompt 更灵活 |
| 只有一个命令的动作 | 直接写 shell 或脚本 |

不要为了“看起来高级”而 skill 化。**Skill 是经验沉淀，不是 prompt 仓库。**

## `/skills` 命令

在 CodeWhale TUI 中输入：

```text
/skills
```

你可以查看当前会话发现了哪些 skills。排查 skill 不生效时，先看这里。

常见排查顺序：

1. 目录路径是否在发现路径里？
2. 文件名是否叫 `SKILL.md`？
3. frontmatter 是否包含 `name` 和 `description`？
4. description 是否写得足够具体？
5. 当前请求是否真的匹配触发条件？

## 初始化 skill 目录

CodeWhale 提供了初始化命令：

```bash
codewhale-tui setup --skills
```

它会帮助你创建推荐的 skill 目录结构。第一次学习时，不要手工猜路径，先用初始化命令建立正确骨架。

## 真实场景：团队代码风格检查

假设你的团队经常出现这些问题：

- React 组件命名不统一。
- API 字段前后端不一致。
- 改完代码忘记补验证证据。
- 提交前漏看 diff。

你可以创建一个 `project-code-review` skill，让 CodeWhale 在“帮我 review 这次改动”时自动加载检查清单。

这不是让模型变聪明，而是让它**每次都按同一套尺子工作**。

## 小结

Skills 的核心不是“写更多提示词”，而是把稳定工作方式产品化。

本节你只需要记住四句话：

1. CodeWhale 兼容 Claude 的 `SKILL.md`。
2. `description` 决定能不能自动触发。
3. 五级发现路径让旧 skill 可以迁移复用。
4. 一个 Skill 只做一件事。


# 3.2 MCP 集成：让 TUI 接上真实世界

## 为什么学

没有 MCP，CodeWhale 只能依赖你输入的上下文和本地文件；有了 MCP，它可以连接数据库、浏览器、内部系统、云服务和自定义工具。

MCP 的意义不是“多一个插件系统”，而是把 agent 从聊天框带到真实工作流里。记住：**模型负责推理，MCP 负责接触世界。**

## ROI：MCP 带来的收益

| 投入 | 回报 |
|------|------|
| 配置一个本地 stdio server | 让 CodeWhale 调用你的脚本、CLI、内部工具 |
| 配置一个远程 http server | 连接外部 SaaS、知识库、数据服务 |
| 理解工具命名规则 | 会话中能精准要求调用具体工具 |

当任务需要“查外部数据、调用外部能力、执行受控动作”时，MCP 就开始有价值。

## MCP 是什么

MCP，全称 Model Context Protocol，可以理解为 agent 和工具之间的标准接口。

它解决三个问题：

1. **工具怎么暴露给模型**：server 声明有哪些 tools。
2. **模型怎么调用工具**：TUI 通过协议发送参数。
3. **结果怎么返回上下文**：server 把结构化结果交回模型。

你不需要一开始就写 MCP server。学习阶段先会配置、会验证、会调用，就已经够用了。

## 两种传输方式

CodeWhale 支持两类 MCP server：`stdio` 和 `http`。

| 类型 | 运行位置 | 适合场景 |
|------|----------|----------|
| stdio | 本地进程 | 本地脚本、CLI、文件系统工具、内部开发工具 |
| http | 远程服务 | SaaS、云端知识库、团队共享 MCP 服务 |

选择原则很简单：

- 工具跟你的电脑强相关，用 `stdio`。
- 工具是远程服务或多人共享，用 `http`。

## stdio：本地工具的入口

stdio server 本质上是一个本地命令。CodeWhale 启动它，通过标准输入输出交换 JSON 消息。

典型配置会包含：

```json
{
  "servers": {
    "local-tools": {
      "transport": "stdio",
      "command": "node",
      "args": ["/path/to/server.js"],
      "env": {
        "API_KEY": "xxx"
      }
    }
  }
}
```

适合场景：

- 调用本地数据库查询脚本。
- 包装公司内部 CLI。
- 读取本机项目元数据。
- 调用只能在本机运行的工具。

## http：远程能力的入口

http server 是一个远程 MCP 服务。CodeWhale 通过 HTTP 连接它。

典型配置：

```json
{
  "servers": {
    "docs": {
      "transport": "http",
      "url": "https://mcp.example.com/mcp"
    }
  }
}
```

适合场景：

- 团队统一知识库。
- 云端搜索服务。
- 公司内部 API 网关。
- 第三方 MCP 平台。

http 的好处是共享方便，坏处是依赖网络和鉴权。

## 配置文件位置

CodeWhale 的 MCP 配置文件位于：

```text
~/.codewhale/mcp.json
```

第一次使用时，用命令初始化：

```bash
codewhale-tui mcp init
```

不要手写第一版配置。先让工具生成结构，再在上面修改，能少踩很多格式坑。

## `/mcp` 命令家族

在 TUI 会话中，`/mcp` 是管理 MCP 的主入口。

| 命令 | 作用 |
|------|------|
| `/mcp init` | 初始化配置 |
| `/mcp add` | 添加 server |
| `/mcp enable` | 启用 server |
| `/mcp disable` | 禁用 server |
| `/mcp remove` | 删除 server |
| `/mcp validate` | 校验配置 |
| `/mcp reload` | 重载配置 |

学习时最常用的是：init、add、validate、reload。

## 工具命名规则

MCP 工具在 CodeWhale 中通常按这个格式出现：

```text
mcp_<server>_<tool>
```

例如 server 名叫 `weather`，工具名叫 `forecast`，最终可能显示为：

```text
mcp_weather_forecast
```

这条规则很重要。你在对话中可以更明确地说：

```text
请使用 mcp_weather_forecast 查询上海明天的天气。
```

比起“帮我查一下天气”，这种表达更稳定。

## CodeWhale 自身也能作为 MCP server

CodeWhale 不只是 MCP client，也可以作为 MCP server 对外提供能力：

```bash
codewhale mcp-server
# 或运行时命令：codewhale-tui serve --mcp
```

这意味着其他支持 MCP 的工具，也可以把 CodeWhale 当作一个能力节点来调用。

先不用急着深入 server 开发。你只需要知道：CodeWhale 在 MCP 生态里可以双向工作，既能消费工具，也能提供工具。

## 什么时候用 MCP

适合使用 MCP：

| 场景 | 原因 |
|------|------|
| 需要实时数据 | 模型知识可能过期 |
| 需要访问私有系统 | 对话里不应粘贴大量敏感上下文 |
| 需要执行工具动作 | 让 agent 调用受控接口 |
| 多工具要统一接入 | MCP 提供标准协议 |

例如：查询 Jira、读取数据库、查内部文档、调用浏览器自动化、访问监控系统。

## 什么时候不要用 MCP

不适合使用 MCP：

| 场景 | 更好的方式 |
|------|------------|
| 一次性复制几行数据 | 直接贴到对话里 |
| 只是在本地跑一个命令 | 直接让 TUI 执行命令 |
| 工具接口不稳定 | 先写脚本验证，再封装 MCP |
| 没有明确输入输出 | 先定义工具契约 |

原则：**不是所有自动化都需要 MCP；只有可复用、可结构化、可授权的能力才值得 MCP 化。**

## 错误与正确用法

❌ 错误：

```text
我把所有公司系统都接成 MCP，让模型想用什么用什么。
```

这会带来权限、误调用和维护风险。

✅ 正确：

```text
先接一个只读文档搜索 MCP，只暴露 search_docs 和 get_doc 两个工具。
```

MCP 的第一原则是：**先只读，后写入；先小工具，后大系统。**

## 安全边界

接入 MCP 时要特别注意权限边界。

建议遵守三条：

1. 默认只读，除非你明确需要写操作。
2. 高风险动作必须让工具端做确认或限制。
3. 不要把生产密钥硬编码进可提交文件。

MCP 让 agent 能做更多事，也意味着你要更清楚地定义它不能做什么。

## 真实场景：查外部数据

假设你在写一份技术选型建议，需要查公司内部知识库里的历史决策。

没有 MCP：你要打开网页、搜索、复制、粘贴、再让模型总结。

有 MCP：你可以说：

```text
请用 docs MCP 搜索“向量数据库选型”，总结最近三次决策的共同原因。
```

这就是 MCP 的价值：把“人工搬运上下文”变成“agent 主动获取上下文”。

## 小结

本节你要记住：

1. MCP 是 CodeWhale 连接外部工具和数据的标准协议。
2. stdio 适合本地工具，http 适合远程服务。
3. 配置文件在 `~/.codewhale/mcp.json`。
4. `/mcp` 命令负责 init、add、validate、reload。
5. 工具名通常是 `mcp_<server>_<tool>`。


# 3.3 User Memory：让偏好跨会话延续

## 为什么学

如果每次打开 CodeWhale 都要重新说明“用中文回答”“提交信息用中文”“我偏好简洁方案”，那 agent 只是一个临时助手。

Memory 的价值，是让 CodeWhale 记住长期偏好、项目习惯和个人工作方式。记住：**上下文解决当前会话，Memory 解决长期协作。**

## ROI：记忆能省什么

| 投入 | 回报 |
|------|------|
| 写入 3-5 条稳定偏好 | 每次新会话少重复说明 |
| 定期清理 memory | 避免旧偏好污染新任务 |
| 用 doctor 检查状态 | 快速定位“为什么没记住” |

Memory 不会替你思考，但会减少“重复交代背景”的摩擦。

## Memory 是什么

CodeWhale 的 User Memory 是一份持久文件：

```text
~/.codewhale/memory.md
```

它保存跨会话可复用的信息，比如：

- 你偏好中文沟通。
- 你希望代码优先简单可维护。
- 你的项目测试账号是什么。
- 你的团队提交信息格式是什么。

它不是临时聊天记录，也不是无限知识库，而是一份精简的长期偏好表。

## Memory 默认是 opt-in

CodeWhale 的 memory 需要显式开启。

方式一：环境变量开启：

```bash
DEEPSEEK_MEMORY=on codewhale-tui
```

方式二：配置文件开启：

```toml
[memory]
enabled = true
```

这是一个好设计。持久记忆会影响后续行为，应该由用户明确打开。

## 三种写入方式

CodeWhale 提供三种写入 memory 的方式：

| 方法 | 适合场景 |
|------|----------|
| `#` 前缀 | 会话中快速记录偏好 |
| `/memory edit` | 手动整理、删除、改写 |
| `remember` 工具 | 让 agent 在合适时主动保存 |

三种方式不是互斥的。日常使用时，`#` 最快，`/memory edit` 最可控，`remember` 最自然。

## `#` 前缀：最快的写入方式

在聊天里输入：

```text
# 我偏好所有示例使用 TypeScript
```

CodeWhale 会把这类内容写入 memory。

适合记录短句偏好：

```text
# 回答我时默认使用中文
# 代码示例优先使用最小可运行版本
# 解释命令时先说目的，再给命令
```

注意：不要把临时任务写成 memory。

❌ 不适合：

```text
# 今天下午帮我改登录页按钮
```

✅ 适合：

```text
# 前端视觉改动完成后需要截图验证
```

一句话：**Memory 记长期偏好，不记临时待办。**

## `/memory edit`：整理比写入更重要

持久记忆最大的问题不是“不够多”，而是“过期了还在影响你”。

使用：

```text
/memory edit
```

你可以打开 memory 文件，手动整理内容。

建议每隔一段时间做三件事：

1. 删除已经过期的偏好。
2. 合并重复表达的规则。
3. 把含糊描述改成明确规则。

❌ 含糊：

```text
我喜欢好的代码。
```

✅ 明确：

```text
代码改动优先小而清晰，避免无需求的抽象和顺手重构。
```

## `remember` 工具：让 agent 帮你记

当会话中出现明显长期偏好时，CodeWhale 可以通过 `remember` 工具写入 memory。

例如你说：

```text
以后这个项目的任务说明都用中文，验证结果也要附命令输出。
```

agent 可以调用 remember，把它保存下来。

但你要理解边界：remember 适合保存稳定偏好，不适合保存敏感信息、一次性任务或未经确认的推断。

## 查看当前 memory

在 TUI 中输入：

```text
/memory show
```

它会显示当前会话加载的 memory 内容。

如果你发现 CodeWhale 没按记忆工作，先看 `/memory show`，不要凭感觉猜。

## 用 doctor 排查

`doctor --json` 会报告 memory 状态，包括：

- `memory.enabled`
- `memory.path`
- `memory.file_present`

你可以用它确认：

1. memory 是否开启。
2. 文件路径是否正确。
3. memory 文件是否存在。

排查顺序：**先看 enabled，再看 path，最后看内容。**

## 什么时候应该写 Memory

适合写入：

| 内容 | 示例 |
|------|------|
| 长期沟通偏好 | 默认用中文，少说客套话 |
| 稳定技术偏好 | 示例优先 TypeScript |
| 项目固定规则 | API baseURL 已包含前缀，不要重复加 `/api` |
| 验收习惯 | 完成前必须运行验证命令 |

## 什么时候不要写 Memory

不适合写入：

| 内容 | 原因 |
|------|------|
| 密钥、密码、token | 安全风险高 |
| 今天的临时任务 | 很快过期 |
| 未确认的猜测 | 会污染后续行为 |
| 太长的文档内容 | memory 不是知识库 |

Memory 越短越有用。你不是在写百科，而是在写“长期协作契约”。

## Memory、Skill、MCP 的区别

| 能力 | 解决什么问题 | 示例 |
|------|--------------|------|
| Memory | 记住长期偏好 | “默认中文回答” |
| Skill | 固化一类任务流程 | “代码审查按 8 项清单执行” |
| MCP | 连接外部工具数据 | “查询知识库/数据库” |

不要混用：

- 偏好放 Memory。
- 流程放 Skill。
- 外部能力放 MCP。

这句话非常重要：**Memory 记我是谁，Skill 记怎么做，MCP 负责去哪里拿。**

## 真实场景：减少重复交代

你经常要求 CodeWhale：

- 用中文回答。
- 代码改动必须验证。
- 不要顺手重构无关文件。
- 给选项时必须给建议。

这些都适合写入 memory。

下一次新会话，CodeWhale 就能从这些长期偏好开始，而不是从零开始认识你。

## 小结

本节你要记住：

1. Memory 需要显式开启：`DEEPSEEK_MEMORY=on` 或 `[memory] enabled = true`。
2. 文件位置是 `~/.codewhale/memory.md`。
3. 写入有三种：`#` 前缀、`/memory edit`、`remember` 工具。
4. `/memory show` 和 `doctor --json` 用于验证状态。
5. Memory 只记录长期稳定偏好，不记录临时任务。

