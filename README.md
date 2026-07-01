# Ilaka

> **Hyperlocal community, event & class discovery — a two-sided mobile marketplace.**
> Discover events, classes, and communities in your immediate neighbourhood; let organisers list, sell tickets, and grow a local following.

<p align="left">
  <img alt="React Native" src="https://img.shields.io/badge/React_Native-20232A?logo=react&logoColor=61DAFB">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white">
  <img alt="NestJS" src="https://img.shields.io/badge/NestJS-E0234E?logo=nestjs&logoColor=white">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL_16-4169E1?logo=postgresql&logoColor=white">
  <img alt="PostGIS" src="https://img.shields.io/badge/PostGIS-336791?logo=postgresql&logoColor=white">
  <img alt="pgvector" src="https://img.shields.io/badge/pgvector-4169E1?logo=postgresql&logoColor=white">
  <img alt="Redis" src="https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white">
  <img alt="Status" src="https://img.shields.io/badge/status-in%20development-yellow">
</p>

*Ilaka* (from the Hindi/Urdu word for *neighbourhood*) is a founder-stage startup building a hyperlocal marketplace that connects local event organisers, tutors, and class instructors with participants nearby. This repository is a **public engineering showcase** — it documents the product, system architecture, and key technical decisions. The application source is kept in private repositories.

---

## Table of Contents

