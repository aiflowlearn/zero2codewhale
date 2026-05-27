# 实战任务 1.1：用 npm 全局安装 CodeWhale

## Goal

通过 npm 安装 `codewhale`，并理解它会提供 `codewhale`、`codew`、`codewhale-tui` 三个 bin。

> 原则：**安装不是结束，能找到两个核心二进制才算开始。**

## Steps

1. 执行全局安装：

```bash
npm install -g codewhale
```

2. 验证主命令：

```bash
codewhale --version
```

3. 验证三个 bin 是否进入 PATH：

```bash
which codewhale
which codew
which codewhale-tui
```

## ❌/✅ 对比

❌ 只看 `codewhale --version` 就以为安装完整。

✅ 同时确认 `which codewhale-tui`，因为它是真正的 TUI runtime。

## Completion Criteria

- `codewhale --version` 输出版本号。
- `which codewhale` 和 `which codewhale-tui` 都有路径。
- 你能解释：`codewhale` 是入口，`codewhale-tui` 是运行时；少了后者会导致会话无法启动。


# 实战任务 1.2：用 version 和 doctor 验证安装

## Goal

用 `codewhale --version` 和 `codewhale doctor` 做完整体检，区分“命令存在”和“环境可用”。

> 原则：**version 证明装了，doctor 证明能用。**

## Steps

1. 查看版本：

```bash
codewhale --version
```

2. 运行诊断：

```bash
codewhale doctor
```

3. 查看 JSON 诊断：

```bash
codewhale doctor --json
```

4. 重点看三项：runtime 是否存在、API key 是否缺失、`~/.codewhale/` 是否可用。

## ❌/✅ 对比

❌ 一看到版本号就开始对话。

✅ 先跑 doctor，把安装、认证、runtime 问题分清楚。

## Completion Criteria

- `codewhale --version` 正常输出。
- `codewhale doctor` 能运行并给出诊断结果。
- 你能指出 doctor 中哪一项对应 companion binary / runtime。
- 你知道 API Key 缺失属于认证问题，不等于安装失败。


# 实战任务 1.3：配置 DeepSeek API Key

## Goal

为 CodeWhale 配置 DeepSeek API Key，并理解 `auth set`、`auth login`、`DEEPSEEK_API_KEY` 三种方式的边界。

> 原则：**本机长期用 auth set，临时环境用 env。**

## Steps

1. 推荐方式：交互式保存 key。

```bash
codewhale auth set --provider deepseek
```

2. 按提示粘贴 DeepSeek API Key。

3. 验证认证状态：

```bash
codewhale auth status
```

4. 如果你在 Docker 或 CI 中，也可以使用环境变量：

```bash
export DEEPSEEK_API_KEY=sk-你的密钥
codewhale auth status
```

## ❌/✅ 对比

❌ 设置完就直接假设成功。

✅ 用 `auth status` 看 provider 和 key source。

## Completion Criteria

- `codewhale auth status` 显示 provider 为 `deepseek`。
- key source 非空，来自 config 或 env。
- 你能解释配置目录为什么是 `~/.codewhale/`：这是 DeepSeek-TUI 更名前留下的历史路径。
- 你知道环境变量方式只对当前 shell / 容器环境生效。


# 实战任务 1.4：跑通第一次 auto 对话

## Goal

用 `codewhale --model auto` 启动第一次安全会话，体验 CodeWhale 的终端 TUI。

> 原则：**第一次对话先建立信任，不要先交出生产项目。**

## Steps

1. 创建安全目录：

```bash
mkdir -p ~/my-first-codewhale
cd ~/my-first-codewhale
```

2. 启动 auto mode：

```bash
codewhale --model auto
```

3. 在 TUI 中输入：

```text
请用三句话介绍你能在终端里帮我做什么。不要修改任何文件。
```

4. 观察回复和状态栏，确认模型请求正常。

## ❌/✅ 对比

❌ 第一次就说：“帮我重构当前项目。”

✅ 第一次先发只读请求，并明确“不要修改任何文件”。

## Completion Criteria

