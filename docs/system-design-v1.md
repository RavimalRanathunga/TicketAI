# TicketAI — System Design & Architecture

| | |
|---|---|
| **Document** | `docs/system-design-v1.md` |
| **Version** | 0.1 (draft for review) |
| **Status** | System design stage of the SDLC |
| **Input** | [`docs/mvp-spec-v1.md`](./mvp-spec-v1.md) (requirement IDs such as FR-011, NFR-021, AI-006 refer to it) |
| **Next documents** | Backend design (`apps/api/docs/`) and frontend design (`apps/web/docs/`), written once those folders exist |

## 0. Purpose and boundaries of this document

This document records the decisions that affect **both** the frontend and the backend, or the system as a whole: overall architecture, repository layout, technology stack, shared contracts (data model, API conventions, real-time channel), multi-tenancy, AI pipeline, deployment, quality gates and cost.

It deliberately does **not** describe the internals of a single application (backend package structure, service classes, frontend component hierarchy, state management, styling). Those belong in the backend and frontend design documents.

Technology choices are recommendations with a recorded rationale (§14). Where a choice depends on a quick experiment, it is marked **[validate]** and has a named milestone for confirmation.

## 1. Architectural drivers

The requirements that most strongly shape the architecture:

| Driver | Source | Architectural consequence |
|---|---|---|
| Strict tenant isolation, provably tested | FR-011, NFR-021, AI-006 | Tenant context on every layer; database-level enforcement as defence in depth (§7) |
| AI must never block or break core ticketing | FR-031, FR-071, NFR-040 | AI work runs in background jobs behind a failure-tolerant pipeline (§5, §10) |
| AI quality is measured and gated | AI-020…AI-028 | Evaluation harness shares code with the production pipeline and runs in CI (§10, §13) |
| Live queues and AI results appear without refresh | FR-100, FR-101 | Server-to-client event stream (§9.5) |
| Replaceable LLM, embedding and email providers | NFR-061 | Provider interfaces with adapters (§10.5) |
| One developer now, up to five later | spec §6.3 | Modular monolith, strong contracts, clear ownership boundaries (§3, §4) |
| Low running cost, public demo with spend cap | NFR-080, FR-015, FR-122 | Few moving parts, managed services, quotas and global AI cap (§12, §16) |
| Observability of every AI run | NFR-050, NFR-052 | One trace/correlation ID across web, API, jobs and AI calls (§11) |

## 2. System context

```mermaid
flowchart LR
    Customer([Customer])
    Agent([Agent / Admin])
    Operator([Platform operator])

    subgraph TicketAI[TicketAI platform]
        Web[Web app]
        API[API + realtime]
        Worker[Background workers]
    end

    LLM[(LLM provider)]
    Emb[(Embedding provider)]
    Mail[(Email service)]
    Obs[(Monitoring & error tracking)]

    Customer --> Web
    Agent --> Web
    Operator --> Web
    Web --> API
    API --> Worker
    Worker --> LLM
    Worker --> Emb
    API --> Mail
    Worker --> Mail
    Mail -. inbound email, Should .-> API
    API --> Obs
    Worker --> Obs
```

External dependencies: one LLM provider, one embedding provider (may be the same vendor or a local model), one transactional email service, and monitoring/error-tracking services. All are behind interfaces (NFR-061).

## 3. Architecture overview

### 3.1 Style

A **modular monolith plus workers**, not microservices:

- One **API application** (FastAPI) that owns all business logic and the data model.
- One **worker application** that is the *same codebase and container image* as the API with a different entry point, consuming a job queue. This keeps a single deployable artefact and one set of models and tests, but lets slow work (AI, email, indexing) scale and fail independently of request handling (NFR-011, NFR-012).
- One **web application** (Next.js) that is a client of the API. It contains no business rules and no direct database access.

Rationale: a solo developer (growing to a small team) gets clear internal module boundaries without the cost of distributed systems. Boundaries are chosen so a module could be extracted later (ADR-002).

### 3.2 Container view

```mermaid
flowchart TB
    subgraph Browser
        UI[Next.js web app<br/>customer portal + agent/admin app]
    end

    subgraph Platform
        API[FastAPI API<br/>REST + SSE]
        W[Worker<br/>same image as API]
        PG[(PostgreSQL<br/>+ pgvector)]
        R[(Redis<br/>queue, pub/sub, rate limits)]
        S3[(Object storage<br/>S3-compatible)]
    end

    UI -- "HTTPS JSON (cookies)" --> API
    UI -- "SSE stream" --> API
    API --> PG
    API --> R
    API --> S3
    W --> PG
    W --> R
    W --> S3
    API -- enqueue --> R
    R -- dequeue --> W
    W -- publish events --> R
    R -- subscribe --> API
    W --> LLM[(LLM / embedding APIs)]
    API --> Mail[(Email service)]
    W --> Mail
```

### 3.3 Logical modules (system level)

The backend is organised into these modules. Only their responsibilities and the shared data they own are fixed here; their internal design is for the backend document.

| Module | Responsibility | Key requirements |
|---|---|---|
| Identity & access | Sign-up, login, sessions, roles, invitations | FR-001…006, FR-020…024 |
| Tenancy | Tenants, settings, categories, quotas, suspension | FR-010…015, FR-122, FR-123 |
| Tickets | Ticket lifecycle, messages, history, attachments, search | FR-030…058 |
| Routing | Assignment of triaged tickets, availability, workload | FR-080…083 |
| AI | Triage, retrieval, reply drafting, providers, evaluation hooks, AI runs | AI-001…AI-016 |
| Knowledge base | Articles, documents, chunking, indexing | FR-090…097 |
| Notifications | Email, in-app, delivery tracking | FR-130…133 |
| Realtime | Event publishing and the SSE stream | FR-100, FR-101 |
| Analytics | Aggregates for dashboards | FR-110…114 |
| Audit & usage | Audit log, AI usage and cost | FR-120, FR-121, FR-150 |

### 3.4 Key flows

**Ticket creation and AI triage (the most important flow).**

```mermaid
sequenceDiagram
    autonumber
    participant C as Customer (web)
    participant A as API
    participant DB as PostgreSQL
    participant Q as Redis queue
    participant W as Worker
    participant L as LLM provider
    participant E as Event stream (SSE)

    C->>A: POST /tickets (Idempotency-Key)
    A->>DB: insert ticket (status New) + outbox event, one transaction
    A-->>C: 201 Created (immediately)
    A->>Q: enqueue triage job (tenant_id, ticket_id)
    W->>Q: take job
    W->>DB: load ticket + tenant categories (tenant context set)
    W->>W: redact PII, build prompt, check quota
    W->>L: structured triage request
    L-->>W: JSON result
    W->>W: validate schema, apply confidence threshold
    alt valid and confident
        W->>DB: save AI run, set category/priority/summary, route to agent
    else invalid, low confidence, or provider failure
        W->>DB: save AI run (failure reason), move to Needs human triage
    end
    W->>E: publish ticket.triaged
    E-->>C: live update (agent sees ticket in queue)
```

