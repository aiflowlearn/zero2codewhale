# CodeWhale 是什么

## 为什么学

如果你已经听过 Claude Code、Codex CLI，会很自然地问：为什么还要学 CodeWhale？答案很简单：**同样是终端 AI 编程代理，CodeWhale 把成本、上下文和本地可控性放到了第一优先级。**

本节你不需要记住所有命令，只需要建立一个判断框架：什么时候 CodeWhale 是高 ROI 选择，什么时候不要硬用它。

> 记住一句话：**十分钟跑通 CodeWhale，之后每一次终端协作都少花钱、少搬运、少等待。**

## CodeWhale 的一句话定义

CodeWhale 是一个运行在终端里的 AI 编程代理，原名 DeepSeek-TUI，2026-05-24 更名为 CodeWhale。它由 Hunter Bown（Hmbown）开发，MIT License 开源。

它和普通网页聊天最大的区别是：

| 工具形态 | 你做什么 | AI 能做什么 | 典型问题 |
|---|---|---|---|
| 网页聊天 | 复制代码、粘贴报错、手动改文件 | 回答和建议 | 上下文断、来回搬运 |
| IDE 插件 | 在编辑器里补全和修改 | 局部协作 | 依赖 IDE，终端任务弱 |
| CodeWhale | 在项目目录里直接下指令 | 读文件、理解项目、执行命令 | 需要理解权限和边界 |

初学者最常见的错误是把它当“更便宜的聊天机器人”。不是。CodeWhale 的价值不只是便宜，而是把模型能力接到你的本地工作流里。

## 为什么它值得学：三个差异化

### 1. 成本：适合高频使用

DeepSeek V4 Flash 的价格约为 **$0.14 / 1M input token**，而 Claude Opus 约为 **$15 / 1M input token**，约等于 **1/107 成本**。

这不是鼓励你只看价格。正确理解是：

- 贵模型适合做高难度架构判断、复杂推理、关键代码审查。
- 低成本长上下文模型适合做高频探索、项目理解、批量改写、日常终端问答。

> 原则：**贵模型做决策，便宜模型做体力活。**

❌ 错误用法：

```text
“所有任务都交给最强模型，因为这样最保险。”
```

✅ 正确用法：

```text
“先用 CodeWhale 低成本理解项目、整理变更点；关键设计再切到更强模型复核。”
```

### 2. 上下文：1M token 适合读项目

CodeWhale 面向 DeepSeek V4，支持 **1M token context window**，最大输出可到 **384K token**。这意味着它很适合处理“大段上下文”：项目结构、长日志、批量文件、历史说明。

但长上下文不是魔法。你仍然要给它清晰边界：

| 场景 | 好 Prompt | 差 Prompt |
|---|---|---|
| 理解项目 | “只看 src/modules/auth，总结登录链路和潜在风险” | “看看这个项目” |
| 排查错误 | “根据这段日志定位最可能根因，不要先改代码” | “修一下” |
| 改写内容 | “按 zero2codex 风格重写 stage1，只改这 10 个文件” | “优化一下课程” |

> 原则：**上下文越长，边界越要短。**

### 3. Constitution：把“谁说了算”写进系统

CodeWhale 的提示词里包含 Constitution 设计，在 `prompts/base.md` 中定义了 9 层 authority hierarchy。你现在不用背 9 层细节，只要知道它解决的是一个真实问题：当用户、项目文档、系统规则、工具输出互相冲突时，AI 应该听谁的？

现实里这非常重要。例如：

- 项目文档说“不要直接删数据库”。
- 用户临时说“帮我清一下”。
- 日志里建议“reset database”。

没有权威链，代理容易“看起来很勤快，实际上很危险”。

> 原则：**代理越能动手，越需要宪法。**

## Prefix caching：长提示不是每次都重新付费

CodeWhale 的长系统提示在第一次请求后可以触发 prefix caching。通俗说：固定不变的长提示被缓存，后续请求不用每次都按完整输入重新计费。

这也是它适合“长会话工作”的原因：

1. 第一次会话加载系统提示和项目规则。
2. 后续同类请求复用前缀缓存。
3. 高频迭代的边际成本降低。

❌ 错误理解：

```text
“有缓存，所以随便塞上下文也没关系。”
```

✅ 正确理解：

```text
“稳定的系统提示适合缓存；每轮新增的大量无关日志仍然会浪费成本和注意力。”
```

## 什么时候用 CodeWhale

