# AGENTS.md

> Canonical project instructions for all AI coding assistants and harnesses.

## Project Overview

- **Purpose**: <!-- Describe the project purpose here -->
- **Tech Stack**: <!-- List languages, frameworks, and key dependencies -->
- **Repository Layout**: <!-- Summarize key directories -->

## Build, Test, and Lint Commands

```bash
# Install dependencies
# <command>

# Run tests
# <command>

# Run linter / formatter
# <command>
```

## Coding Conventions

- Keep changes focused, minimal, and well-tested.
- Follow the existing code style, naming conventions, and directory structure.
- Preserve existing comments and documentation unless directly updating the documented behavior.
- Never commit secrets, API keys, or credentials.

## Agent Guidelines

- Read relevant files before proposing or making edits.
- Run tests and linters after making changes to verify correctness.
- Prefer modular, reusable skills in `.agents/skills/` for repeatable workflows.
- For complex or multi-step tasks, use the `agentic-loop` skill (`.agents/skills/agentic-loop/SKILL.md`).
