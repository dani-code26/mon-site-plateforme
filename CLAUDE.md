# CLAUDE.md — AI Assistant Guide for mon-site-plateforme

This file provides context and conventions for AI assistants (Claude, Copilot, etc.) working on this repository. Keep it up to date as the project evolves.

---

## Project Overview

**Name:** mon-site-plateforme
**Description:** A web platform project (details to be defined as development progresses).
**Language(s):** To be determined — no stack has been committed yet.
**Repository state as of 2026-02-27:** Freshly initialized. Only a `README.md` exists. All architecture, tooling, and code is yet to be added.

---

## Repository Structure (current)

```
mon-site-plateforme/
├── .git/
├── CLAUDE.md          ← this file
└── README.md
```

Update this section whenever significant directories or files are added.

---

## Git Workflow

### Branches

| Branch | Purpose |
|--------|---------|
| `master` | Stable, deployable code |
| `claude/<session-id>` | AI-driven feature or task branches |

- **Never push directly to `master`** without a pull request.
- AI assistant branches must follow the pattern `claude/<slug>-<session-id>` (e.g., `claude/claude-md-mm51yqxx9a37mgof-eI5zE`).

### Commit conventions

Use the **Conventional Commits** format:

```
<type>(<scope>): <short summary>

[optional body]

[optional footer]
```

**Types:** `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `ci`

Examples:
```
feat(auth): add JWT-based login endpoint
fix(ui): correct button alignment on mobile
docs: update CLAUDE.md with stack details
chore: add ESLint and Prettier configuration
```

- Keep subject lines under 72 characters.
- Write in the **imperative mood** ("add", not "added" or "adds").
- Reference GitHub issues when applicable: `Closes #42`.

### Git push

Always push with tracking:
```bash
git push -u origin <branch-name>
```

---

## Development Setup

> This section will be updated once the technology stack is chosen.

### Prerequisites (placeholder)

- Node.js >= 20 LTS **or** Python >= 3.11, depending on chosen stack.
- A package manager (`npm`, `pnpm`, `yarn`, `pip`, `poetry`, etc.).

### First-time setup (placeholder)

```bash
# Clone
git clone <repo-url>
cd mon-site-plateforme

# Install dependencies (update command once stack is defined)
npm install   # or: pip install -r requirements.txt

# Copy environment variables
cp .env.example .env
# Edit .env with your local values
```

### Running the development server (placeholder)

```bash
npm run dev   # or the equivalent for the chosen stack
```

---

## Environment Variables

> Populate `.env.example` and document variables here once they are defined.

| Variable | Description | Required | Default |
|----------|-------------|----------|---------|
| *(none yet)* | — | — | — |

**Rules:**
- Never commit `.env` files containing real secrets.
- Always keep `.env.example` up to date with dummy/placeholder values.
- `.env` must be listed in `.gitignore`.

---

## Testing

> Update this section once a test framework is chosen.

### Running tests (placeholder)

```bash
npm test          # unit tests
npm run test:e2e  # end-to-end tests
```

**Conventions:**
- All new features must include tests.
- Tests live alongside source files in a `__tests__/` subdirectory **or** in a top-level `tests/` directory (decide and document the choice here once the project structure is established).
- Aim for ≥ 80 % line coverage on business-logic modules.
- Tests must pass before a PR is merged.

---

## Code Style & Linting

> Update once linting/formatting tools are configured.

### Current status

No linter or formatter is configured yet.

### Planned conventions (to confirm)

- **Formatter:** Prettier (JS/TS) or Black (Python)
- **Linter:** ESLint (JS/TS) or Flake8/Ruff (Python)
- **Editor config:** `.editorconfig` for cross-editor consistency (2-space indent for JS/TS, 4-space for Python)

When added, run before committing:
```bash
npm run lint       # report issues
npm run lint:fix   # auto-fix where possible
npm run format     # reformat files
```

---

## CI/CD

> No CI/CD pipeline is configured yet.

When added, document:
- Which CI platform is used (GitHub Actions, GitLab CI, etc.).
- Pipeline stages (lint → test → build → deploy).
- Required secrets and where to set them.
- Deployment targets and environments.

---

## AI Assistant Guidelines

These rules apply whenever Claude (or another AI) makes changes to this repository.

### General principles

1. **Read before writing.** Always read a file before editing it. Understand existing patterns before proposing changes.
2. **Minimal footprint.** Only modify what the task requires. Do not refactor unrelated code, add unsolicited comments, or introduce new abstractions unless explicitly asked.
3. **No speculative features.** Do not add configuration options, error handlers, or future-proofing that the task does not call for.
4. **Security first.** Never introduce command injection, XSS, SQL injection, hardcoded secrets, or other OWASP Top 10 vulnerabilities.
5. **Keep it French-friendly.** The project name is French; user-facing strings, documentation, and comments may be in French or English — match the surrounding context.

### When adding new files

- Check that the file does not already exist.
- Follow the project's directory structure (update this document if you introduce a new top-level directory).
- Add the file to `.gitignore` if it should not be tracked (build artifacts, local config, etc.).

### When updating dependencies

- Pin versions in `package.json` / `requirements.txt` (exact or caret range, no `*` wildcards).
- Run the install command and verify no peer-dependency warnings before committing.
- Update lock files (`package-lock.json`, `yarn.lock`, `poetry.lock`, etc.) in the same commit.

### Pull requests created by AI

- Title: follow Conventional Commits format (`feat: …`, `fix: …`, `docs: …`).
- Body must include: summary of changes, test plan, and a link to the originating issue if applicable.

---

## Decision Log

Record significant architectural or tooling decisions here to provide context for future contributors and AI sessions.

| Date | Decision | Rationale |
|------|----------|-----------|
| 2026-02-27 | Repository initialized | Project kickoff |
| 2026-02-27 | CLAUDE.md created | Establish AI-assistant conventions before development begins |

---

## Useful Commands Reference

> Fill in once the stack is defined.

| Task | Command |
|------|---------|
| Install dependencies | *(TBD)* |
| Start dev server | *(TBD)* |
| Run all tests | *(TBD)* |
| Lint code | *(TBD)* |
| Format code | *(TBD)* |
| Build for production | *(TBD)* |
| Deploy | *(TBD)* |

---

*This file should be updated whenever the project stack, structure, or conventions change.*
