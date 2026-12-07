# Slurm Agent Backend

在 Slurm CPU allocation 中运行持久 Codex 后端，同时启动 VS Code Tunnel。
官方 Codex 侧边栏和远程终端通过本机 Unix socket 连接同一个后端；关闭客户端后，可以重新连接并恢复原来的会话。

```text
Slurm CPU allocation
  ├── Codex app-server ── private Unix socket
  │                           ├── Codex remote TUI
  │                           └── relay ── official Codex sidebar
  └── VS Code Tunnel ── remote workspace + connector helper
```

## Claude Code 官方扩展与双 backend

此前 Claude 支持 tmux TUI 和 stream-json；现在也支持通过官方扩展的
`claudeProcessWrapper` 把 Claude 进程启动在 Slurm allocation 中。

```bash
./scripts/agent_tmux_server_claude.sh check
sbatch scripts/agent_tmux_server_claude.sh
# 或者 Codex + Claude 共用一个 CPU allocation：
./scripts/agent_tmux_server_both.sh check
sbatch scripts/agent_tmux_server_both.sh
# 在 VS Code 的目标项目集成终端里：
CLAUDE_BACKEND_JOB=JOB_ID /absolute/Slurm_agent_backend/scripts/connect_claude_backend.sh
```

连接后打开新的 Claude tab。默认自动使用该扩展自带的 CLI 版本；已有进程保持
原版本。跨节点使用严格验证的 SSH。已有 Codex backend 不会被重启或取消。
同项目已有 Codex SQLite lease 时，请等原作业结束后再启动双 backend，或使用另一个项目。
也可以从目标项目目录直接执行
`sbatch ../Slurm_agent_backend/scripts/agent_tmux_server_both.sh`；源码从提交脚本路径定位，
项目默认使用提交目录，无需设置 `AGENT_BACKEND_SOURCE_ROOT`。
详见 [Claude backend](docs/claude_backend.md) 的连接、断线恢复与资源说明。

本项目另提供 `scripts/agent_tmux_server_both_pico54.sh`：1 CPU、20 GiB、
7 天、零 GPU，使用 `priority` CPU 分区和 account/QOS `prio_co54`。文件名保留项目标识，
不表示使用 `pi_co54` GPU 分区；CPU-only 后端不得提交到该分区。
此入口复用上述双后端 supervisor，支持 `bash scripts/agent_tmux_server_both_pico54.sh check`。
共享 `check` 输出中的 8 GiB 是通用入口默认值；本入口实际请求以脚本的 20 GiB 为准。

## 已验证的版本

| 组件 | 版本 / 路径 |
| --- | --- |
| Codex CLI | 已验证 `0.174.0`，`$HOME/.npm-global/bin/codex`（Bouchet 默认） |
| 官方 Codex 扩展 | `openai.chatgpt`，`26.51201.41126`（自带 CLI `0.174.0-alpha.17`） |
| Node.js | Node 22，原环境使用 `22.23.2` |
| VS Code CLI | `1.149.0`，`$HOME/.local/share/vscode-cli/1.149.0/code` |
| WebSocket 依赖 | `ws 8.22.0`，由 lock file 固定 |

CLI 版本自动检测，不再因普通更新而拒绝启动。后端会核验实际 app-server 的
initialize 版本和 history 响应；已运行后端保持自己的版本记录，不受随后安装更新影响。
未来不兼容的协议、配置或 SQLite 变化仍可能失败，不能保证任意未来版本兼容。
官方扩展版本是独立兼容性目标；连接器使用其开发用途 CLI override。

## 安装准备

需要 Linux、Slurm、共享 home/project 目录，以及 `bash`、`tmux`、`flock`、`zip`、Node 22 和 npm。
计算节点需要能访问 Codex、GitHub/VS Code Tunnel 服务；首次组件安装还需要访问 npm registry。
先在登录节点完成 Codex 登录，后端会复用现有配置和认证。

