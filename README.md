<p align="center">
  <img src="./assets/banner.svg" alt="Noman Khan — Full-Stack Web Developer" width="100%" />
</p>

<p align="center">
  <a href="https://your-portfolio-url.com"><img src="https://img.shields.io/badge/Portfolio-161b22?style=flat-square&logo=vercel&logoColor=e6edf3" alt="Portfolio" /></a>
  <a href="https://linkedin.com/in/your-handle"><img src="https://img.shields.io/badge/LinkedIn-161b22?style=flat-square&logo=linkedin&logoColor=e6edf3" alt="LinkedIn" /></a>
  <a href="https://x.com/nomankhxn"><img src="https://img.shields.io/badge/X_/_Twitter-161b22?style=flat-square&logo=x&logoColor=e6edf3" alt="X" /></a>
  <a href="mailto:your-email@example.com"><img src="https://img.shields.io/badge/Email-161b22?style=flat-square&logo=gmail&logoColor=e6edf3" alt="Email" /></a>
</p>

---

I build production web applications end-to-end—from operator-friendly interfaces down to PostgreSQL schemas, auth boundaries, and automated test suites. Most of my recent work spans **B2B financial reporting**, **Shopify e-commerce systems**, and **internal business tools** where reliability and clean UX matter more than hype.

### Now

