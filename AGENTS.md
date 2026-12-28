# AGENTS.md

## About this repo

<!-- Owned by people. Agents propose changes by pull request (factory-knowledge skill). Written from main @ e3cb3bc and its code graph. -->

- **Purpose:** the Citius Console: a Gradio API Workbench hosted in FastAPI. It calls a `citius-server` through the Python SDK and signs users in through Zitadel hosted login. Used for demos and to try the API by hand.
- **Layout:**
  - `src/citius_ui/main.py` - FastAPI app, sessions, `/login`, `/auth/callback`, `/dev-login`.
  - `src/citius_ui/workbench/` - Gradio surface, forms, RPC registry and request building.
  - `src/citius_ui/actions/`, `history/` - action model, `ActionExecutor`, in-memory history.
  - `src/citius_ui/auth/` - OIDC (PKCE, ID-token checks), session store, redaction, demo personas.
  - `src/citius_ui/grpc_client/` - SDK clients bound to the session token.
  - `src/citius_ui/showcases/` - runbooks, replay, diagrams, inventory.
  - `citius-python-sdk/`, `citius-server/` - git submodules (`.gitmodules`).
- **Build and test:** `.github/workflows/ci.yml` inits the SDK submodule, then runs `uv sync --extra dev --locked`, `uv run ruff format --check src tests`, `uv run ruff check src tests`, `uv run mypy`, `uv run pytest -q`, `uv build` on Python 3.11. Needs `uv`. The `Makefile` has no test target; `make start` runs the local stack (Docker or Podman, Zitadel, a built `citius-server`, Go, mkcert, jq) and then the UI. `uv run citius-ui-mock` needs no server.
- **Uses / used by:** uses `citius-python-sdk` (editable path to the submodule, `pyproject.toml:28`) and, through it, `citius-api-python`. Talks to `citius-server` over gRPC; the `citius-server` submodule provides the Zitadel bootstrap. No agile-crypto repo depends on it.
- **Pitfalls:**
  - Run `git submodule update --init` first; `uv sync` fails without `citius-python-sdk/` (`pyproject.toml:28`, `.github/workflows/ci.yml:18`).
  - Code imports `citius_api` directly (`src/citius_ui/workbench/actions.py:18`), but the version comes from the SDK submodule's pin, not from this repo.
  - Port: the default is 7860 (`src/citius_ui/config.py:53`), but hosted login needs the port in the registered redirect URI, 7861 in the local stack (`start-citius-ui.sh:68`).
  - `/dev-login` stays open even when OIDC is configured (`src/citius_ui/main.py:216`); it is a local aid, not access control.
  - `citius-ui-mock` uses placeholder cryptography; it proves nothing about security (`README.md:6`).
- **Ask the graph:**
  - `graphify explain "ActionExecutor"`
  - `graphify query "hosted login callback PKCE nonce ID token validation" --budget 1500`
  - `graphify query "how does a workbench action call the Python SDK with the session token" --budget 1500`

