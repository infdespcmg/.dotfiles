# AGENTS.md

## Layout
- The only extension lives in `.pi/agent/extensions/web-search`; `index.ts` is its entrypoint and entire implementation.
- Installation symlinks that directory to `~/.pi/agent/extensions/web-search`, so the installed extension and this working tree are the same files. Follow the README rather than replacing an existing link.
- pi loads the TypeScript directly and supplies `@earendil-works/*` and `typebox` at runtime; they are intentionally absent from `package.json`. `turndown` is the only declared dependency.
- Run `npm install --omit=dev` from the extension directory. Root `.gitignore` excludes the resulting `node_modules/` and any `secrets.env`; keep both out of commits.

## Change constraints
- Preserve `webfetch`'s anti-SSRF validation on the initial URL and every redirect, including private/loopback/metadata IP rejection, redirect and response-size limits, and timeouts.
- Keep `EXA_API_KEY` in `x-api-key` and `PARALLEL_API_KEY` in the Bearer authorization header, never in URLs.
- Update `README.md` when changing installation, provider selection, environment variables, or user-visible tool behavior.

## Verification
- There is no build, test, lint, typecheck, or CI configuration. Validate changes with focused runtime checks through pi and report exactly what was exercised; no repository test command exists.
- Read the manual redirect, body-limit, HTML conversion, and provider-selection paths after editing them: their behavior is spread across `index.ts`, not isolated in separate modules.
