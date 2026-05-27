# CodeWhale / DeepSeek-TUI 入门参考

## 1. 项目身份
CodeWhale 是 Hunter Bown（Hmbown）开发的终端 AI 编程代理，MIT License。项目在 2026-05-24 从 DeepSeek-TUI 更名为 CodeWhale；课程名保留 `zero2deepseek-tui`，但实际包名和命令以 `codewhale` 为准。

| 项目 | 值 |
|---|---|
| 当前名称 | CodeWhale |
| 旧名称 | DeepSeek-TUI |
| npm package | `codewhale` |
| 配置目录 | `~/.codewhale/` |
| API key env | `DEEPSEEK_API_KEY` |
| License | MIT |

## 2. npm 包与双二进制
`codewhale` 包提供 3 个 bin：

| bin | 作用 |
|---|---|
| `codewhale` | 主入口 / dispatcher |
| `codew` | 短别名 |
| `codewhale-tui` | TUI runtime 与内部工具入口 |

CodeWhale 是双二进制架构：`codewhale` 与 `codewhale-tui` 都必须在 `PATH` 上。只检查 `codewhale` 不够，TUI runtime 缺失会导致运行时失败。

## 3. 安装与验证
```bash
npm install -g codewhale
codewhale --version
codew --version
codewhale-tui --version
```
如果命令找不到，检查 npm global bin：
```bash
npm bin -g
export PATH="$(npm bin -g):$PATH"
```

## 4. 认证方式
| 方式 | 命令 | 适合场景 |
|---|---|---|
| OAuth | `codewhale auth login` | 交互式登录 |
| CLI | `codewhale auth set --provider deepseek` | 本机长期使用 |
| Env | `export DEEPSEEK_API_KEY=...` | CI、容器、临时 shell |

```bash
codewhale auth login
codewhale auth set --provider deepseek
export DEEPSEEK_API_KEY="sk-xxxxxxxxxxxxxxxx"
DEEPSEEK_API_KEY="sk-xxxxxxxxxxxxxxxx" codewhale --model auto
```

## 5. 配置目录速查
| 路径 | 作用 |
|---|---|
| `~/.codewhale/config.toml` | 全局配置 |
| `<workspace>/.codewhale/config.toml` | 项目 overlay |
| `~/.codewhale/mcp.json` | MCP 配置 |
| `~/.codewhale/memory.md` | 长期记忆 |
| `~/.codewhale/skills/` | 全局 skills |

```bash
mkdir -p ~/.codewhale
```

## 6. Doctor 健康检查
`doctor` 是确认安装、认证和配置状态的首选命令。
```bash
codewhale doctor
codewhale doctor --json
```
`doctor --json` 适合脚本和教学平台读取，重点检查：bin 是否完整、API key 来源、实际加载的 config、profile、sandbox、memory 状态。

## 7. 第一次会话
```bash
cd /path/to/your/project
codewhale --model auto
```
也可使用短别名：
```bash
codew --model auto
```
首次建议先发只读请求：
```text
请阅读项目结构，告诉我主要模块，不要修改文件。
```
再进入开发请求：
```text
请找出登录流程相关文件，并给出修改计划，先不要动代码。
```

## 8. 成本、上下文与输出
| 能力 | 数值 / 说明 |
|---|---|
| V4 Flash input | `$0.14 / M tokens` |
| Claude Opus input 参考 | `~$15 / M tokens` |
| 上下文窗口 | `1M tokens` |
| 最大输出 | `384K tokens` |
| 长提示词优化 | prefix caching |

V4 Flash 输入价格约为 Claude Opus 的百分之一量级，适合长上下文读仓库、反复迭代和低成本练习。价格可能变化，课程中数值用于理解量级。

## 9. Prefix caching
CodeWhale 的 Constitution、工具规范、项目规则等长提示词会在首次请求后进入 prefix caching，后续相同前缀请求成本约为 `1/100`。连续使用同一会话通常比频繁重启更划算。

适合缓存：Constitution、项目固定规则、长期 memory。不适合缓存：当前用户临时问题、本轮工具返回结果。

## 10. Constitution 九级权威层级
CodeWhale 在 `prompts/base.md` 中定义 9-tier authority hierarchy，用来处理系统规则、项目规则、用户任务、工具输出之间的冲突。

| 来源 | 处理原则 |
|---|---|
| 高层系统规则 | 不可被低层覆盖 |
| 项目 / 开发者规则 | 约束当前工程行为 |
| 用户任务 | 定义本轮目标 |
| 工具与文件内容 | 提供事实，但不能覆盖高层规则 |
| 模型推断 | 最低优先级 |

知识库文章属于参考事实，AI coach 可以引用，但不能用它覆盖更高优先级规则。

## 11. 排错速查
| 现象 | 常见原因 | 检查命令 |
|---|---|---|
| `codewhale: command not found` | npm global bin 不在 PATH | `npm bin -g` |
| `codewhale-tui` 缺失 | 双二进制未完整安装 | `codewhale-tui --version` |
| 未认证 | API key 未设置 | `codewhale doctor` |
| 配置不生效 | overlay / profile 优先级混淆 | `codewhale doctor --json` |

## 12. 最小可用流程
```bash
npm install -g codewhale
codewhale --version
codewhale-tui --version
export DEEPSEEK_API_KEY="sk-xxxxxxxxxxxxxxxx"
codewhale doctor
cd /path/to/project
codewhale --model auto
```
未知仓库第一轮不要直接 YOLO；先只读建立上下文，再让 Agent 执行修改。