- **Shipping** — Finishing the final stretch of [**GreenMist**](https://greenmist-website.vercel.app) (guest booking storefront + companion staff operations console).
- **Deepening** — TypeScript backend engineering: SQL, HTTP servers, file servers & CDNs, Docker, web security, and Pub/Sub architecture.
- **Open to** — Full-Stack and Frontend Engineering roles (`React` · `Next.js` · `TypeScript`).

---

### Selected Work

#### 1. AI Financial & Accounting Reporting SaaS *(Production Contract — NDA)*
Core frontend and full-stack contributor on an AI-powered accounting review and financial reporting platform for accounting firms and multi-firm operators, primarily owning the dynamic report rendering engine alongside workspace views and stability fixes.
> `Next.js` · `React` · `TypeScript` · `Recharts` · `Stripe` · `Descope` · `PostHog`

<details>
<summary>Technical highlights</summary>

- **Dynamic Report Engine** — Built the frontend renderer powering two distinct report formats: **accounting quality assessments** (quality scores, severity breakdowns, and step-by-step remediation plans) and **executive financial reports** (KPI summaries, period-over-period **Recharts** visualizations, and plain-English financial narratives), parsing raw structured JSON payloads and dynamically mapping `sectionId` and node types to modular UI components.
- **Workspace & Stability** — Built a compact dashboard view and resolved critical UI and state bugs across the **Clients** and **Team Access** pages.
- **Full-Stack & Integrations** — Implemented **Next.js** backend endpoints using an AI-assisted workflow, and contributed to **Stripe** billing touchpoints, **Descope** role-based auth, and **PostHog** analytics.

</details>

#### 2. Shopify B2B Wholesale App *(Production Contract)*
Modernized a multi-tenant B2B wholesale platform across **80 routes** and **5 Shopify extensions**, using a structured AI-assisted engineering workflow to accelerate large-scale refactoring without sacrificing production reliability.
> `React Router v7` · `TypeScript` · `Prisma` · `PostgreSQL` · `Shopify Polaris` · `Tailwind CSS` · `Vitest`

<details>
<summary>Technical highlights</summary>

- Executed a spec-driven, AI-assisted migration from Remix to **React Router v7** (alongside Prisma and Tailwind upgrades), breaking complex refactors into small, verifiable milestones.
- Engineered per-theme storefront isolation supporting **Horizon, Dawn, Trade, and Prestige** Shopify themes without style leakage.
- Guardrailed AI-accelerated changes with strict TypeScript checks and **550+ automated Vitest tests** covering core business and storefront flows.

</details>

#### 3. Retail Showroom POS & ERP *(Full-Stack Client System)*
Designed and built an end-to-end, tablet-first showroom management platform covering point-of-sale billing, inventory, dispatch logistics, credit ledgers, and supplier accounting.
> `React 19` · `TypeScript` · `Refine v5` · `Tailwind CSS v4` · `Supabase` · `PostgreSQL` · `@react-pdf/renderer`

<details>
<summary>Technical highlights</summary>

- **Split-Screen POS & Invoicing** — Built a fast showroom checkout supporting category filtering, live stock validation, quick delivery scheduling, partial/advance settlements across payment modes, quotations & invoices, and instant PDF receipt generation.
- **Dispatch & COD Safeguards** — Engineered an urgency-ranked delivery queue with driver notes, overdue alerts, and an explicit **COD Safeguard workflow** that enforces either cash settlement or credit-ledger conversion before closing a delivery.
- **Full Showroom Accounting Loop** — Implemented customer Khata account statements, partial balance collection synced with fulfillment state, petty cash tracking, supplier/workshop inward bills and advances, and floor-price margin controls with a showroom privacy toggle.
- **Data Integrity & Testing** — Backed financial mutations and stock updates with **Supabase** (PostgreSQL, RLS, and atomic RPCs) and **420+ automated tests**.

</details>

#### 4. GreenMist — Multi-Property Hotel Booking & Operations *(Personal Project)*
A two-app hospitality platform for three boutique estates in Munnar backed by a shared Supabase/PostgreSQL database: a live guest booking storefront paired with an internal staff operations console *(in active development)*.
> `Next.js` · `React` · `TypeScript` · `Tailwind CSS` · `Supabase` · `PostgreSQL`

**[Live Booking Site](https://greenmist-website.vercel.app)** *(includes 1-click demo login)* · **[Source Code](https://github.com/NomanKhan13/greenmist-website)**

<details>
<summary>Technical highlights</summary>

- **Guest Booking Engine** — Built a URL-synced multi-property search and availability flow across three estates, complete with live room inventory counts, a slide-over stay customizer (per-stay and per-night add-ons with real-time 18% tax calculation), checkout confirmation, and downloadable receipts.
- **Self-Service Guest Portal** — Implemented authentication (with a 1-click demo account for instant review), profile and password management, and a reservations hub supporting live stay modifications, cancellations, and one-click rebooking.
- **Staff Operations Console *(In Progress)*** — Building the companion React/Vite admin portal featuring a multi-property guest manifest with multi-field filtering/sorting, a 3-step staff booking workflow with real-time availability checks and ID capture, and room inventory management drawers.

</details>

---

### Technical Toolkit

<p>
  <img src="https://skillicons.dev/icons?i=ts,react,nextjs,tailwind,nodejs,postgres,supabase,prisma,vitest,git,linux,vercel&theme=dark" alt="Technical Toolkit" />
</p>

| Area | Tools & Focus |
| :--- | :--- |
| **Frontend & UI** | TypeScript, React 19, Next.js, React Router v7, Tailwind CSS v4, shadcn/ui, TanStack Query & Table, React Hook Form, Zod |
| **Backend & Data** | Node.js, PostgreSQL, Supabase (Auth, RLS, PL/pgSQL RPCs), Prisma, GraphQL |
| **Platforms & Quality** | Vitest, Shopify Admin & Storefront APIs, Stripe, Descope, PostHog, Vercel |

---

### How I Build

- **Strict types, tested paths** — TypeScript + Zod at the boundaries, automated tests around billing, auth, and state-heavy workflows.
- **AI with engineering guardrails** — Structured, spec-driven AI workflows to move faster on large refactors and feature builds, verified through scoped diffs, strict types, and automated tests.
- **Clarity over noise** — Interfaces built for people who actually use them all day: fast feedback, legible hierarchy, zero unnecessary clutter.
- **Own the full vertical** — Comfortable jumping from a Tailwind layout bug straight into a PostgreSQL RLS policy or GraphQL query.