- [What it does](#what-it-does)
- [Screenshots](#screenshots)
- [Key features](#key-features)
- [System architecture](#system-architecture)
- [Tech stack](#tech-stack)
- [Engineering highlights](#engineering-highlights)
- [Data & money architecture](#data--money-architecture)
- [Security & compliance](#security--compliance)
- [Project status](#project-status)
- [My role](#my-role)
- [A note on the code](#a-note-on-the-code)

---

## What it does

Ilaka is a **single mobile app with two modes**. Every account starts as a participant; completing organiser onboarding (with KYC) unlocks an organiser workspace in the same app.

- **Participants** get a personalised, location-aware feed of events and classes nearby, register and pay in-app, and receive QR-coded digital tickets stored under *My Events*.
- **Organisers** create one-time, multi-day, or recurring listings, run KYC to receive payouts, check attendees in via QR, view anonymised analytics, and grow **communities** around their recurring classes.
- **Communities** are first-class: verified organisers with recurring listings can create neighbourhood communities that members join and follow for announcements.

The platform is **free for participants**; it monetises the organiser side through registration commissions, tiered organiser subscriptions, and promoted listings.

---

## Screenshots

> On-brand app screenshots go in [`docs/screenshots/`](docs/screenshots/). See the [folder guide](docs/screenshots/README.md) for the recommended shots (onboarding, discovery feed, event detail, checkout + ticket, communities, organiser dashboard).

<!--
Once screenshots are added, embed them here, e.g.:

| Discovery feed | Event detail | Digital ticket |
|:---:|:---:|:---:|
| ![Feed](docs/screenshots/feed.png) | ![Event](docs/screenshots/event.png) | ![Ticket](docs/screenshots/ticket.png) |
-->

---

## Key features

### For participants
- OTP-based phone login — no passwords
- Location + interest onboarding to personalise the feed
- Hyperlocal discovery ranked by proximity, preference, and semantic relevance
- In-app registration and secure payment via a licensed payment aggregator
- QR-coded digital tickets with a *My Events* wallet
- Join and follow neighbourhood communities

### For organisers
- Tiered KYC (Aadhaar OTP, PAN, penny-drop bank verification, liveness) with trust badges
- Listing builder: one-time, multi-day, and recurring schedules with automatic occurrence generation
- QR check-in for attendee verification at the door
- Anonymised, aggregated analytics dashboards (never raw participant PII)
- Subscription tiers and promoted-listing boosts for visibility
- Community creation and announcements for recurring classes

---

## System architecture

Ilaka's MVP is a **React Native app backed by a modular monolith** — chosen deliberately over microservices for a small team pre-product-market-fit: maximum velocity, transactional integrity across the registration → payment → ticketing path, and clean seams for future service extraction.

```mermaid
flowchart TB
    subgraph Client["📱 Mobile App — React Native + Expo (TypeScript)"]
        U["Participant mode"]
        O["Organiser workspace"]
    end

    subgraph Edge["Edge / Gateway"]
        GW["API Gateway<br/>TLS · rate-limit · WAF · min-version"]
        WS["WebSocket Gateway<br/>(RealtimeAdapter)"]
    end

    subgraph App["Modular Monolith — NestJS"]
        direction LR
        M1["Identity & Consent"]
        M2["Discovery"]
        M3["Listings"]
        M4["Communities"]
        M5["Registration & Ticketing"]
        M6["Payments & Ledger"]
        M7["Settlement"]
        M8["KYC & Trust"]
        M9["Subscriptions & Boosts"]
        M10["Analytics"]
        M11["Notifications · Media · Admin"]
    end

    BUS["Domain Event Bus (in-process)"]
    Q["Async Workers — BullMQ<br/>(via QueueProvider)"]

    subgraph Data["Data Layer"]
        PG[("PostgreSQL 16<br/>+ PostGIS + pgvector")]
        RD[("Redis<br/>cache · OTP · locks · pub/sub")]
        OS[("Object Storage<br/>images · KYC artefacts")]
    end

    subgraph Ext["Third parties (adapter interfaces)"]
        PA["Payment Aggregator"]
        KYC["KYC vendor"]
        SMS["SMS / OTP (DLT)"]
        MAP["Maps / geocoding"]
    end

    Client --> GW --> App
    Client <--> WS
    App --> BUS --> Q
    App --> Data
    Q --> Data
    WS <--> RD
    App -. "PaymentGateway" .-> PA
    App -. "KycGateway" .-> KYC
    App -. "OTP adapter" .-> SMS
    App -. "geo adapter" .-> MAP
```

**Design principle — everything external is behind an interface.** Business logic imports only abstractions (`PaymentGateway`, `KycGateway`, `QueueProvider`, `RealtimeAdapter`), never the concrete vendor SDK or infrastructure client. This keeps the money path testable with mocks and makes vendors swappable without touching domain code.

---

## Tech stack

| Concern | Choice | Why |
|---|---|---|
| **Mobile** | React Native + Expo (TypeScript) | Single codebase for Android + iOS; shared language with backend; native camera/push/geo |
| **Backend** | Node.js + NestJS (modular monolith) | First-class modules & DI; in-process domain event bus; strong seams for future extraction |
| **Database** | PostgreSQL 16 | Relational integrity for the money path in one transactional store |
| **Geospatial** | PostGIS | `ST_DWithin` radius queries power the hyperlocal feed |
| **Semantic search** | pgvector | Vector similarity in dedicated embedding tables (HNSW/IVFFlat) |
| **Cache / ephemeral** | Redis | OTP store, rate limits, feed cache, slot locks, pub/sub fan-out |
| **Jobs / queue** | BullMQ (behind `QueueProvider`) | Webhooks, refunds, settlement runs, occurrence & embedding generation |
| **Real-time** | WebSocket gateway + `RealtimeAdapter` (Redis pub/sub) | Live organiser/check-in/community updates; adapter is swap-compatible |
| **Object storage** | S3-compatible bucket | CDN-served media + private encrypted KYC artefacts |
| **Payments** | RBI-licensed payment aggregator (split settlement) | Commission + T+1/T+2 payouts |
| **Admin console** | React (Vite) internal web app | Moderation, KYC review, disputes, feature flags |
| **CI/CD & observability** | GitHub Actions · Sentry · Prometheus/Grafana | Money-path and WebSocket alerting are mandatory |

---

## Engineering highlights

A few decisions I think are worth calling out (documented as ADRs internally):

- **Modular monolith over microservices.** One deployable, strictly separated modules, no cross-module imports — communication only via the domain event bus or defined service interfaces. Payments and Analytics are pre-planned extraction candidates, with the queue and event-bus contracts as the seams.
- **Double-entry ledger for all money movement.** Five named accounts, every transaction posts balanced debit/credit pairs, append-only, with a nightly invariant check. Built-in reconciliation and clean tax reporting instead of a fragile single-entry log.
- **Dedicated embedding tables, not a vector column on `listings`.** Isolates embedding-model changes (e.g. a dimension change) from the transactional table — re-indexing never touches OLTP rows.
- **Analytics schema separation.** Organiser dashboards read only `analytics_*` tables, written by async workers — the reporting workload can never degrade the money path.
- **Adapter pattern for infra + vendors.** `QueueProvider`, `RealtimeAdapter`, `PaymentGateway`, `KycGateway` — consistent seams that keep the core swap-compatible and unit-testable.
- **Privacy-first data exposure.** No member directory over the API; communities expose only a denormalised `member_count` and an anonymous avatar snippet. Organiser analytics are aggregated and anonymised — never raw participant PII.

See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) for a deeper walkthrough.

---

## Data & money architecture

The registration → payment → ticket flow is the heart of the platform and is built for correctness and auditability.

```mermaid
sequenceDiagram
    participant App as Mobile App
    participant API as Registration Module
    participant Redis
    participant PA as Payment Aggregator
    participant Ledger as Ledger (double-entry)
    participant WS as Realtime

    App->>API: Register for occurrence
    API->>Redis: Slot hold (lock + conditional decrement, 10-min TTL)
    API->>PA: Create payment order
    App->>PA: Complete checkout
    PA-->>API: Webhook (idempotent)
    API->>Ledger: Post balanced entries<br/>DR customer_funds / CR organiser_payable + platform_revenue
    API->>App: Issue QR ticket
    API->>WS: publish organiser:{id} "registration.new"
    Note over API,Redis: On timeout → slot restored;<br/>late webhook → auto-refund path
```

**Search** blends three signals in Postgres — full-text (`tsvector`/GIN), semantic similarity (`pgvector` via a `LEFT JOIN` on embedding tables), and geospatial radius (PostGIS) — then a `RankingStrategy` scores results by preference, proximity, boost placement, and community affinity. If embeddings aren't yet generated for a listing, it still surfaces via full-text + geo (no penalty); if pgvector is unavailable, a feature flag cleanly skips the vector join.

---

## Security & compliance

Built for the Indian regulatory context from day one:

- **DPDP Act 2023** — explicit consent capture at onboarding, in-app consent withdrawal and data deletion, and a strict no-PII-sharing posture toward organisers.
- **RBI payment-intermediary guidelines** — registration fees are collected and settled via a licensed payment aggregator; the platform never directly handles card data. Payouts settle T+1 for fully verified organisers, T+2 otherwise.
- **Tiered KYC & trust** — Basic (unverified, free listings only) → Verified (Aadhaar + PAN + penny-drop) → Pro Verified (full business KYC). Unverified accounts cannot receive payments.
- **Auditability** — append-only ledger and audited feature-flag mutations.

---

## Project status

🚧 **In active development (founder-stage MVP).**

- Backend modular monolith — core modules implemented and integrated across the registration, payment, ticketing, and community domains.
- Mobile app — design system and Phase 3 screens in progress.
- Target launch market: single Indian city (hyperlocal-first rollout).

*This public repo is a documentation snapshot and is intentionally lighter than internal planning artefacts.*

---

## My role

I'm a **co-founder** of Ilaka, leading the **mobile application (React Native)** and contributing to the overall **system architecture and product design**. My work spans the design system, the participant and organiser app flows, and the API contracts that connect the app to the backend.

*(Recruiters: happy to walk through the architecture, trade-offs, and code in a private setting.)*

---

## A note on the code

The application source (mobile app, backend, admin console) lives in **private repositories** because Ilaka is a live commercial product handling payments and personal data. This repository exists to document the engineering — architecture, decisions, and product scope — without exposing proprietary code or business-sensitive detail.

---

<sub>© Ilaka. This documentation is shared for portfolio and evaluation purposes. The Ilaka name, product, and source code are proprietary — all rights reserved.</sub>
