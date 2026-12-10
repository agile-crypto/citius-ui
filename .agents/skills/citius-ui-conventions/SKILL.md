---
name: citius-ui-conventions
description: "Use before changing, reviewing or planning citius-ui, the Python Gradio/FastAPI console for Citius. Covers SDK boundaries, browser state, workbench and showcase contracts, OIDC, Mermaid diagrams, security and repository checks."
---

# Citius UI conventions

## What this repository is

Python, Gradio, FastAPI and the async Citius Python SDK; `pyproject.toml` pins the supported versions.
The `citius-ui` command is the live, session-protected host.
`citius-ui-mock` and `citius-ui-layout-mock` are separate demonstration tools.
Source and executable checks win over older implementation-plan prose.

The browser talks to FastAPI/Gradio, not directly to gRPC.
`grpc_client/client.py` adapts configuration and session tokens to five SDK clients.
The server owns authorization, policy evaluation, template selection and crypto.
The UI builds requests, reports outcomes, preserves artifacts and demonstrates flows.
The application never provisions Zitadel identities. `make start` (`scripts.sh`) starts the local
Zitadel + citius-server stack from the `citius-server` submodule, then the UI; `make help` lists the targets.

## Layout map

Paths below are relative to `src/citius_ui/` unless stated otherwise.

| Path | Owns | May depend on |
|---|---|---|
| `config.py` | Validated, non-secret environment configuration | stdlib |
| `actions/model.py`, `registry.py`, `artifacts.py` | Transport-independent action, result and bundle vocabulary | stdlib; action models |
| `actions/executor.py` | Invoke, normalize fallback errors, extract artifacts, record history | action models; redaction; history |
| `history/` | Session-keyed, bounded, in-memory records | action models and artifacts; stdlib |
| `auth/` | Personas, opaque sessions, refresh, PKCE/JWKS, redaction | stdlib; HTTPX; PyJWT |
| `grpc_client/` | SDK configuration, token adapter, error/byte rendering | SDK; generated error types; configuration; action results |
| `workbench/forms.py`, `catalogue.py` | Form specifications, examples, request assembly, live choices | SDK catalogue reads; stdlib |
| `workbench/actions.py` | SDK/proto request construction and action registration | SDK; generated protobuf; action models; inventory helpers |
| `workbench/app.py`, `history_view.py` | Gradio composition, callbacks, presentation and exports | application layers; Gradio; showcase views |
| `showcases/` | Choose/Use/Govern/Transform/Move/Know runbooks, replay, diagrams, CBOM | action vocabulary; workbench forms; SDK for replay/inventory |
| `main.py` | FastAPI composition, session middleware, login/callback/logout | auth; config; history; workbench |
| `single_user_app.py`, `mock_engine.py`, `workbench/mock_surface.py` | Explicitly non-security mock surfaces | Gradio; stdlib; mock engine |
| `tests/`, `docs/` | Flat pytest suite; manual hosted-login runbook | test dependencies; public application seams |
| `citius-python-sdk/`, `citius-server/` (repository root) | Git submodules: the SDK, installed editable, and the server used for the local stack | — |
| `Makefile`, `scripts.sh`, `start-citius-ui.sh` (repository root) | Local stack start/stop/reset and the live UI launcher | the `citius-server` submodule's bootstrap; jq; uv |

These are feature modules, not the Go core's mechanically enforced DDD contexts.
There is no depguard or import-boundary linter in this repository.
See [architecture](./references/architecture.md) for actual imports and Boundary-pattern differences.

## Before you change code

1. Read [hard rules](./RULES.md), [contracts](./references/contracts.md) and the relevant source.
2. Check which entry point is affected: live host, identity mock or layout-only mock.
3. Trace a live call: form → request builder → registered action → SDK → executor/history → view.
4. Keep auth tokens in `SessionStore`; use `Session.history_id` for operation history.
5. Check `IMPLEMENTED`, `CONTRACT_ONLY`, permissions, forms and runbook steps together.
6. Preserve protobuf field names, optional presence and the complete producer bundle.
7. Read `docs/phase7-e2e-login.md` for real-browser login work; passwords are entered by a human.
8. Establish the existing check baseline before changing code. Do not fix unrelated findings silently.

For an RPC addition, update the binding and its form/examples/tests, not a second mock evaluator.
Compiled `citius_api` messages come through the SDK dependency; there is no UI-local generator.
The SDK is the `citius-python-sdk` submodule (`pyproject.toml` `tool.uv.sources`): run
`git submodule update --init` before installing.

## Before you commit

Run from the repository root in a prepared development checkout.
These are the commands of the `quality` job in `.github/workflows/ci.yml`, which also pins the Python version:

```sh
git submodule update --init --depth 1 citius-python-sdk
uv sync --extra dev --locked
uv run ruff format --check src tests
uv run ruff check src tests
uv run mypy
uv run pytest -q
uv build
```

The Gitleaks step in CI is commented out, so no secret scan runs: check for secrets yourself.
The Makefile only drives the local stack; there is no quality target and no pre-commit/pre-push hook.
Use the Python version CI pins: a newer interpreter can resolve NumPy stubs that mypy's target rejects.
See [checks](./references/checks.md) for local setup. Do not format unrelated files or weaken the mypy target.

## Most important rules

1. **UI-1:** Keep action vocabulary and history independent of Gradio and SDK transports.
2. **UI-2:** One browser identity; server-side opaque sessions; no credentials in `gr.State`.
3. **UI-3:** Bind clients to the current session, fetch its token per RPC, and close clients in `finally`.
4. **UI-4:** Validate hosted ID tokens with PKCE-bound nonce, JWKS signature, issuer, audience and expiry.
5. **UI-5:** Live Workbench and Run step calls share `ActionExecutor` and session history.
6. **UI-6:** Preserve value, key name/version, complete metadata and message/digest in producer bundles.
7. **UI-7:** Report real SDK status codes and verification values; do not guess authorization decisions.
8. **UI-8:** Keep forms, registry, examples and runbooks aligned; show unsupported RPCs honestly.
9. **UI-9:** Keep the Python, Gradio, Ruff and strict mypy settings in `pyproject.toml`.
10. **UI-10:** Mermaid bands use translucent RGBA: passed/next 0.22, differs 0.28, failed 0.24.
11. **UI-11:** Inventory is read-only; unreadable catalogue data stays unknown, not invented.
12. **UI-12:** Mock engines and development sign-in are local aids, not security evidence.
13. **R3.2:** Reject unsupported or unused request fields; never silently discard them.
14. **R5.5:** Never log keys, PINs or credentials; use deployment/environment/file references.
15. **R4.5:** Never loosen tests to pass; agents do not edit conformance cases.

The [full catalogue](./references/rules.md) records evidence and distinguishes tests from review.
Shared R-numbered rules retain the workspace golden-rule IDs.


## Reference files

- [Architecture and Boundary mapping](./references/architecture.md)
- [Full rule catalogue](./references/rules.md)
- [Public and wire contracts](./references/contracts.md)
- [Checks, environment and exact commands](./references/checks.md)
- [Security and audit limits](./references/security.md)
- [Findings and doc/code disagreements](./references/findings.md)
