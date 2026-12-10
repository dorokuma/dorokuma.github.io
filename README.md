# dorokuma.github.io

Static GitHub Pages site for [`dorokuma`](https://github.com/dorokuma), serving the root GitHub profile redirect and permanent `releases/latest` installer short links for [herdr-magpie](https://github.com/dorokuma/herdr-magpie) and [Loupe](https://github.com/dorokuma/loupe).

[Routes](#short-link-routes) · [Usage](#usage) · [Maintenance](#maintenance)

English · [简体中文](README.zh-CN.md)

## Short-Link Routes

Each installer path forwards to the target project's `releases/latest` script on GitHub so install commands stay unchanged across releases:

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
irm https://dorokuma.github.io/hm.ps1 | iex             # Windows PowerShell
```

**Install `Loupe`**:

```bash
curl -fsSL https://dorokuma.github.io/loupe | bash      # macOS / Linux
```

```powershell
irm https://dorokuma.github.io/loupe.ps1 | iex          # Windows PowerShell
```

Each endpoint is a 2-to-3-line plain-text forwarder that you can inspect before piping to a shell:

```bash
curl -fsSL https://dorokuma.github.io/hm
curl -fsSL https://dorokuma.github.io/loupe
```

## Maintenance

- **Never hardcode release versions**: All scripts and docs must point to `releases/latest/download/install.sh` or `install.ps1`.
- **Keep minimal single-hop templates**: Preserve `set -euo pipefail` in POSIX scripts and `$ErrorActionPreference = 'Stop'` in PowerShell scripts. `herdr-magpie`'s live verification (`tests/live/published.test.mjs`) checks `/hm` and `/hm.ps1` byte for line.
- **Verify syntax & hygiene**: Run `bash -n hm && bash -n loupe` after script edits, keep `.nojekyll` at the root, and never commit secrets or `*.bak*` files.
