# Backend Architecture Case Studies

Sanitized architecture notes, design decisions, and measured metrics for production and staging backend systems whose source repositories are private.

No proprietary source code, credentials, internal URLs, or client data are included here.

## Case Studies

| System | Role | Core Stack | Key Metrics |
| :--- | :--- | :--- | :--- |
| [POS-Godinov](./pos-godinov.md) | Lead Backend & System Architect | Go 1.26+, `net/http`, PostgreSQL 17, PASETO v4, Docker, Next.js | 247 HTTP endpoints · 61 SQL migrations · 57 test files · ~14 tenants/outlets · `<100 MB` idle RAM on 1 GB RAM / 10 GB disk server |
| [Faiz Medica](./faiz-medica.md) | Backend Engineer | PHP 8.3, Laravel, Passport OAuth2, MySQL 9.0, Pest, Midtrans, KirimChat | 72 API route definitions · 174 Pest tests across 37 test files |
| [PKBM Nurul Ilmi](./pkbm-nurul-ilmi.md) | Backend Engineer | Express.js, GraphQL, Apollo Server, PostgreSQL | 43 GraphQL API endpoints |

## Selected Open Source

- **[rokartur/rscode](https://github.com/rokartur/rscode/issues/2098)** — Diagnosed missing Linux Wayland `wl_touch` input via binary symbol inspection and XWayland checks ([Issue #2098](https://github.com/rokartur/rscode/issues/2098)), reviewed [PR #2109](https://github.com/rokartur/rscode/pull/2109) (all 3 observations addressed in `4f0fa62`), and verified tap and scroll behavior on physical Arch Linux / Hyprland touchscreen hardware.

## Contact

- Portfolio: [fachriakbar.me](https://fachriakbar.me)
- LinkedIn: [linkedin.com/in/fachri-akbar-kutubi](https://www.linkedin.com/in/fachri-akbar-kutubi)
- Email: `fachriakbarkutubi@gmail.com`
