# Faiz Medica — Telemedicine & Electronic Medical Record API

**Role:** Backend Engineer  
**Stack:** PHP 8.3, Laravel, Passport OAuth2, MySQL 9.0, Midtrans, KirimChat WhatsApp Webhooks, Pest  
**Status:** Internal Staging

## Problem

Clinics running remote consultations need strict auth boundaries between patients, doctors, and admins, accurate ICD-10 medical records, automated payment verification, privacy-preserving messaging, and fast triage assistance.

## Architecture Overview

```mermaid
flowchart LR
    Patient["Patient / Doctor Clients"] --> API["Laravel REST API\n(Passport OAuth2)"]
    API --> MySQL[("MySQL 9.0\nEMR + Vector Store")]
    Midtrans["Midtrans Webhooks"] --> API
    WA["KirimChat WhatsApp\nWebhooks"] --> API
    API --> RAG["AI Triage\n(Cosine Similarity RAG)"]
    RAG --> MySQL
```

## Key Design Decisions

- **OAuth2 & role separation:** Laravel Passport secures 72 API route definitions (including 17 `apiResource` declarations, most scoped with `only(...)`).
- **Payment automation:** Midtrans webhook handlers validate consultation fee settlement asynchronously before enabling protected flows.
- **Privacy-preserving messaging:** KirimChat WhatsApp webhooks mediate masked communication between doctors and patients without exposing direct personal numbers.
- **Custom MySQL 9.0 RAG:** Implemented cosine-similarity vector retrieval directly inside MySQL 9.0 to support the AI triage assistant without adding a separate vector database dependency.

## Verification

- **Routes:** 72 API route definitions in `routes/api.php`.
- **Automated tests:** 174 Pest test cases across 37 test files covering core API behavior and domain workflows.
