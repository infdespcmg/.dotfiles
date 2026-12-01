# dotfiles

## pi extensions

`.pi/agent/extensions/web-search` — websearch/webfetch tools for pi (port of opencode's tools).

Install on a new machine:

```bash
git clone https://github.com/infdespcmg/.dotfiles.git ~/.dotfiles
mkdir -p ~/.pi/agent/extensions
ln -s ~/.dotfiles/.pi/agent/extensions/web-search ~/.pi/agent/extensions/web-search
cd ~/.pi/agent/extensions/web-search && npm install --omit=dev
```

Optional env: `PI_WEBSEARCH_PROVIDER` (`exa`|`parallel`), `EXA_API_KEY`, `PARALLEL_API_KEY`.

Provider choice order: `PI_WEBSEARCH_PROVIDER` → `PARALLEL_API_KEY` present → `exa`.
`EXA_API_KEY` goes in the `x-api-key` header, never in the URL.

`websearch` keeps Exa/Parallel as the primary provider. If the primary fails with a network/timeout/MCP error or HTTP 401/403/429/5xx, it makes a single fallback to the pi-configured `oneaiapikey/web-search` model, authenticating via the model registry. A 200 with no results, any other HTTP status, and cancellation do **not** trigger the fallback. If that model or its auth is missing, the error reports both the primary failure and the fallback failure. `webfetch` stays direct HTTP and does **not** use `oneaiapikey/web-fetch`.

`webfetch` refuses private/loopback hosts (SSRF guard) and non-text content types.