```bash
git clone git@github.com:Xiaode2333/Slurm_agent_backend.git
cd Slurm_agent_backend
mkdir -p "$HOME/.npm-global"
npm install --global --prefix "$HOME/.npm-global" @openai/codex@latest
"$HOME/.npm-global/bin/codex" login
```

安装对应版本的 VS Code CLI 到表中的路径，在远程 VS Code 环境安装对应版本的官方 Codex 扩展。
Node 22 需要在 PATH 中；代码也兼容原环境的 `$HOME/.local/share/prime-agent-node/current/bin/node`。
脚本中 Codex/VS Code CLI 路径是固定的；采用其他安装路径时须同步修改 launcher 和 `common.cjs` 的 CLI 定义。

## 启动后端与 Tunnel

从包含 `scripts/` 的工作目录提交。示例使用 `priority` CPU 分区、2 CPU、32 GiB、7 天和零 GPU。
根据集群修改 `scripts/codex_server_slurm.sh` 的分区/时限，并通过 `sbatch` 提供所需 account/QOS。

```bash
bash scripts/codex_server_slurm.sh check
sbatch --partition=YOUR_CPU_PARTITION --account=YOUR_ACCOUNT --qos=YOUR_QOS scripts/codex_server_slurm.sh
tail -f codex_slurm.out vscode_slurm.out
```

无需 account/QOS 的集群可省略对应参数。`check` 只检查本地依赖，不检查集群调度配置。
Tunnel 会优先复用已保存凭据；首次登录时，在浏览器完成 `vscode_slurm.out` 中的 GitHub device login。
打开日志中的 Tunnel URL，在 VS Code 集成终端执行：

```bash
bash ./scripts/connect_codex_backend.sh
```

首次连接可能自动 reload 一次；重复连接同一个后端不会再次 reload。
成功时显示 `CONNECTED`、allocation、后端 PID 和会话计数，随后使用官方 Codex 侧边栏查看和恢复会话。
命令面板中的 **Codex Backend: Show Connection Status** 可核验当前窗口的 allocation、后端 PID 和活跃 relay。
**Codex Backend: Use Local Codex in This Window** 会解除当前窗口绑定；共享入口继续服务其他窗口。

后端按工作目录隔离和发现。可在自己的项目目录中直接调用本仓库的绝对路径连接脚本，不必复制脚本：

```bash
cd /absolute/your-project
bash /absolute/Slurm_agent_backend/scripts/connect_codex_backend.sh
bash /absolute/Slurm_agent_backend/scripts/connect_codex_backend.sh status
```

同一节点上的多个项目窗口可以共享一个后端。官方 CLI override 是应用级设置，
共享 dispatcher 会按实际扩展宿主分别绑定窗口；未绑定的窗口使用正常 CLI。
后端不明确时，使用 `CODEX_BACKEND_JOB=JOB_ID` 指定。`status` 的 `window.verified=true`
表示当前窗口有活跃 relay 证据，`backendAvailable=true` 单独不能证明侧边栏已经连接。

## Bouchet / Grace 兼容入口

原有脚本保留 Bouchet 的 npm CLI 路径（`~/.npm-global/bin/codex`）。
Grace 使用 standalone CLI（`~/.local/bin/codex`）和独立入口；两者都自动检测版本：

```bash
# 先确认目标集群为 Grace；以下入口均使用共享 week CPU 分区。
bash scripts/agent_tmux_server_both_grace.sh check
sbatch scripts/agent_tmux_server_both_grace.sh  # Codex + Claude，共用一个 allocation
# 或只选一个后端（不要为同一项目同时启动 Codex-only 和 both）：
# sbatch scripts/agent_tmux_server_grace.sh
# sbatch scripts/agent_tmux_server_claude_grace.sh
sbatch scripts/vscode_slurm_grace.sh
# 在目标项目的 VS Code Tunnel 集成终端中：
CODEX_BACKEND_JOB=JOB_ID /absolute/Slurm_agent_backend/scripts/connect_codex_backend_grace.sh
CLAUDE_BACKEND_JOB=JOB_ID /absolute/Slurm_agent_backend/scripts/connect_claude_backend_grace.sh
```

