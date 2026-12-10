# Public and wire contracts

Evidence paths are workspace-relative.

## Entry points and configuration

| Surface | Contract | Evidence |
|---|---|---|
| `citius-ui` | FastAPI host mounting live Gradio Workbench at `/workbench` | `citius-ui/pyproject.toml` (`project.scripts`); `citius-ui/src/citius_ui/main.py` (`build_app`, `build_app.auth_dependency`) |
| `citius-ui-mock` | Single-browser-identity mock with shared mock keys/policies | `citius-ui/pyproject.toml` (`project.scripts`); `citius-ui/src/citius_ui/single_user_app.py` (`build_app`) |
| `citius-ui-layout-mock` | Layout decision aid; no gRPC/OIDC/crypto | `citius-ui/pyproject.toml` (`project.scripts`); `citius-ui/src/citius_ui/workbench/mock_surface.py` |
| `AppConfig` | Frozen, validated environment configuration; gRPC target has no URL scheme | `citius-ui/src/citius_ui/config.py` (`AppConfig`, `AppConfig.__post_init__`, `AppConfig.from_env`) |
| Defaults | UI loopback:7860, gRPC localhost:50051, TLS enabled, timeout 10s, Secure cookie, 200 history rows/session | `citius-ui/src/citius_ui/config.py` (`AppConfig`) |
| OIDC file | Non-secret issuer/audience and `web_app` client/redirect/logout/refresh fields | `citius-ui/src/citius_ui/auth/oidc.py` (`OIDCConfig`) |
| Local launcher | Reads the stack/auth JSON emitted by the `citius-server` submodule (or `CITIUS_SERVER_DIR`); sets target, CA, server name and the redirect listen port | `citius-ui/start-citius-ui.sh` |
| Local stack | `make start/restart/stop/reset` run `scripts.sh`, which drives the server submodule's Zitadel bootstrap and then the UI | `citius-ui/Makefile`; `citius-ui/scripts.sh` (`cmd_start`, `server_make`) |

The process does not automatically load `.env` (`citius-ui/README.md` (§ 3.1 FastAPI host with server-side sessions)).
CA file paths and issuer/client IDs are configuration, not bearer credentials.
The launcher's insecure-cookie override is for local HTTP only, not a production default.

## HTTP surfaces

| Route | Current behavior | Evidence |
|---|---|---|
| `GET /` | Identity page if signed in; hosted redirect if OIDC configured; otherwise dev-login page | `citius-ui/src/citius_ui/main.py` (`build_app.index`) |
| `GET/POST /dev-login` | Public persona selection, optional token paste; creates opaque session without validating a hosted login | `citius-ui/src/citius_ui/main.py` (`build_app.dev_login_page`, `build_app.dev_login`) |
| `GET /login` | PKCE/state/nonce authorization redirect, or 503 without configuration | `citius-ui/src/citius_ui/main.py` (`build_app._start_hosted_login`, `build_app.login`) |
| `GET /auth/callback` | One-use state lookup, token exchange, ID-token validation, userinfo grants, session creation | `citius-ui/src/citius_ui/main.py` (`build_app.auth_callback`) |
| `GET /identity` | Public route with its own 401 check; otherwise `Session.public_view`, never access/refresh tokens | `citius-ui/src/citius_ui/main.py` (`build_app.identity`); `citius-ui/src/citius_ui/auth/sessions.py` (`Session.public_view`) |
| `GET/POST /logout` | Deletes session/cookie; redirects to issuer end-session with ID-token hint when present | `citius-ui/src/citius_ui/main.py` (`build_app.logout`); `citius-ui/src/citius_ui/auth/oidc.py` (`end_session_url`) |
| `GET /healthz`, `/readyz` | Static process health/readiness data; not a live server/issuer probe | `citius-ui/src/citius_ui/main.py` (`build_app.healthz`, `build_app.readyz`) |
| Other HTTP paths | Session required; HTML navigation gets 303 to login, API calls get JSON 401 | `citius-ui/src/citius_ui/main.py` (`build_app.require_session`) |

`safe_next` restricts redirects to bounded same-site paths; identity HTML escapes external claims.
HTML responses after routing have `Cache-Control: no-store`
(`citius-ui/src/citius_ui/main.py` (`safe_next`, `build_app.require_session`, `_identity_page`)).
The OIDC callback's pending-state TTL is not fully enforced; see findings.

## Python application seams

| Surface | Contract | Evidence |
|---|---|---|
| `RpcAction` | Immutable service/method/permission/availability with optional builder, async invoke and artifact extractor | `citius-ui/src/citius_ui/actions/model.py` (`RpcAction`) |
| `RpcResult` | `ResultStatus`, message, response dictionary, optional denial hint; `ok` means status OK | `citius-ui/src/citius_ui/actions/model.py` (`ResultStatus`, `RpcResult`) |
| `ActionRegistry` | `(service, method)` key; duplicate registration raises; missing lookup raises | `citius-ui/src/citius_ui/actions/registry.py` (`ActionRegistry.register`, `ActionRegistry.get`) |
| `ActionExecutor.execute` | Returns result and history record; catches build/invoke failures; extracts artifacts only on OK | `citius-ui/src/citius_ui/actions/executor.py` (`ActionExecutor.execute`) |
| `Artifact.bundle` | Value-specific field plus key name, metadata and consumer context | `citius-ui/src/citius_ui/actions/artifacts.py` (`Artifact`, `Artifact.bundle`) |
| `OperationRecord` | Session/subject/service/method/status, snapshots, artifacts, duration/correlation/scenario data | `citius-ui/src/citius_ui/history/model.py` (`OperationRecord`) |
| `MemoryHistoryStore` | Per-session bounded append; newest-first list; session-qualified lookup/clear/method removal | `citius-ui/src/citius_ui/history/memory_store.py` (`MemoryHistoryStore.__init__`, `MemoryHistoryStore.append`, `MemoryHistoryStore.list`, `MemoryHistoryStore.remove_method`) |
| `CitiusClients` | Five SDK service clients bound to an async token supplier; async close | `citius-ui/src/citius_ui/grpc_client/client.py` (`CitiusClients`, `CitiusClients.close`) |
| Package exports | Explicit action/auth `__all__`; executor imported directly to avoid initialization cycle | `citius-ui/src/citius_ui/actions/__init__.py`; `citius-ui/src/citius_ui/auth/__init__.py` |

