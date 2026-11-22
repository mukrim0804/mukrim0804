### Hi, I'm Mukrim — Full-Stack Web Developer

Lulusan **S1 Teknik Komputer (Universitas Negeri Makassar · IPK 3.82)** yang fokus membangun aplikasi web terstruktur berbasis **Laravel, Vue 3, Inertia.js, REST API, dan MySQL** dengan perhatian tinggi pada integritas data, concurrency, keamanan backend, dan performa produksi.

[![Portfolio](https://img.shields.io/badge/Portfolio-mukrim.my.id-1D4ED8?style=flat-square&logo=googlechrome&logoColor=white)](https://mukrim.my.id)
[![Email](https://img.shields.io/badge/Email-mukrim0804%40gmail.com-334155?style=flat-square&logo=gmail&logoColor=white)](mailto:mukrim0804@gmail.com)
[![Publication](https://img.shields.io/badge/SINTA_2_Publication-JUTIF_2026-0F766E?style=flat-square&logo=googlescholar&logoColor=white)](https://doi.org/10.52436/1.jutif.2026.7.5.5790)

---

### Interactive Live Demos (Zero-Auth Sandbox)

Seluruh live demo di bawah ini dirancang **tanpa login** — terisi data awal otomatis, dilengkapi tombol **Reset Demo**, dan memiliki **Telemetry / Proof Indicator** agar rekruter dapat menguji implementasi teknis secara langsung dalam waktu di bawah 1 menit.

> *Source code proyek portofolio disimpan pada repository private dan tersedia untuk code walkthrough saat technical interview.*

| Project | Fokus Rekayasa | Tech Stack | Live Demo |
|---|---|---|---|
| **Engineering Kanban Workbench** | Zero-Spinner Inertia Hydration, Pinia Optimistic UI + Auto-Rollback (`HTTP 500`), Fractional Indexing `DECIMAL(20,10)` & Auto-Rebalancing | Laravel 13, Inertia.js, Vue 3, Pinia, Tailwind v4 | [kanban.mukrim.my.id](https://kanban.mukrim.my.id) |
| **Aplikasi Kasir UMKM (Mini POS)** | Atomic Checkout (`DB::transaction`), InnoDB Row-Level Locking, Anti-Spam Sandbox & Rollback Simulation | Laravel 13, MySQL, JavaScript | [kasir.mukrim.my.id](https://kasir.mukrim.my.id) |
| **Nusantara Weather API** | Decoupled Service Layer, Laravel Cache TTL Telemetry (`HIT`/`MISS`), Graceful Fallback saat Upstream Down | Laravel 13, Open-Meteo API, Chart.js | [weather.mukrim.my.id](https://weather.mukrim.my.id) |
| **Karta & Co. — Booking Antrean** | Concurrency Guard, Anti Double-Booking, Validasi Slot Waktu & Jadwal Layanan | Laravel, MySQL, JavaScript | [antrean.mukrim.my.id](https://antrean.mukrim.my.id) |
| **GeoField Perimeter — Absensi Anti-Curang** | Server-Side Timestamp Validation, Haversine Geofencing di Backend, Anti Fake-GPS | Laravel, MySQL, Geolocation | [absen.mukrim.my.id](https://absen.mukrim.my.id) |

---

### Architecture Highlight — Hybrid Inertia + Pinia Optimistic UI

```mermaid
flowchart LR
    A["GET / (Initial Load)"] --> B["Laravel Controller"]
    B -->|"Inertia Props (0 extra fetch)"| C["Vue 3 + Pinia Store"]
    C -->|"0ms Optimistic Update + Deep Snapshot"| D["Background JSON Sync"]
    D -->|"200 OK (1 UPDATE Fractional Index)"| E["Commit Position + Telemetry"]
    D -->|"500 / 422 (Simulated Failure)"| F["Auto-Rollback Snapshot"]
```

---

### Core Tech Stack

**Backend & Architecture**

![PHP](https://img.shields.io/badge/PHP_8.3-777BB4?style=flat-square&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel_13-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![REST API](https://img.shields.io/badge/REST_API-0F766E?style=flat-square)
![PHPUnit](https://img.shields.io/badge/PHPUnit-3C9CD7?style=flat-square)

**Frontend & Tooling**

![Vue.js](https://img.shields.io/badge/Vue_3-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white)
![Inertia.js](https://img.shields.io/badge/Inertia.js-9553E9?style=flat-square&logo=inertia&logoColor=white)
![Pinia](https://img.shields.io/badge/Pinia-FFD859?style=flat-square&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_v4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript_ES6+-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

---

### Research & Engineering Background

- **First Author — SINTA 2 Accredited Journal (JUTIF, Vol. 7 No. 5, 2026):** *"Efficient Household Waste Material Classification Using Artificial Neural Network with RGB–HSV Color and Shape Features"* ([DOI](https://doi.org/10.52436/1.jutif.2026.7.5.5790))
- **Full-Stack Developer Intern:** Pengalaman pengembangan aplikasi manajemen web, integrasi REST API frontend–backend, debugging, dan pemeliharaan sistem produksi.
- **Open for Opportunities:** Terbuka untuk peran **Full-Stack Web Developer**, **Backend Developer (Laravel)**, maupun kolaborasi proyek rekayasa perangkat lunak → **[mukrim.my.id](https://mukrim.my.id)**