Properties: the customer response never depends on the AI (FR-031); the job is idempotent and retried on transient failure (NFR-041); every outcome produces an AI run record and an event.

**Reply drafting.** An agent requests a draft (or it is generated automatically per tenant setting) → API enqueues a job → worker retrieves tenant passages, decides to abstain or generate, streams tokens through the event channel → agent edits and sends. Detail in §10.3.

**Knowledge-base indexing.** Article saved or document uploaded → job extracts text, chunks, embeds, and upserts passages; deletions remove passages in the same job (NFR-033).

## 4. Repository and project structure

A single monorepo. Only the top level is fixed here; each application's internal layout is defined in its own design document.

```
TicketAI/
├── apps/
│   ├── api/            FastAPI application + worker entry point (one Python project, one image)
│   └── web/            Next.js application (customer portal + agent/admin app)
├── packages/
│   └── api-client/     TypeScript client + types generated from the API's OpenAPI schema
├── evals/              AI evaluation harness, golden datasets, baselines, reports
├── prompts/            Versioned prompt templates (shared by API/worker and evals)
├── infra/              Dockerfiles, docker-compose for local dev, deployment config, IaC
├── docs/               Spec, this document, ADRs, evaluation report, demo script
├── .github/            CI/CD workflows, CODEOWNERS, PR template
└── Makefile / justfile Single entry point for common tasks (setup, dev, test, lint, eval, migrate)
```

**Principles**

1. **The API schema is the contract.** FastAPI emits an OpenAPI document; `packages/api-client` is generated from it and committed or built in CI. A frontend/back-end mismatch fails type-checking, not production (NFR-065). A CI job also detects breaking changes to the schema.
2. **Prompts and evals live outside the app code** so they can be reviewed, versioned and run by the harness without importing web code (§10.4).
3. **One command to run everything locally** (NFR-064): `make dev` starts PostgreSQL, Redis, S3-compatible storage, a local mail catcher, the API, the worker and the web app.
4. **Tooling per language, minimal glue:** Python workspace managed by `uv`; JavaScript workspace by `pnpm`. No heavyweight monorepo build system is needed for two apps and one package; this can be revisited if build times grow.
5. **Ownership for up to five developers:** `CODEOWNERS` assigns `apps/api`, `apps/web`, `evals`+`prompts`, and `infra`. Cross-area changes happen through the API schema and PR review.
6. **Trunk-based flow:** short-lived branches, pull requests, conventional commit messages, squash merge to `main`.

## 5. Technology stack

Versions are not pinned here; the lockfiles are the source of truth. Use current stable releases when the project is scaffolded.

### 5.1 Stack summary

| Area | Choice | Why (short) | Alternatives considered |
|---|---|---|---|
| Backend language/runtime | Python 3.12+ | Constraint (C-1); best AI ecosystem | — |
| API framework | FastAPI + Pydantic v2 | Constraint; typed models, OpenAPI for free, async | — |
| ORM / migrations | SQLAlchemy 2.x (typed) + Alembic | Mature, explicit control over RLS and transactions | SQLModel, Django ORM |
| Primary database | PostgreSQL | Relational integrity, JSONB, full-text search, row-level security | MongoDB (reference repo; weak fit for tenant-scoped relational data) |
| Vector search | **pgvector** inside the same PostgreSQL | One datastore, tenant filter and vectors in one transaction, simpler isolation story (ADR-003) | Qdrant, Pinecone, Weaviate |
| Hybrid retrieval | pgvector similarity + PostgreSQL full-text, fused (reciprocal rank fusion) | Better recall on exact terms (product names, error codes) | Vector only |
| Queue / cache / pub-sub | Redis | One service for jobs, SSE fan-out across instances, rate limits, quota counters | Postgres-only queue, RabbitMQ, SQS |
| Background jobs | Celery on Redis **[validate]** | Widely known; retries, scheduling, monitoring | arq, Dramatiq, Procrastinate (Postgres queue) |
| Real-time | Server-Sent Events | One-way server push is all that is needed; plain HTTP, simple to proxy | WebSockets |
| Object storage | S3-compatible (Cloudflare R2 recommended) | Attachments and uploaded documents; no egress fees | AWS S3, Backblaze B2 |
| LLM access | Own thin `LLMClient` interface with provider adapters; default adapter for Anthropic Claude; model tiers (fast for triage, stronger for drafting) | Replaceable (NFR-061), structured output + tool use, tiers control cost | LiteLLM or LangChain as a dependency (see ADR-010) |
| Embeddings | Behind `EmbeddingClient`; default a hosted embedding API or a small open model **[validate in M4]** | Chosen on measured retrieval quality (AI-022) and cost | — |
| Email | Transactional provider with inbound-parse support (e.g. Postmark), behind an interface | Verified sending, bounce webhooks, inbound for FR-033 | SES, Resend |
| Frontend framework | Next.js (App Router) + React + TypeScript | Constraint; routing, SSR for the public portal | — |
| UI | Tailwind CSS + shadcn/ui (Radix) | Accessible primitives (NFR-070), matches reference app's style | MUI, Chakra |
| Data fetching | Generated typed client + TanStack Query | Cache, retries, optimistic updates; no hand-written API types | SWR |
| Forms/validation (client) | React Hook Form + Zod | Typed forms, schemas mirror API validation | — |
| Python quality tooling | ruff (lint+format), mypy or pyright, pytest | Fast, strict typing (NFR-060) | — |
| JS quality tooling | ESLint, Prettier (or Biome), tsc, Vitest, Playwright | NFR-060, NFR-062 | Jest, Cypress |
| Containers | Docker, one image per app | Portable across PaaS/cloud (NFR-064) | Buildpacks |
| CI/CD | GitHub Actions | Repo host; free tier sufficient | — |
| Observability | OpenTelemetry (traces, metrics, logs) → hosted backend (Grafana Cloud free tier **[validate]**); Sentry for errors | Vendor-neutral instrumentation (NFR-050…052) | Datadog, self-hosted stack |
| Secrets/config | Environment variables from the platform's secret store; `.env` only locally | NFR-064, NFR-020 | Vault |

### 5.2 Notes on the more consequential choices

