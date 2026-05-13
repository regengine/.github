# RegEngine

RegEngine is an FSMA 204 traceability evidence layer for food suppliers and operators.

It sits beside existing ERP, EDI, and supplier systems, turns supply-chain records into FDA-required CTE/KDE evidence, and produces audit-ready exports without asking customers to replace their system of record.

## Current Product State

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

What is demonstrable today:

- FSMA CTE/KDE intake through webhook, CSV, EPCIS 2.0, and EDI-oriented paths.
- Inflow Workbench preflight, readiness scoring, fix queue, scenario replay, and commit-gate workflow.
- Tenant-scoped evidence persistence with hash-chain and audit-chain verification surfaces.
- FDA 21 CFR 1.1455 spreadsheet exports, EPCIS 2.0 JSON-LD export scaffolding, recall-drill reporting, and public bundle verification.
- A deterministic Inflow Lab simulator for demos, onboarding, ingestion testing, and design-partner walkthroughs.

Public proof surfaces:

- [regengine.co/proof](https://regengine.co/proof) - synthetic FSMA bundle downloads.
- [regengine.co/verify](https://regengine.co/verify) - public hash-chain bundle verifier.
- [regengine.co/proof/recall-drill](https://regengine.co/proof/recall-drill) - synthetic recall-drill proof path.

## Repositories

### [RegEngine](https://github.com/regengine/RegEngine)

Core product repository.

- FastAPI backend plus Next.js frontend.
- FSMA ingestion, Inflow Workbench, validation, compliance scoring, audit evidence, and FDA export.
- Tenant, user, API-key, audit-log, and production-boundary controls.
- Pre-production codebase with active hardening around auth, tenant isolation, schema validation, and deploy safety.

### [inflow-lab](https://github.com/regengine/inflow-lab)

Simulator and demo repository.

- Generates realistic FSMA lifecycle events and RegEngine-compatible ingest payloads.
- Supports local mock demos, shared demo environments, live-ingest trials, pressure testing, and remote smoke checks.
- Stays separate from the customer-facing production application.

## What RegEngine Is Not

- Not an ERP, inventory system, or order-management system.
- Not a broad multi-vertical regulatory platform.
- Not an AI-first product; ML may assist normalization, but the product value is deterministic traceability evidence.
- Not a claim of regulatory approval, FDA certification, or broad production adoption.

## Status

- Stage: pre-production, design-partner focused.
- Product wedge: FSMA 204 food traceability.
- Primary promise: turn messy supplier and ERP records into verifiable evidence and exports inside the 24-hour FDA response window.
