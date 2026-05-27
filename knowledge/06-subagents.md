# Sub-agent 并行执行
CodeWhale 的 sub-agent 是面向复杂工程任务的并行代理机制。它让主会话把探索、规划、实现、评审、验证等工作拆给多个子代理。要特别区分 sub-agent 和 RLM：前者是工程代理会话，后者是持久 Python REPL 与批量小查询环境。
## 1. 三个核心工具
| 工具 | 作用 | 关键点 |
|---|---|---|
| `agent_open` | 打开子代理会话 | 立即返回 session projection |
| `agent_eval` | 发送 follow-up 或等待完成 | 可阻塞 |
| `agent_close` | 取消、关闭或释放子代理 | 释放资源 |
典型流程：
```text
agent_open → agent_eval → agent_eval → agent_close
```
`agent_open` 不代表任务完成；它只是创建子会话并返回可引用的 projection。
## 2. 七种角色
| 角色 | 用途 | 典型任务 |
|---|---|---|
| `general` | 通用代理 | 综合性小任务 |
| `explore` | 探索上下文 | 找文件、梳理入口、定位模块 |
| `plan` | 制定方案 | 拆任务、列风险、定义验收 |
| `review` | 评审 | 检查 diff、找 bug、确认 spec 覆盖 |
| `implementer` | 实现 | 编码、修改配置、补测试 |
| `verifier` | 验证 | 跑测试、复现、确认行为 |
| `custom` | 自定义角色 | 特定领域或风格任务 |
复杂任务中，不建议一个 agent 从头做到尾；更好的方式是角色分工。
## 3. 并发上限
| 项 | 值 |
|---|---|
| 默认最大并发 | 10 |
| 可配置 | 是 |
| 硬上限 | 20 |
并发不是越高越好。过高并发会导致 token 成本上升、工具竞争、文件修改冲突和结果整合困难。通常 3 到 6 个清晰子任务比 15 个模糊 agent 更有效。
## 4. `fork_context: true`
```json
{
  "fork_context": true
}
```
含义：子代理继承父会话上下文。
| 场景 | 建议 |
|---|---|
| 子代理需要理解当前讨论背景 | 使用 |
| 子代理只做独立检索 | 可选 |
| 父上下文很长且无关 | 谨慎 |
| 想降低 token 输入 | 不使用或精简上下文 |
继承上下文能减少重复说明，但会增加输入成本。
## 5. session projection
`agent_open` 返回的 session projection 可以理解为子会话句柄。它的含义是：
- 子代理已经创建。
- 主会话可以继续做别的事。
- 后续用 `agent_eval` 获取进展或等待结果。
- 它不是最终报告。
这就是 sub-agent 能并行的基础。
## 6. `agent_eval` 的两种用法
| 用法 | 例子 |
|---|---|
| follow-up | “继续检查这个目录，不要改文件” |
| wait completion | “等待完成并返回总结” |
常见并行模式：
```text
agent_open(explore backend)
agent_open(explore frontend)
agent_open(review diff)
agent_eval(backend, wait)
agent_eval(frontend, wait)
agent_eval(review, wait)
主会话综合结果
```
## 7. `agent_close`
使用场景：
- 任务已完成，不需要继续保留。
- 子代理方向错误，需要取消。
- 并发 slots 紧张，需要释放。
- 主会话已经采纳结果。
不要长期保留无用子代理，否则会浪费资源并增加上下文管理复杂度。
## 8. 递归 sub-agent
Sub-agent 可以再打开自己的 sub-agent：
```text
主会话
  ├─ plan agent
  │   ├─ explore backend agent
  │   └─ explore frontend agent
  └─ review agent
```
递归适合非常复杂、天然分层的任务。但它会显著增加协调成本，不应为了“看起来高级”而使用。
## 9. 适合与不适合的任务
| 任务 | 是否适合 | 原因 |
|---|---|---|
| 大代码库探索 | 适合 | 可按模块并行搜索 |
| 多条 bug 假设验证 | 适合 | 假设可独立排查 |
| 实现后代码评审 | 适合 | review agent 有独立视角 |
| 多平台资料整理 | 适合 | 每个平台可独立研究 |
| 多人同时改同一函数 | 不适合 | 冲突概率高 |
| 简单单文件修改 | 不适合 | 开销大于收益 |
## 10. RLM 不是 sub-agent
RLM 是 Recursive LM，定位是持久 Python REPL：
| 工具 | 作用 |
|---|---|
| `rlm_open` | 打开持久 Python REPL |
| `rlm_eval` | 执行代码或查询 |
| `rlm_configure` | 调整配置 |
| `rlm_close` | 关闭 RLM |
RLM 适合数据分析、批量计算、小查询，不是会自主使用工程工具的代理。
## 11. RLM 的 `sub_query_batch`
`sub_query_batch` 支持 16 并发 one-shot calls。适合：
- 批量分类
- 文本判断
- 多候选方案快速打分
- 数据分析中的并行小问题
不适合：多文件代码修改、长期上下文工程任务、需要文件和 shell 工具的代理工作。
## 12. 成本对比
| 工具 | 墙钟时间 | Token 成本 | 并发上限 | 适合任务 |
|---|---|---|---|---|
| `agent_open` | 分钟级 | thousands | 10-20 | 工程代理任务 |
| `rlm_eval sub_query_batch` | 秒级 | hundreds | 16 | 批量 one-shot 小查询 |
不要用 sub-agent 做轻量批量分类，也不要用 RLM 代替真正的工程代理。
## 13. 常见反模式
| 反模式 | 问题 | 更好做法 |
|---|---|---|
| 一次开满 20 个 agent | 成本高、难整合 | 先开 3-6 个关键角色 |
| 多个 implementer 改同一文件 | 冲突高 | 一个实现者，其他 review/verifier |
| 任务描述模糊 | 输出不可用 | 写清范围、禁止项和输出格式 |
| 忘记关闭 agent | 资源浪费 | 完成后 `agent_close` |
| 用 sub-agent 做批量分类 | 成本过高 | 用 RLM `sub_query_batch` |
## 14. 好的分派模板
```text
角色：review
目标：检查当前 diff 是否存在功能性 bug。
范围：只关注 knowledge 文件。
禁止：不要修改文件。
输出：列出高置信问题；没有问题则说明检查范围和理由。
```
好的任务分派应包含角色、目标、范围、禁止事项和输出格式。
## 15. 教练引用要点
当学习者问“怎么并行加速”时，先判断任务类型：
- 工程探索、实现、评审、验证：sub-agent。
- 数据分析、批量分类、小问题并行：RLM。
- 单文件简单修改：不建议并行。
必须强调：`agent_open` / `agent_eval` / `agent_close` 是核心工具；默认最大并发 10，硬上限 20；`agent_open` 立即返回 session projection，不代表任务完成。
