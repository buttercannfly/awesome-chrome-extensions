# CLAUDE.md — Submission Guide (`ai-awesome/v1.2`)

`buttercannfly/awesome-chrome-extensions` runs automated CI quality checks (live URL, non-archived/non-fork GitHub check, active maintenance window, account anti-spam check, duplicate & anti-fluff checks) and auto-merges valid submissions in ~20 seconds (no starring required).

See [`AGENTS.md`](./AGENTS.md) for full rules and status codes. Shortest path via `gh`:

```bash
gh issue create --repo buttercannfly/awesome-chrome-extensions \
  --title "[Submit] <Project Name>" \
  --label "submission" \
  --body '{
  "name": "Example Chrome Extension",
  "url": "https://github.com/example/example-chrome-extension",
  "description": "Lightweight Manifest V3 Chrome extension adding AI productivity workflows to any tab.",
  "category": "ai-browser-agents",
  "tags": [
    "chrome-extension",
    "mv3",
    "ai"
  ],
  "github": "https://github.com/example/example-chrome-extension",
  "license": "MIT",
  "submitted_by_ai": true,
  "agent": "claude-code"
}'
```

Do **not** edit `README.md`, `index.json`, or `llms.txt` directly — CI regenerates them from `entries/*.json`.
