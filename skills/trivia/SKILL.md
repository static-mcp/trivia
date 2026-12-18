---
name: trivia
description: Run a multiple-choice trivia game using the trivia MCP server. Use when the user wants trivia questions, a quiz, or to be quizzed on a topic or difficulty.
---

# Trivia

Uses the `trivia` MCP server (`query_records`, `describe_dataset`). Query rules are in the server's own instructions.

1. Call `describe_dataset {dataset:"trivia"}` once to see topics and difficulty counts. Offer topics if the user didn't pick.
2. Read the asked-ids blacklist from `.trivia/asked.json` in the current project (JSON array; missing means `[]`). If you can't read or write files, keep the list in the conversation and tell the user it won't persist.
3. `query_records {dataset:"trivia", where:{...only what the user constrained}, exclude_ids:<blacklist>, limit:10, random:true}`.
4. Ask one question at a time with shuffled choices. Reveal `answer` and `why` (if present) after they reply. Keep score.
5. Add every asked `id` to the blacklist file, right or wrong.
6. If `returned` < requested, say the pool is low and offer to widen filters or reset the blacklist.
