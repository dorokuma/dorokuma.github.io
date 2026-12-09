# dorokuma.github.io
档位：L0（静态 GitHub Pages 引导站点）

## 结构与职责
- `index.html` / `.nojekyll`：纯静态引导主页，跳转至 `https://github.com/dorokuma` 并禁用 Jekyll 构建。
- `hm`（POSIX shell）与 `hm.ps1`（PowerShell）：`dorokuma/herdr-magpie` 的一键安装短链跳板，固定指向 GitHub `releases/latest` 下的 `install.sh` 与 `install.ps1`。
- `loupe`（POSIX shell）与 `loupe.ps1`（PowerShell）：`dorokuma/loupe` 的一键安装短链跳板，固定指向 GitHub `releases/latest` 下的 `install.sh` 与 `install.ps1`。

## 约束与校验
- `hm` / `loupe` 改动须运行 `bash -n <脚本>` 校验语法，并保持 `hm` / `hm.ps1` / `loupe` / `loupe.ps1` 跨平台安装兼容。
- 短链目标必须固定指向 GitHub `releases/latest`，严禁硬编码具体版本号。
- 严禁写入任何密钥凭据、Token 或私有地址，严禁提交 `*.bak*` 备份文件。
