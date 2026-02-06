# CLAUDE.md

## Project Overview

**Repository:** `contacts`
**Status:** New/empty repository — no source code, dependencies, or configuration have been added yet.
**Purpose:** Contacts management application (to be implemented).

## Repository State

This repository is freshly initialized. There are currently:

- No source files
- No package manager configuration (no `package.json`, `requirements.txt`, `go.mod`, etc.)
- No build or CI/CD configuration
- No test infrastructure
- No linting or formatting setup
- No database schema or migrations

## Getting Started

When initializing this project, the following should be set up:

1. **Choose a language/framework** and add the appropriate configuration files
2. **Add a README.md** describing the project's purpose, setup instructions, and usage
3. **Set up a test framework** early — write tests alongside implementation
4. **Configure linting and formatting** tools to maintain code consistency
5. **Add a `.gitignore`** appropriate for the chosen language/framework
6. **Set up CI/CD** for automated testing and deployment

## Conventions for AI Assistants

### General Principles

- Read existing code before proposing changes
- Keep changes minimal and focused on the task at hand
- Do not over-engineer or add speculative features
- Prefer editing existing files over creating new ones
- Do not add comments, docstrings, or type annotations to code you did not change

### Git Workflow

- Use clear, descriptive commit messages
- Commit related changes together in logical units
- Do not commit secrets, credentials, or environment files (`.env`, API keys, etc.)
- Do not force-push or amend commits without explicit permission

### Code Quality

- Avoid introducing security vulnerabilities (injection, XSS, etc.)
- Validate at system boundaries (user input, external APIs), trust internal code
- Write tests for new functionality
- Follow the project's established patterns and naming conventions once they exist

### When the Project Has No Code Yet

- Ask clarifying questions about technology choices before scaffolding
- Propose a minimal viable structure rather than a complex boilerplate
- Document decisions in commit messages and README
