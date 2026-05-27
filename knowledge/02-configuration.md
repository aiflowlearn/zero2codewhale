# CodeWhale 配置体系参考
## 1. 优先级与位置
CodeWhale 的配置优先级是：
```text
CLI args > Profile > config.toml > defaults
```
不符合预期时，用 `codewhale doctor --json` 看最终状态。
| 类型 | 路径 | 作用 |
|---|---|---|
| 全局配置 | `~/.codewhale/config.toml` | 用户默认配置 |
| 项目 overlay | `<workspace>/.codewhale/config.toml` | 当前项目覆盖 |
| MCP 配置 | `~/.codewhale/mcp.json` | 外部工具服务 |
| Memory | `~/.codewhale/memory.md` | 长期记忆 |
```bash
mkdir -p ~/.codewhale .codewhale
```
## 2. 全局配置模板
```toml
default_text_model = "auto"
sandbox_mode = "workspace-write"
approval_mode = "suggest"
reasoning_effort = "medium"
show_thinking = false
[memory]
enabled = true
```
| key | 示例 | 说明 |
|---|---|---|
| `default_text_model` | `"auto"` | 默认文本模型 |
| `sandbox_mode` | `"workspace-write"` | 沙箱权限 |
| `approval_mode` | `"suggest"` | 审批策略 |
| `reasoning_effort` | `"medium"` | 推理强度 |
| `show_thinking` | `false` | 是否展示 thinking |
## 3. 项目 overlay
`<workspace>/.codewhale/config.toml` 适合放项目级非敏感策略：
```toml
sandbox_mode = "workspace-write"
approval_mode = "suggest"
reasoning_effort = "high"
show_thinking = true
```
可提交团队策略；不要提交私人 API key。
## 4. sandbox_mode
| 值 | 含义 | 场景 |
|---|---|---|
| `read-only` | 只读 | 审查、学习、风险评估 |
| `workspace-write` | 可写 workspace | 日常开发默认 |
| `danger-full-access` | 高权限访问 | 本地可信环境，谨慎使用 |
| `external-sandbox` | 外部沙箱隔离 | 容器、CI、受控平台 |
```toml
sandbox_mode = "workspace-write"
```
```bash
DEEPSEEK_SANDBOX_MODE=read-only codewhale --model auto
```
## 5. approval_mode
| 值 | 行为 | 场景 |
|---|---|---|
| `suggest` | 默认受控审批 | 日常开发 |
| `auto` | 自动批准更多操作 | 可信项目快速迭代 |
| `never` | 不请求审批 | 只读、CI、只看建议 |
```toml
approval_mode = "suggest"
```
```bash
codewhale --approval-mode auto
```
## 6. reasoning_effort 与 show_thinking
| 值 | 场景 |
|---|---|
| `off` | 简单问答、格式转换 |
| `low` | 小范围明确修改 |
| `medium` | 日常开发默认 |
| `high` | 跨模块 bug、复杂重构 |
| `max` | 架构决策、疑难根因分析 |
```toml
reasoning_effort = "medium"
show_thinking = false
```
```bash
codewhale --reasoning-effort high
```
`show_thinking=true` 适合教学和 prompt 调试；日常编码通常关闭。
## 7. Profiles
```toml
[profiles.safe]
sandbox_mode = "read-only"
approval_mode = "never"
reasoning_effort = "medium"
[profiles.dev]
sandbox_mode = "workspace-write"
approval_mode = "suggest"
reasoning_effort = "high"
[profiles.fast]
default_text_model = "auto"
sandbox_mode = "workspace-write"
approval_mode = "auto"
reasoning_effort = "low"
```
```bash
codewhale --profile safe
codewhale --profile dev
codewhale --profile fast
```
`safe` 用于只读审查，`dev` 用于日常开发，`fast` 用于低风险批量任务。
## 8. 环境变量
| 环境变量 | 作用 | 示例 |
|---|---|---|
| `DEEPSEEK_API_KEY` | API key | `export DEEPSEEK_API_KEY=sk-...` |
| `DEEPSEEK_SANDBOX_MODE` | 覆盖沙箱 | `read-only` |
| `DEEPSEEK_PREFER_BWRAP` | 偏好 bubblewrap | `1` |
| `DEEPSEEK_MEMORY` | 开关 memory | `on` |
```bash
export DEEPSEEK_API_KEY="sk-xxxxxxxxxxxxxxxx"
export DEEPSEEK_MEMORY=on
DEEPSEEK_SANDBOX_MODE=read-only codewhale --model auto
```
## 9. CLI 覆盖与诊断
CLI 参数优先级最高，适合临时覆盖：
```bash
codewhale --model auto --profile dev
codewhale --profile safe --reasoning-effort high
codewhale --approval-mode never
```
若 config 是 `reasoning_effort="medium"`，但 CLI 传 `--reasoning-effort high`，最终生效 `high`。
```bash
codewhale doctor --json
codewhale doctor --json > /tmp/codewhale-doctor.json
```
`doctor --json` 用于确认 config、profile、env、memory、sandbox 的最终状态。
## 10. 推荐模板
安全学习：
```toml
default_text_model = "auto"
sandbox_mode = "read-only"
approval_mode = "never"
reasoning_effort = "medium"
show_thinking = false
```
日常开发：
```toml
default_text_model = "auto"
sandbox_mode = "workspace-write"
approval_mode = "suggest"
reasoning_effort = "medium"
show_thinking = false
```
## 11. 排错速查
| 现象 | 可能原因 | 检查方式 |
|---|---|---|
| API key 不生效 | env 未导出 | `codewhale doctor --json` |
| 项目配置不生效 | 不在 workspace 根 | 查 `.codewhale/config.toml` |
| profile 不生效 | 名称错或未加 `--profile` | `codewhale --profile dev` |
| 只读却能写 | CLI 覆盖 config | 检查启动命令 |
| memory 没加载 | 未设 env 或 `[memory]` | `codewhale doctor --json` |
长期默认写全局 config，项目策略写 overlay，临时实验用 CLI/env。
