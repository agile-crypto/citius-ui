# Architecture

Paths are relative to the Citius workspace root.
The graph was queried first; imports and implementation were then checked in source.
Python language-server import audits can include unrelated workspace projects; confirm the scope
before using them as dependency evidence. Source AST import analysis confirmed the map below.

## Responsibilities and dependency direction

This is a console/client application, not a server-side cryptographic domain implementation.
The feature boundaries are action vocabulary, session identity, history, workbench and showcases.
They are not Go-core aggregate boundaries with sibling-import prohibitions.

| Module | Responsibility | Actual dependencies | Evidence |
|---|---|---|---|
| `config` | Frozen validated runtime configuration | stdlib dataclasses, environment and paths | `citius-ui/src/citius_ui/config.py` (`AppConfig`, `AppConfig.__post_init__`, `AppConfig.from_env`) |
| `actions.model` | `RpcAction`, `RpcResult`, status and availability enums | stdlib only | `citius-ui/src/citius_ui/actions/model.py` (`Availability`, `ResultStatus`, `RpcAction`) |
| `actions.registry`, `artifacts` | Qualified RPC identity; reusable value/metadata bundles | action model; stdlib | `citius-ui/src/citius_ui/actions/registry.py` (`ActionRegistry`); `citius-ui/src/citius_ui/actions/artifacts.py` (`Artifact`) |
| `actions.executor` | Callback orchestration and recording | action models; auth redactor; history model/store | `citius-ui/src/citius_ui/actions/executor.py` (`ActionExecutor`, `ActionExecutor.execute`) |
| `history` | Bounded session-keyed records, newest-first reads | action result/artifact types; stdlib | `citius-ui/src/citius_ui/history/model.py`; `citius-ui/src/citius_ui/history/memory_store.py` (`MemoryHistoryStore`) |
| `auth.sessions` | Opaque IDs, tokens, expiry, per-session serialized refresh | stdlib threading, asyncio, secrets | `citius-ui/src/citius_ui/auth/sessions.py` (`SessionStore`, `SessionStore.create`, `SessionStore.refreshing_token_provider`) |
| `auth.oidc` | Config, PKCE, token HTTP calls, JWKS validation and claims | HTTPX; PyJWT; stdlib | `citius-ui/src/citius_ui/auth/oidc.py` (`PkceChallenge`, `validate_id_token`) |
| `grpc_client.client` | UI→SDK config and token-provider adapter | five SDK service clients; UI config | `citius-ui/src/citius_ui/grpc_client/client.py` (`client_config`, `CitiusClients`) |
| `grpc_client.serialization` | SDK errors→UI status and byte views | SDK errors; grpc; action models | `citius-ui/src/citius_ui/grpc_client/serialization.py` (`RequestError`, `error_result`) |
| `workbench.forms` | Declarative fields/examples and ordered request assembly | stdlib; catalogue name constants | `citius-ui/src/citius_ui/workbench/forms.py` (`RpcFormSpec`) |
| `workbench.catalogue` | Read live provider/scope choices; retain static fallback | SDK enum and error classes | `citius-ui/src/citius_ui/workbench/catalogue.py` (`load_choices`) |
| `workbench.actions` | Transport adapter: proto construction, overrides, normalization, binding | generated `citius_api`; SDK; actions; inventory helper | `citius-ui/src/citius_ui/workbench/actions.py` (`_key_scope_spec`, `build_registry`) |
| `workbench.app` | Gradio view composition and per-callback wiring | all application layers; Gradio; protobuf JSON | `citius-ui/src/citius_ui/workbench/app.py` (`build_workbench`) |
| `showcases.model`, `runbooks` | Declarative steps, expected outcomes, proofs, prerequisites | stdlib; action availability | `citius-ui/src/citius_ui/showcases/model.py`; `citius-ui/src/citius_ui/showcases/runbooks.py` |
| `showcases.replay`, `diagram`, `inventory` | Reuse forms/actions, judge results, draw proofs, read inventory/CBOM | workbench forms/actions; SDK for replay/inventory | `citius-ui/src/citius_ui/showcases/replay.py` (`form_values`, `run_step`, `_clients`); `citius-ui/src/citius_ui/showcases/inventory.py` (`collect`) |
| `main` | FastAPI composition and security middleware | auth; config; history; workbench | `citius-ui/src/citius_ui/main.py` (`build_app`, `build_app.require_session`, `build_app.auth_dependency`) |
| mock paths | Deliberate simulation/layout review only | Gradio and mock engine; no live SDK transport | `citius-ui/src/citius_ui/mock_engine.py`; `citius-ui/src/citius_ui/workbench/mock_surface.py` |

No depguard rule names apply here. Ruff enables E/F/I, not dependency rules
(`citius-ui/pyproject.toml` (`tool.ruff.lint`)). Layering is review-only.
`actions/__init__.py` intentionally does not import the executor: history imports action models,
and importing the executor there would create an initialization cycle
(`citius-ui/src/citius_ui/actions/__init__.py`).

## Live RPC flow

1. FastAPI middleware rejects unauthenticated non-public paths, including Gradio API routes.
2. A callback re-resolves the opaque cookie in `SessionStore`.
3. `forms.build_request` creates an ordered dictionary from validated form fields.
4. The callback creates `CitiusClients` using this session's token provider.
5. `build_registry` binds actions to those clients; builders construct SDK/protobuf requests.
6. `ActionExecutor` invokes the action, extracts successful artifacts and records redacted snapshots.
7. The response/history/diagram views render outcomes. SDK clients close in `finally`.

