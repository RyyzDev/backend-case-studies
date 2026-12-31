# POS-Godinov — Offline-First Multi-Tenant POS & ERP

**Role:** Lead Backend & System Architect  
**Stack:** Go 1.26+ (`net/http`), PostgreSQL 17, Next.js (React 19), Docker, Nginx, GitHub Actions, PASETO v4

## Problem

Small and mid-sized retail/F&B outlets need fast, reliable point-of-sale and inventory management that keeps operating during intermittent internet connections, isolates tenant data strictly, and runs economically on constrained VPS hardware.

## Architecture Overview

```mermaid
flowchart LR
    Clients["Web / Android / Menu / Supplier Clients"] --> Nginx["Nginx Reverse Proxy"]
    Nginx --> API["Go net/http API\n(Clean Architecture)"]
    API --> Auth["PASETO v4 Local Tokens\n+ RBAC Middleware"]
    Auth --> DB[("PostgreSQL 17\nDatabase-per-Tenant + RLS")]
    Clients -.->|"Offline Queue"| Sync["Background Reconciliation"]
    Sync --> API
```

## Key Design Decisions

- **Database-per-Tenant isolation:** Each tenant operates in an isolated schema managed through automated migrations (`golang-migrate`, 61 SQL migrations / 122 up-down files), reducing cross-tenant leak risk.
- **Defense in depth:** Local encrypted **PASETO v4** tokens paired with RBAC middleware and PostgreSQL Row-Level Security (RLS).
- **Financial & stock integrity:** Atomic Dual-Stock inventory tracking and shift cash drawer discrepancy calculations prevent race conditions and stock drift during concurrent checkout.
- **Offline-first synchronization:** Clients continue recording transactions offline and reconcile with the backend through background sync workflows.
- **Low resource footprint:** Choosing Go's standard `net/http` stack without heavy frameworks keeps the backend running under **100 MB idle RAM** on a **1 GB RAM / 10 GB disk** server.

## Delivery & Verification

- **API surface:** 247 active HTTP routes (`mux.HandleFunc`).
- **Database schema:** 61 SQL migrations (122 up/down SQL files).
- **Testing:** 57 unit and feature test files covering authentication, tenant isolation, shift reconciliation, inventory, payments, and sync contracts.
- **CI/CD:** Automated `test -> build -> container image -> registry push -> SSH pull -> compose up` pipeline averaging **7–10 minutes** end to end.
- **Scale:** Serving approximately **14 tenants/outlets**.
