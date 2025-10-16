# Repository Guidelines

## Project Structure & Module Organization
- Keep Serena configuration in `.serena/`; adjust `project.yml` when language, tooling, or metadata changes.
- Manage specs, prompts, and acceptance criteria under `.sdd/` (e.g., `.sdd/specs/feature-name.md`), and update them with every feature change.
- Add Python source packages in `src/` (for example, `src/spec_driven/__init__.py`) and mirror them with tests in `tests/` to keep behaviour traceable to specs.

## Build, Test, and Development Commands
- `python3 -m venv .venv && source .venv/bin/activate` — create and enter an isolated environment before installing dependencies.
- `pip install -r requirements.txt` — install runtime and test dependencies; commit the lockfile that accompanies this spec-driven workflow.
- `pytest` — execute the test suite; combine with `pytest tests/spec_driven/test_feature.py` to focus on a spec.
- `ruff format && ruff check` — format and lint Python modules; run from the repo root so config in `pyproject.toml` (once added) is picked up.

## Coding Style & Naming Conventions
- Follow PEP 8 with 4-space indentation, explicit type hints, and informative docstrings that cite the matching spec section.
- Name modules after their capability (`src/spec_driven/reporting.py`) and tests after behaviours (`tests/spec_driven/test_reporting.py`).
- Avoid inline ignores (`# noqa`, `# type: ignore`) unless paired with a comment explaining the spec constraint.

## Testing Guidelines
- Use `pytest` with the Arrange-Act-Assert structure; place fixtures in `tests/conftest.py` to stay DRY.
- Name tests `test_<behaviour>_when_<condition>` so failures map to spec language.
- Track coverage with `pytest --cov=src --cov-report=term-missing` and maintain ≥90% to ensure specs stay enforced.

## Commit & Pull Request Guidelines
- Use Conventional Commits (`feat:`, `fix:`, `chore:`) and include the relevant spec reference (e.g., `feat: add login flow (spec #auth-001)`).
- Keep PRs focused, describe the impacted spec files, list test results, and attach screenshots or logs when behaviour is user-facing.
- Update `.sdd/` documents in the same PR as code changes so reviewers can validate implementation against the latest spec.

## Spec-Driven Workflow Tips
- Start each task by refining `.sdd/description.md` and adding scenario files under `.sdd/specs/`.
- Before handing off, verify the doc, code, and tests all reference the same spec identifiers to keep the repository truthful.
