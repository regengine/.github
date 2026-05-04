# RegEngine

RegEngine is FSMA 204 traceability infrastructure for food suppliers under retailer and regulatory pressure.

It converts supplier and ERP data into audit-ready evidence and FDA export material through a focused compliance pipeline.

## Repositories

### RegEngine

Core application for the RegEngine compliance system.

- FastAPI backend and Next.js frontend
- FSMA 204 ingestion, validation, compliance scoring, audit evidence, and FDA export
- Tenant-scoped data model with production security boundaries

### inflow-lab

Deterministic simulator for FSMA lifecycle events.

- Generates realistic CTE/KDE supply-chain event flows
- Supports demos, onboarding, and ingestion stress testing
- Stays separate from the customer-facing production application

## System Flow

```text
inflow-lab
  -> ingestion
  -> canonicalization
  -> validation
  -> evidence
  -> FDA export
```

## Status

- Pre-production
- Design partner stage
- Focused exclusively on FSMA 204 traceability

