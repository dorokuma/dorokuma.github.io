# dorokuma.github.io

[`dorokuma`](https://github.com/dorokuma) 的静态 GitHub Pages 短链站点，提供个人主页自动跳转，以及 [herdr-magpie](https://github.com/dorokuma/herdr-magpie) 和 [Loupe](https://github.com/dorokuma/loupe) 的一键安装短链。

[短链路由](#短链路由) · [使用示例](#使用示例) · [维护说明](#维护说明)

[English](README.md) · 简体中文

## 短链路由

`/` 为 HTML 页面自动跳转，其余 4 条安装短链均为静态托管的 2 至 3 行引导脚本，在本地拉取并执行对应仓库的 `releases/latest` 安装脚本：

| 路径 | 适用环境 | 目标地址 |
| --- | --- | --- |
| `/` (`index.html`) | 浏览器 | 自动跳转至 `https://github.com/dorokuma` |
| `/hm` | macOS / Linux (`bash`) | `https://github.com/dorokuma/herdr-magpie/releases/latest/download/install.sh` |
| `/hm.ps1` | Windows (`PowerShell`) | `https://github.com/dorokuma/herdr-magpie/releases/latest/download/install.ps1` |
| `/loupe` | macOS / Linux (`bash`) | `https://github.com/dorokuma/loupe/releases/latest/download/install.sh` |
| `/loupe.ps1` | Windows (`PowerShell`) | `https://github.com/dorokuma/loupe/releases/latest/download/install.ps1` |

根目录放置 `.nojekyll` 空文件以关闭 Jekyll 构建，确保无扩展名脚本（`hm` 与 `loupe`）按纯文本原样托管。

## 使用示例

**安装 `herdr-magpie`**：

```bash
curl -fsSL https://dorokuma.github.io/hm | bash         # macOS / Linux
```

```powershell
irm https://dorokuma.github.io/hm.ps1 | iex             # Windows PowerShell（原生环境，勿在 WSL 内运行）
```

**安装 `Loupe`**：

```bash
curl -fsSL https://dorokuma.github.io/loupe | bash      # macOS / Linux
```

```powershell
irm https://dorokuma.github.io/loupe.ps1 | iex          # Windows PowerShell（原生环境，勿在 WSL 内运行）
```

每个安装短链仅有 2 至 3 行纯文本引导命令，执行前可直接查看脚本内容：

```bash
curl -fsSL https://dorokuma.github.io/hm
curl -fsSL https://dorokuma.github.io/loupe
```

**命令行参数与环境变量说明**：短链引导脚本内部直接通过管道执行 `| bash` 或 `| iex`，**不会透传位置参数**（例如向 `/loupe` 传 `--uninstall` 或向 `/hm` 传 `--no-switch` 仍会执行普通安装，而非卸载或跳过布局切换）。如需传递命令行参数，请直连上表中的 GitHub `releases/latest/download/install.sh` 地址并配合 `bash -s --` 执行；环境变量（如 `HERDR_APP_HOME`、`HERDR_MAGPIE_NO_SWITCH=1`、`HERDR_MAGPIE_VERSION`、`LOUPE_VERSION` 以及 PowerShell `$env:LOUPE_UNINSTALL=1`）则可直接配合短链生效。

## 维护说明

- **严禁硬编码版本号**：所有跳板脚本与文档必须固定指向 `releases/latest/download/install.sh` 或 `install.ps1`。
- **保持单跳极简模板**：Bash 脚本保留 `set -euo pipefail`，PowerShell 脚本保留 `$ErrorActionPreference = 'Stop'`。其中 `/hm` 与 `/hm.ps1` 受 `herdr-magpie` 线上发布测试（`tests/live/published.test.mjs`）逐行比对校验，请勿添加额外语句。
- **语法与安全检查**：修改脚本后需运行 `bash -n hm && bash -n loupe` 确认零报错；保留根目录 `.nojekyll`，严禁提交密钥凭据、私有地址或 `*.bak*` 备份文件。