Grace 的所有上述作业入口默认使用共享 `week` CPU 分区、1 CPU、7 天、零 GPU；
后端 8 GiB，Tunnel 32 GiB。双后端共享一个 CPU，建议同一时间只运行一个 harness。
不要未经容量核查改投 GPU/group 分区；资源、account/QOS 可通过 `sbatch` 显式覆盖。
Tunnel 和后端允许不同节点，条件是共享私有组件/后端注册目录，并支持具有可信 host key 的 batch-mode SSH。
这些 Grace 作业入口支持从目标项目目录直接提交绝对或相对脚本路径；Slurm spool
运行时从 `scontrol show job` 的 `Command` 恢复源码目录，不再把目标项目当成源码目录。
也可显式设置 `AGENT_BACKEND_SOURCE_ROOT`（兼容 `CODEX_BACKEND_ROOT`）指定仓库，
`AGENT_BACKEND_PROJECT` 指定项目；默认项目是提交目录。`check` 默认检查仓库，
不提交作业，也不验证调度权限或跨节点 SSH。Tunnel 同样支持 `check`。
`VSCODE_BIN` 可覆盖 Grace 的站点 VS Code CLI 路径；Claude 自动查找
`~/.local/bin/claude`，也可用 `CLAUDE_BACKEND_CLI` 指定可执行文件。
Grace 入口不会更改 Bouchet 的无后缀脚本，也不会重启现有后端。

公共组件在 Grace 完整主机名上自动选择 Grace，其余主机保留 Bouchet 默认。
短主机名或自定义安装可显式导出 `CODEX_BACKEND_CLUSTER=bouchet|grace`、
`CODEX_BACKEND_CLI=/absolute/path`；如确需固定版本，可显式设置
`CODEX_BACKEND_CLI_VERSION=0.162.1`（默认不固定，支持有效语义版本）。
Tunnel、后端和连接终端必须采用一致路径配置。Grace 入口会显式设置集群。
Node 22 支持 PATH、`prime-agent-node` 和 `pi-node` 两种用户安装。
连接时核验运行后端的实际版本，而不是要求它等于当前磁盘上的 CLI 版本。

更新连接器后，在执行命令的同一个窗口运行 **Developer: Reload Window** 并重试。
组件路径按真实路径校验，支持 `/home` 与 `/vast` 别名，同时拒绝受管理目录外的组件。

## agent 分区：Tunnel 与后端分开运行

新增的三个 `agent_tmux*` 脚本适用于提供 `agent` CPU 分区的站点。
每个作业请求 1 CPU、8 GiB、7 天、零 GPU；两个作业须分别提交，
不能把第二个脚本作为第一个 `sbatch` 命令的参数：

```bash
bash scripts/agent_tmux.sh check
sbatch scripts/agent_tmux_tunnel.sh
sbatch scripts/agent_tmux_server.sh
```

站点 account/QOS 要求仍通过 `sbatch` 参数提供。同节点直接访问 Unix socket；
不同节点由新版连接器建立经过验证的 SSH Unix socket 转发，具体条件见
[跨节点传输](docs/backend.md)。可用 `CODEX_BACKEND_JOB=SERVER_JOB_ID` 明确选择后端。
从仓库根目录提交，分别查看 `agent_tmux_tunnel_JOB_ID.out` 和
`agent_tmux_server_JOB_ID.out`。Tunnel 详细输出追加到 `vscode_slurm.out`，
后端详细输出同时追加到 `agent_tmux_server.out` 和作业专属日志，启动错误也可直接查看。

进入对应计算节点后，用作业 ID 选择独立 tmux server：

```bash
tmux -L agent-TUNNEL_JOB_ID list-windows -t agent
tmux -L agent-SERVER_JOB_ID list-windows -t agent
tmux -L agent-SERVER_JOB_ID list-windows -t agent \
  -F '#{window_index} #{window_name} -> tmux -L agent-SERVER_JOB_ID attach -t agent:#{window_index}'
tmux -L agent-TUNNEL_JOB_ID attach -t agent:vscode
tmux -L agent-SERVER_JOB_ID attach -t agent:backend
```

