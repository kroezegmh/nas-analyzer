# CLAUDE.md — nas-analyzer

This file provides guidance for AI assistants working on this repository.

## Project Overview

**nas-analyzer** is a new project repository. The codebase is currently being bootstrapped — no source code, build configuration, or dependencies exist yet.

## Repository Status

- **State**: Empty / uninitialized (no commits, no source files)
- **Remote**: `origin` → hosted Git repository at `kroezegmh/nas-analyzer`
- **Primary development branch**: `claude/claude-md-mlakqrqsn2vsvrl4-AgLiU`

## Git Configuration

- **Committer**: Claude (`noreply@anthropic.com`)
- **Signing**: GPG signing enabled via SSH key (`/home/claude/.ssh/commit_signing_key.pub`)
- Always push with: `git push -u origin <branch-name>`
- Branch names must start with `claude/` and match the session ID suffix

## Getting Started (for future development)

When bootstrapping this project, consider:

1. **Choose a language/framework** — determine whether this will be a CLI tool, web app, library, etc.
2. **Initialize the project** — add `package.json` (Node.js), `pyproject.toml` (Python), `Cargo.toml` (Rust), or equivalent
3. **Add a `.gitignore`** appropriate for the chosen stack
4. **Set up linting and formatting** early to enforce consistent style
5. **Add tests from the start** — establish test patterns before the codebase grows
6. **Update this file** — once the tech stack and conventions are chosen, update CLAUDE.md with specific build commands, test commands, coding conventions, and architecture notes

## Conventions to Follow

- Keep commits small and focused with clear messages
- Prefer editing existing files over creating new ones
- Do not introduce security vulnerabilities (OWASP top 10)
- Avoid over-engineering; implement only what is needed now
- Update this CLAUDE.md as the project evolves
