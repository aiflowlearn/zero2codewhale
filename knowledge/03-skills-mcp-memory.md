# CodeWhale Skills、MCP 与 Memory 参考
## 1. 三个扩展层
| 能力 | 解决的问题 | 入口 |
|---|---|---|
| Skills | 给 AI 增加专业工作方法 | `SKILL.md`、`/skills` |
| MCP | 连接外部工具与服务 | `~/.codewhale/mcp.json`、`/mcp` |
| Memory | 记住长期偏好与规则 | `~/.codewhale/memory.md`、`/memory show` |
Skills 是“怎么做事”，MCP 是“能调用什么工具”，Memory 是“长期记住什么”。
## 2. Skills 基本结构
CodeWhale Skills 兼容 Claude 的 `SKILL.md` 格式。一个 skill 是一个目录，目录内包含 `SKILL.md`。
```text
my-skill/
  SKILL.md
```
```markdown
---
name: repo-review
description: Use when the user asks for a structured repository review
---
# Repo Review
1. Inspect project structure.
2. Identify entry points.
3. Summarize architecture.
4. List risks and next actions.
```
## 3. Frontmatter 与 lazy loading
| 字段 | 必填 | 说明 |
|---|---|---|
| `name` | 是 | skill 名称，建议短横线命名 |
| `description` | 是 | 触发条件描述 |
```markdown
---
name: api-debugging
description: Use when investigating API errors, failed HTTP requests, or backend stack traces
---
```
Skills 是按需加载，description 必须写清触发场景。不要写泛泛描述。
## 4. Skills 发现路径
```text
skills/
.codewhale/skills/
.agents/skills/
.opencode/skills/
.claude/skills/
~/.codewhale/skills/
```
| 路径 | 作用 |
|---|---|
| `skills/` | 项目根目录通用 skills |
| `.codewhale/skills/` | CodeWhale 项目级 skills |
| `.agents/skills/` | Agents 生态兼容 |
| `.opencode/skills/` | OpenCode 兼容 |
| `.claude/skills/` | Claude Skills 兼容 |
| `~/.codewhale/skills/` | 用户全局 skills |
```bash
codewhale-tui setup --skills
```
```text
/skills
```
项目专属 skill 放 `.codewhale/skills/`，个人通用 skill 放 `~/.codewhale/skills/`。
## 5. MCP 概念
MCP 让 CodeWhale 连接文件系统、浏览器、数据库、内部 API、知识库等外部工具。
| Transport | 说明 | 场景 |
|---|---|---|
| `stdio` | 本地进程标准输入输出通信 | 本地 MCP server |
| `http` | HTTP 访问远端服务 | 远程工具服务 |
配置文件：`~/.codewhale/mcp.json`
## 6. MCP 配置示例
stdio server：
```json
{"servers":{"filesystem":{"transport":"stdio","command":"npx","args":["-y","@modelcontextprotocol/server-filesystem","/Users/me/project"]}}}
```
http server：
```json
{"servers":{"company-api":{"transport":"http","url":"https://mcp.example.com/mcp"}}}
```
带环境变量：
```json
{"servers":{"github":{"transport":"stdio","command":"npx","args":["-y","@modelcontextprotocol/server-github"],"env":{"GITHUB_PERSONAL_ACCESS_TOKEN":"${GITHUB_PERSONAL_ACCESS_TOKEN}"}}}}
```
## 7. MCP 管理与命名
```bash
codewhale-tui mcp init
codewhale-tui mcp validate
codewhale doctor --json
```
```text
/mcp init
/mcp add
/mcp enable
/mcp disable
/mcp remove
/mcp validate
/mcp reload
```
工具名规则：`mcp_<server>_<tool>`。
| Server | Tool | 暴露名称 |
|---|---|---|
| `filesystem` | `read_file` | `mcp_filesystem_read_file` |
| `github` | `search_repositories` | `mcp_github_search_repositories` |
## 8. CodeWhale 作为 MCP server
CodeWhale 也可以暴露为 MCP server：
```bash
codewhale serve --mcp
```
适合让其他 AI 工具调用 CodeWhale、统一团队工具入口、调试 agent-to-agent 工作流。
## 9. Memory 开启与文件
Memory 默认关闭。开启方式：
```bash
export DEEPSEEK_MEMORY=on
```
或：
```toml
[memory]
enabled = true
```
文件位置：`~/.codewhale/memory.md`
## 10. Memory 写入与查看
| 方式 | 示例 | 场景 |
|---|---|---|
| `#` 前缀 | `# 记住：我偏好 pnpm` | 快速手动记录 |
| `/memory edit` | 打开编辑器 | 批量整理 |
| `remember` tool | 模型自动写入 | 长期偏好 |
```text
# 记住：这个项目默认使用 pnpm，不使用 npm。
/memory edit
/memory show
```
```bash
codewhale doctor --json
```
## 11. Memory 内容边界
适合写入：编码偏好、项目规则、常用命令、回答语言、长期稳定习惯。不适合写入：当前任务临时状态、一次性错误日志、密钥和密码、未验证猜测。
```markdown
# CodeWhale Memory
- 回答用户时默认使用中文。
- 修改代码后必须运行相关验证命令。
- 这个项目的前端使用 pnpm，后端使用 npm。
```
## 12. 组合用法与排错
| 目标 | Skills | MCP | Memory |
|---|---|---|---|
| 代码审查 | review skill | filesystem / github | review 风格 |
| 修线上 bug | debugging skill | logs / observability | 系统约束 |
| 写技术文章 | writing skill | docs / browser | 作者口吻 |
```text
/skills
/mcp validate
/memory show
```
| 现象 | 常见原因 | 检查方式 |
|---|---|---|
| skill 不出现 | 路径错误或 frontmatter 缺失 | `/skills` |
| MCP server 不出现 | `mcp.json` 路径错误 | `/mcp validate` |
| 工具调用失败 | command 或 env 缺失 | 直接运行 server command |
| memory 没加载 | 未开启 env 或 config | `codewhale doctor --json` |
