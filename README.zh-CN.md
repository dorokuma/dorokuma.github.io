# dorokuma.github.io

[`dorokuma`](https://github.com/dorokuma) 的静态 GitHub Pages 短链站点，提供个人主页自动跳转，以及 [herdr-magpie](https://github.com/dorokuma/herdr-magpie) 和 [Loupe](https://github.com/dorokuma/loupe) 的一键安装短链。

[短链路由](#短链路由) · [使用示例](#使用示例) · [维护说明](#维护说明)

[English](README.md) · 简体中文

## 短链路由

所有安装短链固定指向对应仓库的 GitHub `releases/latest` 安装脚本，上游发版后自动生效，无需修改本站：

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
irm https://dorokuma.github.io/hm.ps1 | iex             # Windows PowerShell
```

**安装 `Loupe`**：

```bash
curl -fsSL https://dorokuma.github.io/loupe | bash      # macOS / Linux
```

```powershell
irm https://dorokuma.github.io/loupe.ps1 | iex          # Windows PowerShell
```

每个短链脚本仅有 2 至 3 行纯文本转发命令，执行前可直接查看脚本内容：

```bash
curl -fsSL https://dorokuma.github.io/hm
curl -fsSL https://dorokuma.github.io/loupe
```

## 维护说明

- **严禁硬编码版本号**：所有跳板脚本与文档必须固定指向 `releases/latest/download/install.sh` 或 `install.ps1`。
- **保持单跳极简模板**：POSIX 脚本保留 `set -euo pipefail`，PowerShell 脚本保留 `$ErrorActionPreference = 'Stop'`。其中 `/hm` 与 `/hm.ps1` 受 `herdr-magpie` 线上发布测试（`tests/live/published.test.mjs`）逐行比对校验，请勿添加额外语句。
- **语法与安全检查**：修改脚本后需运行 `bash -n hm && bash -n loupe` 确认零报错；保留根目录 `.nojekyll`，严禁提交密钥凭据、私有地址或 `*.bak*` 备份文件。
