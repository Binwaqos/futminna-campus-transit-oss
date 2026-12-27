# Contributing to futminna-campus-transit-oss

Thank you for contributing! By participating in this project, you agree to abide by our [Code of Conduct](./CODE_OF_CONDUCT.md).

## 1. How to Contribute
1. Fork this repository and clone it locally.
2. Create a new branch from `main` using our branch naming rules below.
3. Make small, focused changes and commit using Conventional Commits.
4. Push your branch and open a Pull Request (PR) targeting `main`.

## 2. Branch Naming Convention
Use lowercase, hyphen-separated names with a clear prefix:
- `feat/<short-description>` — New features (e.g., `feat/shuttle-eta-endpoint`)
- `fix/<short-description>` — Bug fixes (e.g., `fix/gps-timeout-error`)
- `docs/<short-description>` — Documentation updates (e.g., `docs/api-setup-guide`)
- `chore/<short-description>` — Tooling, configs, or maintenance (e.g., `chore/lint-config`)
- `refactor/<short-description>` — Code restructuring with no behavior change
- `test/<short-description>` — Adding or updating tests

## 3. Conventional Commits
All commit messages must follow the format:
`<type>(<optional-scope>): <short imperative description>`

**Allowed types:** `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `ci`

**Examples:**
- `feat(api): add GET /shuttles/live endpoint`
- `fix(mobile): handle offline cache fallback`
- `docs: clarify branch naming rules`

## 4. Pull Request (PR) Criteria
Before a PR is merged, it must meet these checks:
- **Linked Issue:** Reference the issue being addressed (e.g., `Closes #12`).
- **Clear Description:** Explain what changed, why, and how to test it (attach screenshots for UI changes).
- **Atomic Commits:** Keep commits clean and focused on one logical change.
- **Checks Passing:** All tests, linters, and CI checks pass with zero errors.
- **Code Review:** At least **1 approving review** from a maintainer (with no unresolved change requests).
- **License Compliance:** Confirm any new dependencies are license-compatible with `AGPL-3.0-only` (include SPDX identifiers where appropriate).
