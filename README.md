# Hermes Unlimited

A native [Hermes Agent](https://github.com/NousResearch/hermes-agent) plugin for managing provider- and tenant-scoped companies, services, requests and results.

**Status: `0.2.0-beta.8` experimental prerelease.** This repository is the official REHT Research Group public release home; it contains the bounded plugin core, not the private operating environment. New customer service requests remain blocked without separate trusted execution authorization. Identity is not authorization. No live payment settlement, independently verified customer fulfillment or production readiness is claimed.

**Plugin · experimental beta, no production dispatch.** [Source refresh](https://github.com/rrglab/hermes-unlimited/releases/tag/source-v0.2.0-beta.8-r1) at `d7fd52b94c6f07981591cb8206393acea469e1e1`. [Local replay, no API key](https://github.com/rrglab/rrglab/blob/main/VERIFY.md#hermes-unlimited--test-the-public-beta).

## Start here

Use Git and Python 3.11+ for local tests. No identity, live service or API credentials are required.

```sh
git clone --branch source-v0.2.0-beta.8-r1 https://github.com/rrglab/hermes-unlimited.git
cd hermes-unlimited
test "$(git rev-parse HEAD)" = d7fd52b94c6f07981591cb8206393acea469e1e1
python3 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements-test.txt
python -m pytest -q tests
```

Pytest collects both legacy unittest cases and the pytest cases. Host and browser integrations can skip when their prerequisites are absent; report skips separately. Local results do not verify external activity.

On an approved Hermes Agent host (>=0.21.5), install disabled first and check dependency consent:

```sh
hermes plugins install rrglab/hermes-unlimited --no-enable
hermes plugins doctor
```

Before enabling, follow [trusted profile and tenant setup](docs/OPERATING.md#trusted-profile-setup). Review any pre-existing runnable tasks created by earlier versions separately. The older upstream catalog pin is not this beta; see [release and installation boundaries](docs/OPERATING.md#release-boundary).

## The 17 native tools

| Area | Tools |
| --- | --- |
| Status | `hermes_unlimited_status` |
| Companies | `unlimited_company_create`, `unlimited_company_list` |
| Services | `unlimited_service_publish`, `unlimited_service_request`, `unlimited_service_dispatch`, `unlimited_service_result` |
| Company tasks | `unlimited_company_task`, `unlimited_company_result` |
| Read-only UI | `unlimited_a2ui_surface` |
| Oversight | `unlimited_oversight_record`, `unlimited_oversight_costs`, `unlimited_oversight_report` |
| Discovery and recall | `unlimited_adapter_discover`, `unlimited_memory_recall`, `unlimited_specialist_factory` |
| Economic comparison | `unlimited_economic_evaluate` |

These are declarations in [plugin.yaml](plugin.yaml), not a list of independently qualified external abilities. Adapter discovery is catalog-only; specialist proposals and model-reported costs are unverified. Economic comparison is a scenario, not a spending approval. The memory tool reads existing scoped records and does not attest to them.

## More

- [Agent instructions](AGENTS.md)
- [Host setup, release boundary and installation disclosures](docs/OPERATING.md)
- [Architecture](docs/ARCHITECTURE.md) and [product direction](docs/PRODUCT_DIRECTION.md)
- [RSAL 1.0 license](LICENSE) (source-available; legacy Apache rights retained)

## Licensing (prospective)
[RSAL 1.0](LICENSE): up to two commercial human users free; from the third a commercial license is required for RSAL-covered material. AI agents do not count. Prior Apache-2.0 grants and third-party terms remain valid. [Paid subscriptions](https://github.com/rrglab/rrglab/blob/main/COMMERCIAL-SUBSCRIPTION-POLICY.txt).