The package version is `0.0.0`; no release/semver compatibility gate is configured
(`citius-ui/pyproject.toml` (`project`)). These seams are application reuse points, not a separately
versioned cryptographic SDK.

## Generated API ownership and compatibility

`citius_api` protobuf/gRPC modules are supplied by `citius-python-sdk`'s dependency.
The UI has no `generated/`, local protoc script, Buf check or generated-drift job.
The SDK is the `citius-python-sdk` submodule, installed editable; the SDK's own `pyproject.toml`
pins the generated API source to a git commit
(`citius-ui/pyproject.toml` (`tool.uv.sources`); `citius-ui/uv.lock`; `citius-python-sdk/pyproject.toml` (`project`)).
Do not hand-maintain protobuf schemas in the UI or make runtime reflection a prerequisite
(`citius-ui/IMPLEMENTATION_PLAN.md` (§ 2.3 Compiled API descriptors, not runtime reflection)).

The registry holds SDK-backed and contract-only entries. It lists only a few streaming RPCs, so most
streaming methods of the installed descriptor are not shown (see findings). Compare against the
descriptor the SDK installs, not another binding's descriptor; counts are not an assurance of server
implementation status (`citius-ui/src/citius_ui/workbench/actions.py` (`build_registry`, `_register_contract_only`)).

## Request, response and artifact fidelity

- `forms.build_request` follows `RpcFormSpec.fields` order, strips text, drops blank/None,
  parses JSON objects and coerces number fields (`citius-ui/src/citius_ui/workbench/forms.py`).
- Scope remains explicit even when a template is supplied; advanced scope/requirements JSON
  rejects unknown fields (`citius-ui/src/citius_ui/workbench/actions.py` (`_key_scope_spec`, `_provider_requirements`)).
- Optional security booleans use `None` for unset, not false
  (`citius-ui/src/citius_ui/workbench/actions.py` (`_tristate`)).
- `_full_response` uses canonical protobuf JSON with snake_case proto field names, base64 bytes,
  and only fields actually set (`citius-ui/src/citius_ui/workbench/actions.py` (`_full_response`)).
- Unknown metadata JSON fields are currently dropped (`workbench/actions.py`). This contradicts
  strict unused-field handling and is recorded as a finding.
- Preserve whole metadata, not just `key_version`; Sign and DigestSign carry different consumer
  context (`citius-ui/src/citius_ui/actions/artifacts.py` (`Artifact`); `citius-ui/tests/test_workbench_integration.py` (`test_digest_sign_bundle_carries_the_digest_for_digest_verify`)).
- Invalid verification can be an OK transport result with `valid=false`. Do not turn every OK
  status into a successful proof (`citius-ui/src/citius_ui/showcases/replay.py` (`judge`)).

## Showcases, replay and diagrams

Runbooks are Choose, Use, Govern, Transform, Move and Know. Each step declares persona, RPC,
prefill, expected outcome, optional bundle and response evidence.
Tests require names inside demo patterns and dependencies on earlier runbooks/bundles
(`citius-ui/tests/test_runbooks.py` (`test_the_runbooks_are_the_six_part_showcase_with_unique_keys`, `test_names_stay_inside_the_demo_identities_patterns`, `test_consumer_steps_paste_a_bundle_an_earlier_step_copies`, `test_a_runbook_continues_only_from_earlier_showcase_runbooks`, `test_every_runbook_has_a_goal_whose_proofs_name_its_steps`)).
`judge` checks accepted statuses and `look_for` paths; SKIPPED is not an executed identity proof
(`citius-ui/src/citius_ui/showcases/replay.py` (`StepResult.passed`, `judge`, `replay`)).
CLI replay uses an insecure local endpoint without token providers. It skips method/resource
denials and directly invokes actions; live Run step uses the signed-in browser and executor.
The UI never switches identity to the step's persona automatically.
Separate browser profiles and explicit bundle copy/paste remain necessary.

Mermaid output is a fenced sequence diagram, numbered from 1, with unique actors,
`mirrorActors:false`, escaped separators and translucent state bands.
RGBA alpha is exactly 0.22 passed/next, 0.28 differs and 0.24 failed.
CSS overrides text/arrows/actors when Gradio toggles dark mode without rerendering Mermaid
(`citius-ui/src/citius_ui/showcases/diagram.py` (`sequence_diagram`);
`citius-ui/src/citius_ui/workbench/app.py`).