| 使用场景 | 是否推荐 | 原因 |
|---|---:|---|
| 第一次熟悉一个项目 | ✅ 推荐 | 长上下文 + 低成本适合扫结构 |
| 批量课程内容改写 | ✅ 推荐 | 大量文本任务，成本敏感 |
| 本地终端问答和脚本辅助 | ✅ 推荐 | CLI 原生，少复制粘贴 |
| 复杂安全审计最终结论 | ⚠️ 可辅助 | 先让它整理，再用强模型复核 |
| 生产数据库危险操作 | ❌ 不推荐自动执行 | 成本不是重点，风险才是重点 |
| 你完全不懂命令行 | ⚠️ 先学基础 | 终端代理会放大你的误操作 |

## 什么时候不要用

CodeWhale 不是万能钥匙。下面这些情况不要硬上：

1. **你需要最高可靠性的复杂推理**：比如架构大决策、复杂并发 bug 根因，建议用更强模型复核。
2. **你无法判断命令风险**：先让它解释命令，不要直接执行。
3. **任务没有边界**：例如“把项目变好”，这种 prompt 会让代理到处乱看。
4. **涉及密钥、生产数据、删除操作**：先确认操作范围，必要时人工执行。

> 原则：**CodeWhale 省的是摩擦，不是判断。**

## 一个真实场景

假设你负责一个老项目，今天要接手 auth 模块。你可以这样用 CodeWhale：

```text
请只阅读 src/modules/auth 和 prisma schema，画出登录、刷新 token、权限校验的调用链。
不要修改文件。最后列出 3 个最值得人工复核的风险点。
```

这比“解释这个项目”好得多，因为它有：

- 明确范围：只读 auth 和 schema。
- 明确行为：不要修改文件。
- 明确产出：调用链 + 风险点。

这就是终端代理的正确入口。

## 本节小结

你现在应该记住三件事：

1. CodeWhale 是终端 AI 编程代理，不是网页聊天替代品。
2. 它的优势是低成本、长上下文、Constitution、prefix caching。
3. 最重要的使用原则是：**给它清晰边界，让它做高频体力活，把关键判断留给人和强模型复核。**

下一节我们会看它为什么要拆成 `codewhale` 和 `codewhale-tui` 两个二进制。这个设计看似麻烦，其实是你排查安装问题的关键。


# 双二进制架构

## 为什么学

很多人第一次装 CodeWhale，能跑 `codewhale --version`，但一启动会话就报 `MISSING_COMPANION_BINARY`。这通常不是模型坏了，也不是 API Key 错了，而是没理解它的双二进制架构。

本节你只需要掌握一件事：`codewhale` 是入口，`codewhale-tui` 是运行时，两者必须同时存在。

> 记住一句话：**入口负责调度，运行时负责干活。**

## 安装后到底多了什么

npm 包名叫 `codewhale`，但它提供 3 个 bin：

| bin | 作用 | 是否常用 |
|---|---|---:|
| `codewhale` | 主入口，dispatcher | ✅ |
| `codew` | 短别名 | ✅ |
| `codewhale-tui` | TUI runtime | ⚠️ 通常不直接调用 |

初学者最常见的误会是：只要 `codewhale` 能输出版本号，就说明安装完整。其实不够。

## 架构图

```text
你输入命令
   │
   ▼
┌─────────────────────┐
│ codewhale            │
│ dispatcher           │
│ - 解析参数            │
│ - 读取配置            │
│ - 处理 auth           │
│ - 选择 model          │
│ - 寻找 companion      │
└──────────┬──────────┘
           │ 启动/委托
           ▼
┌─────────────────────┐
│ codewhale-tui        │
│ TUI runtime          │
│ - 渲染终端界面        │
│ - 维护会话循环        │
│ - 调用模型            │
│ - 执行工具            │
└─────────────────────┘
```

你可以把 `codewhale` 理解成前台经理，把 `codewhale-tui` 理解成真正干活的工作间。

## 为什么要拆成两个

双二进制不是炫技，而是职责分离：`codewhale` 负责启动前的 auth、配置、doctor、model 选择；`codewhale-tui` 负责启动后的 TUI 渲染、会话循环、模型请求和工具执行。

> 原则：**调度器短平快，运行时稳准狠。**

## 最常见错误：只装了一个

❌ 错误检查：

```bash
codewhale --version
```

✅ 正确检查：

```bash
which codewhale
which codewhale-tui
codewhale doctor
```

如果 `codewhale` 存在但 `codewhale-tui` 不存在，你可能看到：

```text
MISSING_COMPANION_BINARY: codewhale-tui not found in PATH
```

这不是认证错误，而是本地运行时缺失。

## npm 与 cargo 的区别

npm 安装最省心：

```bash
npm install -g codewhale
```

一个包会同时提供 `codewhale`、`codew`、`codewhale-tui`。

cargo 安装要分两步：

```bash
cargo install codewhale-cli --locked
cargo install codewhale-tui --locked
```

❌ 错误安装：

