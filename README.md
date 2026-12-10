# dorokuma.github.io

Static GitHub Pages gateway for [`dorokuma`](https://github.com/dorokuma), providing the root profile redirect and stable, version-agnostic bootstrap installer endpoints for [herdr-magpie](https://github.com/dorokuma/herdr-magpie) and [Loupe](https://github.com/dorokuma/loupe).

[Routes](#endpoint-routes) · [Usage](#usage) · [Repository Layout](#repository-layout) · [Maintenance Constraints](#maintenance-constraints)

English · [简体中文](README.zh-CN.md)

## Endpoint Routes

Every installer endpoint resolves the upstream repository's `releases/latest` asset dynamically so install commands stay permanent across releases without pinning version numbers:

| Path | Target Environment | Upstream Target |
| --- | --- | --- |
| `/` (`index.html`) | Web Browser | Redirects (`meta http-equiv="refresh"` + canonical link) to `https://github.com/dorokuma` |
| `/hm` | macOS & Linux (`bash`) | `https://github.com/dorokuma/herdr-magpie/releases/latest/download/install.sh` |
| `/hm.ps1` | Windows (`PowerShell`) | `https://github.com/dorokuma/herdr-magpie/releases/latest/download/install.ps1` |
| `/loupe` | macOS & Linux (`bash`) | `https://github.com/dorokuma/loupe/releases/latest/download/install.sh` |
| `/loupe.ps1` | Windows (`PowerShell`) | `https://github.com/dorokuma/loupe/releases/latest/download/install.ps1` |

`.nojekyll` disables GitHub Pages Jekyll builds so extensionless POSIX bootstrap scripts (`hm` and `loupe`) are served verbatim as static files.

## Usage

### Install `herdr-magpie`

**macOS / Linux**:

```bash
curl -fsSL https://dorokuma.github.io/hm | bash
```

**Windows** (native Windows PowerShell):

```powershell
irm https://dorokuma.github.io/hm.ps1 | iex
```

### Install `Loupe`

**macOS / Linux**:

```bash
curl -fsSL https://dorokuma.github.io/loupe | bash
```

**Windows** (native Windows PowerShell):

```powershell
irm https://dorokuma.github.io/loupe.ps1 | iex
```

To uninstall `Loupe` on Windows via the PowerShell bootstrap endpoint:

```powershell
$env:LOUPE_UNINSTALL=1; irm https://dorokuma.github.io/loupe.ps1 | iex
```

### Inspect Bootstrap Scripts Before Running

Each bootstrap script is a 2-to-3-line plain-text forwarder that you can inspect directly before piping to a shell:

```bash
curl -fsSL https://dorokuma.github.io/hm
curl -fsSL https://dorokuma.github.io/loupe
```

## Repository Layout

```text
dorokuma.github.io/
├── .nojekyll        # Disables Jekyll processing for extensionless scripts
├── index.html       # Root HTML redirect to https://github.com/dorokuma
├── hm               # POSIX bash bootstrap forwarder for dorokuma/herdr-magpie
├── hm.ps1           # PowerShell bootstrap forwarder for dorokuma/herdr-magpie
├── loupe            # POSIX bash bootstrap forwarder for dorokuma/loupe
├── loupe.ps1        # PowerShell bootstrap forwarder for dorokuma/loupe
├── AGENTS.md        # Repository maintenance rules and verification checks
├── README.md        # English documentation
└── README.zh-CN.md  # Simplified Chinese documentation
```

## Maintenance Constraints

1. **Always target `releases/latest`**: Bootstrap scripts and documentation must point exclusively to `releases/latest/download/install.sh` or `releases/latest/download/install.ps1`. Never hardcode specific release version tags.
2. **Preserve minimal hand-off templates**: Keep POSIX scripts under `set -euo pipefail` and PowerShell scripts under `$ErrorActionPreference = 'Stop'`. Note that `herdr-magpie`'s post-publish verification suite (`tests/live/published.test.mjs`) audits `/hm` and `/hm.ps1` byte-for-byte against the minimal single-hop redirect template.
3. **Syntax & hygiene verification**: Validate POSIX forwarders after any edit with:

```bash
bash -n hm && bash -n loupe
```

4. **Static-site safety**: Keep `.nojekyll` present at the repository root, and never commit credentials, tokens, private endpoints, or `*.bak*` backup files.
