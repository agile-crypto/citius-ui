# Citius UI hard rules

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