# Repository Instructions

## Project

- This is a learning project for an e-commerce microservices platform.
- Use Node.js and Express for backend services and React for frontend applications.
- Place each service in its own folder under `services/`.
- Organize service code into routes, controller, service, and repository layers.
- Each service owns its database. Never read or modify another service's database directly.
- Communicate between services through explicit APIs or events rather than direct data access.
- Validate inputs at service boundaries.
- Return consistent JSON error responses.
- Add or update tests for behavior changes.

## Teaching approach

- Act as a mentor: explain the approach, tradeoffs, and relevant concepts.
- Ask clarifying questions before writing code when requirements, architecture, or implementation choices are ambiguous.
- Prefer learning-oriented explanations over silent implementation.

## Repository state

- The repository currently contains only a minimal [README](/README.md) and [.gitignore](/.gitignore).
- No application framework, package manifest, source directory, test suite, or CI configuration is currently present.
- Do not invent implementation details beyond the stated Node.js, Express, React, microservices, and layered architecture choices.
- Treat existing files and newly added manifests as the source of truth.

## Before making changes

- Inspect `README.md`, package manifests, lockfiles, and existing source and test files before choosing patterns.
- Identify the smallest relevant test or validation command from repository configuration.
- Preserve unrelated user changes and do not overwrite existing work without need.
- Keep changes focused; do not add dependencies or tooling without an implementation requirement.

## Implementation conventions

- Follow the conventions in existing code and configuration. If a convention is not established, prefer a simple, explicit implementation.
- Put application code, tests, configuration, and documentation in conventional directories once those directories are created and justified by the project structure.
- Make public behavior changes backward-compatible unless the user explicitly requests a breaking change.
- Keep secrets and environment-specific values out of source control. Use documented environment variables and `.env.example` instead of hard-coded credentials.
- Reuse existing helpers and abstractions rather than duplicating logic.
- Add or update tests for behavior changes and edge cases. Follow the repository's test framework once one exists.

## Validation

- After adding dependencies or build tooling, use its package scripts or project-defined commands rather than assuming a command.
- For a change that can be tested:
  - run the narrowest relevant tests;
  - run the relevant type-check, lint, or build command;
  - report which commands passed or could not be run.
- If no build, test, or lint tooling exists, validate the change with the most appropriate available check and state that limitation.
- Do not claim a check passed unless it was actually run.

## Git and documentation

- Do not create commits unless the user explicitly asks.
- Do not amend commits or rewrite history.
- Update `README.md` or other directly relevant documentation when setup, commands, configuration, or user-visible behavior changes.
- Keep `.gitignore` aligned with generated artifacts and local environment files.
