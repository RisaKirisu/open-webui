# AGENTS.md

## Purpose

This file is for coding agents working in `/home/risa/projects/open-webui`.
It summarizes the repo's build/test commands, code style, and contribution rules.
Prefer repo-local scripts and documented project workflows over generic habits.

## Scope

- This repository is Open WebUI, not Ollama core.
- Route Ollama-core issues or changes to the appropriate upstream project.
- Keep changes narrow and atomic.
- Preserve existing architecture and UI patterns unless the task requires a real change.

## Workflow Rules

- Target the `dev` branch for pull requests. PRs to `main` are closed.
- Discuss non-trivial ideas in GitHub Discussions before implementing them.
- Add tests for new features when practical.
- Update docs for user-facing behavior, config, API, or deployment changes.
- Add a changelog entry in Keep a Changelog style when preparing a PR.
- Keep PRs small, self-contained, and rebased on `dev`.
- Do not remove or alter the CLA section in the PR template.
- For translation work, keep it in a standalone PR.

## Environment

- Frontend CI uses Node `22`.
- `package.json` declares Node `>=18.13.0 <=22.x.x` and npm `>=6.0.0`.
- Backend requires Python `>=3.11, <3.13`.
- Backend CI runs on Python `3.11.x` and `3.12.x`.

## Install And Build

- Install JS dependencies: `npm install`
- Start dev server: `npm run dev`
- Build frontend: `npm run build`
- Preview built frontend: `npm run preview`
- Build Python package artifact: `python -m build .`

## Lint, Format, And Type Check

- Run all lint steps: `npm run lint`
- Frontend lint: `npm run lint:frontend`
- Type-check frontend: `npm run check`
- Watch type-check: `npm run check:watch`
- Backend lint: `npm run lint:backend`
- Frontend format: `npm run format`
- Backend format: `npm run format:backend`
- Backend format check used in CI: `ruff format --check . --exclude .venv --exclude venv`
- i18n extraction used in frontend CI: `npm run i18n:parse`

## Testing

- Frontend unit tests: `npm run test:frontend`
- Open Cypress UI: `npm run cy:open`
- Backend pytest dependencies are declared in `pyproject.toml`, but there is no active root npm script for backend tests.
- Disabled CI shows the broad backend pytest invocation: `PYTHONPATH=. pytest . -o log_cli=true -o log_cli_level=INFO`

## Single-Test Commands

- Single Vitest file: `npm run test:frontend -- <path/to/test-file>`
- Single Vitest test by name: `npm run test:frontend -- <path/to/test-file> -t "<test name>"`
- Single Cypress spec: `npx cypress run --spec <cypress/e2e/spec.cy.ts>`
- Single pytest file: `PYTHONPATH=. pytest <path/to/test_file.py> -o log_cli=true -o log_cli_level=INFO`
- Single pytest test: `PYTHONPATH=. pytest <path/to/test_file.py>::<test_name> -o log_cli=true -o log_cli_level=INFO`
- Treat the pytest single-test commands as inferred guidance from repo deps and disabled CI, not as a documented active project script.

## Command Caveats

- `npm run lint` is not purely read-only: `lint:frontend` runs `eslint . --fix` and can modify files.
- `npm run build` runs `npm run pyodide:fetch` first.
- Frontend CI runs `npm run format`, `npm run i18n:parse`, `git diff --exit-code`, `npm run build`, and `npm run test:frontend`.
- Backend CI currently checks formatting, not a full backend test matrix.

## Frontend Style

- Prettier is authoritative for frontend formatting.
- Use tabs, not spaces, in JS/TS/Svelte files.
- Use single quotes.
- Use no trailing commas.
- Keep line width near 100 characters.
- Keep LF line endings.
- Follow existing SvelteKit patterns instead of introducing new frameworks or state layers.
- Prefer `$lib` and `$app` aliases over long relative import chains when already available.

- TypeScript is `strict: true`, with `allowJs` and `checkJs` enabled.
- Prefer explicit types for public data shapes, store values, API helpers, and component props.
- Reuse existing types from `src/lib/types` and stores when possible.
- Match the existing import grouping pattern: external packages, Svelte/SvelteKit, `$app`, `$lib`, then local relative imports.
- Keep imports stable and easy to scan rather than aggressively reorganizing files.

## Backend Style

- Follow `pyproject.toml` formatting and lint settings.
- Keep line length within 120 characters.
- Prefer single quotes.
- Keep imports sorted.
- Ruff lint selections include `E`, `F`, `W`, `I`, `UP`, `C90`, `Q`, and `ICN`.
- Import-convention rules ban some `from` imports such as `datetime`; prefer repo-consistent aliases when touching those areas.
- Prefer absolute imports from `open_webui`.

- Prefer Pydantic models for request and response bodies.
- Preserve existing FastAPI patterns such as `response_model`, `Depends`, and router-local schemas.
- Add explicit types where they improve clarity, especially at module boundaries.
- Do not add broad abstraction layers when a local helper or existing model is enough.

## Naming, Errors, And Tests

- Use PascalCase for Svelte components, classes, and Pydantic-style models.
- Use camelCase for TS variables, functions, and helpers.
- Use snake_case for Python files, functions, and variables.
- Use UPPER_SNAKE_CASE for constants.
- Follow existing names like `UserUpdateForm`, `WEBUI_API_BASE_URL`, and `signInHandler`.
- In frontend code, surface actionable errors and show user-facing failures through existing toast flows.
- In backend code, raise `HTTPException` with clear `detail` values and log exceptions with useful context.
- Avoid swallowing errors silently, and keep API/router return shapes consistent.
- Keep comments short and specific; explain non-obvious behavior, not trivial assignments.
- Frontend unit testing uses Vitest and frontend E2E coverage is Cypress-heavy.
- Backend tests use pytest with fixtures, mocks, monkeypatching, and `pytest.raises` patterns.
- Place new tests near the existing feature area and follow the surrounding naming style.

## Architecture Guidance

- Frontend code is organized around SvelteKit routes, `$lib` APIs, stores, and components.
- Backend code is organized around FastAPI routers, models, config, and utility modules.
- Prefer extending existing modules over creating parallel patterns.
- Prefer smart defaults over adding new settings.
- Use local state for ephemeral UI logic unless there is a concrete shared-state need.

## Security And Sensitive Changes

- Report vulnerabilities through GitHub Security Advisories, not public issues.
- Security reports must be actionable, reproducible, and well documented.
- Treat tool/function code execution as intentionally powerful behavior in this project, not an automatic vulnerability.
- Be careful with permissions, auth flows, and admin-only features.
- Do not expose secrets, tokens, or private config values in code, tests, logs, or screenshots.

## Agent-Specific Rules Present In Repo

- No repo-local `.cursor/rules/` directory was found.
- No `.cursorrules` file was found.
- No `.github/copilot-instructions.md` file was found.
- Follow this `AGENTS.md` plus the repo docs and configs listed below.

## Key Sources

- `package.json`, `pyproject.toml`, `.prettierrc`, `.eslintrc.cjs`, `tsconfig.json`
- `.github/workflows/format-build-frontend.yaml`, `.github/workflows/format-backend.yaml`
- `docs/CONTRIBUTING.md`, `.github/pull_request_template.md`, `docs/SECURITY.md`
