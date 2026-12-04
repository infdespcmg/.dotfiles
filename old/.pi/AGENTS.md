# PROJECT CONTEXT

## CODEGRAPH (MCP)
Structural queries (calls, defs, impact) -> `codegraph_*` tools. Grep only for literal strings/comments.

| Query | Tool |
|-------|------|
| define X / find symbol | search |
| callers of Y | callers |
| callees of Y | callees |
| breaking change of Z | impact |
| signature/source of X | node |
| context for area | context |
| explore unfamiliar module | explore (heavy; use subagent if available) |
| list files | files |
| health check | status |

Trust AST results; no re-verify with grep. Prefer `context` over chaining `search`+`node`. Index lags ~500ms after writes; if missing, ask user to run `codegraph init -i`.

## DEV RULES
Commits: conventional (`<type>: <desc>`). PRs: draft early. Branches: `feat|fix|chore/`.
Match existing lint/format and code style. Add/update tests with each change. Minimize new deps. Comment only non-obvious logic. Update README on feature changes. Keep secrets out of commits.

## DECISION CEREMONY
- Trivial (<20ln, typo, rename): do it.
- Module/schema/auth/breaking: full proposal (Goal, Qs w/defaults, Assumptions, Plan) -> wait.
