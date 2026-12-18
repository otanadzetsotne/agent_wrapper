# AGENTS.INIT.md — project initialization

This repository was created from a base template. `AGENTS.md` is still generic: its Project, Commands, Conventions and Gotchas sections are empty templates. Your job is to learn the project from the user and the repository, then turn the template into instructions for this specific project.

Run this procedure once, when `AGENTS.md` has an empty Project section or the user asks to initialize the project. Follow `docs/AGENTS.DOCS.md` for every document you write.

## 1. Look before you ask

Read what already exists so you don't ask what the repository answers:
- `ls -la` at the root; `.gitignore`; manifests and configs (`package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, `Dockerfile`, CI files, `.env.example`), `README*`, existing code.
- `git log --oneline -20` if the repository has history.
- Existing docs in `docs/agent/` and `docs/human/`.

Note what you learned and what's still unknown.

## 2. Interview the user

Ask in rounds of at most 5 questions, most important first. For each question, propose a default when you have a sensible one, so the user can just confirm. Skip questions the repository already answered — state your assumption instead. Stop asking once you can fill every section below; don't interrogate for detail that can be decided later.

Cover these topics:

1. **Purpose** — what the project does, for whom, what problem it solves, what "done" looks like for the first version.
2. **Plans** — near-term milestones and features, what's explicitly out of scope, long-term direction.
3. **Stack** — language and version, frameworks, package manager, database and storage, target platform (CLI, web, service, desktop, mobile).
4. **Technical requirements** — performance, scale, budgets and quotas, security and privacy, platforms or versions to support.
5. **Integrations** — external services and APIs, how they authenticate, rate limits, where secrets live.
6. **Workflow** — how to install, run, test, lint, type-check, build and deploy; branching, commit and review rules; CI.
7. **Conventions** — code style beyond tool defaults, project layout, naming, error handling, logging.
8. **Risky actions** — which actions agents must confirm first (deploys, publishing, paid API calls, data deletion, messages to others).
9. **Human docs** — language for `docs/human/` and who reads it.

## 3. Confirm

Before writing, give the user a short summary of what you'll record (a list per `AGENTS.md` section, plus the docs you'll create). Apply corrections, then proceed.

## 4. Update `AGENTS.md`

- **Project**: 1–3 sentences on purpose and audience.
- **Commands**: exact commands for install, run, all tests, a single test, type check, lint/format, build. Only commands that work now; if the stack isn't set up yet, set it up only if the user asked, otherwise leave a note of what's missing.
- **Conventions**: only rules that differ from tool defaults and can't be read from the code. Keep the English-only rule.
- **Gotchas**: known traps (required env vars, quotas, legacy areas).
- **Safe actions**: add the project's risky actions from the interview to the confirm-first list.
- Remove the template comments from the sections you filled, and the "Project initialization" section. Leave the maintenance comment at the top of the file.
- Write only what an agent can't learn from the code; keep the file under 200 lines.

## 5. Set up `.gitignore`

Check it exists; create it if not; add what's missing for this project. Group entries under short `# comments`:
- **Stack**: dependencies, build output, caches and virtual environments for the chosen stack (e.g. `node_modules/`, `dist/`, `.venv/`, `__pycache__/`, `target/`).
- **Secrets**: `.env`, `.env.*`, key and credential files; keep templates tracked with `!.env.example`.
- **OS and editors**: `.DS_Store`, `Thumbs.db`, `*.swp`; `.idea/` and `.vscode/` unless the user wants shared editor settings in git.
- **Local agent files**: `CLAUDE.local.md`, `.claude/settings.local.json`.
- **Project data**: large generated files, local data, logs and media the interview revealed.

Rules:
- Never ignore `AGENTS.md`, `AGENTS.INIT.md` or anything in `docs/`.
- Don't remove or rewrite existing entries without asking; only append.
- If the repository has git, run `git ls-files -ci --exclude-standard` to find tracked files that are now ignored. Report them, especially secrets; don't untrack or delete anything without the user's approval.

## 6. Write the docs

- `docs/agent/project-goals-and-plans.md` — purpose, milestones, out of scope, technical requirements.
- `docs/agent/architecture-overview.md` — only if architecture decisions were made; components, boundaries, data flow, and the reasons behind choices.
- `docs/agent/<integration>-api.md` — one per external integration that has known contracts, quotas or auth details.
- `docs/AGENTS.DOCS.md` — set the language for `docs/human/` and remove the "ask the user" placeholder.
- `docs/human/` — nothing yet unless the user asks; human guides come once there's something to use.
- `README.md` — create or update a short one if the user wants it.

## 7. Finish

1. Verify: every command you wrote in `AGENTS.md` runs (or is marked as not yet available); every doc follows the naming and length rules; with git, `git status --ignored` shows secrets and build artifacts as ignored and the docs as not ignored.
2. Write a log in `docs/agent-logs/` describing the initialization.
3. Report to the user what you recorded and what's still open.
4. Ask the user whether to delete `AGENTS.INIT.md`: it's only needed once, and keeping it costs agents tokens and may trigger a second initialization.
