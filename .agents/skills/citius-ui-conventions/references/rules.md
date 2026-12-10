# Full rule catalogue

Snapshot: `citius-ui` `e3587eb`. Evidence paths are workspace-relative.
R-numbered IDs are reused from `citius-plans/GOLDEN_RULES.md`.
`test/review` means existing tests cover part of a rule; review must check the remainder.
There is no import-boundary linter or tracked quality hook in this repository.

## Layering

| ID | Rule | Evidence (path:line) | Enforced |
|---|---|---|---|
| UI-1 | Keep action vocabulary, registry and history independent of SDK/Gradio. Bind transports in `grpc_client/` and `workbench/actions.py`; compose views in `workbench/app.py`. | `citius-ui/src/citius_ui/actions/model.py:56`; `citius-ui/src/citius_ui/actions/__init__.py:3`; `citius-ui/src/citius_ui/workbench/actions.py:543` | review |
| UI-3 | Create clients for the current session token supplier; re-read its token per RPC; close every created client in `finally`. | `citius-ui/src/citius_ui/grpc_client/client.py:24`, `:51`, `:63`; `citius-ui/src/citius_ui/auth/sessions.py:167`; `citius-ui/src/citius_ui/workbench/app.py:730` | test/review |
| UI-5 | Live Workbench and Run step use the same executor and `Session.history_id`; do not duplicate server policy/authorization/selection. | `citius-ui/src/citius_ui/workbench/app.py:714`, `:1054`, `:1060`; `citius-ui/IMPLEMENTATION_PLAN.md:185` | test/review |

## Errors

| ID | Rule | Evidence (path:line) | Enforced |
|---|---|---|---|
| UI-7 | Preserve SDK/gRPC statuses, failure messages and verification booleans. `denial_reason` is a hint, not authoritative policy data. | `citius-ui/src/citius_ui/grpc_client/serialization.py:28`, `:54`, `:61`; `citius-ui/src/citius_ui/showcases/replay.py:83`; `citius-ui/tests/test_workbench_integration.py:198` | test/review |
| R2.8 | Do not terminate the host from reusable modules. Return/raise normalized errors; exits are limited to CLI/test entry points. | `citius-plans/GOLDEN_RULES.md:38`; `citius-ui/src/citius_ui/workbench/actions.py:515`; `citius-ui/src/citius_ui/showcases/replay.py:229` | review |

## Contracts

| ID | Rule | Evidence (path:line) | Enforced |
|---|---|---|---|
| UI-6 | Producer bundles preserve key name/version, value, metadata and message/digest context; explicit consumer fields take precedence over bundle defaults. | `citius-ui/src/citius_ui/actions/artifacts.py:25`, `:42`; `citius-ui/src/citius_ui/workbench/actions.py:188`; `citius-ui/tests/test_workbench_integration.py:110` | test |
| UI-8 | Keep availability tables, permission labels, registered bindings, forms, examples and runbooks aligned. Unsupported calls stay visible, not emulated. | `citius-ui/src/citius_ui/workbench/actions.py:48`, `:92`, `:119`, `:1589`; `citius-ui/tests/test_runbooks.py:59`; `citius-ui/tests/test_workbench_actions.py:14` | test/review |
| UI-9 | Preserve Python >=3.11, Gradio >=5,<6, dependency source/lock declarations, Ruff E/F/I and the configured strict mypy target. | `citius-ui/pyproject.toml:7`, `:9`, `:28`, `:48`, `:52`, `:55`; `citius-ui/uv.lock:263` | lint/CI |

## Validation

| ID | Rule | Evidence (path:line) | Enforced |
|---|---|---|---|
| R3.2 | Reject unused/unsupported fields instead of dropping them. Use JSON and protobuf schema builders; preserve absent versus explicit false. Metadata's permissive parser is a known exception, not permission to extend it. | `citius-plans/GOLDEN_RULES.md:45`; `citius-ui/src/citius_ui/workbench/actions.py:251`, `:328`, `:382`, `:431`; `citius-ui/src/citius_ui/showcases/replay.py:36` | test/review |
| UI-10 | Mermaid labels escape `#`, `;` and backticks; numbered steps and mirrorActors=false remain. Use existing RGBA alpha values, not opaque bands. Keep theme CSS overrides. | `citius-ui/src/citius_ui/showcases/diagram.py:24`, `:43`, `:48`, `:103`; `citius-ui/src/citius_ui/workbench/app.py:225`; `citius-ui/tests/test_diagram.py:28` | test/review |
| UI-11 | Inventory reads server catalogue metadata. Unreadable data remains unknown; report bounded pagination truncation; CBOM contains no secret key bytes. | `citius-ui/src/citius_ui/showcases/inventory.py:34`, `:214`, `:239`, `:296`; `citius-ui/tests/test_inventory.py:1` | test/review |

## Tests

