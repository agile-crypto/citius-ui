# Checks and local execution

Paths are workspace-relative.

## Exact CI gate

`citius-ui/.github/workflows/ci.yml` has one Ubuntu `quality` job on push and pull request.
It checks out the repository with full history, initializes only the `citius-python-sdk` submodule,
sets up uv with caching and the Python version the workflow pins (the oldest supported one), then runs:

```sh
uv sync --extra dev --locked
uv run ruff format --check src tests
uv run ruff check src tests
uv run mypy
uv run pytest -q
uv build
```

The Gitleaks step is commented out, so CI runs no secret scan (`citius-ui/README.md` (§ 5. Test)).
There is no Python version matrix, dependency-boundary check, coverage threshold or browser-E2E job.
Remote CI results were not fetched.
The `Makefile` only drives the local stack (`make help`: start, restart, stop, reset); it has no quality
target. There is no `.githooks/` or pre-commit configuration.
Do not advertise the Go repositories' `make ci`/pre-push checks as UI enforcement.

## Configured language checks

| Check | Configuration | Evidence |
|---|---|---|
| Ruff formatting | Line length and target version in `tool.ruff`; CI checks `src tests` | `citius-ui/pyproject.toml` (`tool.ruff`); `citius-ui/.github/workflows/ci.yml` |
| Ruff lint | E = pycodestyle errors, F = Pyflakes, I = import sorting | `citius-ui/pyproject.toml` (`tool.ruff.lint`) |
| Mypy | Strict; Python target and explicit module/test list in `tool.mypy` | `citius-ui/pyproject.toml` (`tool.mypy`) |
| Mypy external imports | Missing-import ignores for Gradio, generated API, SDK, grpc and protobuf | `citius-ui/pyproject.toml` (`tool.mypy.overrides`) |
| Pytest | `pythonpath=[src]`, flat `tests`, `asyncio_mode=auto` | `citius-ui/pyproject.toml` (`tool.pytest.ini_options`) |
| Packaging | Hatchling, `src/citius_ui`, three console entry points | `citius-ui/pyproject.toml` (`project.scripts`, `build-system`, `tool.hatch.build.targets.wheel`) |

Configured mypy inputs: config; actions/history/auth/grpc_client/showcases; workbench
actions/history_view/forms; tests for config/redaction/registry/history/artifacts/executor/
sessions/workbench actions/history view/runbooks/OIDC/forms.
`main.py`, `workbench/app.py`, `catalogue.py`, mock paths and many tests are not explicitly listed.
Imported files may still be analyzed. This is not whole-repository strict type certification.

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

Evidence: `citius-ui/tests/test_workbench_integration.py` (`FakeCrypto.Sign`, `FakeCrypto`, `test_sign_then_verify_through_full_stack`);
`citius-ui/tests/test_runbooks.py` (`test_every_step_prefills_a_valid_form_request`, `test_every_runbook_has_a_goal_whose_proofs_name_its_steps`); `citius-ui/docs/phase7-e2e-login.md` (§ Phase 7 — Browser end-to-end login runbook).
Automated tests do not certify real Zitadel passwords, external provider crypto or FIPS mode.

## Running the checks locally

The SDK is the `citius-python-sdk` git submodule, installed editable from `citius-python-sdk/`
(`citius-ui/pyproject.toml` (`tool.uv.sources`)). Initialize it, then run the CI commands from the
repository root. Use the Python version CI pins (`uv sync --python <version>`): with a newer interpreter,
uv can resolve NumPy stubs that use syntax mypy's configured target rejects, and mypy stops before
checking the project.

```sh
git submodule update --init citius-python-sdk
uv sync --extra dev --locked
uv run ruff format --check src tests
uv run ruff check src tests
uv run mypy
uv run pytest -q
uv build
```

Ruff's `RUFF_NO_CACHE` environment boolean is `true`, not `1`. Format commands above are check-only.
Existing unrelated edits must never be reformatted.

## Not established by these checks

Remote CI results, live Zitadel sign-in and visual UI rendering. Record the baseline you observe
before changing code; do not report a gate as green without running it.