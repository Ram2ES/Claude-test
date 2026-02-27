# CLAUDE.md

This file provides guidance for AI assistants (Claude and others) working in this repository.

## Repository Overview

**Repository**: Ram2ES/Claude-test
**Status**: New repository — no source code has been committed yet.

This file will be updated as the project grows. The sections below establish conventions and workflows that AI assistants must follow from the start.

---

## Project Status

This repository is currently empty. When code is added, this file should be updated to reflect:

- The primary language and framework in use
- The directory structure and its purpose
- How to build, test, and lint the project
- Any domain-specific conventions

---

## Git Workflow

### Branch Naming

All AI-generated work must be done on dedicated branches following this pattern:

```
claude/<short-description>-<session-id>
```

Example: `claude/add-claude-documentation-gx40C`

### Commit Messages

Use clear, imperative-style commit messages:

```
Add initial CLAUDE.md with project conventions
Fix authentication bug in user login flow
Refactor database connection pooling logic
```

- Start with a capital letter
- Use the imperative mood ("Add", not "Added" or "Adds")
- Keep the subject line under 72 characters
- Reference relevant issue numbers where applicable: `Fix login redirect (#42)`

### Push Protocol

Always push using:

```bash
git push -u origin <branch-name>
```

Retry on network failure with exponential backoff: 2s → 4s → 8s → 16s (max 4 retries).

Never push directly to `main` or `master`.

### Pull Request Guidelines

- Title: concise, under 70 characters
- Body: include a summary, test plan, and link to the originating issue if any
- Target branch: `main` (or as specified in the task)

---

## Development Principles

### Code Quality

- Write code that is readable and self-documenting
- Prefer clarity over cleverness
- Keep functions and modules small and focused
- Add comments only where logic is non-obvious — do not add them to self-evident code

### Avoid Over-Engineering

- Only make changes that are directly requested or clearly necessary
- Do not add features, refactor unrelated code, or make unsolicited "improvements"
- Do not create abstractions or utilities for one-time use
- Do not add error handling for scenarios that cannot happen

### Security

- Never commit secrets, credentials, API keys, or tokens
- Validate all user input at system boundaries
- Avoid SQL injection, XSS, command injection, and other OWASP Top 10 vulnerabilities
- Use environment variables or a secrets manager for sensitive configuration

### Backwards Compatibility

- Avoid backwards-compatibility hacks (re-exporting removed types, unused `_var` renames, etc.)
- If something is confirmed unused, delete it completely

---

## Working with This Repository

### Before Making Changes

1. Read the relevant files before editing them — never modify code you have not read
2. Understand the existing patterns before introducing new ones
3. Check for an existing implementation before writing something new

### File Operations

- Prefer editing existing files over creating new ones
- Never create documentation files (`.md`) unless explicitly requested
- Do not create helper utilities or abstractions for operations used only once

### Testing

Once a test suite is established, all changes must:

- Pass all existing tests
- Include new tests for new behaviour where appropriate
- Not reduce existing test coverage

Run tests before committing (command to be added here when test tooling is set up).

### Linting and Formatting

Run the linter and formatter before committing (commands to be added here when tooling is set up). Never skip linting hooks with `--no-verify`.

---

## AI Assistant Conventions

### Scope of Changes

Match the scope of your changes to what was actually requested:

- A bug fix does not warrant cleaning up surrounding code
- A simple feature does not need extra configurability
- Do not add docstrings, comments, or type annotations to code you did not change

### Asking for Clarification

If a request is ambiguous, ask before acting — especially for:

- Destructive operations (deleting files, dropping data, force-pushing)
- Changes that affect shared or production systems
- Architectural decisions with significant trade-offs

### Risky Operations

Always confirm with the user before:

- Deleting files or branches
- Force-pushing (`--force`)
- Hard-resetting (`git reset --hard`)
- Modifying CI/CD pipelines
- Pushing to remote branches other than the designated feature branch

---

## Updating This File

This CLAUDE.md should be updated whenever:

- A new language, framework, or major dependency is added
- A new development tool or workflow is established
- Project-wide conventions change
- New CI/CD steps are introduced

Keep this file accurate and current — it is the primary reference for AI assistants working in this codebase.