| ID | Rule | Evidence (path:line) | Enforced |
|---|---|---|---|
| UI-T1 | Put tests in `tests/test_*.py`; use pytest assertions and async fixtures for async SDK wiring. Use exact status/metadata assertions rather than mock-only success. | `citius-ui/pyproject.toml:43`; `citius-ui/tests/test_workbench_integration.py:52`, `:65`, `:198` | test/CI |
| UI-T2 | Runbook steps must prefill valid forms, name earlier bundles, declare expected refusals and reference actual proof steps. Judge returned fields as well as status. | `citius-ui/tests/test_runbooks.py:70`, `:90`, `:118`, `:124`; `citius-ui/src/citius_ui/showcases/replay.py:83` | test |
| R4.4 | Every new check gets a negative control; restore the control byte for byte. | `citius-plans/GOLDEN_RULES.md:57` | review |
| R4.5 | Never weaken tests to pass; changed expectations require traced behavior changes. Agents do not edit conformance cases. | `citius-plans/GOLDEN_RULES.md:58` | review |
| R4.6 | Real cryptographic changes require independent known-answer/interop checks; UI fakes cannot certify algorithms. | `citius-plans/GOLDEN_RULES.md:59`; `citius-ui/src/citius_ui/mock_engine.py:3`; `citius-ui/tests/test_workbench_integration.py:28` | review |

## Security

| ID | Rule | Evidence (path:line) | Enforced |
|---|---|---|---|
| UI-2 | One browser identity. Tokens stay server-side; opaque HTTP-only/Lax cookies use Secure by default. History uses `history_id`; `gr.State` is for view/runbook data, not credentials. | `citius-ui/src/citius_ui/auth/sessions.py:29`, `:58`, `:93`; `citius-ui/src/citius_ui/main.py:84`; `citius-ui/src/citius_ui/config.py:62`; `citius-ui/src/citius_ui/workbench/app.py:998` | test/review |
| UI-4 | Validate hosted ID-token signature, allowed asymmetric algorithm, issuer, client audience, nonce and expiry before session creation. PKCE uses S256. | `citius-ui/src/citius_ui/auth/oidc.py:48`, `:132`, `:438`, `:465`, `:475`; `citius-ui/src/citius_ui/main.py:285`; `citius-ui/tests/test_id_token.py:1` | test |
| UI-S1 | Preserve non-public-route session middleware, safe same-site return paths, HTML escaping and no-store HTML responses. | `citius-ui/src/citius_ui/main.py:50`, `:56`, `:155`, `:179`, `:451`; `citius-ui/tests/test_main.py:341` | test/review |
| UI-S2 | Record redacted request/response snapshots. Review messages, stringified JSON and artifacts separately; the redactor is not a universal secret scanner. | `citius-ui/src/citius_ui/auth/redaction.py:10`, `:32`; `citius-ui/src/citius_ui/actions/executor.py:75`, `:86`, `:88`; `citius-ui/tests/test_redaction.py:6` | test/review |
| UI-12 | Mock paths and public development persona sign-in are local aids only, never evidence of real auth, crypto or FIPS assurance. | `citius-ui/README.md:3`, `:183`; `citius-ui/src/citius_ui/mock_engine.py:3`; `citius-ui/src/citius_ui/main.py:221` | review |
| R5.5 | Never log key bytes, PINs or credentials; use non-secret config and deployment/environment/file references. Identities are provisioned in the server repo; human passwords are never scripted. | `citius-plans/GOLDEN_RULES.md:70`; `citius-ui/README.md:60`, `:63`; `citius-ui/docs/phase7-e2e-login.md:10`; `citius-ui/.github/workflows/ci.yml:26` | CI/review |

## Style

| ID | Rule | Evidence (path:line) | Enforced |
|---|---|---|---|
| UI-ST1 | Use typed dataclasses and async callable seams for backend code; preserve explicit `__all__` exports. Do not broaden ignores to hide errors. | `citius-ui/src/citius_ui/actions/model.py:37`, `:51`; `citius-ui/src/citius_ui/config.py:48`; `citius-ui/src/citius_ui/actions/__init__.py:11`; `citius-ui/pyproject.toml:56` | lint/review |
| R6.1 | Comments explain why; no process/plan/finding/ticket IDs or phase/next-commit notes in new code comments. Existing historical comments are findings, not examples to copy. | `citius-plans/GOLDEN_RULES.md:76` | review |

## Commits

| ID | Rule | Evidence (path:line) | Enforced |
|---|---|---|---|
| UI-C1 | Run CI's format, lint, configured mypy, tests and package build; retain secret scanning. Record current baseline failures instead of calling the gate green. | `citius-ui/.github/workflows/ci.yml:20`; `citius-ui/README.md:171` | CI/review |
| R6.6 | Stage explicit paths; no bypass, amend or unrequested push. Use the Python gates above, not a nonexistent `make ci`. | `citius-plans/GOLDEN_RULES.md:81`; `citius-ui/.github/workflows/ci.yml:20` | review |