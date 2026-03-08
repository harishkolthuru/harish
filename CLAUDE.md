# CLAUDE.md

This file provides guidance for AI assistants (Claude and others) working in this repository.

## Repository Overview

**Repository:** harishkolthuru/harish
**Status:** Newly initialized — no application code exists yet.

The repository currently contains only a `README.md`. All architecture, tooling, and conventions below represent the expected baseline and should be updated as the project evolves.

---

## Repository Structure

```
harish/
├── CLAUDE.md        # This file
└── README.md        # Project description
```

As code is added, update this section to reflect the real directory layout.

---

## Git Workflow

### Branches

- `master` — stable, production-ready code
- `claude/<task-id>` — branches created by Claude for specific tasks

### Commit Style

- Write short, imperative commit messages (e.g., `Add login endpoint`, `Fix null check in parser`)
- Keep commits focused; one logical change per commit
- Never amend commits that have already been pushed

### Pushing

Always push with tracking:

```bash
git push -u origin <branch-name>
```

Claude-managed branches must follow the naming pattern `claude/<task-id>` to avoid 403 errors on push.

---

## Development Guidelines

### General Conventions

- Prefer editing existing files over creating new ones
- Keep solutions simple — avoid premature abstraction
- Do not add comments unless the logic is non-obvious
- Do not add error handling for impossible scenarios
- Validate only at system boundaries (user input, external APIs)

### Security

- Never commit secrets, API keys, or credentials
- Sanitize all user-supplied input before use
- Avoid command injection, SQL injection, and XSS patterns
- Follow OWASP Top 10 guidelines

### Code Quality

- Write code that is immediately readable without needing docs
- Delete unused code rather than commenting it out
- Do not leave backwards-compatibility shims for code that has no callers

---

## Adding a Tech Stack

Once a language/framework is chosen, add sections below for:

- **Language & runtime** — version, install instructions
- **Dependencies** — how to install (`npm install`, `pip install -r requirements.txt`, etc.)
- **Build** — how to compile or bundle
- **Run** — how to start the development server
- **Test** — how to run the test suite and where tests live
- **Lint/Format** — commands and config file locations
- **Environment variables** — required vars and where to find an `.env.example`

---

## Working in This Repository

### Before Making Changes

1. Check the current branch: `git status`
2. Pull the latest changes: `git pull origin <branch>`
3. Read any relevant existing files before editing them

### After Making Changes

1. Run tests if a test suite exists
2. Run the linter/formatter if configured
3. Commit with a clear message
4. Push to the appropriate branch

### AI-Specific Notes

- Always read a file before editing it
- Do not create files that aren't strictly necessary
- Do not add features beyond what was requested
- Confirm with the user before taking destructive or irreversible actions (force-push, file deletion, etc.)
- Update this CLAUDE.md whenever the project structure, tooling, or conventions change significantly
