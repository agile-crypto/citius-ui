# Checks and local execution

Snapshot: `citius-ui` `e3587eb`. Paths are workspace-relative.

## Exact CI gate

`.github/workflows/ci.yml` has one Ubuntu `quality` job on push and pull request.
It checks out only this repository with full history, configures uv caching, then runs:

```sh
uv sync --extra dev --locked
uv run ruff format --check src tests
uv run ruff check src tests
uv run mypy
uv run pytest -q
uv build
```

Finally `gitleaks/gitleaks-action@v2` receives the GitHub token for secret scanning.
Evidence: `citius-ui/.github/workflows/ci.yml:14`, `:17`, `:20`, `:26`.
No pinned Python version/matrix, standalone SDK checkout, explicit dependency-boundary check,
coverage threshold or browser-E2E job is present. Remote CI results were not fetched.
No tracked Makefile, `.githooks/` quality checks or pre-commit configuration was found.
Do not advertise the Go repositories' `make ci`/pre-push checks as UI enforcement.

## Configured language checks

| Check | Configuration | Evidence |
|---|---|---|
| Ruff formatting | 120 columns, py311 target; CI checks `src tests` | `citius-ui/pyproject.toml:47`; `citius-ui/.github/workflows/ci.yml:21` |
| Ruff lint | E = pycodestyle errors, F = Pyflakes, I = import sorting | `citius-ui/pyproject.toml:51` |
| Mypy | Strict, Python 3.11; explicit module/test list | `citius-ui/pyproject.toml:54` |
| Mypy external imports | Missing-import ignores for Gradio, generated API, SDK, grpc and protobuf | `citius-ui/pyproject.toml:81` |
| Pytest | `pythonpath=[src]`, flat `tests`, `asyncio_mode=auto` | `citius-ui/pyproject.toml:42` |
| Packaging | Hatchling, `src/citius_ui`, three console entry points | `citius-ui/pyproject.toml:30`, `:35`, `:39` |

Configured mypy inputs: config; actions/history/auth/grpc_client/showcases; workbench
actions/history_view/forms; tests for config/redaction/registry/history/artifacts/executor/
sessions/workbench actions/history view/runbooks/OIDC/forms.
`main.py`, `workbench/app.py`, `catalogue.py`, mock paths and many tests are not explicitly listed.
Imported files may still be analyzed; a diagnostic run did report `workbench/app.py`.
This is not whole-repository strict type certification.

## Test coverage by kind

| Kind | Representative files | What it proves |
|---|---|---|
| Pure application | `tests/test_registry.py`, `test_executor.py`, `test_artifacts.py`, `test_history_store.py` | Registration, recording, bundle fidelity, isolation and retention |
| Session/OIDC | `test_sessions.py`, `test_oidc.py`, `test_id_token.py`, `test_main.py` | Opaque cookies, token hiding, PKCE/claims, rejection and refresh behavior using fakes |
| Forms/catalogue | `test_forms.py`, `test_catalogue.py`, `test_request_preview.py`, `test_workbench_actions.py` | Prefill, request builders, optional filters, response/status rendering |
| Showcase/CBOM | `test_runbooks.py`, `test_diagram.py`, `test_inventory.py`, `test_workbench_prefill.py` | Step contract, bundles, proof rendering and inventory projection |
| In-process transport | `test_workbench_integration.py` | Real grpc.aio wiring and metadata using a fake Crypto servicer |
| Mock model | `test_mock_engine.py` | Interaction simulation only, not security or algorithm correctness |
| Manual live login | `docs/phase7-e2e-login.md` | Human three-persona browser exercise against a separately prepared stack |

Evidence: `citius-ui/tests/test_workbench_integration.py:28`, `:52`, `:65`;
`citius-ui/tests/test_runbooks.py:66`, `:124`; `citius-ui/docs/phase7-e2e-login.md:3`.
Automated tests do not certify real Zitadel passwords, external provider crypto or FIPS mode.

## Running the checks locally

The sibling `citius-python-sdk` checkout must be available at `../citius-python-sdk`.
Run the CI commands with the repository root as working directory:

```sh
uv sync --extra dev --locked
uv run ruff format --check src tests
uv run ruff check src tests
uv run mypy
uv run pytest -q
uv build
```

Ruff's `RUFF_NO_CACHE` environment boolean is `true`, not `1`. Format commands above are check-only.
Existing unrelated edits must never be reformatted.

## Observed results

The observed local baseline used Python 3.12.14.

| Check | Result |
|---|---|
| Ruff format | PASS: 57 files already formatted |
| Ruff lint | PASS: all checks passed |
| Configured mypy | FAIL before project checking: NumPy 2.5.3 `__init__.pyi:737` uses a Python-3.12 type statement, while configured target is 3.11 |
| Diagnostic mypy `--python-version 3.12` | FAIL: 30 errors in 3 files, 38 checked; not a valid substitute for CI's target |
| Pytest | PASS: 354 tests, 217 deprecation warnings, 155.95s |
| Hatchling package build | PASS: wheel and sdist |
| Gitleaks/remote CI | Unconfirmed; action configuration read, remote gate not executed |
| Manual live Zitadel/visual UI | Unconfirmed; source and test wiring checked, no browser/password exercise performed |

The NumPy failure is a lock/environment incompatibility, not proof of a remote CI result.
The source-only install problem is independently visible: editable `../citius-python-sdk` with no
sibling checkout step (`citius-ui/pyproject.toml:28`, `citius-ui/.github/workflows/ci.yml:14`).