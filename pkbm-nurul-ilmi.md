# PKBM Nurul Ilmi — Institutional Web Platform API

**Role:** Backend Engineer  
**Stack:** Express.js, GraphQL, Apollo Server, PostgreSQL  
**Live site:** [pkbmnurulilmi.sch.id](https://pkbmnurulilmi.sch.id)

## Overview

Backend API powering curriculum delivery, content management, and online student admissions for PKBM Nurul Ilmi.

```mermaid
flowchart LR
    Web["Web Platform"] --> GQL["Express.js +\nApollo Server (GraphQL)"]
    GQL --> DB[("PostgreSQL")]
```

## Key Details

- **API surface:** 43 GraphQL endpoints serving public curriculum/information pages, admissions workflows, and admin content management.
- **Typed schema contract:** GraphQL schema via Apollo Server gives the frontend predictable query shapes and avoids over-fetching across admissions and CMS screens.
- **Relational persistence:** PostgreSQL stores structured admissions, curriculum, and administrative records.
