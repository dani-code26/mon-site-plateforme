# CLAUDE.md — AI Assistant Guide for mon-site-plateforme

This file provides guidance for AI assistants (Claude and others) working in this repository. Keep it up to date as the project evolves.

---

## Project Overview

**Name**: mon-site-plateforme
**Description**: A web platform project (currently in initial setup phase).
**Primary Language**: To be determined — no source code exists yet.
**Repository state**: Freshly initialized; only a `README.md` exists as of the latest commit.

---

## Repository Structure

```
mon-site-plateforme/
├── CLAUDE.md        # This file — AI assistant guide
└── README.md        # Project overview
```

As the project grows, update this section to reflect the actual directory layout. A typical web-platform structure might look like:

```
mon-site-plateforme/
├── src/             # Application source code
│   ├── components/  # UI components
│   ├── pages/       # Route-level views
│   ├── api/         # Backend API routes / services
│   ├── lib/         # Shared utilities
│   └── types/       # TypeScript type definitions
├── public/          # Static assets
├── tests/           # Test files (unit, integration, e2e)
├── scripts/         # Automation / build scripts
├── .github/         # CI/CD workflows
├── CLAUDE.md
├── README.md
└── package.json
```

---

## Git Workflow

### Branch naming

| Type        | Pattern                              | Example                          |
|-------------|--------------------------------------|----------------------------------|
| Feature     | `feature/<short-description>`        | `feature/user-auth`              |
| Bug fix     | `fix/<short-description>`            | `fix/login-redirect`             |
| Chore       | `chore/<short-description>`          | `chore/update-deps`              |
| AI sessions | `claude/<session-id>`                | `claude/claude-md-mly8n2nman1l32qs-9NN1F` |

- **Default branch**: `master`
- Never commit directly to `master` for non-trivial changes; open a pull request.
- AI assistants must develop on the branch specified at the top of each session prompt and push only to that branch.

### Commit messages

Use the [Conventional Commits](https://www.conventionalcommits.org/) format:

```
<type>(<scope>): <short summary>

[optional body]

[optional footer(s)]
```

**Types**: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `ci`

**Examples**:
```
feat(auth): add JWT-based login endpoint
fix(ui): correct button alignment on mobile
docs: update README with setup instructions
chore: upgrade ESLint to v9
```

### Push instructions

```bash
git push -u origin <branch-name>
```

- AI assistants: the branch **must** start with `claude/` and end with the matching session ID, or the push will fail with HTTP 403.

---

## Development Setup

> **Note**: No tooling has been configured yet. When you set up the project, document the commands here and remove this note.

### Recommended first steps

1. Choose a tech stack (e.g., Next.js + TypeScript, or a Node/Express API + React frontend).
2. Run the appropriate scaffold command (e.g., `npx create-next-app@latest .`).
3. Install dependencies and commit `package.json` / lock file.
4. Configure linting, formatting, and TypeScript.
5. Update this file with the actual commands below.

### Expected commands (fill in once the stack is chosen)

```bash
# Install dependencies
npm install           # or: pnpm install / yarn

# Run development server
npm run dev

# Run tests
npm test              # or: npm run test:watch

# Lint
npm run lint

# Format
npm run format

# Build for production
npm run build
```

---

## Code Conventions

These conventions apply as soon as source code is added. They serve as defaults until explicit tooling overrides them.

### General

- **Language**: Prefer TypeScript over JavaScript for all new files.
- **Formatting**: Use Prettier defaults (2-space indent, single quotes, trailing commas in multi-line structures).
- **Linting**: Follow ESLint recommended rules; fix all warnings before merging.
- **File naming**: `kebab-case` for files and directories; `PascalCase` for React components and their files.

### TypeScript

- Enable `strict` mode in `tsconfig.json`.
- Avoid `any`; use `unknown` and narrow types explicitly.
- Prefer `interface` for object shapes, `type` for unions and intersections.
- Export types from a dedicated `types/` directory; do not mix type definitions with business logic.

### React / Frontend (if applicable)

- Prefer functional components with hooks over class components.
- Keep components small and single-purpose.
- Co-locate styles with components (CSS Modules or a CSS-in-JS solution).
- Use the `src/` directory as the root; do not scatter files at the repo root.

### API / Backend (if applicable)

- Validate all external inputs at the boundary (request body, query params, headers).
- Never log secrets or personally identifiable information.
- Return consistent error shapes: `{ error: { code, message } }`.
- Use environment variables for all secrets and configuration; document required variables in `.env.example`.

### Testing

- Write tests alongside source code (e.g., `foo.test.ts` next to `foo.ts`).
- Aim for unit tests on pure functions; integration tests on API routes; e2e tests on critical user flows.
- All tests must pass before a pull request can be merged.

---

## Environment Variables

Store secrets in environment variables; never hard-code them.

| Variable       | Description                    | Required |
|----------------|--------------------------------|----------|
| _(none yet)_   | _(add variables as they are created)_ | — |

Create a `.env.example` file at the repo root listing all required variables without values. Never commit `.env` files containing real secrets.

---

## AI Assistant Instructions

When working in this repository, AI assistants should:

1. **Read before writing** — always read existing files before modifying them.
2. **Follow the branch rules** — develop on the designated `claude/<session-id>` branch and push only there.
3. **Keep changes minimal** — only modify what is necessary for the requested task; avoid unsolicited refactors.
4. **Update CLAUDE.md** — if you add tooling, change conventions, or restructure the project, update the relevant section of this file in the same PR.
5. **No secrets in code** — if credentials or tokens are needed, use environment variables and add them to `.env.example`.
6. **Commit frequently** — make small, logical commits with descriptive messages; do not bundle unrelated changes.
7. **Run checks before pushing** — run lint, format, and tests (once they exist) before pushing to remote.
8. **Respect existing conventions** — match the style and patterns already present in the codebase rather than introducing new ones.

---

## Current State & Known Gaps

| Area             | Status                        | Next action                         |
|------------------|-------------------------------|-------------------------------------|
| Tech stack       | Not chosen                    | Decide framework and scaffold        |
| Source code      | None                          | Initial implementation pending       |
| Tests            | None                          | Add after first feature              |
| CI/CD            | Not configured                | Add GitHub Actions workflow          |
| Linting/format   | Not configured                | Add ESLint + Prettier                |
| Environment vars | None defined                  | Add `.env.example` when needed       |
| Documentation    | Minimal (README + CLAUDE.md)  | Expand README once stack is chosen   |

---

*Last updated: 2026-02-22 — initial CLAUDE.md creation on empty repository.*
