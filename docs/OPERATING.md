# Public plugin operations and release boundary

## Release boundary

This repository is the official home of the bounded public Hermes Unlimited plugin. The published beta.8 is experimental. The [original upstream catalog entry](https://github.com/NousResearch/hermes-agent/pull/153503) is a separate, older alpha.4 citation; any change to that pin must be reviewed upstream. Do not equate public source, an approved prerelease, or a catalog listing with production readiness.

`VERSION` and `plugin.yaml` must agree. Existing release tags are not moved. A release candidate needs exact-commit local tests, public plugin validation/security review, and actual-host compatibility evidence. No private deployment tooling or operational acceptance traces are included.

## Trusted profile setup

The plugin requires an **independently host-pinned** JustYou resolver (`ctx.justyou_resolver`). A loopback session validator may be provided by the host or configured using the endpoint below, but a plugin-controlled binding cache or authority public key cannot establish trust. It fails closed if the host resolver is absent. The required secret is `HERMES_UNLIMITED_JUSTYOU_SESSION_TOKEN`, supplied through the host-scoped Hermes secret store. Configure the remaining non-secret values through the native Hermes plugin config:

- `HERMES_UNLIMITED_PROVIDER_ID`
- `HERMES_UNLIMITED_TENANT_ID`
- `HERMES_UNLIMITED_JUSTYOU_IDENTITY`
- `HERMES_UNLIMITED_REGISTRY_DB`
- Optional `HERMES_UNLIMITED_HERMES_CLI`

Optional loopback session validator endpoint (never a source of binding authority):

- `HERMES_UNLIMITED_JUSTYOU_REGISTRY_URL` (`http://127.0.0.1:<port>` only)

The trusted Hermes host must independently configure its authority key and construct `ctx.justyou_resolver` outside the plugin's mutable settings. Hosts can use `unlimited.justyou_host.load_resolver(bindings_path, trusted_authority_key_id, trusted_authority_key_file)` after independently pinning the trust-root file and checking its ownership. The plugin never loads an authority root from `config.yaml`. Without a host resolver, identity-dependent tools remain unavailable.

The Ed25519 binding verification implementation is included in `unlimited/authoritative_binding.py`; `cryptography>=41,<51` is declared in `plugin.yaml`. A bindings JSON file is only a cache; every operation revalidates the active session. No private keys, signed live identities, or tokens are bundled.

The session token is read from the trusted Hermes profile secret store; a token-file fallback is not implemented. Do not put credentials, customer data or keys in the plugin repository.

## Tenant-isolated Kanban boards

Hermes Unlimited pins every Kanban create/list operation to a dedicated board computed from the **trusted provider and tenant**. Hermes tenant filtering alone is not a hard isolation boundary; each board has its own SQLite queue and worker scope.

Provision the board **before** dispatch using the provider/tenant values from the trusted Hermes profile:

```bash
python3 -c 'from unlimited.hermes_kanban import board_for; print(board_for("YOUR_PROVIDER_ID", "YOUR_TENANT_ID"))'
hermes kanban boards create <printed-board-slug>
```

Do not set the board to `default` or reuse a board across customers. Missing boards must fail closed; no fallback to the active board. Board provisioning alone is not a proof of worker completion or independent customer-delivery verification.

## Validate

Use [the offline quick start](../README.md#start-here). Optional host checks must use an approved Hermes installation and existing tenant configuration. Run `hermes plugins doctor` without automatically installing additional dependencies. Local tests, a runnable board, a receipt and a customer's independently verified result are different observations.

## Public distribution scope

The native plugin does not bundle operator-specific systemd configuration, gateway bridges or desktop runtime-pinning scripts. Such deployment tooling is outside the plugin release boundary; existing operator installations are not modified by this source change.

## Installation and execution disclosures (catalog rule 13)

- **Network:** The seventeen registered core tools do not send mandatory telemetry or invoke ComfyUI. Hermes workers can contact model providers selected and paid for by the host. Optional ComfyUI client code exists but is not registered as a native tool in this beta.
- **Local files and persistence:** Provider, company, service and customer-request metadata are stored in the configured SQLite registry. The JustYou verifier requires a host-pinned resolver. Only an independently trusted host provisioning operation may read signed bindings and the public verification key from operator-controlled private files; the plugin never selects its own authority root.
- **Shell and background work:** The plugin invokes the local `hermes kanban` CLI to create and read worker tasks on an explicitly provisioned tenant board. Hermes, not the plugin, owns scheduling and workers. No additional privileged daemon, unattended shell job or self-updater is installed.
- **Secrets:** Identity, tenant and authority are resolved from host/profile scope; no API credentials, private keys or bearer tokens ship with the repository. Secrets remain in the host's configured stores.
- **Approvals:** No auto-approval, disabling of Hermes guards or core override. Missing authorization fails closed. Identity verification is required but does not authorize customer service dispatch. New service requests remain blocked in beta.8 without separate trusted execution authorization.
- **Limits:** No live payment settlement, no independently attested worker effects and no claim of production customer fulfillment. A Hermes task marked `done` is not proof of customer acceptance.

## Boundary

Hermes owns the worker, channels, scheduler and Kanban execution. JustYou supplies verified identity. Unlimited supplies provider/customer company and service semantics, task routing and result retrieval. Task state is not independent evidence. Company Memory (The Thread), Captain's Bridge, Jackets, Veritas, model routing and commercial optimization are optional integrations and are not bundled here.

See [architecture](ARCHITECTURE.md). The public code is Apache-2.0 licensed; private customer data and separately licensed extensions are not included.

## Optional ComfyUI creative engine

`unlimited.comfyui.ComfyUI` provides an opt-in HTTP client for an existing
[ComfyUI](https://github.com/comfyanonymous/ComfyUI) server. It submits an
API-format workflow to `/prompt`, reads `/history/{prompt_id}` and downloads
output descriptors from `/view`. No ComfyUI runtime, models, weights, workflow
templates or GPU are installed or bundled. Configure the origin explicitly:

```python
from unlimited.comfyui import ComfyUI

creative = ComfyUI("http://127.0.0.1:8188")
ack = creative.submit(api_format_workflow)
result = creative.result(ack["prompt_id"])
if result["state"] == "completed":
    print(result["outputs"])
```

Use only a trusted deployment and reviewed workflows. The calling Hermes
service must enforce tenant permissions, cost ceilings, allowed nodes and
output ownership; this low-level client does not grant execution authority.
ComfyUI is separately licensed (GPL-3.0) and is not redistributed here. A
successful offline test does not establish a live GPU workflow or finished media.

