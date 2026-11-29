# AGENTS.md

`cookiecutter-mlops-package` is a [Cookiecutter](https://cookiecutter.readthedocs.io/) template scaffolding production-shaped MLOps Python packages synchronized with [mlops-python-package](https://github.com/fmind/mlops-python-package).

## Principles

- **Two toolchains and single source of truth**: Maintain both the root harness and `{{cookiecutter.repository}}/` layers (`mise.toml`/`mise.lock`, `pyproject.toml`, `lefthook.yml`, `dprint.jsonc`, `trivy.yaml`); run `mise lock` in each layer touched (`tests/test_locks.py` enforces parity). Drive versions and metadata from `cookiecutter.json` variables (`{{cookiecutter.python_version}}`) and remove unused prompts; edit template sources, never baked temp output.
- **Jinja and status-check safety**: Wrap GitHub Actions `${{ ... }}` expressions inside `{{cookiecutter.repository}}/.github/workflows/*.yml` (including comments) in `{% raw %}...{% endraw %}`. Keep the template's `ci.yml` job named `checks` to match `{{cookiecutter.repository}}/.github/rulesets/main.json`.
- **Scaffold boundary and reference parity**: Shared files should differ from `mlops-python-package` only by cookiecutter variables. Keep the generated CLI a minimal scaffold (logging config paths and exiting), initialize SQLite before `docker:compose`, and keep the generated CD workflow scanning candidate images by digest before tagging.
- **Root excludes**: Keep `{{cookiecutter.repository}}/` excluded from root formatters and linters (raw Jinja is linted inside the baked project during `mise run test`).

## Commands

- **Install**: `mise install && mise run install`
- **Format**: `mise run format` (`ruff` + `dprint`)
- **Checks**: `mise run check` (lint, types, format, leaks, scans, workflows)
- **Full gate**: `mise run all` (format, check, and full Docker-backed bake test `mise run test`; list all via `mise tasks`).

## Layout

- **`{{cookiecutter.repository}}/`**: Raw Jinja project template (own `mise.toml`, `pyproject.toml`, `src/`, `tests/`, `confs/`, `Dockerfile`, `.github/`).
- **`hooks/` & `cookiecutter.json`**: Pre-generation validator and template variables.
- **`tests/` & docs**: Bake integration tests (`test_cookiecutter.py`), lock checks (`test_locks.py`), and [README.md](README.md); community, conduct, PR template, and security defaults inherit from `fmind/.github`.
