# 安装深度指南
CodeWhale / DeepSeek-TUI 有 6 条安装路径。知识库引用时，默认推荐 npm；只有用户明确需要 Rust、Docker、Homebrew、离线或国内 Cargo 镜像时，才切换到其他路径。
## 1. 六种安装路径总览
| 路径 | 命令 / 入口 | 适合场景 | 注意点 |
|---|---|---|---|
| npm | `npm install -g codewhale` | 大多数用户 | 推荐；postinstall 下载 Rust 二进制 |
| Cargo | `cargo install codewhale-cli --locked` + `cargo install codewhale-tui --locked` | Rust 用户 | 两个 crate 都要装 |
| Homebrew | `brew install codewhale` | macOS 用户 | 取决于 formula 是否可用 |
| Docker | `docker run --rm -it ... ghcr.io/hmbown/codewhale:latest` | 隔离环境、CI | 要挂载项目和配置目录 |
| GitHub Releases | 下载预编译二进制 | 离线、固定版本 | 注意系统架构和执行权限 |
| Cargo 国内镜像 | 配置 `~/.cargo/config.toml` | 国内网络慢 | 只影响 Cargo 下载 |
## 2. 推荐：npm 全局安装
```bash
npm install -g codewhale
```
npm 包主要负责下载匹配平台的 Rust 预编译二进制。安装后应能找到两个可执行文件：
| 二进制 | 作用 |
|---|---|
| `codewhale` | CLI 入口，处理参数、配置、调度 |
| `codewhale-tui` | TUI 运行时，处理终端交互和 AI 流式输出 |
验证：
```bash
codewhale --version
which codewhale
which codewhale-tui
```
如果只有 `codewhale`，没有 `codewhale-tui`，启动时通常会报 `MISSING_COMPANION_BINARY`。
## 3. npm PATH 问题
症状：
```text
command not found: codewhale
```
检查 npm 全局路径：
```bash
npm config get prefix
```
将 `<prefix>/bin` 加入 shell profile，例如：
```bash
# ~/.zshrc
export PATH="<prefix>/bin:$PATH"
```
修改后重开终端或执行 `source ~/.zshrc`。
## 4. Cargo 安装：必须装两个 crate
```bash
cargo install codewhale-cli --locked
cargo install codewhale-tui --locked
```
| crate | 生成物 | 缺失后果 |
|---|---|---|
| `codewhale-cli` | `codewhale` | 没有主命令 |
| `codewhale-tui` | `codewhale-tui` | `MISSING_COMPANION_BINARY` |
`--locked` 表示使用锁定依赖版本，能减少依赖漂移导致的构建失败。
## 5. Cargo 国内镜像
国内网络下可配置清华 TUNA 镜像：
```toml
# ~/.cargo/config.toml
[source.crates-io]
replace-with = 'tuna'

[source.tuna]
registry = "sparse+https://mirrors.tuna.tsinghua.edu.cn/crates.io-index/"
```
然后再执行 Cargo 安装命令。注意：镜像只改善 Cargo 依赖下载，不影响 npm、Docker 或 GitHub Releases。
## 6. Homebrew 安装
如果 formula 已可用：
```bash
brew install codewhale
```
或使用维护者 tap：
```bash
brew tap hmbown/codewhale
brew install codewhale
```
Homebrew 的优点是路径、升级、卸载统一；缺点是 formula 可能滞后于 npm 或 GitHub Releases。
## 7. Docker 运行
```bash
docker run --rm -it \
  -e DEEPSEEK_API_KEY \
  -v codewhale-home:/home/codewhale/.codewhale \
  -v "$PWD:/workspace" \
  -w /workspace \
  ghcr.io/hmbown/codewhale:latest
```
| 参数 | 作用 |
|---|---|
| `-e DEEPSEEK_API_KEY` | 传入 API Key |
| `-v codewhale-home:/home/codewhale/.codewhale` | 持久化配置和会话 |
| `-v "$PWD:/workspace"` | 挂载当前项目 |
| `-w /workspace` | 设置工作目录 |
不挂载项目目录，容器看不到代码；不挂载 home volume，每次都是新环境。
## 8. GitHub Releases 直接下载
适合离线、内网、固定版本和企业审核场景。步骤：下载对应系统/架构的压缩包，解压 `codewhale` 和 `codewhale-tui`，放入同一个 PATH 目录，并赋权：
```bash
chmod +x codewhale codewhale-tui
mv codewhale codewhale-tui ~/.local/bin/
```
两个二进制必须同时可执行、同时可被 PATH 找到。
## 9. macOS Gatekeeper
互联网下载的二进制可能被 macOS quarantine：
```bash
xattr -d com.apple.quarantine $(which codewhale)
xattr -d com.apple.quarantine $(which codewhale-tui)
```
如果只处理 `codewhale`，但 `codewhale-tui` 仍被隔离，启动 TUI 仍可能失败。
## 10. `MISSING_COMPANION_BINARY` 排查
含义：`codewhale` 找不到伴随二进制 `codewhale-tui`。排查：
```bash
which codewhale
which codewhale-tui
codewhale --version
codewhale-tui --version
```
| 原因 | 修复 |
|---|---|
| npm postinstall 不完整 | 重新 `npm install -g codewhale` |
| Cargo 只装了 CLI | 补装 `cargo install codewhale-tui --locked` |
| 手工下载只移动一个文件 | 把两个二进制放到同一 PATH 目录 |
| PATH 指向旧版本 | 清理旧路径或调整 PATH 顺序 |
## 11. API Key 与升级
配置 API Key：
```bash
export DEEPSEEK_API_KEY="你的 key"
codewhale
```
npm 升级：
```bash
npm install -g codewhale@latest
```
Cargo 升级：
```bash
cargo install codewhale-cli --locked --force
cargo install codewhale-tui --locked --force
```
## 12. 教练排查顺序
1. 确认安装路径：npm、Cargo、brew、Docker、Releases 还是镜像。
2. 运行 `which codewhale` 和 `which codewhale-tui`。
3. npm 问题优先查全局 bin PATH。
4. Cargo 问题优先查两个 crate 是否都装。
5. macOS 问题检查 Gatekeeper quarantine。
6. Docker 问题检查 API Key、volume 和工作目录挂载。
多数安装问题不是系统损坏，而是 PATH、伴随二进制缺失或 macOS 隔离属性。