- **PostgreSQL + pgvector, not a separate vector database.** At the capacity target (50 tenants × modest KBs, NFR-010) a single instance is ample. Keeping vectors beside relational data means tenant filtering, deletion cascades (NFR-033) and transactional indexing are all simple and testable. The retrieval code sits behind an interface so a dedicated vector store remains an option (§15).
- **Own LLM interface rather than a framework.** The pipelines are small (classify, retrieve, generate, validate). A thin interface keeps behaviour explicit and testable, avoids framework churn, and is easy to explain. Libraries may still be used inside adapters.
- **Structured output.** Triage uses the provider's schema-constrained output or tool-use mechanism, and *always* re-validates with Pydantic (AI-010).

## 6. Data model

This is the logical model shared by backend (storage) and frontend (via generated API types). Physical details (index choices, column types) are finalised in the backend design.

### 6.1 Conventions

- Every tenant-owned table has `tenant_id` (non-null, indexed, part of composite uniqueness where relevant).
- Primary keys are UUIDs (time-ordered, e.g. UUIDv7) so IDs are non-guessable and sortable.
- Timestamps are UTC (`timestamptz`); `created_at` and `updated_at` on mutable tables.
- Enumerations are stored as constrained text/enum types and mirrored in the API schema.
- Human-readable ticket numbers are per-tenant sequences (e.g. `#1042`); the UUID stays the API identifier.
- Deleting a tenant cascades to all its rows, including passages/embeddings and AI runs (NFR-033).

### 6.2 Entity-relationship overview

```mermaid
erDiagram
    TENANT ||--o{ USER : has
    TENANT ||--o{ CATEGORY : defines
    TENANT ||--o{ TICKET : owns
    TENANT ||--o{ KB_ARTICLE : owns
    TENANT ||--o{ KB_DOCUMENT : owns
    TENANT ||--o{ AUDIT_LOG : records
    TENANT ||--|| TENANT_SETTINGS : configures
    TENANT ||--o{ USAGE_COUNTER : meters

    USER ||--o{ INVITATION : receives
    USER ||--o{ SESSION : opens
    USER ||--o{ AGENT_CATEGORY : handles
    CATEGORY ||--o{ AGENT_CATEGORY : "handled by"

    USER ||--o{ TICKET : "requests (customer)"
    USER ||--o{ TICKET : "assigned (agent)"
    CATEGORY ||--o{ TICKET : classifies
    TICKET ||--o{ TICKET_MESSAGE : contains
    TICKET ||--o{ TICKET_EVENT : "history"
    TICKET ||--o{ ATTACHMENT : has
    TICKET ||--o{ AI_RUN : "analysed by"

    KB_ARTICLE ||--o{ KB_CHUNK : "split into"
    KB_DOCUMENT ||--o{ KB_CHUNK : "split into"
    AI_RUN ||--o{ AI_FEEDBACK : "rated by"
    AI_RUN }o--o{ KB_CHUNK : "retrieved"

    USER ||--o{ NOTIFICATION : receives
    TICKET ||--o{ EMAIL_DELIVERY : triggers
```

### 6.3 Entities

| Entity | Purpose | Key attributes (not exhaustive) |
|---|---|---|
| `tenant` | An organisation workspace | slug (portal path), name, status (active/suspended), plan limits |
| `tenant_settings` | Per-tenant configuration | business hours, AI triage on/off, confidence threshold, auto-draft on/off, retention, SLA policy refs |
| `user` | A person within **one** tenant | email, password hash, role (customer/agent/admin), status, availability (agents), email-verified, unique (`tenant_id`, `email`) |
| `invitation` | Invite to join as agent/admin | email, role, token hash, expires_at, accepted_at |
| `session` | Refresh-token record for revocation (FR-004) | user, token hash, device info, expires_at, revoked_at |
| `category` | Tenant-defined ticket type | name, description, examples (guide the AI), is_active |
| `agent_category` | Which categories an agent handles | user, category |
| `ticket` | The support request | number, subject, description, status, priority, category, requester, assignee, language, sentiment, summary, AI-field provenance and confidence, channel, source email thread id, tags, first-response and resolution timestamps, SLA due times |
| `ticket_message` | Conversation entry | ticket, author, `visibility` (public/internal), body, source (web/email), created_at |
| `ticket_event` | Immutable history (FR-052) | ticket, actor (user/system/AI), type, old/new value, created_at |
| `attachment` | File on a ticket/message | storage key (tenant-prefixed), name, size, content type, scan status |
| `kb_article` | Authored help content | title, body, status (draft/published), author, version |
| `kb_document` | Uploaded source document | file reference, extracted-text status, source type |
| `kb_chunk` | Retrieval unit | source (article or document), text, position, embedding vector, full-text index, embedding model id |
| `ai_run` | One AI invocation (spec §10.6) | capability, ticket, prompt id/version/hash, model id and parameters, input reference (content capture is opt-in, NFR-032), retrieved chunk ids, output, validation result, failure reason, latency, tokens in/out, cost |
| `ai_feedback` | Agent verdict on an AI output | run, user, verdict (accepted/edited/rejected), edited value, comment |
| `notification` | In-app notification | user, type, ref, read_at |
| `email_delivery` | Outbound email record | recipient, template, provider message id, status, attempts, last error |
| `audit_log` | Security/config events (FR-120) | actor, action, target, metadata, ip, created_at; append-only |
| `usage_counter` | Quota metering (FR-122) | tenant, period, metric (ai_runs, tokens, storage), value |
| `outbox_event` | Reliable event/job hand-off (see §9.4) | tenant, type, payload, status, created_at |

### 6.4 Lifecycles and state rules

- **Ticket status:** `New → Open → Pending Customer → Resolved → Closed`, with `Reopen` from Resolved/Closed to Open (FR-050). The allowed transition table is part of the shared contract: the API enforces it and the client displays only valid actions.
- **Priority:** `Low | Medium | High | Urgent` (final naming confirmed at API design; exposed as an enum in the schema).
- **AI-set fields** carry provenance (`ai` or `human`) and confidence so the UI can label them (FR-075) and corrections are tracked (FR-072).
- **Needs human triage** is a flag/state on the ticket rather than a status, so it composes with the lifecycle.

## 7. Multi-tenancy design

**Model:** shared database, shared schema, `tenant_id` on every tenant-owned row (ADR-004). It is the cheapest model that still supports the capacity target, and isolation is enforced in layers so that a single mistake cannot leak data.

### 7.1 Defence in depth

