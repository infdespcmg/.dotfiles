# dotfiles

`.pi/agent/extensions/web-search` — websearch/webfetch tools for pi (port of opencode's tools).

## Installation

The extension is loaded from `~/.pi/agent/extensions/web-search`. Clone the repo and link that path to the copy inside the clone.

### Linux / macOS

```bash
git clone https://github.com/infdespcmg/.dotfiles.git ~/.dotfiles  # skip if already cloned
mkdir -p ~/.pi/agent/extensions
ln -s ~/.dotfiles/.pi/agent/extensions/web-search ~/.pi/agent/extensions/web-search
npm install --omit=dev --prefix ~/.dotfiles/.pi/agent/extensions/web-search
```

### Windows (PowerShell)

```powershell
$repo = Join-Path $HOME ".dotfiles"
$src  = Join-Path $repo ".pi\agent\extensions\web-search"
$dst  = Join-Path $HOME ".pi\agent\extensions\web-search"
if (-not (Test-Path $repo)) { git clone https://github.com/infdespcmg/.dotfiles.git $repo }
New-Item -ItemType Directory -Force -Path (Split-Path $dst) | Out-Null
New-Item -ItemType SymbolicLink -Path $dst -Target $src
npm install --omit=dev --prefix $src
```

Creating a symbolic link needs Developer Mode or an elevated shell. If neither is available, use a junction instead of the `SymbolicLink` line:

```powershell
New-Item -ItemType Junction -Path $dst -Target $src
```

### Backing up an existing install

If `$dst` already exists, move it out of `extensions` first so the link can take its place. These commands never delete anything.

```bash
# Linux / macOS
mv ~/.pi/agent/extensions/web-search ~/.pi/agent/backups/web-search-$(date +%Y%m%d%H%M%S)
```

```powershell
# Windows (PowerShell)
$backup = Join-Path $HOME ".pi\agent\backups\web-search-$(Get-Date -Format yyyyMMddHHmmss)"
New-Item -ItemType Directory -Force -Path (Split-Path $backup) | Out-Null
Move-Item $dst $backup
```

To roll back: remove only the link/junction and restore the backup.

```bash
# Linux / macOS
rm ~/.pi/agent/extensions/web-search
mv ~/.pi/agent/backups/web-search-<timestamp> ~/.pi/agent/extensions/web-search
# Windows (PowerShell)
Remove-Item $dst
Move-Item $backup $dst
```

### Verifying

```bash
# Linux / macOS
readlink -f ~/.pi/agent/extensions/web-search
cmp ~/.dotfiles/.pi/agent/extensions/web-search/index.ts ~/.pi/agent/extensions/web-search/index.ts
# Windows (PowerShell)
Get-Item $dst | Select-Object LinkType, Target
(Get-FileHash (Join-Path $src "index.ts")).Hash -eq (Get-FileHash (Join-Path $dst "index.ts")).Hash
```

One smoke test, then restart any running pi sessions:

```bash
pi -p --verbose --model oneaiapikey/web-search "Search for the official Node.js documentation and return its URL"
```

## Configuration

Optional env: `PI_WEBSEARCH_PROVIDER` (`exa`|`parallel`), `EXA_API_KEY`, `PARALLEL_API_KEY`.

Provider choice order: `PI_WEBSEARCH_PROVIDER` → `PARALLEL_API_KEY` present → `exa`.
`EXA_API_KEY` goes in the `x-api-key` header, never in the URL.

`websearch` keeps Exa/Parallel as the primary provider. If the primary fails with a network/timeout/MCP error or HTTP 401/403/429/5xx, it makes a single fallback to the pi-configured `oneaiapikey/web-search` model, authenticating via the model registry. A 200 with no results, any other HTTP status, and cancellation do **not** trigger the fallback. If that model or its auth is missing, the error reports both the primary failure and the fallback failure. `webfetch` stays direct HTTP and does **not** use `oneaiapikey/web-fetch`.

`webfetch` refuses private/loopback hosts (SSRF guard) and non-text content types.
