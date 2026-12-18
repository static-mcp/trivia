# static-mcp/trivia

Multiple-choice trivia questions, served read-only to agents through [@static-mcp/server](https://github.com/static-mcp/static-mcp).

**Status: example data.** 848 AI-generated questions across 12 topics. The licence for a larger bank is undecided.

## Use

    { "mcpServers": { "trivia": { "command": "npx", "args": ["-y", "@static-mcp/server", "https://static-mcp.github.io/trivia"] } } }

Then `query_records {dataset:"trivia", where:{topic:["History"], difficulty:"hard"}, exclude_ids:[...], limit:10}`.
The agent skill in `skills/trivia` plays a quiz and keeps the list of asked ids.

## Data

`data/<topic>.jsonl`: first line `{"format":1,"topic":"History"}`, then one question per line (`id`, `question`,
`choices`, `answer`, `why`, `difficulty`, `quality`, `source`). `dataset.json` describes the fields. Pushes to `main`
(and a weekly cron) rebuild and deploy to GitHub Pages.

Preview locally: `npx @static-mcp/server build . --out dist`