| Layer | Mechanism |
|---|---|
| Identity | A session identifies exactly one user, who belongs to exactly one tenant (ADR-005). The tenant is taken **from the authenticated principal**, never from a request parameter. |
| Unauthenticated portal | The tenant is resolved from the portal slug in the URL (`/t/{slug}/…`); only public, non-sensitive operations are allowed (sign-up, login, submit ticket as verified guest, public KB suggestions). |
| Application | A request-scoped tenant context is required by the data-access layer; queries without it fail. All repository functions take the context, not a raw tenant ID. |
| Database | PostgreSQL **row-level security** policies on every tenant table, keyed by a per-transaction setting (e.g. `SET LOCAL app.tenant_id`). The application connects with a role that **cannot bypass** RLS. Migrations use a separate privileged role. |
| Retrieval | Every `kb_chunk` query is filtered by tenant in SQL; the retrieval function has no overload that omits the tenant (AI-006). |
| Background jobs | Every job payload carries `tenant_id`; the worker sets the tenant context before touching data; a job without it is rejected. |
| Cache / queue / pub-sub | Redis keys and channels are prefixed with the tenant ID; SSE subscriptions are filtered by tenant and role. |
| Object storage | Keys are `tenant/{id}/…`; downloads use short-lived signed URLs issued after an authorisation check. |
| Logs / traces | `tenant_id` is a field on every log line and span; ticket content is not logged by default (NFR-032). |

### 7.2 Proving it (US-01, US-09, NFR-021)

- **Route-matrix isolation test:** generated from the API's route table. For every endpoint that takes a resource ID, the test creates the resource under tenant A and requests it as tenant B and as each role; the expected result is always "not found" (never "forbidden", to avoid existence leaks).
- **Database-level test:** run raw queries as the application role with the wrong (and with no) tenant setting; expect zero rows.
- **Retrieval test:** two tenants with overlapping content; assert no passage from B is ever returned or cited for A (runs in the evaluation suite on every build, AI-025).
- **Job test:** enqueue a job with a mismatched tenant/ticket pair; expect rejection.

### 7.3 Tenant URLs

Portal and app routes are path-based (`https://<app-domain>/t/{slug}/…`) for the MVP, which avoids wildcard certificates and DNS on a PaaS (ADR-012). Subdomains or custom domains are a later enhancement.

## 8. Authentication and session design (shared contract)

- **Credentials:** email + password (adaptive hashing, NFR-020); email verification before access (FR-002); password reset by expiring link (FR-003).
- **Sessions:** short-lived access token plus a rotating refresh token, both in `HttpOnly`, `Secure`, `SameSite=Lax` cookies. Refresh tokens are stored hashed in `session` so they can be revoked (FR-004).
- **Domains:** the web app and API share a registrable domain (e.g. `app.<domain>` and `api.<domain>`), so cookies are same-site while browsers still treat the API as a separate origin; the API allows CORS with credentials from the web origin only.
- **CSRF:** `SameSite` cookies plus a required custom request header and `Origin` check on state-changing requests.
- **Authorisation:** role and tenant are checked server-side on each endpoint (FR-020, FR-024); the web app uses role information only to decide what to show.
- **Public/anonymous calls** (portal sign-up, login, guest ticket, KB suggestions) are rate-limited by IP and tenant (FR-015, NFR-024).

## 9. API design (shared contract)

### 9.1 Conventions

| Topic | Decision |
|---|---|
| Style | REST over HTTPS, JSON, base path `/api/v1`; resource nouns, standard verbs |
| Contract | OpenAPI generated by FastAPI; typed client generated from it (§4) |
| Versioning | URL major version; additive changes are non-breaking; CI flags breaking schema diffs |
| Errors | RFC 9457 `application/problem+json` with a stable machine-readable `code`, human `title`, field errors for validation, and the request/trace ID |
| Pagination | Cursor-based (`limit`, `cursor`) with a stable sort; responses include `next_cursor` |
| Filtering/search | Query parameters on list endpoints (`status`, `category`, `priority`, `assignee`, `q`, date range) (FR-056) |
| Idempotency | `Idempotency-Key` header on ticket creation and other non-idempotent POSTs the client may retry |
| Concurrency | `ETag`/`If-Match` (or a `version` field) on ticket updates to prevent silent overwrites |
| Time and IDs | ISO-8601 UTC timestamps; UUID identifiers |
| Rate limiting | `429` with `Retry-After`; limits per IP, user and tenant |
| Tracing | Client may send a request ID; server always returns `X-Request-ID` / trace ID |
| Visibility | Internal notes are excluded server-side from any customer-facing response (US-07) |

### 9.2 Resource overview

| Area | Representative resources (all under `/api/v1`) | Roles |
|---|---|---|
| Auth | `POST /auth/signup`, `/auth/login`, `/auth/refresh`, `/auth/logout`, `/auth/verify-email`, `/auth/password-reset` | public / any |
| Tenants | `POST /tenants` (create workspace), `GET/PATCH /tenant`, `GET/PATCH /tenant/settings`, `/categories` | admin (create: public) |
| Team | `/users`, `/users/{id}`, `/invitations`, `/me`, `/me/availability` | admin / self |
| Tickets | `/tickets`, `/tickets/{id}`, `/tickets/{id}/messages`, `/tickets/{id}/events`, `/tickets/{id}/attachments`, `/tickets/{id}/assign`, `/tickets/{id}/status` | customer (own) / agent / admin |
| AI actions | `POST /tickets/{id}/triage` (re-run), `PATCH /tickets/{id}/triage` (accept/correct), `POST /tickets/{id}/draft`, `POST /ai-runs/{id}/feedback` | agent / admin |
| Knowledge base | `/kb/articles`, `/kb/documents`, `GET /kb/search`, `GET /portal/{slug}/kb/suggest` | admin / agent; suggest is public |
| Analytics | `/analytics/overview`, `/analytics/tickets`, `/analytics/ai` | admin (agents limited) |
| Admin | `/audit-log`, `/usage`, `/notifications`, `/notification-preferences` | admin / self |
| Platform | `/platform/tenants`, `/platform/usage` | operator only |
| Real-time | `GET /events/stream` (SSE) | any authenticated |
| Ops | `/healthz`, `/readyz` | internal |

Exact request/response schemas are produced from code and reviewed through the OpenAPI document, not duplicated here.

### 9.3 File upload flow

The client requests an upload URL (API validates type, size and quota), uploads directly to object storage, then confirms; the API records the attachment and queues scanning. Downloads use short-lived signed URLs (FR-035, NFR-026).

### 9.4 Reliable hand-off from request to job

To avoid "ticket saved but job lost" (or the reverse), state changes and an `outbox_event` row are committed in **one transaction**; a dispatcher enqueues jobs and publishes events from the outbox and marks them sent. Jobs are idempotent (keyed by ticket + purpose) so redelivery is harmless (NFR-041).

