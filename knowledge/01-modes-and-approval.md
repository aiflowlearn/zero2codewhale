# CodeWhale 运行模式与审批参考

## 1. 两套控制面
CodeWhale 的安全控制分为 TUI modes 与 approval modes。TUI mode 决定 AI 以什么工作风格运行，approval mode 决定工具调用是否需要人工确认。两者正交，不要混为一谈。

| 控制面 | 关注点 | 可选值 |
|---|---|---|
| TUI mode | 当前会话工作方式 | Plan / Agent / YOLO |
| Approval mode | 工具调用审批策略 | suggest / auto / never |

## 2. 三种 TUI 模式
| 模式 | 定位 | 写文件 | Shell | 场景 |
|---|---|---|---|---|
| Plan | 只读规划 | 不允许 | 禁用或受限 | 读代码、问架构、做方案 |
| Agent | 受控执行 | 可执行 | 通常需审批 | 日常开发、修 bug |
| YOLO | 全自动 | 自动批准 | 自动批准 | 可信仓库低风险迭代 |

```text
/mode plan
/mode agent
/mode yolo
```
会话中也可以按 `Tab` 在模式之间切换。

## 3. Plan 模式
Plan 模式强调只读探索，适合在未知仓库中建立上下文。
```text
/mode plan
请阅读认证模块相关代码，解释登录态如何传递，不要修改任何文件。
```

| 适合场景 | 原因 |
|---|---|
| 新仓库首次接触 | 避免未理解结构就改代码 |
| 需求拆解 | 先形成方案再实施 |
| 风险评估 | 只读分析不会破坏现场 |
| Code review | 目标是发现问题，不是写入 |

不适合：已明确的小修复、需要跑测试修复、需要连续编辑多个文件的任务。

## 4. Agent 模式
Agent 是日常开发主模式。AI 可以读文件、改文件、组织多步任务，并按审批策略请求确认。
```text
/mode agent
请修复这个表单校验 bug，改完后运行相关测试，并说明验证结果。
```
Agent 适合常规 bugfix、小功能开发、重构、配置修正。注意：Agent 不等于全自动，是否审批取决于 approval mode。

## 5. YOLO 模式
YOLO 会自动批准工具调用，适合完全可信且可回滚的任务。
```text
/mode yolo
/trust
```
`/trust` 可临时提升信任级别，减少审批打断。适合：个人练习仓库、已有 git 保护、重复机械修改、本地沙盒。不建议用于生产配置、数据库迁移、不熟悉的大仓库、没有版本控制的目录。

## 6. Approval modes
Approval modes 独立于 TUI modes，控制工具调用审批行为。

| approval mode | 行为 | 场景 |
|---|---|---|
| `suggest` | 默认受控审批 | 日常开发 |
| `auto` | 自动批准更多工具调用 | 可信环境但不切 YOLO |
| `never` | 不请求审批，只做允许范围内操作 | 只读、CI、只看建议 |

```bash
codewhale --approval-mode suggest
codewhale --approval-mode auto
codewhale --approval-mode never
```
```toml
approval_mode = "suggest"
```

## 7. TUI mode × approval mode
| TUI mode | suggest | auto | never |
|---|---|---|---|
| Plan | 只读为主，必要时提示 | 仍受 Plan 限制 | 最保守只读 |
| Agent | 日常受控执行 | 更少打断 | 只做无需审批操作 |
| YOLO | 接近全自动 | 全自动 | 通常不推荐 |

关键原则：approval mode 不能突破 TUI mode 的根本边界。Plan 不会因为 `auto` 就变成可随意写文件。

## 8. Esc 键行为
`Esc` 是 TUI 中的万能中断键，具体效果取决于当前状态。

| 当前状态 | Esc 效果 |
|---|---|
| 模型正在生成 | 取消当前 turn |
| 等待审批 | 跳过或拒绝当前 approval |
| 菜单打开 | 关闭菜单 |
| 输入中 | 清空或退出编辑状态 |
| 空闲 | 可能触发退出确认 |

如果 AI 开始沿错误方向执行，优先按 `Esc` 中断，不要等整轮完成。

## 9. 推荐工作流
新项目：
```text
/mode plan
请阅读项目结构，列出需要修改的文件，不要改代码。
```
确认方案后：
```text
/mode agent
按刚才计划执行，改完后运行最小验证命令。
```
低风险批量任务：
```text
/mode yolo
请把这批文档中的旧名称统一替换为 CodeWhale，但不要修改代码块里的历史命令。
```

## 10. 常见误区
| 误区 | 正确认知 |
|---|---|
| Tab 只是切 UI 页面 | Tab 会切换 TUI 工作模式 |
| Agent 就是全自动 | Agent 仍可能请求审批 |
| approval auto 等于 YOLO | auto 是审批策略，不是 TUI mode |
| YOLO 永远最高效 | 未理解仓库时会放大错误 |
| Esc 只用于退出 | Esc 也可取消 turn 或跳过审批 |

## 11. 推荐默认策略
真实项目建议默认：
```toml
sandbox_mode = "workspace-write"
approval_mode = "suggest"
```
启动：
```bash
codewhale --model auto
```
进入后先 Plan，再 Agent。只有任务边界明确、仓库可回滚、无生产风险时，再临时使用 `/trust` 或 `/mode yolo`。