Evidence: `citius-ui/src/citius_ui/workbench/app.py` (`build_workbench._run_form._handler`);
`citius-ui/src/citius_ui/actions/executor.py` (`ActionExecutor.execute`).
`CitiusClients` currently opens five service clients, not one long-lived browser-shared channel
(`citius-ui/src/citius_ui/grpc_client/client.py` (`CitiusClients.__init__`)).

Proto↔UI conversion lives in `workbench/actions.py` and the SDK, not the transport-independent models.
Request previews reuse `REQUEST_BUILDERS`; they do not implement a second wire schema
(`citius-ui/src/citius_ui/workbench/app.py` (`_request_preview`); `citius-ui/src/citius_ui/workbench/actions.py` (`_sent_requirements`)).
The live UI must not duplicate server policy, provider matching or authorization logic
(`citius-ui/IMPLEMENTATION_PLAN.md` (§ 4. Target architecture)).

## State ownership

| State | Scope/lifetime | Evidence |
|---|---|---|
| Sessions and raw tokens | Server process, indexed by opaque cookie ID; expired entries removed on lookup | `citius-ui/src/citius_ui/auth/sessions.py` (`SessionStore.__init__`, `SessionStore.get`) |
| Operation history | Server process; keyed by random `Session.history_id`; 200 records per session by default | `citius-ui/src/citius_ui/auth/sessions.py` (`SessionStore.create`); `citius-ui/src/citius_ui/history/memory_store.py` (`MemoryHistoryStore.__init__`) |
| Runbook results and bundles | Gradio page/session `gr.State`, not another persona's state | `citius-ui/src/citius_ui/workbench/app.py` (`build_workbench._render_runbook`) |
| Producer dropdown bundles/property selection | Gradio `gr.State` | `citius-ui/src/citius_ui/workbench/app.py` (`_render_section`, `build_workbench._render_rpc_body`) |
| Mock keys/policies/versions | Shared mock-process dictionary under a lock | `citius-ui/src/citius_ui/single_user_app.py` |
| Mock login/history/artifacts | Browser Gradio state | `citius-ui/src/citius_ui/single_user_app.py` (`build_app`) |
| CBOM files | One process-global temporary directory; not currently per-session | `citius-ui/src/citius_ui/workbench/app.py` (`_write_cbom`) |

Logout removes the session but not its history; history has no global session-count/TTL limit.
These are retention limitations, not a persistent/auditable store.

## Boundary-pattern mapping

Reference patterns: [citius-boundary-pattern](https://github.com/agile-crypto/citius-core/blob/HEAD/.agents/skills/citius-boundary-pattern/SKILL.md).
Use the workspace golden rules over conflicting generic Boundary handler advice.

| Pattern | What this repository actually does | Evidence / limit |
|---|---|---|
| Ports/adapters | Async `RpcAction.invoke` and token supplier are callable seams; SDK binding is separate | `citius-ui/src/citius_ui/actions/model.py` (`RpcAction`); `citius-ui/src/citius_ui/grpc_client/client.py` |
| Per-request factories | Clients are created per live callback with the current session supplier | `citius-ui/src/citius_ui/workbench/app.py` (`build_workbench._open_clients`) |
| Constructor injection | `build_app` takes config/store; executor takes history | `citius-ui/src/citius_ui/main.py` (`build_app`); `citius-ui/src/citius_ui/actions/executor.py` (`ActionExecutor.__init__`) |
| Thin handlers | Composition routes delegate to auth/builders/executor; large view module still orchestrates and renders | `citius-ui/src/citius_ui/main.py` (`build_app.auth_dependency`); `citius-ui/src/citius_ui/workbench/app.py` (`build_workbench`) |
| Repository pattern | Concrete in-memory stores, not read/write repository interfaces or DB adapters | `citius-ui/src/citius_ui/history/memory_store.py` (`MemoryHistoryStore`); `citius-ui/src/citius_ui/auth/sessions.py` (`SessionStore`) |
| Structured errors with operation context | SDK exception hierarchy→`RpcResult`; no Go domain `op`/`Wrap` chain | `citius-ui/src/citius_ui/grpc_client/serialization.py` (`error_result`) |
| Functional options | Frozen dataclasses and keyword parameters, not Go functional options | `citius-ui/src/citius_ui/config.py` (`AppConfig`, `AppConfig.from_env`) |
| Storage proto/KMS wrappers | Not implemented; tokens and history are plain in-memory Python values | `citius-ui/src/citius_ui/auth/sessions.py` (`Session`); `citius-ui/src/citius_ui/history/model.py` (`OperationRecord`) |
| Transaction retries/oplog/audit sinks | Not implemented; history append is not a durable ordered audit log | `citius-ui/src/citius_ui/history/memory_store.py` (`MemoryHistoryStore.append`) |

Standalone replay deliberately calls actions directly without `ActionExecutor` history
(`citius-ui/src/citius_ui/showcases/replay.py` (`_invoke_directly`, `run_step`)). Live Run step injects the executor instead
(`citius-ui/src/citius_ui/workbench/app.py` (`build_workbench._render_runbook._run_runbook_step.invoke`)). That is an explicit mode difference.