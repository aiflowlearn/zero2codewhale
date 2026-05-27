# Auto Mode 与 Thinking
CodeWhale 的 Auto Mode 由 Fin routing、复杂度分类、thinking level 选择和 prefix caching 共同组成。它不是简单的“自动选模型”，而是让简单任务更快更便宜，让复杂任务获得更强推理。
## 1. 启用方式
```bash
codewhale --model auto
```
启用后，CodeWhale 会先用 Flash 模型进行轻量分类，再决定实际使用 flash 还是 pro，并选择合适的 thinking level。
## 2. Auto Mode 路由流程
| 步骤 | 行为 | 目的 |
|---|---|---|
| 1. Flash 分类 | 先调用 Flash 判断复杂度 | 低成本路由决策 |
| 2. 模型选择 | 简单走 flash，复杂走 pro | 平衡速度、质量、成本 |
| 3. Thinking 选择 | 选择 off / high / max | 控制推理深度 |
简化流程：
```text
用户请求 → Flash 分类 → 简单: flash → 复杂: pro
                         ↓              ↓
                    thinking off/high   thinking high/max
```
## 3. 什么时候用 Auto Mode
| 场景 | 建议 | 原因 |
|---|---|---|
| 日常代码问答 | 推荐 | 简单问题不用走最贵模型 |
| 多文件改造 | 推荐 | 可自动提升推理强度 |
| 调试根因分析 | 推荐 | 复杂问题通常需要 pro/high 或 max |
| 固定 benchmark | 不推荐 | benchmark 需要固定模型 |
| 演示指定模型 | 不推荐 | 应显式指定模型 |
| 成本严格预算 | 谨慎 | 自动路由使单次成本不完全可预测 |
如果用户不知道选什么，默认建议 `--model auto`。
## 4. Thinking 与 `reasoning_content`
DeepSeek V4 在流式响应中可以返回 `reasoning_content`。这是模型的推理内容，不是最终答案。CodeWhale 可以把它实时渲染在终端里，让用户看到分析过程。
常见配置：
```toml
show_thinking = true
reasoning_effort = "high"
```
也可以在 TUI 内使用：
```text
/config
```
## 5. 三个 reasoning effort 档位
| 档位 | 含义 | 适合场景 | 成本 |
|---|---|---|---|
| `off` | 不请求显式推理 | 简单问答、命令查询、润色 | 最低 |
| `high` | 较强推理 | 常规开发、调试、方案取舍 | 中等 |
| `max` | 最大推理预算 | 架构分析、复杂 bug、多约束规划 | 最高 |
Reasoning tokens 会额外增加成本。Thinking 能提升复杂任务质量，但不应无脑全开 `max`。
## 6. `show_thinking` 不等于 `reasoning_effort`
| 配置 | 控制对象 | 类比 |
|---|---|---|
| `show_thinking` | 是否显示推理内容 | “要不要把思考过程展示出来” |
| `reasoning_effort` | 推理预算和强度 | “要思考多深” |
| show_thinking | reasoning_effort | 效果 |
|---|---|---|
| false | high | 可能推理，但不展示 |
| true | off | 展示开关开着，但推理内容很少 |
| true | high | 展示常规推理 |
| true | max | 展示更深入推理 |
教练引用时要避免把“显示 thinking”和“启用强推理”混为一谈。
## 7. Live thinking 的学习价值
终端中可能出现类似体验：
```text
Thinking...
- 先判断错误是否来自 PATH
- 再确认 codewhale-tui 是否存在
- 最后给出最小修复命令

Answer...
请先运行 which codewhale 和 which codewhale-tui。
```
对学习场景来说，这比只给答案更有价值，因为学习者能看到问题拆解路径。
## 8. Thinking 的收益与代价
| 收益 | 说明 |
|---|---|
| 复杂任务更稳定 | 多文件、多约束任务更少跳步 |
| 更容易发现边界条件 | 模型会先列假设和风险 |
| 更适合教学 | 能展示“为什么这样做” |
| 更适合调试 | 根因分析比直接猜修复可靠 |
| 风险 | 说明 |
|---|---|
| 响应更慢 | 推理需要额外时间 |
| 成本更高 | reasoning tokens 额外计费 |
| 简单任务过度分析 | off 可能更合适 |
## 9. 任务到 effort 的建议
| 任务 | 建议 effort |
|---|---|
| “这个命令怎么写” | off |
| “解释这个报错” | high |
| “找 bug 根因” | high / max |
| “设计架构迁移方案” | max |
| “润色这段文字” | off |
| “并发多个 sub-agent 做复杂工程任务” | high，谨慎 max |
## 10. Prefix caching
CodeWhale 的 Constitution，例如 `prompts/base.md`，通常很长，但属于稳定前缀，适合 prefix caching。
工作方式：
| 请求 | 成本特征 |
|---|---|
| 第一次 | 发送完整长前缀，成本较高 |
| 后续命中缓存 | 复用缓存前缀，成本可降到约 1/100 |
这意味着长系统提示不等于每轮都按完整价格付费。真正要关注的是缓存是否命中、用户新增上下文多长、thinking tokens 有多少。
## 11. Auto Mode 与 prefix caching 的关系
| 机制 | 优化对象 | 典型收益 |
|---|---|---|
| Auto Mode | 模型与 thinking 强度 | 简单任务便宜，复杂任务质量高 |
| Prefix caching | 重复系统前缀 | 多轮对话中 Constitution 成本下降 |
Auto Mode 解决“该用多强的模型”，prefix caching 解决“重复前缀别反复按全价付费”。
## 12. 提高缓存命中率
更容易命中缓存的做法：
- 保持 Constitution 和基础 prompt 稳定。
- 不把每轮变化的信息拼进系统前缀。
- 把变化内容放在用户消息或后续上下文。
- 避免频繁修改 `prompts/base.md`。
如果每轮系统提示都不同，prefix caching 收益会下降。
## 13. 配置示例
保守成本：
```toml
model = "auto"
show_thinking = false
reasoning_effort = "off"
```
日常开发：
```toml
model = "auto"
show_thinking = true
reasoning_effort = "high"
```
复杂任务：
```toml
model = "auto"
show_thinking = true
reasoning_effort = "max"
```
## 14. 教练引用要点
解释 Auto Mode：
> Auto Mode 会先用 Flash 做复杂度分类，再路由到 flash 或 pro，并自动选择 off/high/max thinking level。
解释 Thinking：
1. `reasoning_content` 是 DeepSeek V4 的流式推理内容。
2. `show_thinking` 控制是否显示，`reasoning_effort` 控制推理强度。
3. Reasoning tokens 会增加成本，但复杂任务通常值得。
解释成本：
> Constitution 很长，但稳定前缀会缓存；第一次贵，后续命中缓存后前缀成本可降到约 1/100。
