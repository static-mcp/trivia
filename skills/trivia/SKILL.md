---
name: trivia
description: Run a multiple-choice trivia game using the static-mcp "trivia" dataset. Use when the user wants trivia questions, a quiz, or to be quizzed on a topic or difficulty.
---

# Trivia

Requires the trivia MCP server: `npx -y @static-mcp/server https://static-mcp.github.io/trivia` (see README).

1. Call `describe_dataset {dataset:"trivia"}` once to see the topics and difficulty counts.
2. Load the blacklist of already-asked ids from `~/.static-mcp/trivia-asked.json` (a JSON array; treat missing as `[]`).
3. Call `query_records` with `{dataset:"trivia", where:{topic:[...], difficulty:"easy|medium|hard"}, exclude_ids:<blacklist>, limit:10, random:true}`. Omit `where` keys the user didn't constrain. Topic names must match `describe_dataset` exactly.
4. Ask one question at a time, shuffling `choices`. Reveal `answer` and, if present, `why`. Keep score.
5. Append every asked question's `id` to the blacklist file, even if answered wrong.
6. If `returned` is less than requested, tell the user the pool is running low and offer to widen the filters or reset the blacklist.
