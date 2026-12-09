### Hi, I'm Mukrim — Full-Stack Web Developer & Software Engineer

Computer Engineering graduate (**Universitas Negeri Makassar · GPA 3.82/4.00**) building production-ready web applications with **Laravel, Vue 3, TypeScript, PostgreSQL 16, MySQL, Redis, Docker, and Rust/WebAssembly** — focused on transactional integrity, concurrency safety, application security, and automated verification.

[![Portfolio](https://img.shields.io/badge/Portfolio-mukrim.my.id-1D4ED8?style=flat-square&logo=googlechrome&logoColor=white)](https://mukrim.my.id/?lang=en)
[![Email](https://img.shields.io/badge/Email-mukrim0804%40gmail.com-334155?style=flat-square&logo=gmail&logoColor=white)](mailto:mukrim0804@gmail.com)
[![Publication](https://img.shields.io/badge/SINTA_2_Publication-JUTIF_2026-0F766E?style=flat-square&logo=googlescholar&logoColor=white)](https://doi.org/10.52436/1.jutif.2026.7.5.5790)

---

### Public Production Projects & Live Zero-Auth Demos

All 7 repositories below are **public, containerized (multi-stage non-root Docker), bilingual (EN/ID synced across subdomains), and verified by GitHub Actions CI**. Every live demo runs in an isolated **Zero-Auth Sandbox** with sample data, 1-click Reset, and live backend telemetry so reviewers can test real behavior in under 60 seconds without creating an account.

| Project & Repo | Engineering Focus | Live Demo & API Docs | CI Status |
|---|---|---|---|
| [**LocalDoc**](https://github.com/mukrim0804/docstool) | 100% client-side Rust/WASM (`-O3`) in Web Workers (PDF/DOCX/image tools, zero upload), Vue 3 + strict TypeScript, 23 Cargo tests, 0 Clippy warnings, read-only unprivileged Nginx Docker | [docs.mukrim.my.id](https://docs.mukrim.my.id/?lang=en) | [![CI](https://github.com/mukrim0804/docstool/actions/workflows/ci.yml/badge.svg)](https://github.com/mukrim0804/docstool/actions/workflows/ci.yml) |
| [**PacketFlow**](https://github.com/mukrim0804/gamepacketflow) | 60fps HTML5 Canvas + Vue 3 strict TypeScript, 7-layer deterministic anti-cheat & HMAC-SHA256 run tokens, PG16 mixed-direction leaderboard index (`0.028 ms`), 421 PHPUnit assertions | [flow.mukrim.my.id](https://flow.mukrim.my.id/?lang=en) | [![CI](https://github.com/mukrim0804/gamepacketflow/actions/workflows/ci.yml/badge.svg)](https://github.com/mukrim0804/gamepacketflow/actions/workflows/ci.yml) |
| [**Engineering Kanban**](https://github.com/mukrim0804/projectkanban) | Laravel + Inertia.js + Vue 3 strict TypeScript + Pinia Optimistic UI (`0 ms` + HTTP 500 rollback), `DECIMAL(20,10)` Fractional Indexing (`0.058 ms` PG16 `Index Scan`), `/api/health` | [kanban.mukrim.my.id](https://kanban.mukrim.my.id/?lang=en) | [![CI](https://github.com/mukrim0804/projectkanban/actions/workflows/ci.yml/badge.svg)](https://github.com/mukrim0804/projectkanban/actions/workflows/ci.yml) |
| [**Queue & Booking**](https://github.com/mukrim0804/projectantrean) | Database-enforced anti-double booking (`HTTP 409` across PG16 & MySQL 8), Redis 7 async Queue Worker (`RecordBookingAuditJob`), Playwright Chromium E2E, OpenAPI 3.1 | [antrean.mukrim.my.id](https://antrean.mukrim.my.id/?lang=en) · [API Docs](https://antrean.mukrim.my.id/docs/api) | [![CI](https://github.com/mukrim0804/projectantrean/actions/workflows/ci.yml/badge.svg)](https://github.com/mukrim0804/projectantrean/actions/workflows/ci.yml) |
| [**Mini POS (SME Cashier)**](https://github.com/mukrim0804/projectcatalog) | Atomic `DB::transaction` checkout with sorted `SELECT ... FOR UPDATE` (`LockRows` verified on PG16), historical price snapshots, OpenAPI 3.1, PII-free JSON logs, 26 PHPUnit tests | [kasir.mukrim.my.id](https://kasir.mukrim.my.id/?lang=en) · [API Docs](https://kasir.mukrim.my.id/docs/api) | [![CI](https://github.com/mukrim0804/projectcatalog/actions/workflows/ci.yml/badge.svg)](https://github.com/mukrim0804/projectcatalog/actions/workflows/ci.yml) |
| [**GeoField Perimeter**](https://github.com/mukrim0804/projectabsensi) | Server Authority Clock, 100m Haversine GPS geofencing, client-side E2EE Timemark photos (RSA-OAEP + AES-256-GCM), 10-min ephemeral vault, PG16 composite indexes (`0 Seq Scan`) | [absen.mukrim.my.id](https://absen.mukrim.my.id/?lang=en) | [![CI](https://github.com/mukrim0804/projectabsensi/actions/workflows/ci.yml/badge.svg)](https://github.com/mukrim0804/projectabsensi/actions/workflows/ci.yml) |
| [**Weather Public API**](https://github.com/mukrim0804/dashboardapi) | Redis 7 TTL caching (`phpredis`), IP `RateLimiter` (`HTTP 429`), graceful upstream fallback + structured JSON logging, OpenAPI 3.1, `/api/health`, 337 PHPUnit assertions | [weather.mukrim.my.id](https://weather.mukrim.my.id/?lang=en) · [API Docs](https://weather.mukrim.my.id/docs/api) | [![CI](https://github.com/mukrim0804/dashboardapi/actions/workflows/ci.yml/badge.svg)](https://github.com/mukrim0804/dashboardapi/actions/workflows/ci.yml) |

---

### Core Tech Stack

**Backend, Databases & APIs**

![PHP](https://img.shields.io/badge/PHP_8.3-777BB4?style=flat-square&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel_13-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_16-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL_8-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis_7-DC382D?style=flat-square&logo=redis&logoColor=white)
![OpenAPI](https://img.shields.io/badge/OpenAPI_3.1-6BA539?style=flat-square&logo=openapiinitiative&logoColor=white)
![REST API](https://img.shields.io/badge/REST_API-0F766E?style=flat-square)

**Frontend & Client-Side Systems**

![Vue.js](https://img.shields.io/badge/Vue_3-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript_(strict)-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Inertia.js](https://img.shields.io/badge/Inertia.js-9553E9?style=flat-square&logo=inertia&logoColor=white)
![Pinia](https://img.shields.io/badge/Pinia-FFD859?style=flat-square&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_v4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![WebAssembly](https://img.shields.io/badge/WebAssembly-654FF0?style=flat-square&logo=webassembly&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)

**Infrastructure, CI/CD & Testing**

![Docker](https://img.shields.io/badge/Docker_(Multi--Stage)-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![PHPUnit](https://img.shields.io/badge/PHPUnit-3C9CD7?style=flat-square)
![Playwright](https://img.shields.io/badge/Playwright_E2E-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

---

### Background & Engineering Highlights

- **Junior Programmer Intern — CV. Afila Media Karya (Jun–Oct 2025):** Built management web interfaces, integrated frontend–backend REST APIs, and handled systematic root-cause debugging and production maintenance.
- **First Author — SINTA 2 Accredited Journal (JUTIF, Vol. 7 No. 5, 2026):** *"Efficient Household Waste Material Classification Using Artificial Neural Network with RGB–HSV Color and Shape Features"* ([DOI](https://doi.org/10.52436/1.jutif.2026.7.5.5790)).
- **Production-First Engineering Habits:** Dual-driver PostgreSQL 16 + MySQL 8 testing, `EXPLAIN (ANALYZE, BUFFERS)` query verification, stateless `/api/health` probes, PII-free structured JSON logging, and 1-command `docker compose up --build` setups across all public repos.
- **Open to Opportunities:** Junior / Entry-Level **Full-Stack Web Developer**, **Backend Developer (Laravel / PHP)**, **Software Engineer**, **Frontend Developer (Vue 3 / TypeScript)**, and **QA Automation / SDET** → **[mukrim.my.id](https://mukrim.my.id/?lang=en)**
