# citius-ui

## About this repo

<!-- Owned by people. Agents propose changes by pull request (factory-knowledge skill). -->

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

Hard rules: see the `citius-ui-conventions` skill `RULES.md`.

<!-- factory-console:skills -->
## Project knowledge

- Design goals of Citius-Agent-Project: [citius-plans/DESIGN_GOALS.md](https://github.com/agile-crypto/citius-plans/blob/HEAD/DESIGN_GOALS.md). Read them before you plan, spec or review a change.
- This repo in Citius-Agent-Project: The Citius Console: a Gradio workbench in FastAPI that calls a server through the Python SDK.. Uses `citius-python-sdk`, `citius-api-python`.
- People own the "About this repo" section of this file, outside these markers: purpose, layout, build and test, pitfalls.
- Find your way with the code graph before grepping: `graphify update .`, then `graphify query "..."` (`code-graph` skill). `graphify-out/` is local: never commit it.
- Learned something that will still be true next month? Propose it by a small docs-only pull request: facts about this repo go in "About this repo" (outside these markers, which the console rewrites), goals and decisions in the design goals file. Agent memory holds only short working notes.

## Skills

People and agents working here use these skills, kept in `.agents/skills/`. The factory console
installs and updates them from the project's catalog by pull request; change them there, not in this repo.

- `agilecrypto-contracts`: Use before planning, changing or reviewing a Citius interface that crosses repositories: public, provider or storage protobufs, generated bindings, SDK and C consumers, gRPC error mapping and golden rules R1–R6.
- `citius-ui-conventions`: Use before changing, reviewing or planning citius-ui, the Python Gradio/FastAPI console for Citius. Covers SDK boundaries, browser state, workbench and showcase contracts, OIDC, Mermaid diagrams, security and repository checks.
- `code-graph`: Use before grepping or reading many files in a repo: build or refresh the repo's graphify knowledge graph and ask it where something is defined, who calls it, what a change affects and how a flow runs; then read only what it points to.
- `factory-knowledge`: Use at the start of every card and whenever you are unsure what a project wants: where the project's design goals, each repo's facts and rules, the card's own history and your notes live, which one wins, and how to change what agents know (by pull request, never by memory).

## Rules

Hard rules for this repo. Each skill's `references/` folder holds the evidence and the exceptions.

### Citius UI hard rules

Evidence and check limits: `.agents/skills/citius-ui-conventions/references/`.
These rules apply to `src/citius_ui/` and its tests; mock paths are explicitly non-security tools.

| ID | Rule | Enforced |
|---|---|---|
| UI-1 | Keep action models, registry, artifacts and history transport-independent. SDK/proto binding belongs in `grpc_client/` and `workbench/actions.py`; Gradio composition belongs in views. | review |
| UI-2 | Keep access/refresh/ID tokens in server-side sessions, not `gr.State`, URLs added by new features, browser storage or global persona/client maps. Keep opaque HTTP-only, SameSite=Lax cookies; Secure is the default. | test/review |
| UI-3 | Resolve the current session on callbacks; bind SDK clients to its per-RPC token supplier and close them in `finally`. Never reuse another browser's clients or token. | test/review |
| UI-4 | Hosted login must validate PKCE/state/nonce and asymmetric JWKS signature, issuer, client audience and expiry before creating a session. | test |
| UI-5 | SDK-backed Workbench and Run step executions go through `ActionExecutor` with `Session.history_id`; history remains bounded and session-scoped. | test/review |
| UI-6 | Copyable crypto bundles retain key name/version, value, full operation metadata and message/digest context. Consumer split fields override only the fields the caller explicitly supplies. | test |
| UI-7 | Preserve normalized SDK/gRPC statuses and `valid=false`; denial-reason text is only a display hint, not an authorization engine. | test/review |
| UI-8 | Keep registry availability, permission labels, forms, examples and runbooks consistent. Unsupported RPCs remain visible as unsupported, never locally emulated in live mode. | test/review |
| UI-9 | Keep the Python and Gradio bounds, lockfile/source declarations, Ruff settings and strict mypy coverage in `pyproject.toml`, and the Python version CI pins in `.github/workflows/ci.yml`. Do not suppress failures to pass. | CI (ruff, mypy) |
| UI-10 | Mermaid bands use RGBA fills: passed/next alpha 0.22, differs 0.28, failed 0.24. Escape `#`, `;` and backticks in labels; preserve numbered sequence steps and light/dark theme CSS. | test/review |
| UI-11 | Inventory/CBOM reads catalogue metadata, not key material. Unreadable templates/providers stay unknown; pagination limits must be reported as truncation. | test/review |
| UI-12 | Mock crypto and public development persona sign-in are local aids only. They cannot establish real authentication, authorization, FIPS or crypto guarantees. | review |
| R3.2 | Reject unsupported or unused request fields; never silently drop them. Use JSON/schema builders, not Python expression evaluation. | test/review |
| R5.5 | Never log key bytes, PINs or credentials. Credentials come from deployment/environment/file references; UI auth configuration is non-secret and provisioning stays in the server repository. | review (the CI Gitleaks step is commented out) |
| R4.4 | Every new check needs a negative control; restore the control byte for byte. | review |
| R4.5 | Never loosen existing tests to pass. Changed expectations require verified behavior changes; agents do not edit conformance cases. | review |
| R4.6 | Real crypto changes require independent vectors or cross-implementation checks, not only self round-trips or mocks. | review |
| R6.1 | Comments explain why; no process, plan, finding or ticket IDs or phase/next-commit notes in new code comments. | review |
| R6.6 | Run the repository gates before committing; stage explicit paths. Do not bypass checks, amend, or push unless asked. The Makefile has no quality target: run the CI commands. | review |

More rules: `.agents/skills/agilecrypto-contracts/RULES.md`.
<!-- /factory-console:skills -->
