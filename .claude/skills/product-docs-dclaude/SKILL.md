---
name: product-docs-dclaude
description: dclaude's additions to the product-docs skill. Use together with product-docs when creating, revising, or reviewing dclaude's one-pager, PRD, module briefs, or roadmap.
---

# Product docs in dclaude

`product-docs` has the document shapes and the module model. This skill adds what is specific to
dclaude, a command-line tool with no one-pager or PRD yet.

## One-pager

It answers: what changes for the person using Claude Code, and why would they care? Close with how to
get the tool. An option list does not belong in it.

## PRD

Cover these flows:

- The first run: installing, pointing it at `~/.claude/projects`, reading the first report.
- The everyday uses: checking what a session or project cost, exporting CSV, watching `--tail`.
- Setting up and correcting a price file.
- Missing, partial, or malformed input: no transcripts, a line cut off mid-write, an unknown model, a
  bad price file.

In dclaude, sections 9 to 11 of the shared outline become:

- **Output principles and states.** The principles that guide trade-offs, such as never guessing a
  cost and showing `?` instead. Then the states every output must handle: no data, partial data,
  unknown values, and a terminal too narrow for everything.
- **Data and privacy.** What the tool reads, where it lives, and what it must never do with it. Say
  that it reads only local files and writes only to stdout, and what would change that.
- **Non-functional requirements.** Performance on a large `~/.claude/projects`, refresh cost in
  `--tail`, supported Node versions, and platform constraints.

Ask the human about any product decision the documents leave open: a new option, a new column, what a
cost of `?` should mean.

## Modules

| Word           | Meaning in dclaude                                                                      |
| -------------- | --------------------------------------------------------------------------------------- |
| **Capability** | A product outcome, such as "price a turn" or "watch usage live"                         |
| **Module**     | Transcript parsing, pricing, the `--tail` view                                          |
| **File**       | The physical unit that holds a module, such as `lib/present/csv.mjs`                    |
| **Layer**      | Loading, transformation, or presentation; also pure layout vs. terminal I/O in `--tail` |

dclaude departs from the shared advice in one way: its layers are the main axis, because each answers
a different question (what is on disk, what does it add up to, how is it shown). Inside a layer,
modules are split by capability. `docs/ARCHITECTURE.md` has the layers and the rules that keep them
apart.

A module brief here also says:

- which file under `lib/` holds the module, and its layer;
- what it reads (transcripts, the price file, terminal size, the clock) and any state it keeps between
  calls, such as the parse cache `--tail` uses;
- what can fail, and whether the user sees it skipped, shown as `?`, or reported with an exit code;
- for a user-facing module, its options and output format;
- how it behaves at the limits: a huge transcript, a narrow terminal, each `--tail` refresh;
- the fixtures its tests need, so they never read the real `~/.claude`.

Its definition of done includes `README.md` and `--help`. Node's built-ins are the dependency budget.

## Roadmap

The first entries came from a code review on 2026-11-27, not from a PRD. Re-derive them once a PRD
exists. One-session tasks go in `.context/todos.md` or the PR description.
