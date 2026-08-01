# RegEngine

Inflow prepares, Engine proves.

RegEngine is an FSMA 204 traceability evidence layer for food suppliers and operators.

It sits beside existing ERP, EDI, and supplier systems, turns supply-chain records into FDA-required CTE/KDE evidence, and produces audit-ready exports without asking customers to replace their system of record.

## Start Here

- [Product proof](https://www.regengine.co/proof): download synthetic FSMA CSV, EPCIS 2.0 JSON-LD, and audit evidence bundles.
- [Public verifier](https://www.regengine.co/verify): check bundle hash-chain integrity without trusting RegEngine infrastructure.
- [Recall drill](https://www.regengine.co/proof/recall-drill): reproduce the synthetic recall-drill proof path.
- [Core repository](https://github.com/regengine/RegEngine): product application, API, frontend, evidence store, and export surfaces.
- [Inflow Lab](https://github.com/regengine/inflow-lab): deterministic simulator for demos, onboarding, and ingestion testing.

## Product Spine

The product is focused on one narrow compliance spine:

```text
source records
  -> Inflow Workbench preflight
  -> CTE/KDE normalization
  -> readiness scoring and fix queue
  -> commit gate
  -> tenant-scoped evidence store
  -> audit, recall drill, and FDA export surfaces
```

## What Is Demonstrable Today

- FSMA CTE/KDE intake through webhook, CSV, EPCIS 2.0, and EDI-oriented paths.
- Inflow Workbench preflight, readiness scoring, fix queue, scenario replay, and commit-gate workflow.
- Tenant-scoped evidence persistence with hash-chain and audit-chain verification surfaces.
- FDA 21 CFR 1.1455 spreadsheet exports, EPCIS 2.0 JSON-LD export scaffolding, recall-drill reporting, and public bundle verification.
- A deterministic Inflow Lab simulator for demos, onboarding, ingestion testing, and design-partner walkthroughs.

## Repositories

| Repository | Purpose | Status | License |
| --- | --- | --- | --- |
| [RegEngine](https://github.com/regengine/RegEngine) | Core FastAPI and Next.js product: ingestion, Inflow Workbench, validation, evidence persistence, audit, and FDA export. | Pre-production, actively hardened. | Source-visible proprietary (verifier tools Apache 2.0) |
| [inflow-lab](https://github.com/regengine/inflow-lab) | Mock-first FSMA simulator that emits RegEngine-compatible CTE/KDE payloads for demos, onboarding, smoke tests, and live-ingest trials. | Demo and testing companion. | Apache 2.0 |
| [.github](https://github.com/regengine/.github) | Public organization profile and GitHub presentation layer. | Documentation-only. | Documentation-only |

## What RegEngine Is Not

- Not an ERP, inventory system, or order-management system.
- Not a broad multi-vertical regulatory platform.
- Not an AI-first product; ML may assist normalization, but the product value is deterministic traceability evidence.
- Not a claim of regulatory approval, FDA certification, or broad production adoption.

## Status

- Stage: pre-production, design-partner focused.
- Product wedge: FSMA 204 food traceability.
- Primary promise: turn messy supplier and ERP records into verifiable evidence and exports inside the 24-hour FDA response window.
- Product discipline: public claims should link back to checked-in code, tests, runbooks, or the public proof surfaces above.