### 9.5 Real-time events

- **Transport:** Server-Sent Events at `/events/stream`, authenticated with the session cookie; automatic reconnect with `Last-Event-ID` so missed events can be replayed from a short buffer (or the client refetches).
- **Fan-out:** workers and API instances publish to Redis channels; each API instance forwards matching events to its connected clients.
- **Scoping:** a client only receives events for its tenant, and customers only for their own tickets; internal-note events never reach customers.
- **Envelope:** `{ id, type, tenant_id, occurred_at, ticket_id?, data }` with types such as `ticket.created`, `ticket.updated`, `ticket.triaged`, `ticket.message.created`, `ai.draft.chunk`, `ai.draft.completed`, `notification.created`. Event types and payloads are part of the OpenAPI/JSON-schema contract so the client is typed.
- **Degradation:** if the stream is unavailable, the client falls back to polling or manual refresh; nothing depends on real-time delivery for correctness (FR-100/101 are Should).

## 10. AI pipeline design

### 10.1 Shared principles

1. **AI runs only in workers**, never in the request path, except streaming a draft that an agent explicitly requested (still executed by a worker, streamed through events).
2. **Every call is an `ai_run`** with prompt version, model, inputs reference, output, validation result, cost and latency (spec §10.6).
3. **Untrusted input is isolated** from instructions: ticket text, attachment text and KB passages are passed as clearly delimited data, never concatenated into the instruction text (AI-011).
4. **Structured output is validated;** failure follows the defined fallback, never a silent default (AI-010).
5. **Humans decide:** nothing customer-visible happens without an agent action (AI-014).
6. **Prompts are code:** stored in `prompts/`, versioned, reviewed, and referenced by ID and version from the pipeline and the evaluation harness.

### 10.2 Triage pipeline (AI-001)

```
job(tenant, ticket)
  → quota & global spend check (AI-016)               ── exceeded → human triage queue
  → load ticket + active tenant categories
  → PII redaction (NFR-031)
  → prompt assembly (triage@version, categories as data, ticket as delimited data)
  → LLMClient.generate_structured(schema, tier=fast, timeout, retry≤1 on transient error)
  → schema validation (Pydantic)                       ── invalid → one repair retry → human triage queue
  → semantic checks (category ∈ tenant categories, enum values)
  → confidence evaluation vs tenant threshold          ── low → human triage queue
  → persist: ai_run + ticket fields (provenance = ai) + ticket_event
  → deterministic routing (not AI): eligible = available agents handling category; pick least open tickets; none → unassigned queue + admin alert (FR-082)
  → publish events
```

**Confidence.** Models' self-reported confidence is not trusted as calibrated. The model returns a coarse confidence band plus rationale; the evaluation harness measures the relationship between band and actual accuracy on the golden set (AI-021) and the threshold default is set from that data. Calibration is re-checked on each prompt/model change.

**Priority.** The model reasons over urgency signals in the text (outage, data loss, deadlines, sentiment) in addition to category; there is no hard-coded category-to-priority mapping (addresses the prototype gap in spec §2.4). Tenants may add simple override rules later (FR-081).

### 10.3 Knowledge retrieval and reply drafting (AI-002, AI-003)

**Ingestion:** article/document change → job → extract text → split into overlapping chunks that respect headings → embed (batch) → upsert `kb_chunk` with `embedding_model_id`; deletions and edits remove stale chunks. Changing the embedding model triggers a tenant-by-tenant re-index.

**Query-time:**

```
draft request (tenant, ticket)
  → build query from ticket summary + latest customer message
  → hybrid retrieval, tenant-filtered: vector top-N + full-text top-N → reciprocal rank fusion → top-k
  → relevance gate: if best score < threshold → ABSTAIN (no generation call; say no supported answer, FR-094)
  → prompt assembly (draft@version; passages as delimited, ID-tagged data; ticket as data)
  → LLMClient.stream_text(tier=quality)
  → post-checks: every citation ID ∈ retrieved set; no system-prompt/secret leakage (AI-015); optional groundedness check (Should)
  → persist ai_run (+ retrieved chunk ids); stream chunks via events; agent edits/sends/discards → ai_feedback
```

The abstain-before-generate gate saves cost, and makes "does not fabricate" a measurable property (AI-023).

### 10.4 Evaluation harness (AI-020…AI-028)

- **Location:** `evals/`, importing the same pipeline functions and prompt files the worker uses, so the thing tested is the thing shipped.
- **Datasets:** versioned golden sets for triage, retrieval and drafting (public support-ticket data plus synthetic), with labelling guidelines; no real customer data (A-3).
- **Two run modes:**
  - **Replay:** model calls are served from recorded responses; deterministic, free, fast. Verifies pipeline logic, validation, metrics code and guardrail behaviour. Runs on every pull request.
  - **Live:** calls real providers. Runs when `prompts/`, pipeline code, model/provider settings or retrieval parameters change, on demand, and on a scheduled subset sample, to bound cost (§16).
- **Outputs:** metrics JSON + Markdown report; compared against a committed **baseline**; thresholds in a committed file; regression beyond tolerance fails CI (AI-026).
- **Judges:** if an LLM judge is used (faithfulness), it uses a different model from the generator and is calibrated against human labels, with agreement reported (AI-024).
- **Safety suites:** prompt-injection corpus and cross-tenant leakage tests run in every mode (AI-025).
- **Feedback loop:** agent corrections and rejected drafts can be exported (with consent and redaction) to grow the golden set.

### 10.5 Provider abstraction

```
LLMClient
  generate_structured(prompt, schema, tier, timeout) -> validated object + usage
  stream_text(prompt, tier, timeout)                 -> token stream + usage
EmbeddingClient
  embed(texts)                                       -> vectors + model id
```

- **Tiers, not model names, in application code** (`fast`, `quality`); a configuration file maps tiers to provider + model + price per token.
- **Adapters** per provider; a fake adapter backs unit tests and the replay mode.
- **Resilience:** per-call timeout, bounded retry with backoff on transient errors, circuit breaker per provider, optional secondary provider for fallback (NFR-040, R-6).
- **Cost accounting:** each adapter returns token usage; the price table in configuration converts it to cost for `ai_run` and quotas.

### 10.6 Prompt and model change control

A change to a prompt, model mapping, chunking or retrieval parameter is a pull request that includes the evaluation comparison against the baseline. The merged result updates the baseline. Each `ai_run` records versions, so online metrics (acceptance rate, edits) can be compared per version (AI-027).

## 11. Observability and cost control

