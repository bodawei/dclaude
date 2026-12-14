---
name: tech-docs-dclaude
description: dclaude's additions to the tech-docs skill. Use together with tech-docs when writing or reviewing an explanation of how dclaude works, such as how transcript records become turns, calls, costs, and lines on screen.
---

# Technical docs in dclaude

`tech-docs` has the document shapes and the rules for a trace. This skill applies them to dclaude,
where the usual subject is a data path: how Claude Code's transcript records become turns, calls,
costs, and lines on screen.

- Treat each hop as a message in the trace: API to Claude Code, Claude Code to the `.jsonl` file, the
  file to dclaude's parser, the parser to a report.
- For every number, say which side produced it and whether it has been de-duplicated, summed, or
  estimated.
- Name a step by what crosses the hop: "Claude Code → transcript: one `assistant` record per content
  block", not "the parser reads usage". For a file, say what record type is written and how often.

Read `references/transcript-trace.md` before writing about usage or cost. It traces one API response
to one row in the report, and shows why summing transcript records counts the same usage more than
once.

`docs/ARCHITECTURE.md` is the canonical description of the layers; link to it instead of restating
it.
