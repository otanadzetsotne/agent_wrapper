# AGENTS.DOCS.md — documentation rules for agents

These rules define where project knowledge lives and how agents read and write it. The goal is to spend as few tokens as possible: an agent lists file names, picks the relevant ones and reads only those.

## Structure

```
docs/
├── AGENTS.DOCS.md   # this file
├── agent-logs/      # immutable change logs, one file per change
├── agent/           # knowledge for agents: architecture, APIs, data, integrations
└── human/           # guides for people: how to install and use, no technical internals
```

| Directory | Audience | Content | Mutable | Language |
|---|---|---|---|---|
| `agent-logs/` | agents | what an agent changed and why | no, never edit after creation | English |
| `agent/` | agents | current state of the system | yes, keep in sync with code | English |
| `human/` | people | usage guides and instructions | yes | defined separately; ask the user until set |

## Reading docs

1. List the directory first (`ls docs/agent`); choose files by name. Don't read a directory in full.
2. Read the first lines of a file (title and summary) before reading the rest; stop if it's not relevant.
3. For history, list `docs/agent-logs/` — names are sorted by time — and open only the entries that match your task.
4. Docs can be stale. If a doc contradicts the code, the code wins: fix the doc in the same task.

## General rules for every document

- One topic per file. If a file covers two topics, split it.
- Short: aim for under 100 lines; 150 is the hard limit. Over the limit, split by subtopic.
- File names are lowercase kebab-case `.md` and say what's inside, so the name alone tells an agent whether to open it. Good: `payments-api.md`, `image-processing-pipeline.md`. Bad: `notes.md`, `misc.md`, `api.md`, `doc1.md`.
- Every file starts with a `# Title` and a one-line summary of what the file covers.
- Write facts, not prose: lists, tables, short code snippets. No introductions, no filler.
- Don't copy code or what's obvious from it. Link to it as `path/to/file:line` and explain what the code doesn't say: purpose, contracts, decisions, constraints.
- Don't duplicate content between files; link to the other file instead.

## `agent-logs/` — change logs

Every task in which an agent changes files in the repository (code, config, docs) ends with one new log file. A read-only task needs no log.

- Name: `YYYY-MM-DD-HHMM-short-description.md` in local time, e.g. `2026-12-18-2050-add-upload-retry.md`. Get the time with `date '+%Y-%m-%d-%H%M'`. The description is 2–6 kebab-case words naming the change.
- Immutable: never edit, rename or delete an existing log, even to fix a mistake. To correct or revert, write a new log that names the earlier one.
- One change per log. If a task made several unrelated changes, write one log per change.
- Keep it under 40 lines. Use this template:

```markdown
# <What changed, one line>

- Date: YYYY-MM-DD HH:MM
- Request: <what the user asked for, one line>

## Changes
- `path/to/file` — what changed and why

## Verification
- <command run> — <result>, or "not verified: <reason>"

## Notes
- <decisions, follow-ups, known issues; omit the section if empty>
```

## `agent/` — agent knowledge

Describes the system as it is now; history belongs in `agent-logs/`.

- What belongs here: architecture and module boundaries, internal and external APIs (endpoints, contracts, quotas, auth), data formats and schemas, integrations, non-obvious decisions with their reasons, known limitations.
- Name files by subject: `architecture-overview.md`, `<area>-<topic>.md` (e.g. `auth-oauth-flow.md`, `storage-file-layout.md`).
- When your change makes a doc here wrong, update it in the same task and list it in your log. When you add a module, API or integration an agent would need to understand, add or extend a doc.
- Delete docs that describe removed code (record it in the log).

## `human/` — human documentation

For people who use the project, not for developers.

- Content: what the project does, how to install, configure and use it, step-by-step instructions, FAQ, troubleshooting.
- No technical internals: no architecture, code paths, APIs or implementation details — those go in `agent/`.
- Plain language, short steps, one task per file, named by the task: `install-and-setup.md`, `export-a-report.md`.
- Language: not set yet — it is chosen during project initialization (`AGENTS.INIT.md`). Until then, ask the user before writing here.
- Update a guide in the same task when your change alters what a user sees or does.

## Checklist before finishing a task

- [ ] `agent/` docs touched by the change are updated.
- [ ] `human/` guides are updated if user-visible behaviour changed.
- [ ] A new log file is in `agent-logs/`; no existing log was edited.
- [ ] Every new or edited doc follows the naming and length rules.