### 11.1 Telemetry design

| Signal | Design |
|---|---|
| **Logs** | Structured JSON; fields: timestamp, level, service, `trace_id`/`request_id`, `tenant_id`, `user_id` (if any), event name. Ticket text, emails and secrets are not logged by default (NFR-032). |
| **Traces** | OpenTelemetry across web (browser/server) → API → Redis job → worker → LLM/embedding calls. Trace context is carried in job headers so a ticket's whole journey is one trace (NFR-050). |
| **AI traces** | Spans for each pipeline stage (redact, retrieve, generate, validate) with attributes: prompt version, model, tokens, latency, cost, validation result, retrieved chunk IDs. Content capture is off by default; enabling it is a per-environment switch with restricted access (NFR-052). The `ai_run` table is the durable record; spans are for debugging. |
| **Metrics** | Request rate/error/latency by route; queue depth and job age; job failure and retry counts; SSE connections; per-tenant AI runs, tokens, cost; fallback rate; abstention rate; email failures (NFR-051). |
| **Errors** | Sentry (web and API/worker) with tenant ID as a tag and personal data scrubbed. |
| **Health** | `/healthz` (process alive) and `/readyz` (database, Redis reachable) per service (NFR-053). |

**Alerts (initial):** API 5xx rate, p95 latency, queue age above threshold, job failure spike, AI fallback rate above 5 %, spend at 50/80/100 % of cap, email failure rate.

### 11.2 Cost control mechanisms

| Mechanism | Behaviour |
|---|---|
| Per-tenant quotas | AI runs/month and storage; checked before every AI call using Redis counters, persisted to `usage_counter`; on exhaustion, AI features degrade to manual with a clear message (FR-122) |
| Global spend cap | Estimated daily/monthly AI spend tracked from `ai_run.cost`; at the cap, a **kill switch** disables new AI calls platform-wide until reset (NFR-080) |
| Input limits | Maximum characters/tokens per ticket sent to the model; long threads are summarised or truncated deterministically |
| Model tiering | Cheap model for triage; stronger model only for drafts; abstention avoids a call entirely |
| Caching | Embeddings are computed once per chunk; identical triage input (same hash and prompt version) within a short window reuses the stored result |
| Rate limiting | Per-IP and per-tenant limits on ticket creation and AI-triggering endpoints (FR-015) |
| Visibility | Cost per tenant and per capability in the admin usage view and the operator dashboard (FR-121, FR-123) |

## 12. Deployment architecture

### 12.1 Platform choice

**Containers on a managed PaaS** (ADR-011). The reference platform is **Render**, chosen because one platform provides web services, background workers, cron jobs, managed PostgreSQL with pgvector, managed Redis-compatible key-value storage, private networking, and per-PR preview environments. The artefacts are plain Docker images and environment variables, so moving to Fly.io, Railway, a cloud container service or Kubernetes later is a configuration change, not a rewrite. **[validate]** platform limits (pgvector support, connection limits, pricing) in M0.

### 12.2 Topology

```mermaid
flowchart TB
    User([Users]) --> DNS[DNS + TLS]
    DNS --> Web
    DNS --> API

    subgraph PaaS[Managed PaaS - production]
        Web[web service<br/>Next.js container]
        API[api service<br/>FastAPI container, 1-N instances]
        Worker[worker service<br/>same image, 1-N instances]
        Cron[scheduled jobs<br/>auto-close, outbox sweep, retention]
        PG[(Managed PostgreSQL<br/>+ pgvector, daily backups)]
        R[(Managed Redis)]
    end

    S3[(Object storage<br/>Cloudflare R2)]
    Mail[(Email provider)]
    LLM[(LLM / embedding providers)]
    Obs[(Grafana Cloud / Sentry)]

    Web -- HTTPS --> API
    API --> PG
    API --> R
    Worker --> PG
    Worker --> R
    Cron --> PG
    API --> S3
    Worker --> S3
    API --> Mail
    Worker --> Mail
    Worker --> LLM
    API --> Obs
    Worker --> Obs
    Web --> Obs
    Mail -. inbound webhook .-> API
```

- **Network:** only `web` and `api` are public. Database and Redis are reachable only on the platform's private network. Workers expose no public port.
- **Domains:** `app.<domain>` → web, `api.<domain>` → API (same registrable domain, see §8). TLS certificates are managed by the platform.
- **Scaling units:** `api`, `worker` and `web` scale horizontally and independently; all are stateless (NFR-012).
- **Migrations:** run as a **pre-deploy step** on the new image before traffic shifts. Migrations follow expand/contract so the previous version keeps working during rollout (NFR-044).
- **Backups:** daily managed database backups with a documented, rehearsed restore (NFR-043); object storage versioning for attachments.
- **Configuration:** all via environment variables; secrets in the platform's secret store; a documented variable list is maintained with the code.

### 12.3 Environments

| Environment | Purpose | How it runs |
|---|---|---|
| **Local** | Development | `docker compose`: PostgreSQL+pgvector, Redis, S3-compatible store (MinIO), mail catcher (Mailpit); API, worker and web run from source with reload. A **fake LLM adapter** is the default, so development needs no API key or spend |
| **CI** | Automated checks | GitHub Actions with service containers; replay-mode evals |
| **Preview** (Should) | One ephemeral environment per pull request for review | Created by the platform from the branch; small instances; AI quotas minimal; destroyed on merge |
| **Production** | Public demo and pilots | The topology above. A separate **staging** environment is added only when real pilot customers exist (cost) |

Production AI keys have a low spend limit configured at the provider as a second line of defence behind the application's cap.

### 12.4 Release flow

1. Pull request → CI must pass (§13).
2. Merge to `main` → images built and tagged with the commit SHA.
3. Deploy to production: run migrations, then roll out `api`, `worker`, `web`; health checks gate traffic.
4. Rollback: redeploy the previous image tag; because migrations are backward-compatible, no database rollback is normally needed.
5. Release notes record any prompt/model baseline change and its evaluation result.

## 13. CI/CD, testing strategy and quality gates

### 13.1 Pipeline stages

