# dorokuma.github.io

[`dorokuma`](https://github.com/dorokuma) 的静态 GitHub Pages 引导站点，负责提供个人主页自动跳转，以及 [herdr-magpie](https://github.com/dorokuma/herdr-magpie) 与 [Loupe](https://github.com/dorokuma/loupe) 的跨平台 `releases/latest` 一键安装短链入口。

[短链路由对照](#短链路由对照表) · [使用示例](#使用示例) · [目录结构](#目录结构) · [维护约束](#维护约束)

[English](README.md) · 简体中文

## 短链路由对照表

所有安装短链均固定转发至对应上游仓库的 GitHub `releases/latest` 安装脚本资产，发版后无需更新站点即可自动指向最新正式版本：

| 站点路径 | 适用平台与终端 | 对应项目 | 上游 `releases/latest` 目标地址 |
| --- | --- | --- | --- |
| `/` (`index.html`) | 浏览器访问 | GitHub 主页 | 通过 `meta http-equiv="refresh"` 与 `canonical` 标签跳转至 `https://github.com/dorokuma` |
| `/hm` | macOS 与 Linux (`bash`) | `dorokuma/herdr-magpie` | `https://github.com/dorokuma/herdr-magpie/releases/latest/download/install.sh` |
| `/hm.ps1` | Windows (`PowerShell`) | `dorokuma/herdr-magpie` | `https://github.com/dorokuma/herdr-magpie/releases/latest/download/install.ps1` |
| `/loupe` | macOS 与 Linux (`bash`) | `dorokuma/loupe` | `https://github.com/dorokuma/loupe/releases/latest/download/install.sh` |
| `/loupe.ps1` | Windows (`PowerShell`) | `dorokuma/loupe` | `https://github.com/dorokuma/loupe/releases/latest/download/install.ps1` |

仓库根目录放置空文件 `.nojekyll` 以禁用 GitHub Pages 的 Jekyll 构建流程，确保无扩展名的 POSIX 脚本（`hm` 与 `loupe`）按原始纯文本静态分发。

## 使用示例

### 安装 `herdr-magpie`

**macOS / Linux**：

```bash
curl -fsSL https://dorokuma.github.io/hm | bash
```

**Windows**（Windows 原生 PowerShell）：

```powershell
irm https://dorokuma.github.io/hm.ps1 | iex
```

### 安装 `Loupe`

**macOS / Linux**：

```bash
curl -fsSL https://dorokuma.github.io/loupe | bash
```

**Windows**（Windows 原生 PowerShell）：

```powershell
irm https://dorokuma.github.io/loupe.ps1 | iex
```

Windows 下也可通过环境变量结合 `/loupe.ps1` 短链执行卸载：

```powershell
$env:LOUPE_UNINSTALL=1; irm https://dorokuma.github.io/loupe.ps1 | iex
```

### 执行前审阅跳板脚本

每个短链文件均为 2 至 3 行极简纯文本转发脚本，可在执行前直接查看原始内容：

```bash
curl -fsSL https://dorokuma.github.io/hm
curl -fsSL https://dorokuma.github.io/loupe
```

## 目录结构

```text
dorokuma.github.io/
├── .nojekyll        # 禁用 Jekyll 构建，保证无扩展名脚本原样静态托管
├── index.html       # 站点根主页，自动跳转至 https://github.com/dorokuma
├── hm               # dorokuma/herdr-magpie 的 POSIX bash 安装短链脚本
├── hm.ps1           # dorokuma/herdr-magpie 的 PowerShell 安装短链脚本
├── loupe            # dorokuma/loupe 的 POSIX bash 安装短链脚本
├── loupe.ps1        # dorokuma/loupe 的 PowerShell 安装短链脚本
├── AGENTS.md        # 仓库工程规范与维护约束
├── README.md        # 英文项目说明文档
└── README.zh-CN.md  # 简体中文项目说明文档
```

## 维护约束

1. **禁止硬编码版本号**：所有短链跳板与说明文档必须固定指向 GitHub `releases/latest/download/install.sh` 或 `install.ps1`，严禁写入具体发布版本号。
2. **保持极简转发契约**：POSIX 脚本须保留 `set -euo pipefail`，PowerShell 脚本须保留 `$ErrorActionPreference = 'Stop'`。其中 `/hm` 与 `/hm.ps1` 受 `herdr-magpie` 线上发布验收测试（`tests/live/published.test.mjs`）严格校验，不得掺入额外语句。
3. **语法与洁净度校验**：修改 `hm` 或 `loupe` 后必须运行语法检查并确保零报错：

```bash
bash -n hm && bash -n loupe
```

4. **安全红线**：保留根目录 `.nojekyll`，严禁写入任何密钥凭据、Token 或私有地址，严禁提交 `*.bak*` 备份文件。
