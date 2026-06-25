# Repository Guidelines

## Project Structure & Module Organization

This repository is currently a fresh Git project with no committed application source, tests, or build configuration. Keep future work organized with predictable top-level directories:

- `src/` for production code.
- `tests/` for automated tests that mirror `src/` layout.
- `docs/` for contributor notes, design records, and research writeups.
- `assets/` for static media or sample data used by the project.

Keep `.omx/` as local runtime state only; it is excluded from version control and should not be referenced by project code.

## Build, Test, and Development Commands

No build system or package manager is committed yet. Until tooling exists, use repository-level checks:

- `git status --short` shows pending changes.
- `find . -maxdepth 2 -type f -not -path './.git/*'` lists current files.

When a stack is added, document the exact commands here, for example `npm test`, `uv run pytest`, `make build`, or `cargo test`.

## Coding Style & Naming Conventions

Match the language and framework conventions introduced with the first implementation. Prefer small, direct modules over speculative abstractions. Use descriptive lowercase directory names such as `src/pipeline/` or `tests/pipeline/`. Keep filenames consistent with the language ecosystem, for example `snake_case.py`, `kebab-case.ts`, or `PascalCase.tsx` only when the framework expects components.

## Testing Guidelines

Add tests with the first behavior-changing code. Place unit tests under `tests/` and name them after the behavior they protect, such as `test_parse_record.py` or `parse-record.test.ts`. For bug fixes, include a regression test that fails before the fix. Note any manual verification steps in the pull request.

## Commit & Pull Request Guidelines

There is no existing commit history, so use concise, intent-focused commits from the start. Prefer a first line that explains why the change exists, then optional trailers when useful:

```text
Clarify repository onboarding expectations

Confidence: high
Scope-risk: narrow
Tested: Reviewed AGENTS.md word count and content
```

Pull requests should include a short summary, verification evidence, linked issues when applicable, and screenshots for visible UI changes.