- TUI 成功启动，模型返回自然语言回复。
- 你能解释 `--model auto`：让 CodeWhale 自动选择合适模型。
- 你能说明为什么第一次请求要加“不要修改任何文件”：这是建立权限边界。


# 实战任务 1.5：用清华镜像 + cargo 安装

## Goal

在 npm 安装不稳定时，使用 cargo 和清华镜像完成备用安装，并理解 cargo 路径必须安装两个 crate。

> 原则：**npm 一包装全家，cargo 两步不能少。**

## Steps

1. 配置 `~/.cargo/config.toml`：
```toml
[source.crates-io]
replace-with = "tuna"

[source.tuna]
registry = "https://mirrors.tuna.tsinghua.edu.cn/git/crates.io-index.git"
```

2. 安装 dispatcher：
```bash
cargo install codewhale-cli --locked
```

3. 安装 TUI runtime：
```bash
cargo install codewhale-tui --locked
```

4. 验证：
```bash
codewhale --version
which codewhale-tui
codewhale doctor
```

## ❌/✅ 对比

❌ 只装 `codewhale-cli`。✅ 同时安装两个 crate。

## Completion Criteria

- 两个 `cargo install` 都成功完成。
- `codewhale --version` 和 `which codewhale-tui` 正常。
- 你能解释只装 `codewhale-cli` 为什么会触发 `MISSING_COMPANION_BINARY`。


# 实战任务 1.6：复现并修复 MISSING_COMPANION_BINARY

## Goal

故意制造 `codewhale-tui` 缺失，理解 `MISSING_COMPANION_BINARY` 的含义，并学会恢复。

> 原则：**报错不是坏事，看懂一次，少怕十次。**

## Steps

1. 记录 runtime 路径：
```bash
CODEWHALE_TUI_PATH=$(which codewhale-tui)
echo "$CODEWHALE_TUI_PATH"
```

2. 临时移走它：
```bash
mv "$CODEWHALE_TUI_PATH" /tmp/codewhale-tui-backup
```

3. 运行诊断：
```bash
codewhale doctor
```

4. 恢复文件并复查：
```bash
mv /tmp/codewhale-tui-backup "$CODEWHALE_TUI_PATH"
which codewhale-tui
codewhale doctor
```

## ❌/✅ 对比

❌ 一看到错误就重装所有东西。✅ 先确认 `which codewhale-tui`。

## Completion Criteria

- 成功复现 runtime 缺失的诊断结果。
- 成功恢复 `codewhale-tui`，doctor 恢复正常。
- 你能解释：这个错误和 API Key 无关，根因是 dispatcher 找不到 companion binary。


# 实战任务 1.7：用 Docker 跑一次 CodeWhale

## Goal

不在本机安装 CodeWhale，直接用 Docker 镜像启动一次会话，理解环境变量和目录挂载。

> 原则：**Docker 省安装，不省边界意识。**

## Steps

1. 设置 API Key 环境变量：

```bash
export DEEPSEEK_API_KEY=sk-你的密钥
```

2. 创建持久化 volume：

```bash
docker volume create codewhale-home
```

3. 在当前目录运行容器：

> **注意**：`ghcr.io/hmbown/codewhale:latest` 镜像可能尚未公开发布或为私有仓库。如果 `docker pull` 失败，请跳过本任务，改用本地 npm 安装方式（Task 1.1）完成后续学习。

```bash
docker run --rm -it   -e DEEPSEEK_API_KEY   -v codewhale-home:/home/codewhale/.codewhale   -v "$PWD:/workspace"   -w /workspace   ghcr.io/hmbown/codewhale:latest
```

4. 在 TUI 中输入：

```text
只列出当前目录下的文件，不要修改任何文件。
```

## ❌/✅ 对比

❌ 忘记挂载工作目录，然后疑惑为什么看不到项目。

✅ 用 `-v "$PWD:/workspace" -w /workspace` 明确把当前目录交给容器。

## Completion Criteria

- Docker 镜像成功启动 CodeWhale。
- TUI 能读取 `/workspace` 下的当前目录。
- 你能解释 `-e DEEPSEEK_API_KEY` 和 `codewhale-home:/home/codewhale/.codewhale` 分别解决什么问题。

