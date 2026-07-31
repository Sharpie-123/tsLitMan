# AGENTS.md

This file gives AI coding agents the minimum repo-specific context needed to work safely and efficiently.

## Current repository state

- The repository is at an early bootstrap stage.
- There is no application source tree yet.
- There is no configured package manager, linter, formatter, or test runner yet.

## Working expectations

- Keep changes small and directly related to the requested task.
- Do not introduce unrelated refactors.
- Prefer updating documentation when behavior, structure, or workflow changes.
- If adding tooling, document exact install and run commands in `README.md`.

## Validation expectations

- Run existing project checks when available.
- If no checks exist (current state), do manual verification by reviewing changed files for correctness and consistency.

## Common next-step tooling (only when requested)

If a task explicitly asks to bootstrap tooling, prefer standard Node/TypeScript defaults:

- initialize: `npm init -y`
- TypeScript: `npm install --save-dev typescript`
- scripts in `package.json`: `build`, `test`, `lint` (once tools are added)
