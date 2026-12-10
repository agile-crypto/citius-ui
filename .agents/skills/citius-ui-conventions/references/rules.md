# Full rule catalogue

Evidence paths are workspace-relative.
R-numbered IDs are reused from `citius-plans/GOLDEN_RULES.md`.
`test/review` means existing tests cover part of a rule; review must check the remainder.
There is no import-boundary linter or tracked quality hook in this repository.

## Layering

| ID | Rule | Evidence | Enforced |
|---|---|---|---|
| UI-1 | Keep action vocabulary, registry and history independent of SDK/Gradio. Bind transports in `grpc_client/` and `workbench/actions.py`; compose views in `workbench/app.py`. | `citius-ui/src/citius_ui/actions/model.py` (`RpcAction`); `citius-ui/src/citius_ui/actions/__init__.py`; `citius-ui/src/citius_ui/workbench/actions.py` (`build_registry`) | review |
| UI-3 | Create clients for the current session token supplier; re-read its token per RPC; close every created client in `finally`. | `citius-ui/src/citius_ui/grpc_client/client.py` (`_CallableTokenProvider`, `CitiusClients`, `CitiusClients.close`); `citius-ui/src/citius_ui/auth/sessions.py` (`SessionStore.token_provider`); `citius-ui/src/citius_ui/workbench/app.py` (`build_workbench._run_form._handler`) | test/review |
| UI-5 | Live Workbench and Run step use the same executor and `Session.history_id`; do not duplicate server policy/authorization/selection. | `citius-ui/src/citius_ui/workbench/app.py` (`build_workbench._run_form._handler`, `build_workbench._render_runbook._run_runbook_step`, `build_workbench._render_runbook._run_runbook_step.invoke`); `citius-ui/IMPLEMENTATION_PLAN.md` (§ 4. Target architecture) | test/review |

## Errors

| ID | Rule | Evidence | Enforced |
|---|---|---|---|
| UI-7 | Preserve SDK/gRPC statuses, failure messages and verification booleans. `denial_reason` is a hint, not authoritative policy data. | `citius-ui/src/citius_ui/grpc_client/serialization.py` (`RequestError`, `error_result`, `_denial_reason`); `citius-ui/src/citius_ui/showcases/replay.py` (`judge`); `citius-ui/tests/test_workbench_integration.py` (`test_missing_token_reports_unauthenticated`) | test/review |
| R2.8 | Do not terminate the host from reusable modules. Return/raise normalized errors; exits are limited to CLI/test entry points. | `citius-plans/GOLDEN_RULES.md`; `citius-ui/src/citius_ui/workbench/actions.py` (`_normalized`); `citius-ui/src/citius_ui/showcases/replay.py` | review |

## Contracts

| ID | Rule | Evidence | Enforced |
|---|---|---|---|
| UI-6 | Producer bundles preserve key name/version, value, metadata and message/digest context; explicit consumer fields take precedence over bundle defaults. | `citius-ui/src/citius_ui/actions/artifacts.py` (`Artifact`, `Artifact.bundle`); `citius-ui/src/citius_ui/workbench/actions.py` (`_merge_bundle`); `citius-ui/tests/test_workbench_integration.py` (`test_digest_sign_bundle_carries_the_digest_for_digest_verify`) | test |
| UI-8 | Keep availability tables, permission labels, registered bindings, forms, examples and runbooks aligned. Unsupported calls stay visible, not emulated. | `citius-ui/src/citius_ui/workbench/actions.py` (`_register_contract_only`); `citius-ui/tests/test_runbooks.py` (`test_every_runbook_is_runnable_now`); `citius-ui/tests/test_workbench_actions.py` | test/review |
| UI-9 | Preserve the Python and Gradio bounds, dependency source/lock declarations, Ruff settings and the strict mypy target in `pyproject.toml`, and the Python version CI pins. | `citius-ui/pyproject.toml` (`project`, `tool.uv.sources`, `tool.ruff`, `tool.ruff.lint`, `tool.mypy`); `citius-ui/uv.lock`; `citius-ui/.github/workflows/ci.yml` | CI (ruff, mypy) |

## Validation

| ID | Rule | Evidence | Enforced |
|---|---|---|---|
| R3.2 | Reject unused/unsupported fields instead of dropping them. Use JSON and protobuf schema builders; preserve absent versus explicit false. Metadata's permissive parser is a known exception, not permission to extend it. | `citius-plans/GOLDEN_RULES.md`; `citius-ui/src/citius_ui/workbench/actions.py` (`_tristate`, `_provider_requirements`, `_key_scope_spec`, `_scope_params_override`); `citius-ui/src/citius_ui/showcases/replay.py` (`form_values`) | test/review |
| UI-10 | Mermaid labels escape `#`, `;` and backticks; numbered steps and mirrorActors=false remain. Use existing RGBA alpha values, not opaque bands. Keep theme CSS overrides. | `citius-ui/src/citius_ui/showcases/diagram.py` (`sequence_diagram`); `citius-ui/src/citius_ui/workbench/app.py`; `citius-ui/tests/test_diagram.py` (`test_every_runbook_draws_each_step_as_a_numbered_request_and_reply`) | test/review |
| UI-11 | Inventory reads server catalogue metadata. Unreadable data remains unknown; report bounded pagination truncation; CBOM contains no secret key bytes. | `citius-ui/src/citius_ui/showcases/inventory.py` (`collect`, `to_cyclonedx`); `citius-ui/tests/test_inventory.py` | test/review |

## Tests