| Stage | Runs on | Content | Blocks merge |
|---|---|---|---|
| 1. Static checks | every PR | ruff, type check (mypy/pyright), ESLint, `tsc`, formatting, secret scan | yes |
| 2. Unit tests | every PR | pytest (core logic, ≥ 80 % coverage target, NFR-062), Vitest | yes |
| 3. Integration tests | every PR | API against real PostgreSQL and Redis containers; migrations apply from scratch and from previous version | yes |
| 4. Contract checks | every PR | regenerate OpenAPI and client; breaking-change diff; client type-checks the web app | yes |
| 5. Tenant isolation suite | every PR | route-matrix, database-level and job tests (§7.2) | yes |
| 6. AI evals — replay | every PR | deterministic evaluation, guardrail and injection suites, leakage test | yes |
| 7. AI evals — live | changes under `prompts/`, `evals/`, AI pipeline, model config; on demand; scheduled sample | real provider calls; compared with baseline and thresholds | yes, when triggered |
| 8. End-to-end | PR (smoke) and main (full) | Playwright against a compose stack with the fake LLM: sign-up → workspace → ticket → triage → reply | smoke yes |
| 9. Security scans | every PR + weekly | dependency audit, container image scan | high severity blocks |
| 10. Build and deploy | `main` | build images, deploy, post-deploy smoke test | n/a |

### 13.2 Test pyramid and principles

- Many fast unit tests; a moderate number of integration tests against real infrastructure containers (not mocks of the database); a small, stable set of end-to-end journeys (NFR-062).
- LLM calls are never made in unit/integration tests; they use the fake adapter. The only tests that spend money are the live evals.
- Tests assert behaviour from the spec's acceptance criteria (US-01…US-13); each user story maps to at least one automated test.
- Accessibility checks (axe) run in end-to-end tests on core pages (NFR-070).
- Load test of the main read/write paths against the NFR-001/002 targets is part of milestone M6.

### 13.3 Branching and review

Trunk-based with short-lived branches; pull requests required; at least one review once more than one developer is active; `CODEOWNERS` routes reviews; conventional commit messages; PR template includes spec requirement IDs and, for AI changes, the evaluation comparison.

## 14. Architecture decision records

These are the initial records, all **Proposed** until the owner approves them. Each will move to its own file under `docs/adr/` when the repository is scaffolded (NFR-066).

**ADR-001 — Monorepo with per-language tooling.**
*Context:* two apps and a generated client, solo now and up to five developers later. *Decision:* one repository; `uv` for Python, `pnpm` for JavaScript; a task runner for common commands; no monorepo build orchestrator yet. *Alternatives:* separate repos (as in the reference), Nx/Turborepo. *Consequences:* atomic cross-cutting changes and one CI; revisit orchestration if CI time grows.

**ADR-002 — Modular monolith with a worker, not microservices.**
*Context:* small team, need for async AI work. *Decision:* one API codebase and image, with a worker entry point and strict internal module boundaries. *Alternatives:* microservices, serverless functions. *Consequences:* simple deployment and testing; modules can be extracted later if scale demands.

**ADR-003 — PostgreSQL with pgvector for relational data and vectors.**
*Context:* tenant-scoped relational data plus semantic retrieval at modest scale. *Decision:* a single PostgreSQL with pgvector and full-text search. *Alternatives:* dedicated vector database (Qdrant, Pinecone), MongoDB as in the reference. *Consequences:* one datastore, transactional indexing, simple tenant filtering; revisit if chunk counts or latency exceed limits (§15).

**ADR-004 — Shared schema multi-tenancy with row-level security.**
*Context:* many small tenants, low cost, strong isolation. *Decision:* `tenant_id` on every row, PostgreSQL RLS as the backstop, application-level tenant context. *Alternatives:* schema per tenant, database per tenant. *Consequences:* cheapest operations and migrations; isolation relies on discipline plus tests, hence the layered controls and route-matrix test.

**ADR-005 — Tenant-scoped user accounts.**
*Context:* staff and customers belong to one organisation. *Decision:* a user row belongs to one tenant; the same email in two tenants is two accounts. *Alternatives:* global identity with memberships. *Consequences:* simpler isolation and RLS; no cross-tenant single sign-on for one person (acceptable for MVP; revisit with SSO).

**ADR-006 — REST + OpenAPI with generated client.**
*Context:* typed contract between Python and TypeScript. *Decision:* REST/JSON, OpenAPI from FastAPI, generated TypeScript client. *Alternatives:* GraphQL, tRPC (not usable across languages). *Consequences:* broad tooling support and easy public API later (FR-140).

**ADR-007 — Server-Sent Events for real-time updates.**
*Context:* server-to-client updates only. *Decision:* SSE with Redis pub/sub fan-out. *Alternatives:* WebSockets, polling. *Consequences:* simpler infrastructure and reconnection; client-to-server actions stay ordinary HTTP.

**ADR-008 — Redis-backed job queue.**
*Context:* retries, scheduling, multiple workers. *Decision:* Redis as broker and Celery as the job library **[validate in M3]**. *Alternatives:* arq, Dramatiq, Postgres-based queue (Procrastinate). *Consequences:* Redis is already needed for pub/sub and rate limits; if Celery's synchronous model proves awkward with async AI clients, switch library without changing the architecture, because jobs are behind a small internal interface.

**ADR-009 — Cookie-based sessions with short-lived access and rotating refresh tokens.**
*Context:* browser app on a shared registrable domain, need revocation. *Decision:* HttpOnly same-site cookies, hashed refresh tokens stored server-side. *Alternatives:* tokens in browser storage, third-party auth service. *Consequences:* resistant to script theft; requires CSRF controls (§8).

**ADR-010 — Own thin LLM abstraction with model tiers.**
*Context:* provider independence, testability, explainability. *Decision:* `LLMClient`/`EmbeddingClient` interfaces, adapters, tier-to-model configuration. *Alternatives:* LiteLLM or LangChain as the core abstraction. *Consequences:* a little more code, full control of validation, retries, cost accounting and fake/replay modes.

**ADR-011 — Containers on a managed PaaS (Render reference).**
*Context:* solo developer, low cost, public demo. *Decision:* Docker images on a managed PaaS with managed PostgreSQL and Redis. *Alternatives:* AWS (ECS/RDS), VPS with Compose, Kubernetes. *Consequences:* least operational work; portable images keep a cloud or Kubernetes migration possible; less infrastructure-as-code showcase, which can be added in `infra/` later.

**ADR-012 — Path-based tenant URLs.**
*Context:* each tenant needs its own portal address (FR-012). *Decision:* `/t/{slug}`. *Alternatives:* subdomain per tenant. *Consequences:* no wildcard certificate/DNS; custom domains later.

**ADR-013 — OpenTelemetry plus an `ai_runs` table; no dedicated LLM-observability product in MVP.**
*Context:* need AI traceability without extra services. *Decision:* durable `ai_run` records in PostgreSQL plus OpenTelemetry spans. *Alternatives:* Langfuse, LangSmith. *Consequences:* fewer services; a hosted or self-hosted LLM-observability tool can be added later by exporting the same data.

