# Public and wire contracts

Snapshot: `citius-ui` `e3587eb`. Evidence paths are workspace-relative.

## Entry points and configuration

| Surface | Contract | Evidence |
|---|---|---|
| `citius-ui` | FastAPI host mounting live Gradio Workbench at `/workbench` | `citius-ui/pyproject.toml:32`; `citius-ui/src/citius_ui/main.py:95`, `:375` |
| `citius-ui-mock` | Single-browser-identity mock with shared mock keys/policies | `citius-ui/pyproject.toml:31`; `citius-ui/src/citius_ui/single_user_app.py:65`, `:293` |
| `citius-ui-layout-mock` | Layout decision aid; no gRPC/OIDC/crypto | `citius-ui/pyproject.toml:33`; `citius-ui/src/citius_ui/workbench/mock_surface.py:12` |
| `AppConfig` | Frozen, validated environment configuration; gRPC target has no URL scheme | `citius-ui/src/citius_ui/config.py:49`, `:74`, `:93` |
| Defaults | UI loopback:7860, gRPC localhost:50051, TLS enabled, timeout 10s, Secure cookie, 200 history rows/session | `citius-ui/src/citius_ui/config.py:52` |
| OIDC file | Non-secret issuer/audience and `web_app` client/redirect/logout/refresh fields | `citius-ui/src/citius_ui/auth/oidc.py:91` |
| Local launcher | Reads server-emitted stack/auth JSON; sets target, CA, server name and redirect listen port | `citius-ui/start-citius-ui.sh:40`, `:46`, `:57`, `:69` |

The process does not automatically load `.env` (`citius-ui/README.md:60`).
CA file paths and issuer/client IDs are configuration, not bearer credentials.
The launcher's insecure-cookie override is for local HTTP only, not a production default.

## HTTP surfaces

| Route | Current behavior | Evidence |
|---|---|---|
| `GET /` | Identity page if signed in; hosted redirect if OIDC configured; otherwise dev-login page | `citius-ui/src/citius_ui/main.py:205` |
| `GET/POST /dev-login` | Public persona selection, optional token paste; creates opaque session without validating a hosted login | `citius-ui/src/citius_ui/main.py:217`, `:221` |
| `GET /login` | PKCE/state/nonce authorization redirect, or 503 without configuration | `citius-ui/src/citius_ui/main.py:195`, `:253` |
| `GET /auth/callback` | One-use state lookup, token exchange, ID-token validation, userinfo grants, session creation | `citius-ui/src/citius_ui/main.py:260`, `:271`, `:285`, `:319` |
| `GET /identity` | Public route with its own 401 check; otherwise `Session.public_view`, never access/refresh tokens | `citius-ui/src/citius_ui/main.py:336`; `citius-ui/src/citius_ui/auth/sessions.py:58` |
| `GET/POST /logout` | Deletes session/cookie; redirects to issuer end-session with ID-token hint when present | `citius-ui/src/citius_ui/main.py:342`; `citius-ui/src/citius_ui/auth/oidc.py:275` |
| `GET /healthz`, `/readyz` | Static process health/readiness data; not a live server/issuer probe | `citius-ui/src/citius_ui/main.py:182`, `:186` |
| Other HTTP paths | Session required; HTML navigation gets 303 to login, API calls get JSON 401 | `citius-ui/src/citius_ui/main.py:50`, `:155` |

`safe_next` restricts redirects to bounded same-site paths; identity HTML escapes external claims.
HTML responses after routing have `Cache-Control: no-store`
(`citius-ui/src/citius_ui/main.py:56`, `:179`, `:451`).
The OIDC callback's pending-state TTL is not fully enforced; see findings.

## Python application seams

| Surface | Contract | Evidence |
|---|---|---|
| `RpcAction` | Immutable service/method/permission/availability with optional builder, async invoke and artifact extractor | `citius-ui/src/citius_ui/actions/model.py:52` |
| `RpcResult` | `ResultStatus`, message, response dictionary, optional denial hint; `ok` means status OK | `citius-ui/src/citius_ui/actions/model.py:21`, `:38` |
| `ActionRegistry` | `(service, method)` key; duplicate registration raises; missing lookup raises | `citius-ui/src/citius_ui/actions/registry.py:16`, `:28` |
| `ActionExecutor.execute` | Returns result and history record; catches build/invoke failures; extracts artifacts only on OK | `citius-ui/src/citius_ui/actions/executor.py:47`, `:74` |
| `Artifact.bundle` | Value-specific field plus key name, metadata and consumer context | `citius-ui/src/citius_ui/actions/artifacts.py:25`, `:42` |
| `OperationRecord` | Session/subject/service/method/status, snapshots, artifacts, duration/correlation/scenario data | `citius-ui/src/citius_ui/history/model.py:14` |
| `MemoryHistoryStore` | Per-session bounded append; newest-first list; session-qualified lookup/clear/method removal | `citius-ui/src/citius_ui/history/memory_store.py:17`, `:23`, `:29`, `:44` |
| `CitiusClients` | Five SDK service clients bound to an async token supplier; async close | `citius-ui/src/citius_ui/grpc_client/client.py:21`, `:51`, `:63` |
| Package exports | Explicit action/auth `__all__`; executor imported directly to avoid initialization cycle | `citius-ui/src/citius_ui/actions/__init__.py:3`, `:11`; `citius-ui/src/citius_ui/auth/__init__.py:21` |

