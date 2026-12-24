# Sebastián Postigo

**Full-Stack Developer · Python · Java · TypeScript** — Arequipa, Peru (UTC-5).<br>
Available now for a full-stack or Odoo developer role, on-site in Arequipa or remote, full-time or contract.<br>
Since May 2026 I've been building full-time: Ghostly, a personal-finance app in private beta, and the projects below.

🌐 [sebpostigo.vercel.app](https://sebpostigo.vercel.app) · 📄 [CV (ES)](https://sebpostigo.vercel.app/cv.pdf) / [CV (EN)](https://sebpostigo.vercel.app/cv-en.pdf) · 💼 [LinkedIn](https://www.linkedin.com/in/sebpostigo) · 📧 sebpost02@gmail.com

---

### Experience

**Odoo 19 Developer** — Inbrasol Web Services · *Nov 2025 – Apr 2026*
- Custom Odoo 19 modules for 8+ clients (veterinary and IT-hardware retail, facilities services, ISO consulting, mining valves): supervisor-approved purchase requests, product laboratories, dining reservations.
- Built an ISO quoting engine (CPQ) that turns the client's spreadsheet pricing rules (sites, headcount, standard) into code, with eight proposal templates; quoting no longer depends on the one person who understood them.
- Customized QWeb invoice, ticket, inventory and transport formats; ported custom modules from earlier Odoo versions to Odoo 19.
- Built an in-house Scrum app on Odoo 17 with a planning-poker widget in OWL.

**Software Developer Intern** — Neo Plus Business · *Feb – May 2025*
- Reorganized a Laravel 11 REST API by domain; JWT + SCRAM-SHA-256 auth with the cryptography kept in the database layer.
- Cut API response sizes by 60% by replacing JSON with MessagePack.

### Selected projects

| Project | What it shows | Proof |
|---|---|---|
| [rental-dashboard-spring](https://github.com/sebpost2/rental-dashboard-spring) | Java 25 / Spring Boot 4 API: Flyway, JPA, Spring Security (JWT in httpOnly cookie), SQL-side reports | 69 tests on Testcontainers, 80% coverage gate · [demo](https://rental-dashboard-java.vercel.app/login) |
| [fila](https://github.com/sebpost2/fila) | Live queue system in NestJS + PostgreSQL: 10 counters calling at once never get the same ticket (`FOR UPDATE SKIP LOCKED`) | 26 tests · [demo](https://fila-umber.vercel.app) |
| [job-alert-agent](https://github.com/sebpost2/job-alert-agent) | Python pipeline: scrapes job boards every 12h, LLM scoring, Notion + Telegram digest | 226 pytest tests, 98% coverage, mypy --strict · [dashboard](https://bevel-rose-8cb.notion.site/Job-Alert-Agent-Live-Dashboard-3674d098c1e7807aafe0cf6a3507e526) |
| [invoice-extractor](https://github.com/sebpost2/invoice-extractor) | Receipt photo → vision LLM → structured data; semantic search on pgvector (HNSW) | CI on every push · [demo](https://invoice-extractor-gules.vercel.app) |
| [invoice-chat](https://github.com/sebpost2/invoice-chat) | LLM agent with tool use (SQL, aggregates) over receipt data | 24 Promptfoo eval cases · [demo](https://invoice-chat-zeta.vercel.app) |
| Odoo 19 modules: [RUC/DNI lookup](https://github.com/sebpost2/l10n_pe_partner_lookup) · [tiered pricing](https://github.com/sebpost2/sale_tiered_pricing) · [supplier compare](https://github.com/sebpost2/purchase_supplier_compare) | Installable addons: SUNAT/RENIEC contacts, volume discounts with a margin guard, cheapest supplier with freight included | 74 tests in CI (Docker) |

More (with problem → approach → result write-ups) at **[sebpostigo.vercel.app](https://sebpostigo.vercel.app)**.

### Skills

- **Frontend:** TypeScript, React, Next.js, Tailwind
- **Backend:** Python (FastAPI, Pydantic), Java (Spring Boot, JPA), Node.js (NestJS), PHP (Laravel), REST, JWT/RBAC
- **Data & AI:** PostgreSQL, pgvector, SQL, Prisma, DuckDB · LLM tool use, embeddings, evals (Promptfoo), Groq, Vercel AI SDK
- **Quality & infra:** pytest, JUnit + Testcontainers, Vitest, Playwright, mypy --strict · GitHub Actions, Docker, Vercel, Render
- **ERP:** Odoo 17 and 19 (custom modules, ORM, QWeb, OWL, migrations)

### Education

B.S. in Computer Science — Universidad Católica San Pablo, Arequipa (2020 – 2025) · Spanish (native), English ([C2, EF SET 85/100](https://cert.efset.org/6r5LVe))<br>
Also: NASA Space Apps 2023 & 2024.
