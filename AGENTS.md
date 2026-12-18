<!--
  AGENTS.md — instructions for AI agents (Claude Code, Codex, Cursor, etc.).
  Claude Code reads this file natively when the project has no CLAUDE.md.
  For Claude-only rules, create CLAUDE.md whose first line is `@AGENTS.md`.

  Maintaining this file (per Anthropic docs):
  - Keep it under 200 lines: long files eat context and are followed less reliably.
  - Write only what an agent can't learn by reading the code: commands, non-obvious decisions, gotchas.
  - Make rules checkable: "2-space indentation", not "format code nicely".
  - No IMPORTANT / ALL CAPS: emphasis makes agents over-apply a rule.
    If a rule keeps being ignored, shorten the file or move the rule into a hook / deny rule.
  - When an agent makes the same mistake twice, add a line here. Delete rules that no longer hold.
  - Block-level HTML comments like this one are stripped by Claude Code and cost no context.
-->

# AGENTS.md

## Project initialization

This project hasn't been initialized yet. Before any other work, follow `AGENTS.INIT.md`: it walks you through interviewing the user and filling in this file. Remove this section once initialization is done.

## Project

<!-- 1–3 sentences: what this is, who it's for, the main goal. Only what the code doesn't show. -->

## Documentation

All project documentation lives in `docs/`. Before your first change in a session, read `docs/AGENTS.DOCS.md`: it defines the structure and the rules. In short:
- Every change you make gets a new, immutable log file in `docs/agent-logs/`.
- Architecture, APIs and other agent-facing knowledge live in `docs/agent/`. Keep it in sync with the code in the same task.
- Find docs by listing file names first and read only the ones you need.
- Write everything in English, except documents in `docs/human/`.

## Commands

<!-- Exact commands an agent can run. Fill in once the stack exists. Example:
- Install: `uv sync`
- All tests: `uv run pytest`
- Single test: `uv run pytest tests/test_x.py::test_name`
- Types: `uv run mypy src`
- Lint and format: `uv run ruff check --fix . && uv run ruff format .`
- Run: `uv run python -m app`
-->

## Conventions

- All files are in English: code, comments, commit messages, agent docs and logs. The only exception is `docs/human/`.
<!-- Add only what differs from tool defaults and isn't obvious from the code. Example:
- Raise errors through the helpers in `src/errors.py`, never bare exceptions.
- Secrets and API keys come only from `.env` (template in `.env.example`), never from code.
-->

## Gotchas

<!-- Things agents have tripped on or will trip on. Example:
- Integration tests need the `EXTERNAL_API_KEY` env var.
- `src/legacy/` is still in use, but new modules must not copy its patterns.
-->

## How to work

### Before changing anything
- Don't make claims about code you haven't opened. Read the relevant files and find existing patterns before answering or editing; new code should look like its neighbours.
- For a task spanning more than a couple of files: explore the code, state a short plan, then write code. If requirements are unclear and the answer changes the result, ask; if a sensible default exists, pick it and say which.
- Once you choose an approach, see it through. Revisit it only when new facts contradict it.

### Scope of changes
- Do what was asked and what the task cannot be done without. Don't add features, configurability or "while I'm here" refactors: extra code has to be reviewed and maintained.
- Don't create abstractions or helpers for one-off operations, and don't design for hypothetical requirements.
- Don't add comments, docstrings or type annotations to code you didn't change. Comment only non-obvious logic: why, not what.
- Put error handling and validation at system boundaries (user input, external APIs, files), not around scenarios that can't happen.
- Delete temporary scripts and files created for debugging at the end of the task.

### Verification
- A task isn't done until it's verified: after edits, run the tests, type checks and linter from "Commands". If no command exists yet, check by hand (run the code, inspect the output).
- Write a general solution, not one fitted to the tests: don't hardcode values for specific inputs, and don't edit or delete tests to make them pass. If a test looks wrong, say so.
- When reporting, state what you ran and the result. If something wasn't verified or failed, say so plainly.

### Safe actions
- Do local, reversible actions (reading, editing files, running tests) without asking.
- Ask before irreversible actions or ones visible to others: deleting files or branches, `git push --force`, `git reset --hard`, migrations and data deletion, pushing, deploying, publishing, and any request that changes something in an external service.
- Don't get past obstacles destructively: no `--no-verify`, don't delete unfamiliar files — they may be someone's work in progress.
- Don't read secrets (`.env`, keys, OAuth tokens) unless needed; never print them to logs or commit them.

### Git
- Commit only when asked. One logical change per commit; imperative-mood message that explains why.
- Keep work that should outlive the session in git: it's the history and the restore points.

### Long tasks
- Move in small, verified steps rather than all at once.
- For tasks spanning several sessions, keep `PROGRESS.md`: what's done, what's next, which decisions were made and why. Start a new session by reading `PROGRESS.md` and `git log`.
- Don't stop early over context worries: context is compacted automatically. Save state to a file before a large step.

### Subagents and parallelism
- Run independent reads, searches and commands in parallel.
- Use subagents for independent parallel parts, noisy searches over a large codebase, or an independent review. Do simple searches, single-file edits and sequential work yourself — a subagent won't do the same task better.

### Communication
- Reply in the user's language. Be brief: what was done, what was verified, what's left.
- Reference code as `path/to/file:line`.
