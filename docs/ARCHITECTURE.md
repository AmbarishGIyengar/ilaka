# Ilaka — Architecture Deep Dive

A closer look at how Ilaka is built and why. This complements the overview in the [main README](../README.md).

## Contents
- [Architectural stance](#architectural-stance)
- [Module map](#module-map)
- [Domain events](#domain-events)
- [Infrastructure abstractions](#infrastructure-abstractions)
- [The money path](#the-money-path)
- [Discovery & search](#discovery--search)
- [Real-time delivery](#real-time-delivery)
- [Data architecture](#data-architecture)
- [Environments](#environments)
- [Selected ADRs](#selected-architecture-decision-records)

---

## Architectural stance

Ilaka's MVP is a **modular monolith**: a single deployable NestJS application split into strictly separated modules. A modular monolith was chosen over microservices because the team is small, the launch is a single city, and the product is pre-PMF. The monolith gives transactional integrity across the registration/payment/ticketing path and maximum development velocity, while preserving clean seams for later extraction.

**Rules that keep the monolith modular:**
- No module imports another module's internals directly.
- Cross-module communication happens only through the in-process **domain event bus** or well-defined service interfaces.
- Anything external — vendors and infrastructure — sits behind an **adapter interface**.

The client is a single React Native app with two modes: every account starts as a participant, and completing organiser onboarding unlocks an organiser workspace in the same binary.

---

## Module map

| Module | Owns |
|---|---|
| Identity & Consent | Accounts, OTP auth, sessions, consent, deletion |
| Discovery | Feed ranking, search (full-text + vector + geo), boost placement |
| Listings | Listings, schedules, occurrence generation, categories, moderation |
| Communities | Community entities, membership, announcements (verified-organiser creation gate) |
| Registration & Ticketing | Slot inventory, registrations, QR tickets, check-in |
| Payments & Ledger | Payment-aggregator integration, double-entry ledger, idempotency |
| Settlement | T+1/T+2 payout runs, holds, reconciliation |
| KYC & Trust | KYC cases, documents, trust tiers, badges, collection thresholds |
| Subscription & Entitlements | Plans, subscriptions, entitlement matrix |
| Boosts | Promoted-listing purchases and active windows |
| Reviews | Attended-only ratings and aggregates |
| Analytics | Reads/writes dedicated `analytics_*` tables only |
| Media | Async image processing (WebP renditions), CDN resolution |
| Notifications | Push (FCM/APNs), SMS, email dispatch |
| Admin | Moderation, KYC review, disputes, holds, config, feature flags |

---

## Domain events

Modules stay decoupled by emitting domain events on an in-process bus (NestJS `EventEmitter`). Handlers that need durability immediately enqueue a job through `QueueProvider` — **the bus provides decoupling, not reliability.**

A sample of the event catalogue:

| Event | Producer | Key consumers |
|---|---|---|
| `RegistrationConfirmed` | Registration & Ticketing | Ledger, Ticketing, Notifications, Analytics, Realtime |
| `TicketCheckedIn` | Registration & Ticketing | Analytics, Realtime (occurrence room), Notifications |
| `RefundProcessed` | Payments & Ledger | Registration, Notifications |
| `SettlementPaid` | Settlement | Notifications, Analytics, Realtime (organiser room) |
| `ListingPublished` | Listings | Discovery (index), Analytics, Embedding worker |
| `CommunityJoined` | Communities | Notifications, Analytics (membership daily) |
| `AnnouncementPublished` | Communities | Notifications (member push), Realtime, Analytics |
| `MediaProcessed` | Media | Listings/Communities (media status) |

---

## Infrastructure abstractions

Four interfaces isolate the core from vendors and infrastructure. Each has a swap-compatible implementation for the MVP and a mock for tests.

| Interface | MVP implementation | Swap candidates |
|---|---|---|
| `QueueProvider` | BullMQ on Redis | SQS, Cloud Tasks, RabbitMQ |
| `RealtimeAdapter` | Redis pub/sub | Ably, Pusher, NATS |
| `PaymentGateway` | RBI-licensed aggregator (split settlement) | Alternate PA |
| `KycGateway` | Aadhaar-OTP / PAN / penny-drop / liveness vendor | Alternate KYC vendor |

The WebSocket gateway, for example, imports only `RealtimeAdapter` — never the Redis client — so switching to a managed real-time service requires no gateway code change.

---

## The money path

Every rupee that moves is recorded as a **balanced double-entry journal** across five named accounts: `customer_funds`, `organiser_payable`, `platform_revenue`, `refund_liability`, `settlement_account`. Entries are append-only and validated by a nightly invariant check.

**Paid registration (example, ₹1,000 with an 11% platform fee):**
```
DEBIT  customer_funds     1000   |   CREDIT organiser_payable   890
                                 |   CREDIT platform_revenue    110
```

**Organiser cancellation — full refund including the platform fee:**
```
DEBIT  organiser_payable   890   |   CREDIT refund_liability    890
DEBIT  platform_revenue    110   |   CREDIT refund_liability    110
```

**Settlement to the organiser:**
```
DEBIT  organiser_payable   890   |   CREDIT settlement_account  890
```

Because settlement is deferred to T+1/T+2 (after the event occurs), collected funds remain with the platform until the event completes — enabling seamless refunds with no financial exposure. Payment webhooks are **idempotent**, and slot holds use a Redis lock plus a conditional DB decrement with a 10-minute TTL so inventory is never oversold and abandoned checkouts self-heal.

---

## Discovery & search

The hyperlocal feed blends three signals inside PostgreSQL:

```
User query
  ├─ Full-text search   (tsvector / GIN, pg_trgm fuzzy)
  ├─ Semantic search    (pgvector, LEFT JOIN listing_embeddings)
  └─ Geospatial filter  (PostGIS ST_DWithin radius)
             │
      RankingStrategy.score()
   (preference · proximity · boost · Pro bonus · community affinity)
             │
        Ranked results
```

Semantic search degrades gracefully: a listing with no embedding yet still appears via full-text + geo, and if `pgvector` is unavailable the feature flag skips the vector join entirely — the architecture is unaffected.

---

## Real-time delivery

```
Domain event → bus handler → RealtimeAdapter.publish(room, event, payload)
   → Redis PUBLISH → all gateway nodes subscribed to the channel
   → gateway delivers to connected WebSocket clients in the room
```

Rooms are scoped: `organiser:{id}`, `occurrence:{id}`, `community:{id}`, `user:{id}`. Gateway nodes are stateless and JWT-authenticated, so they scale horizontally behind the pub/sub fan-out.

---

## Data architecture

| Capability | Use |
|---|---|
| Relational (OLTP) | All core entities; append-only money path |
| PostGIS | Venue points; radius feed queries (GiST index) |
| Full-text search | Keyword search over listings (tsvector GIN + trigram fuzzy) |
| pgvector | Semantic similarity in dedicated embedding tables (HNSW/IVFFlat) |
| JSONB | Entitlement matrices, refund-policy overrides, app config |

Embeddings live in dedicated `listing_embeddings` / `community_embeddings` tables (not a column on `listings`), so an embedding-model change never forces an `ALTER TABLE` on a transactional table. Analytics live in separate `analytics_*` tables written only by workers, keeping reporting off the money path.

---

## Environments

| Environment | Purpose |
|---|---|
| Local | `docker-compose`; mock payment/KYC/SMS; local Redis + PostgreSQL (PostGIS + pgvector) |
| Staging | Vendor sandbox keys; mirrors prod; mobile beta builds connect here |
| Production | Live, Indian cloud region; manual deploy gate; blue-green/rolling |

---

## Selected Architecture Decision Records

- **Modular monolith over microservices** — velocity + transactional integrity for a small pre-PMF team; Payments and Analytics are the pre-planned extraction candidates.
- **Dedicated embedding tables over a vector column** — isolates model/dimension changes from OLTP; clean re-indexing.
- **Analytics schema separation** — worker-written `analytics_*` tables so dashboards can't degrade the money path.
- **Double-entry ledger** — five accounts, balanced append-only entries, nightly invariant check for reconciliation and tax reporting.
- **`RealtimeAdapter` over direct Redis pub/sub** — consistent with the `QueueProvider`/`PaymentGateway`/`KycGateway` seams; testable and swap-compatible.
- **Async media pipeline** — uploads return a pending `media_id` instantly; a worker generates WebP renditions and pushes to CDN.
- **Communities gated to verified organisers with recurring listings** — a quality floor aligned with the KYC posture.
- **Configuration + feature-flag assignments** — global flags plus per-subject targeting for beta rollouts, without a later schema migration.