The package version is `0.0.0`; no release/semver compatibility gate is configured
(`citius-ui/pyproject.toml:3`). These seams are application reuse points, not a separately
versioned cryptographic SDK.

## Generated API ownership and compatibility

`citius_api` protobuf/gRPC modules are supplied by `citius-python-sdk`'s dependency.
The UI has no `generated/`, local protoc script, Buf check or generated-drift job.
The editable SDK path is `../citius-python-sdk`; generated API source is git-pinned at
`9297df08d36d3810fc4cdc8bd7a4695b5f856827`
(`citius-ui/pyproject.toml:28`, `citius-ui/uv.lock:263`, `citius-python-sdk/pyproject.toml:14`).
Do not hand-maintain protobuf schemas in the UI or make runtime reflection a prerequisite
(`citius-ui/IMPLEMENTATION_PLAN.md:96`).

Installed descriptor observation: 98 RPCs in seven services.
The UI registers 23 SDK-backed and 29 contract-only entries, 52 total.
Its four streaming entries omit 46 descriptor RPCs; other service method names are complete.
These are observed counts, not an assurance of server implementation status
(`citius-ui/src/citius_ui/workbench/actions.py:48`, `:83`, `:119`; verification record).
The C binding's separately pinned 90-RPC descriptor must not be substituted here.

## Request, response and artifact fidelity

- `forms.build_request` follows `RpcFormSpec.fields` order, strips text, drops blank/None,
  parses JSON objects and coerces number fields (`citius-ui/src/citius_ui/workbench/forms.py:1106`).
- Scope remains explicit even when a template is supplied; advanced scope/requirements JSON
  rejects unknown fields (`citius-ui/src/citius_ui/workbench/actions.py:363`, `:382`, `:328`).
- Optional security booleans use `None` for unset, not false
  (`citius-ui/src/citius_ui/workbench/actions.py:251`).
- `_full_response` uses canonical protobuf JSON with snake_case proto field names, base64 bytes,
  and only fields actually set (`citius-ui/src/citius_ui/workbench/actions.py:161`, `:172`).
- Unknown metadata JSON fields are currently dropped (`workbench/actions.py:236`). This contradicts
  strict unused-field handling and is recorded as a finding.
- Preserve whole metadata, not just `key_version`; Sign and DigestSign carry different consumer
  context (`citius-ui/src/citius_ui/actions/artifacts.py:29`, `citius-ui/tests/test_workbench_integration.py:110`).
- Invalid verification can be an OK transport result with `valid=false`. Do not turn every OK
  status into a successful proof (`citius-ui/src/citius_ui/showcases/replay.py:83`).

## Showcases, replay and diagrams

Runbooks are Choose, Use, Govern, Transform, Move and Know. Each step declares persona, RPC,
prefill, expected outcome, optional bundle and response evidence.
Tests require names inside demo patterns and dependencies on earlier runbooks/bundles
(`citius-ui/tests/test_runbooks.py:46`, `:73`, `:90`, `:110`, `:124`).
`judge` checks accepted statuses and `look_for` paths; SKIPPED is not an executed identity proof
(`citius-ui/src/citius_ui/showcases/replay.py:65`, `:83`, `:167`).
CLI replay uses an insecure local endpoint without token providers. It skips method/resource
denials and directly invokes actions; live Run step uses the signed-in browser and executor.
The UI never switches identity to the step's persona automatically.
Separate browser profiles and explicit bundle copy/paste remain necessary.

Mermaid output is a fenced sequence diagram, numbered from 1, with unique actors,
`mirrorActors:false`, escaped separators and translucent state bands.
RGBA alpha is exactly 0.22 passed/next, 0.28 differs and 0.24 failed.
CSS overrides text/arrows/actors when Gradio toggles dark mode without rerendering Mermaid
(`citius-ui/src/citius_ui/showcases/diagram.py:24`, `:43`, `:48`, `:103`;
`citius-ui/src/citius_ui/workbench/app.py:225`).