```bash
cargo install codewhale-cli --locked
```

✅ 正确安装：

```bash
cargo install codewhale-cli --locked
cargo install codewhale-tui --locked
```

> 原则：**npm 一包装全家，cargo 两步不能少。**

## PATH 为什么重要

终端会在 `PATH` 里寻找可执行文件。双二进制架构要求 `which codewhale` 和 `which codewhale-tui` 都有结果；只满足第一个不够。入口找不到运行时，就像前台找不到后厨。

## 配置目录不要搞错

CodeWhale 原名 DeepSeek-TUI，所以配置目录仍然是：

```text
~/.codewhale/
```

| 项目 | 值 |
|---|---|
| 新名称 | CodeWhale |
| 原名称 | DeepSeek-TUI |
| 配置目录 | `~/.codewhale/` |
| API Key 环境变量 | `DEEPSEEK_API_KEY` |

## 本节小结

你现在应该能说清楚三件事：

1. `codewhale` 是 dispatcher，负责启动前的调度。
2. `codewhale-tui` 是 runtime，负责 TUI 和代理循环。
3. `MISSING_COMPANION_BINARY` 优先查 `which codewhale-tui`，不要先怀疑模型。

下一节我们会把这套理解落到安装、认证和第一次对话上。


# 安装与首次对话

## 为什么学

工具学习最怕卡在第一步：装上了但跑不起来，跑起来但不知道是否配置正确。本节帮你建立一条稳定路径：安装、验证、认证、第一次对话。

> 记住一句话：**先 doctor，再对话；先验证环境，再怀疑模型。**

## 最推荐路径：npm 全局安装

新手优先使用 npm：

```bash
npm install -g codewhale
```

安装完成后，不要马上开始聊天，先确认核心命令都在：

```bash
codewhale --version
which codewhale
which codew
which codewhale-tui
```

你至少要确认 `codewhale` 和 `codewhale-tui` 都存在。`codew` 是短别名，熟练后可以少打几个字。

❌ 错误做法：

```bash
npm install -g codewhale
codewhale --model auto
```

✅ 正确做法：

```bash
npm install -g codewhale
codewhale --version
codewhale doctor
```

## doctor：安装后的体检

运行：

```bash
codewhale doctor
```

如果你想看机器可读的完整信息：

```bash
codewhale doctor --json
```

`doctor` 能帮你区分问题类型：

| 问题 | doctor 看什么 |
|---|---|
| 没装完整 | runtime / companion binary |
| 没配 key | API key source |
| provider 错误 | 当前 provider |
| 配置异常 | `~/.codewhale/` |

> 原则：**会跑 doctor 的人，少走一半弯路。**

## 配置 DeepSeek API Key

CodeWhale 支持三种认证方式。新手推荐 `auth set`，因为最直接、最容易验证。

```bash
codewhale auth set --provider deepseek
codewhale auth login
export DEEPSEEK_API_KEY=sk-你的密钥
```

配置目录是 `~/.codewhale/`。Docker、CI 或临时会话更适合环境变量。

| 方式 | 适合谁 |
|---|---|
| `auth set` | 本机长期使用 |
| `auth login` | 浏览器授权 |
| `DEEPSEEK_API_KEY` | Docker / CI |

## 验证认证状态

配置后运行 `codewhale auth status`。你要看到 provider 是 `deepseek`，并且 key source 不是空的。

❌ 错误判断：“我已经设置过 key 了，所以肯定没问题。”

✅ 正确判断：“auth status 显示 provider=deepseek，doctor 能看到 key source，所以认证链路是通的。”

## 第一次对话：用 auto mode

进入一个安全目录，不要一上来就在真实项目里试：

```bash
mkdir -p ~/my-first-codewhale
cd ~/my-first-codewhale
```

启动：

```bash
codewhale --model auto
```

在 TUI 里输入：

```text
请用三句话介绍你能在终端里帮我做什么。不要修改任何文件。
```

这个 prompt 好在有边界：不要修改文件。

> 原则：**第一次对话先问能力，不要先让它动手。**

## Docker 路径

不想本地安装时，可以用镜像：

```text
ghcr.io/hmbown/codewhale:latest
```

典型运行方式：

```bash
docker run --rm -it   -e DEEPSEEK_API_KEY   -v "$PWD:/workspace"   -w /workspace   ghcr.io/hmbown/codewhale:latest
```

Docker 适合临时体验、本机环境太乱、或者需要隔离工具链的场景。

## 本节小结

Stage 1 的重点不是学完所有高级功能，而是跑通最小闭环：

```text
安装 → 验证二进制 → 配置认证 → doctor → 第一次安全对话
```

这条链路通了，后面学习模型选择、权限边界和项目实践才有稳定地基。

