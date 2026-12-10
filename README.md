# dorokuma.github.io

Static GitHub Pages site for [`dorokuma`](https://github.com/dorokuma), serving the root GitHub profile redirect and permanent `releases/latest` installer short links for [herdr-magpie](https://github.com/dorokuma/herdr-magpie) and [Loupe](https://github.com/dorokuma/loupe).

[Routes](#short-link-routes) · [Usage](#usage) · [Maintenance](#maintenance)

English · [简体中文](README.zh-CN.md)

## Short-Link Routes

`/` is an HTML page redirect, while the 4 installer short links are statically hosted 2-to-3-line bootstrap scripts that fetch and run each target repository's `releases/latest` install script locally:

| Path | Environment | Target |
| --- | --- | --- |
| `/` (`index.html`) | Browser | Redirects to `https://github.com/dorokuma` |
| `/hm` | macOS / Linux (`bash`) | `https://github.com/dorokuma/herdr-magpie/releases/latest/download/install.sh` |
| `/hm.ps1` | Windows (`PowerShell`) | `https://github.com/dorokuma/herdr-magpie/releases/latest/download/install.ps1` |
| `/loupe` | macOS / Linux (`bash`) | `https://github.com/dorokuma/loupe/releases/latest/download/install.sh` |
| `/loupe.ps1` | Windows (`PowerShell`) | `https://github.com/dorokuma/loupe/releases/latest/download/install.ps1` |

`.nojekyll` disables Jekyll builds so extensionless scripts (`hm` and `loupe`) are served verbatim as plain text.

## Usage

**Install `herdr-magpie`**:

```bash
curl -fsSL https://dorokuma.github.io/hm | bash         # macOS / Linux
```

```powershell
irm https://dorokuma.github.io/hm.ps1 | iex             # Windows PowerShell (native, not WSL)
```

**Install `Loupe`**:

```bash
curl -fsSL https://dorokuma.github.io/loupe | bash      # macOS / Linux
```

```powershell
irm https://dorokuma.github.io/loupe.ps1 | iex          # Windows PowerShell (native, not WSL)
```

Each installer endpoint is a 2-to-3-line plain-text bootstrap script that you can inspect before piping to a shell:

```bash
curl -fsSL https://dorokuma.github.io/hm
curl -fsSL https://dorokuma.github.io/loupe
```

**CLI flags vs. environment variables**: Because the short-link bootstrap scripts pipe directly into `| bash` or `| iex` internally, they **do not forward positional CLI arguments** (for example, passing `--uninstall` to `/loupe` or `--no-switch` to `/hm` runs a normal install instead of uninstalling or skipping layout switching). To pass CLI flags, invoke the GitHub `releases/latest/download/install.sh` URL from the table above directly with `bash -s --`. Environment variables (such as `HERDR_APP_HOME`, `HERDR_MAGPIE_NO_SWITCH=1`, `HERDR_MAGPIE_VERSION`, `LOUPE_VERSION`, and PowerShell `$env:LOUPE_UNINSTALL=1`) take effect directly when used with the short links.

## Maintenance

- **Never hardcode release versions**: All scripts and docs must point to `releases/latest/download/install.sh` or `install.ps1`.
- **Keep minimal single-hop templates**: Preserve `set -euo pipefail` in Bash scripts and `$ErrorActionPreference = 'Stop'` in PowerShell scripts. `herdr-magpie`'s live verification (`tests/live/published.test.mjs`) checks `/hm` and `/hm.ps1` byte for line.
- **Verify syntax & hygiene**: Run `bash -n hm && bash -n loupe` after script edits, keep `.nojekyll` at the root, and never commit secrets or `*.bak*` files.