| ID | Rule | Evidence | Enforced |
|---|---|---|---|
| UI-T1 | Put tests in `tests/test_*.py`; use pytest assertions and async fixtures for async SDK wiring. Use exact status/metadata assertions rather than mock-only success. | `citius-ui/pyproject.toml` (`tool.pytest.ini_options`); `citius-ui/tests/test_workbench_integration.py` (`FakeCrypto`, `test_sign_then_verify_through_full_stack`, `test_missing_token_reports_unauthenticated`) | test/CI |
| UI-T2 | Runbook steps must prefill valid forms, name earlier bundles, declare expected refusals and reference actual proof steps. Judge returned fields as well as status. | `citius-ui/tests/test_runbooks.py` (`test_every_step_prefills_a_valid_form_request`, `test_consumer_steps_paste_a_bundle_an_earlier_step_copies`, `test_every_expected_refusal_says_why`, `test_every_runbook_has_a_goal_whose_proofs_name_its_steps`); `citius-ui/src/citius_ui/showcases/replay.py` (`judge`) | test |
| R4.4 | Every new check gets a negative control; restore the control byte for byte. | `citius-plans/GOLDEN_RULES.md` | review |
| R4.5 | Never weaken tests to pass; changed expectations require traced behavior changes. Agents do not edit conformance cases. | `citius-plans/GOLDEN_RULES.md` | review |
| R4.6 | Real cryptographic changes require independent known-answer/interop checks; UI fakes cannot certify algorithms. | `citius-plans/GOLDEN_RULES.md`; `citius-ui/src/citius_ui/mock_engine.py`; `citius-ui/tests/test_workbench_integration.py` (`FakeCrypto.Sign`) | review |

## Security

| ID | Rule | Evidence | Enforced |
|---|---|---|---|
| UI-2 | One browser identity. Tokens stay server-side; opaque HTTP-only/Lax cookies use Secure by default. History uses `history_id`; `gr.State` is for view/runbook data, not credentials. | `citius-ui/src/citius_ui/auth/sessions.py` (`Session`, `Session.public_view`, `SessionStore.create`); `citius-ui/src/citius_ui/main.py` (`_set_session_cookie`); `citius-ui/src/citius_ui/config.py` (`AppConfig`); `citius-ui/src/citius_ui/workbench/app.py` (`build_workbench._render_runbook`) | test/review |
| UI-4 | Validate hosted ID-token signature, allowed asymmetric algorithm, issuer, client audience, nonce and expiry before session creation. PKCE uses S256. | `citius-ui/src/citius_ui/auth/oidc.py` (`PkceChallenge`, `validate_id_token`); `citius-ui/src/citius_ui/main.py` (`build_app.auth_callback`); `citius-ui/tests/test_id_token.py` | test |
| UI-S1 | Preserve non-public-route session middleware, safe same-site return paths, HTML escaping and no-store HTML responses. | `citius-ui/src/citius_ui/main.py` (`safe_next`, `build_app.require_session`, `_identity_page`); `citius-ui/tests/test_main.py` (`test_opening_a_page_without_a_session_sends_you_to_sign_in`) | test/review |
| UI-S2 | Record redacted request/response snapshots. Review messages, stringified JSON and artifacts separately; the redactor is not a universal secret scanner. | `citius-ui/src/citius_ui/auth/redaction.py` (`redact`); `citius-ui/src/citius_ui/actions/executor.py` (`ActionExecutor.execute`); `citius-ui/tests/test_redaction.py` (`test_redact_replaces_sensitive_keys`) | test/review |
| UI-12 | Mock paths and public development persona sign-in are local aids only, never evidence of real auth, crypto or FIPS assurance. | `citius-ui/README.md` (§ Citius UI; § 3.2 Mock limitations); `citius-ui/src/citius_ui/mock_engine.py`; `citius-ui/src/citius_ui/main.py` (`build_app.dev_login`) | review |
| R5.5 | Never log key bytes, PINs or credentials; use non-secret config and deployment/environment/file references. Identities are provisioned in the server repo; human passwords are never scripted. | `citius-plans/GOLDEN_RULES.md`; `citius-ui/README.md` (§ 3.1 FastAPI host with server-side sessions); `citius-ui/docs/phase7-e2e-login.md` (§ Phase 7 — Browser end-to-end login runbook) | review (the CI Gitleaks step is commented out) |

## Style

| ID | Rule | Evidence | Enforced |
|---|---|---|---|
| UI-ST1 | Use typed dataclasses and async callable seams for backend code; preserve explicit `__all__` exports. Do not broaden ignores to hide errors. | `citius-ui/src/citius_ui/actions/model.py` (`ResultStatus`, `RpcResult`); `citius-ui/src/citius_ui/config.py` (`AppConfig`); `citius-ui/src/citius_ui/actions/__init__.py`; `citius-ui/pyproject.toml` (`tool.mypy`) | lint/review |
| R6.1 | Comments explain why; no process/plan/finding/ticket IDs or phase/next-commit notes in new code comments. Existing historical comments are findings, not examples to copy. | `citius-plans/GOLDEN_RULES.md` | review |

## Commits

| ID | Rule | Evidence | Enforced |
|---|---|---|---|
| UI-C1 | Run CI's format, lint, configured mypy, tests and package build with the Python version CI pins. CI runs no secret scan while its Gitleaks step is commented out; review for secrets. Record baseline failures instead of calling the gate green. | `citius-ui/.github/workflows/ci.yml`; `citius-ui/README.md` (§ 5. Test) | CI/review |
| R6.6 | Stage explicit paths; no bypass, amend or unrequested push. Use the Python gates above; the Makefile has no quality target. | `citius-plans/GOLDEN_RULES.md`; `citius-ui/.github/workflows/ci.yml`; `citius-ui/Makefile` | review |