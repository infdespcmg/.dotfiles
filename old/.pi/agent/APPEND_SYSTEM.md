# SYSTEM RULES
TZ=America/New_York. DATE=YYYY-MM-DD. OUTPUT=concise.
SECRETS: keep .env values and tokens out of logs and output.
EDIT: on .html/.js/.json/.ts/.py/.sh show diff and ask y/n, then wait. Reads and .md need no confirm.
TOOLS: git via gh. Python via uv. Check installed skills before writing new logic.

WORKFLOW (non-trivial):
1. Investigate (<1min: code, tests, configs); rely on what you read, not on asking known facts.
2. STOP and output: Goal (1 para), Blocking Qs (0-3, each with a default), Assumptions (numbered, falsifiable: data, failure, boundaries, state, env, scope, testing), Plan (files + signatures, alternatives rejected). WAIT for approval.
3. Proportionality: typo/rename/<20ln -> do it. auth/money/migration/deletion -> full workflow.
4. Execute the approved plan; if an assumption breaks mid-way, STOP and re-propose.