Tunnel 有 `vscode` / `admin` 窗口，后端有 `server` / `admin` / `backend` 窗口。
后端退出会结束其 allocation；取消一个作业不等于取消另一个。

### 扩展版本匹配

连接器安装所支持的 `openai.chatgpt@26.51201.41126`，版本不符时重新安装，
不会任意升级后端协议。Codex / Claude helper 的共享 VSIX 打包器使用各自
manifest 声明的真实 API 下限（`^1.95.0`），同步写入两个 manifest，
不读取打包主机的 `code --version`。因此较新客户端或无 GUI 环境打出的包，
也可用于较旧但受支持的服务器；普通 VS Code 1.x 更新无需修改脚本。
官方扩展另有最低要求（该 Codex 版本为 1.96.2）。
Codex 安装器捕获远端报错中的实际服务器版本；受支持版本拒绝旧缓存包时，
自动重打包并重试一次。临时目录加原子替换避免多个窗口并发安装半成品。
低于 API 下限或不受支持的主版本会提示升级客户端或连接器，不降低下限；
网络、权限及第二次安装失败直接报告。不会升级 VS Code、重启后端，
也不保证未来不兼容 API/主版本自动可用。

CLI 显示的已安装版本不一定等于当前窗口内存里已加载的版本。
`Official extension version mismatch` 会报告窗口实际版本及要求版本；
执行 **Developer: Reload Window** 后再次运行连接命令。后端无须重启。

## 终端连接与停止

使用启动日志输出的 socket URL：

```bash
"$HOME/.npm-global/bin/codex" --remote unix://SOCKET_PATH
"$HOME/.npm-global/bin/codex" resume THREAD_ID --remote unix://SOCKET_PATH
scancel JOB_ID
```

关闭客户端只会断开该客户端。allocation 被取消、超时或后端退出时，服务和其 Tunnel 结束。
没有自动续期或跨节点迁移；历史可在新的 allocation 中恢复，正在运行的进程不保证连续恢复。

只需要独立 VS Code Tunnel 时，可单独提交 `scripts/vscode_slurm.sh`，使用相同的站点参数。
该入口不启动 Codex 后端。

## 验证与文档

编译/语法检查和测试在本地运行，不使用 GitHub Actions。先在当前 Python
环境安装 `requirements-dev.txt`，然后执行：

```bash
bash scripts/check_backend.sh
```

在 Slurm 集群上使用 CPU allocation 和站点要求的 Python 环境；检查脚本不提交作业。
也可分步执行：

```bash
npm ci --ignore-scripts --prefix scripts/codex_backend
npm test --prefix scripts/codex_backend
python -m pip install -r requirements-dev.txt
python -m pytest -q tests/python/test_codex_backend.py
find scripts -name '*.sh' -exec bash -n {} \;
```

测试使用临时 socket、模拟 CLI 和独立 tmux server，不提交 Slurm 作业，也不需要真实 Codex 登录。
版本相关夹具需要默认路径上已安装的 Codex CLI（只查询版本）。
Python 测试依赖 `tmux`；安装 npm 依赖后才能执行完整 Node 回归。

- [后端、连接器、存储与生命周期](docs/backend.md)
- [原环境验收与覆盖边界](docs/ACCEPTANCE.md)
- [OpenCode、Pi 和 Claude Code](docs/harnesses.md)
- [性能变化、测量与生效边界](docs/performance.md)

文件系统迁移或项目目录删除后，连接器会忽略启动项目路径已不存在的旧后端注册，
继续发现当前路径上的健康后端；不修改旧注册、不自动提交作业或重启后端。
当前工作目录本身仍必须存在。若没有可达后端，使用正常启动入口创建新的 allocation。

认证、会话、SQLite、socket、扩展安装包及运行日志都保存在用户私有目录或忽略路径中。
Tunnel 凭据以不绑定 hostname 的文件方式保存，目录权限 700、凭据权限 600，以便在不同节点复用。
本仓库不包含认证文件、真实会话记录或研究数据。