**ADR-014 — Evaluation in two modes (replay and live).**
*Context:* AI quality must gate merges without unbounded cost or flakiness. *Decision:* deterministic replay on every PR; live runs when AI-relevant files change or on a schedule. *Alternatives:* live on every PR; manual evaluation. *Consequences:* predictable cost; recorded responses must be refreshed when prompts change.

## 15. Scalability and failure modes

### 15.1 Failure behaviour

| Component fails or degrades | Expected behaviour | Requirement |
|---|---|---|
| LLM provider outage, timeout, rate limit | Triage job retries then moves ticket to human triage with the reason recorded; draft button shows "AI unavailable"; ticketing continues | NFR-040 |
| LLM returns invalid output | One repair retry, then human triage; counted in the fallback-rate metric | AI-010 |
| Embedding provider outage | New KB content waits in a retry queue; existing retrieval keeps working; drafts abstain if query embedding fails | NFR-040 |
| Redis unavailable | API still accepts tickets (outbox rows are saved); jobs/events are dispatched when Redis returns; SSE and rate limiting degrade (rate limiting fails closed on sensitive endpoints, open on reads) | NFR-041 |
| Worker crash mid-job | Job redelivered; idempotent processing prevents duplicate effects | NFR-041 |
| Worker backlog | Queue age alert; scale workers; per-tenant fairness limits stop one tenant starving others | NFR-011 |
| PostgreSQL unavailable | API returns 503 and `/readyz` fails; platform restarts or fails over; restore from backup per runbook | NFR-043 |
| Object storage unavailable | Attachment upload/download fails with clear message; tickets and messages unaffected | — |
| Email provider failure | Delivery retried with backoff; failure recorded; in-app notification still delivered | FR-133 |
| SSE disconnect | Client reconnects with `Last-Event-ID`; falls back to refetch/polling | FR-100 |
| Global AI cap reached | Kill switch: new AI calls disabled, tickets go to human triage, operator alerted | NFR-080 |

### 15.2 Likely bottlenecks and scaling path

| Bottleneck | First response | Later option |
|---|---|---|
| API CPU/latency | Add instances (stateless) | Cache hot reads; read replica for analytics |
| Worker throughput / provider rate limits | More workers; per-provider concurrency limits | Batching, queue priorities (triage ahead of indexing) |
| Database connections | Connection pooling (e.g. PgBouncer or platform pooler) | Read replica; partition large tables by tenant |
| Analytics queries | Pre-aggregated tables updated by jobs | Materialised views / separate analytics store |
| Vector search latency | HNSW index; tenant-filtered queries; tune `k` | Partition `kb_chunk` by tenant; dedicated vector database behind the retrieval interface |
| SSE connections per instance | Tune limits and heartbeat; scale API | Dedicated realtime gateway |
| Large tenant | Per-tenant rate limits and quotas | Move that tenant to its own database (shared-schema design allows extraction by `tenant_id`) |

The design target (spec NFR-010) is comfortably within the first-response column; nothing in the right column is built in the MVP.

## 16. Cost estimate

**Method.** Hosting figures are approximate monthly ranges for entry-level tiers and **must be checked against current provider pricing** when provisioning; they are included to size the budget, not as quotes. LLM costs are derived from the spec's cost budgets rather than guessed provider prices, so they stay valid when models change.

### 16.1 Infrastructure (production demo)

| Item | Assumption | Approx. monthly |
|---|---|---|
| Web service | 1 small instance | $7–15 |
| API service | 1 small instance | $7–15 |
| Worker service | 1 small instance | $7–15 |
| PostgreSQL (with pgvector, backups) | smallest paid tier with adequate storage | $10–25 |
| Redis / key-value | smallest paid tier | $0–10 |
| Object storage (R2) | a few GB, low request volume | $0–2 |
| Email provider | free or entry tier at demo volume | $0–15 |
| Domain | 1 domain | ~$1–2 |
| Monitoring and error tracking | free tiers | $0 |
| CI | GitHub Actions free allowance | $0 |
| **Infrastructure total** |  | **≈ $35–100** |

Preview environments (Should) add roughly the cost of their small instances only while they exist.

### 16.2 AI spend — ceilings derived from the spec budgets

Assumed token profile (to be measured in M3/M4): triage ≈ 1.5k input + 0.25k output tokens; draft ≈ 4k input + 0.4k output tokens.

| Budget check | Maximum model price that still meets the spec budget (assuming output costs 5× input) |
|---|---|
| Triage ≤ $0.005 per ticket | input ≤ ≈ $1.8 per million tokens |
| Draft ≤ $0.03 per draft | input ≤ ≈ $5 per million tokens |

If the chosen models exceed these prices, either the budget or the model tier must change; this check is performed when selecting models in M3/M4.

| Scenario (per month) | Calculation (at the budget ceiling) | Ceiling |
|---|---|---|
| Demo traffic: 1,000 tickets triaged | 1,000 × $0.005 | ≈ $5 |
| 500 drafts generated | 500 × $0.03 | ≈ $15 |
| Live evaluation runs: ~300 triage cases + ~150 draft cases + judging ≈ $9 per full run, ~4 full runs | 4 × $9 | ≈ $36 |
| Embeddings and re-indexing | small corpora | ≈ $1–3 |
| **AI total ceiling** |  | **≈ $55–60** |

Real spend should be well below the ceiling because budgets are upper bounds. A starting global AI cap of **$30 per month** for the public demo is suggested, with per-tenant quotas sized so that no single tenant can exhaust it (NFR-080); the owner confirms the figure.

### 16.3 Summary

| | Approx. monthly |
|---|---|
| Infrastructure | $35–100 |
| AI (capped) | up to ~$30 (ceiling ~$60 without cap) |
| **Total target for the public demo** | **≈ $65–130** |

Cost reduction levers if needed: run the demo on smaller or fewer instances (combine worker and API on one instance at low traffic), reduce live-eval frequency, use the cheapest adequate model tier, tighten quotas.

## 17. Decisions needed and items to validate

| # | Item | When |
|---|---|---|
| V-1 | Confirm PaaS choice and limits (pgvector availability, connection limits, preview environments, pricing) | M0 |
| V-2 | Confirm job library (Celery vs. alternatives) with an async AI-call spike | M3 |
| V-3 | Select LLM models/tiers against the price ceilings in §16.2 and the golden-set results | M3 |
| V-4 | Select embedding model by retrieval quality and cost; confirm vector dimension | M4 |
| V-5 | Confirm observability backend (free-tier limits) | M0–M3 |
| V-6 | Owner sets monthly AI spend cap and infrastructure budget | before M6 |
| V-7 | Review and approve ADR-001…014 | before M0 |
