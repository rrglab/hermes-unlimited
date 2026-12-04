# Agent entry point: Hermes Unlimited

This is the public beta plugin core, not a deployment or production authorization tool. Start with [README.md](README.md) and [plugin.yaml](plugin.yaml). Define the expected local test outcome and keep it separate from host execution.

## Code map

- [`__init__.py`](./__init__.py): Hermes loads `register(ctx)`; status, company task/result and adapter discovery are registered here.
- [`unlimited/tools.py`](unlimited/tools.py): company, service, oversight, memory, discovery and economic tool schemas and handlers.
- [`unlimited/runtime.py`](unlimited/runtime.py): scoped company/service state and request intake; [`unlimited/hermes_kanban.py`](unlimited/hermes_kanban.py) is the tenant-board transport.
- [`unlimited/justyou_host.py`](unlimited/justyou_host.py) and [`unlimited/authoritative_binding.py`](unlimited/authoritative_binding.py): trusted host integration and signed identity binding. Never make plugin settings the authority root.
- [`adapters/community/`](adapters/community/README.md) contains catalog descriptors, not active provider connections; [`docs/`](docs/ARCHITECTURE.md) contains integration boundaries.

## Verify locally

Use a clean, temporary checkout with Python 3.11 or newer. Install `requirements-test.txt` inside a virtual environment and run `python -m pytest -q tests`. Do not replace it with unittest discovery: some tests use pytest fixtures or parameterization. Report the exact commit, passed/skipped counts and the command. Do not enable browser, host or live tests implicitly. No GitHub Actions dependence, live provider calls, or production configuration changes are needed.

## Host inputs

Offline tests require none of these values. Host-only settings: `HERMES_UNLIMITED_PROVIDER_ID`, `HERMES_UNLIMITED_TENANT_ID`, `HERMES_UNLIMITED_JUSTYOU_IDENTITY`, `HERMES_UNLIMITED_REGISTRY_DB`. Optional settings: `HERMES_UNLIMITED_HERMES_CLI`, `HERMES_UNLIMITED_JUSTYOU_REGISTRY_URL` (trusted loopback session validator only). `HERMES_UNLIMITED_COMFYUI_URL` is reserved for optional creative integration. Supply `HERMES_UNLIMITED_JUSTYOU_SESSION_TOKEN` only through the trusted Hermes profile secret store, never in files, logs or commits. See [host setup](docs/OPERATING.md#trusted-profile-setup).

A verified identity does not authorize effects. Preserve fail-closed behavior, tenant-board isolation, and the beta.8 customer dispatch block. Do not change the upstream catalog, release tags, private deployments or spend controls from this repository without explicit authorization.
