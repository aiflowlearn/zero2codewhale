# Task 2.1 用 Plan 模式只读探索陌生代码库

## 为什么做

你在真实工作中最常见的失败，不是“不会改代码”，而是“还没看懂就开始改”。
本任务训练你先用 Plan 模式建立项目地图。

## 任务目标

在一个陌生项目中，让 DeepSeek TUI 只读分析，不产生任何文件修改。

## 操作步骤

1. 进入一个你不熟悉的小项目或练习仓库。
2. 启动 DeepSeek TUI。
3. 切换到 Plan 模式。
4. 输入：

```text
请只读分析这个项目：目录结构、启动入口、主要模块、潜在风险点。不要修改任何文件。
```

5. 等待输出完成。
6. 用 `git status` 或文件管理器确认没有新增或修改文件。

## ❌/✅ 对比

❌ 错误做法：

```text
先帮我分析一下，顺便修掉你看到的问题。
```

✅ 正确做法：

```text
只读分析，不要执行写文件或修改配置的动作。
```

## 完成标准

- 你能说出项目的入口文件在哪里。
- 你能列出 2-3 个主要模块。
- 工作区没有新增或修改文件。
- 你能解释为什么此时不该直接进入 YOLO。


# Task 2.2 用 Agent 模式逐项审批一次文件修改

## 为什么做

Agent 模式是日常开发的默认挡。
本任务训练你看懂审批提示，而不是机械按 y。

## 任务目标

让 TUI 修改一个低风险文件，并观察 Agent 模式下的审批边界：shell 命令和付费/高风险工具需要审批；文件写入是否触发审批，取决于当前 approval policy 设置。

## 操作步骤

1. 选择一个练习项目。
2. 进入 Agent 模式。
3. 确认审批模式为 `suggest` 或会出现确认提示。
4. 提出一个小修改：

```text
请在 README 或练习说明文件中新增一行“DeepSeek TUI Agent mode approval demo”。命令和付费/高风险工具先让我审批；文件写入按当前 approval policy 执行。
```

5. 看到写文件动作时，先阅读它准备改哪里。
6. 如果路径正确，再批准。
7. 修改完成后查看 diff。

## ❌/✅ 对比

❌ 错误做法：

```text
看到审批就一路 y，不看命令和路径。
```

✅ 正确做法：

```text
先确认文件路径、修改内容、是否超出任务范围，再批准。
```

## 完成标准

- 你至少经历一次审批提示。
- 你能说明本次批准的文件路径。
- diff 只包含任务要求的那一行或最小必要修改。


# Task 2.3 用 YOLO 模式自动完成一个脚本的创建和运行

## 为什么做

YOLO 不是莽撞，而是把自动化用在可信、低风险、可回滚的小范围里。
本任务让你体验“高信任小任务”的速度。

## 任务目标

在临时目录中让 TUI 自动创建并运行一个脚本，全程不逐项审批。

## 操作步骤

1. 在项目中创建或选择 `playground/`、`tmp/` 这类低风险目录。
2. 切换到 YOLO 模式。
3. 输入：

```text
在 playground/ 下创建 hello-deepseek.sh，脚本输出当前日期、当前目录和一句“YOLO demo done”。创建后运行它，并总结输出。
```

4. 等待 TUI 自动完成创建和运行。
5. 检查脚本是否只出现在指定目录。

## ❌/✅ 对比

❌ 错误做法：

```text
YOLO 模式下帮我整理整个项目结构。
```

✅ 正确做法：

```text
YOLO 只处理 playground/ 下的一个脚本。
```

## 完成标准

- 脚本被创建在指定低风险目录。
- 脚本成功运行并输出预期信息。
- 没有修改项目核心代码。
- 你能说出 YOLO 适用的两个前提：范围清晰、可回滚。



# Task 2.4 编辑 ~/.codewhale/config.toml 切换默认模型和审批模式

## 为什么做

全局配置决定你每次启动 TUI 的默认体验。
把常用设置写进配置，比每次手动输入参数更稳定。

## 任务目标

编辑 `~/.codewhale/config.toml`，设置默认模型、审批模式、沙盒模式和推理强度。

## 操作步骤

1. 打开全局配置文件：

```text
~/.codewhale/config.toml
```

2. 写入或调整以下配置：

```toml
default_text_model = "deepseek-v4-flash"
approval_policy = "untrusted"
sandbox_mode = "workspace-write"
reasoning_effort = "medium"

# 说明：旧模型名 deepseek-chat 是 legacy alias，新配置建议使用 deepseek-v4-flash。
```

3. 保存文件。
4. 重启 DeepSeek TUI。
5. 确认默认行为符合配置。

## ❌/✅ 对比

❌ 错误做法：

```toml
sandbox_mode = "danger-full-access"
approval_policy = "never"
```

✅ 正确做法：

```toml
sandbox_mode = "workspace-write"


# Task 2.5 在项目 .codewhale/config.toml 里锁定模型和沙盒策略

## 为什么做

同一个人会进入不同风险等级的项目。
项目 overlay 能让某个仓库拥有自己的安全边界，而不污染你的全局配置。

## 任务目标

在当前项目中创建或编辑 `.codewhale/config.toml`，覆盖全局默认策略。

## 操作步骤

1. 在项目根目录确认是否已有 `.codewhale/` 目录。
2. 创建或编辑：

```text
.codewhale/config.toml
```

3. 写入项目策略：

```toml
default_text_model = "deepseek-v4-pro"
approval_policy = "on-request"
sandbox_mode = "workspace-write"
reasoning_effort = "high"

# 说明：旧模型名 deepseek-reasoner 是 legacy alias，新配置建议使用 deepseek-v4-pro。
```

4. 在该项目中启动 TUI。
5. 确认它使用项目配置覆盖全局默认。

## ❌/✅ 对比

❌ 错误做法：

```text
为了这个项目，把全局配置也改成 suggest + high。
```

✅ 正确做法：

```text
只在这个项目的 .codewhale/config.toml 里锁定策略。
```


# Task 2.6 用 Tab 键在会话内切换 Plan → Agent → YOLO

## 为什么做

真实开发不是固定一种模式。
你需要先看懂，再受控修改，最后对可信小任务自动化。
Tab 切换训练的就是这种渐进授权能力。

## 任务目标

在同一个 TUI 会话内，用 Tab 完成 Plan → Agent → YOLO 的模式切换。

## 操作步骤

1. 启动 DeepSeek TUI。
2. 保持或切到 Plan 模式，输入：

```text
只读分析当前项目里是否有 playground 或 tmp 目录，适合放临时脚本吗？
```

3. 按 Tab 切到 Agent 模式。
4. 输入：

```text
如果没有 playground 目录，请创建它；创建前让我审批。
```

5. 再按 Tab 切到 YOLO 模式。
6. 输入：

```text
在 playground/ 下创建 mode-switch-demo.txt，写入当前模式切换流程摘要。
```

## ❌/✅ 对比

❌ 错误做法：

```text
一进入会话就 YOLO 做所有事。
```

✅ 正确做法：


