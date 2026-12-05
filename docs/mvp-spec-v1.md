# TicketAI — MVP Requirements Specification

| | |
|---|---|
| **Document** | `docs/mvp-spec-v1.md` |
| **Version** | 0.1 (draft for review) |
| **Status** | Requirements stage of the SDLC |
| **Next documents** | System design & architecture (high-level architecture, tech stack, data model), written after this spec is approved |

**Requirement conventions.** Requirements use "shall" and carry a stable ID: `FR-` functional, `NFR-` non-functional, `AI-` AI capability, `US-` user story. Priorities follow MoSCoW: **M**ust (MVP is not releasable without it), **S**hould (planned for MVP, first to be cut), **C**ould (post-MVP candidate). Numeric targets are *initial* targets and are revalidated once a baseline is measured.

---

## 1. Project overview

**TicketAI** is a multi-tenant, AI-assisted customer-support platform. Organisations sign up, invite their support team, and give their customers a place to raise tickets. AI classifies and prioritises each ticket, routes it to the right agent, and drafts replies grounded in the organisation's own knowledge base. Agents stay in control: AI proposes, humans decide.

**Origin.** The project reimagines two prototype repositories (`TicketAi_frontend`, a Vite/React app, and `TicketAi_backend`, a Spring Boot/MongoDB service) as a production-minded product. They are used for domain understanding only; this is a new build, not a port.

**Goals of the build.**
1. A product real organisations could use.
2. A portfolio-grade AI-engineering project: evaluated, observable, guarded and cost-aware AI.

**Technology constraints (given).** Python backend built on FastAPI; Next.js frontend; one monorepo. Further tooling is chosen in the system-design document.

## 2. Problem definition

### 2.1 Problem statement
Support teams lose time and quality on repetitive manual work: reading each ticket, deciding its category and urgency, finding the right person, and searching documentation for an answer. Customers wait longer, urgent issues get buried, and answers are inconsistent between agents.

### 2.2 Who is affected
- **Customers** wait for a first response and often re-ask questions that documentation already answers.
- **Agents** spend their time on triage and lookup rather than solving problems.
- **Support leads/admins** have little visibility into workload, response times or whether automation is actually helping.
- **Small and mid-sized organisations** cannot afford enterprise helpdesk suites or heavy customisation.

### 2.3 Why AI helps, and where it must not be trusted
LLMs can classify free text, summarise it, and draft answers from retrieved documents. They can also be wrong, be manipulated by hostile ticket text, leak data across customers, and cost more than expected. A usable product has to treat these as first-class concerns, not as afterthoughts.

### 2.4 Limitations of the reference prototype
The prototype proved the idea (AI triage on ticket creation, auto-assignment, role-based dashboards) but is not a product. The gaps this project closes:

| Prototype limitation | Consequence | Addressed by |
|---|---|---|
| Priority is a fixed rule inside the prompt (category → priority); no urgency reasoning | Billing is always High, regardless of content | AI-001, FR-070 |
| Model output is parsed as JSON, and any parse failure silently becomes `other` / `Low` | Wrong triage with no signal that anything failed | AI-001, NFR-040 |
| No confidence score and no human review path for AI decisions | Errors are invisible and cannot be corrected | FR-071, FR-072 |
| Ticket creation fails (404) if no employee matches the category | Customer's ticket is lost when nobody is available | FR-080, FR-082 |
| Ticket status is a free-form string; no lifecycle rules | Inconsistent data, no reliable reporting | FR-050 |
| Notification defects (e.g. completion email addressed to an internal ID rather than an email address) and no delivery handling | Customers are not reliably informed | FR-130–FR-133 |
| No knowledge base, retrieval or reply assistance | AI only classifies; it never helps resolve | FR-090–FR-097 |
| No tenant concept; single shared data set | Cannot serve more than one organisation | FR-010–FR-014 |
| No audit trail, no AI evaluation, no usage or cost tracking | Quality and spend cannot be shown or controlled | FR-150, AI section |
| Roles defined in docs but enforcement is inconsistent between client and server | Access-control risk | FR-020–FR-024, NFR-021 |

## 3. Objectives

Objectives are measurable so they can be demonstrated at the end of the MVP. Targets are initial (see conventions).

### 3.1 Product objectives
| ID | Objective | Measure |
|---|---|---|
| OBJ-P1 | A new organisation can go from sign-up to its first AI-triaged ticket without developer help | ≤ 15 minutes, unaided, in a usability walkthrough |
| OBJ-P2 | Reduce manual triage effort | ≥ 70 % of tickets receive an accepted category and priority without agent edits (on the evaluation set and in the demo workspace) |
| OBJ-P3 | Speed up first responses | Median time from ticket creation to an agent-ready draft reply ≤ 30 s |
| OBJ-P4 | Give support leads visibility | Dashboard shows volume, backlog, resolution time and AI-acceptance rate per tenant |

### 3.2 AI-engineering objectives
| ID | Objective | Measure |
|---|---|---|
| OBJ-A1 | AI quality is measured, not assumed | Golden-set evaluation runs in CI and blocks regressions (see §10) |
| OBJ-A2 | AI answers are grounded | ≥ 90 % of claims in drafted replies are supported by a cited KB passage |
| OBJ-A3 | AI is safe in a multi-tenant setting | Automated tests prove zero cross-tenant retrieval; prompt-injection test suite passes |
| OBJ-A4 | AI cost and latency are controlled | Meets the budgets in §10.5; per-tenant usage and cost visible |

### 3.3 Engineering and portfolio objectives
| ID | Objective | Measure |
|---|---|---|
| OBJ-E1 | Production-style delivery | CI pipeline (lint, tests, evals, build), reproducible local setup in one command, deployed public demo |
| OBJ-E2 | Observability | Every request and AI run is traceable end to end |
| OBJ-E3 | Interview-ready documentation | Spec, design document, architecture decision records, eval report and a demo script in the repo |

## 4. Scope

### 4.1 In scope for the MVP
- Self-service sign-up and workspaces (multi-tenant), role-based access.
- Ticket intake through a customer portal (email intake and an embeddable widget are Should/Could).
- Ticket lifecycle, public replies and internal notes, attachments, history.
- AI triage: category, priority, summary, sentiment, language, with confidence and a human-review fallback.
- Routing to agents by category, availability and workload.
- Per-tenant knowledge base with retrieval-grounded, cited reply drafts that agents review.
- Real-time updates, email and in-app notifications.
- Analytics dashboard, audit log, AI usage and cost view.
- AI evaluation harness, tracing and guardrails.
- Containerised deployment of a public demo.

### 4.2 Out of scope
Listed in full, with the post-MVP roadmap, in **§11**.

### 4.3 Boundaries and dependencies
The system depends on an external LLM provider (and embedding capability) and on an email delivery service. Both are accessed through replaceable interfaces (NFR-061).

## 5. Users, stakeholders and personas

### 5.1 Roles
| Role | Belongs to | Purpose |
|---|---|---|
| **Customer** | A tenant's end-user base | Raise and track tickets, reply, get self-service answers |
| **Agent** | A tenant | Work tickets, review AI suggestions, maintain KB content |
| **Admin** | A tenant | Manage team, categories, routing, AI settings, view analytics and audit log |
| **Platform operator** | The product owner | Operate the service: tenant health, usage, abuse handling (minimal tooling in MVP) |

### 5.2 Personas
**Priya — Customer.** Uses a SaaS product she pays for and has an invoice question. Wants a fast answer and to know someone is on it. Frustrated by being asked to repeat herself. *Needs:* simple submission, status visibility, relevant self-service suggestions before she submits, email updates.

**Marcus — Support agent.** Handles 40+ tickets a day for a 6-person team. Spends a lot of time deciding what each ticket is and finding the right help article. Does not trust AI blindly. *Needs:* tickets pre-triaged and prioritised, a concise summary, a draft reply with sources he can verify and edit, a queue that reflects his skills and workload, and an easy way to say "the AI got this wrong".

**Dana — Support lead / tenant admin.** Owns support quality for a small company with no dedicated tooling team. *Needs:* quick set-up, control over categories and routing, visibility into backlog, response and resolution times, evidence that AI is helping and what it costs, and confidence that customer data is not shared with other organisations.

**Sam — Product owner / platform operator (the project author).** Wants a deployable, demonstrable system and clear evidence of AI quality. *Needs:* tenant and usage overview, ability to disable a misbehaving tenant, cost and error visibility.

### 5.3 Stakeholders
| Stakeholder | Interest |
|---|---|
| Project author | Product that works and can be demonstrated; strong engineering story |
| Interviewers / reviewers | Evidence of sound requirements, engineering practice and AI-engineering judgement |
| Pilot organisations / real users | Reliable, private, useful support tool |
| LLM and email service providers | Terms of use, rate limits and cost constraints on the product |

## 6. Assumptions, constraints and items to confirm

### 6.1 Assumptions
- A-1: One developer, part-time, builds the MVP; the plan in §12 is sized for that.
- A-2: A hosted LLM API is used; there is no budget for self-hosted GPU inference. A small amount of monthly spend is acceptable.
- A-3: No real customer PII is used in development; evaluation data is public support-ticket data plus synthetic data.
- A-4: Initial users are English-speaking; other languages are detected and tagged but not fully supported.
- A-5: The demo and early pilots run on low-cost hosting; scale targets in §9 are design targets, not load-tested guarantees at launch.
- A-6: Tenants are small to mid-sized (≤ 50 agents, ≤ 100 000 tickets).

### 6.2 Constraints
- C-1: Backend in Python on FastAPI; frontend in Next.js; single monorepo.
- C-2: Real user data is involved, so privacy and security requirements (§9) apply from the first release, not as a later phase.
- C-3: Third-party LLM terms apply: no tenant data may be sent to a provider that trains on it by default. Provider choice must respect this.
- C-4: MVP must be deliverable by one person; the Must list is deliberately narrow.

### 6.3 Decisions confirmed by the project owner
| # | Question | Decision | Consequence |
|---|---|---|---|
| Q-1 | Solo, part-time build and the §12 sequence? | **Confirmed: solo**; up to 5 developers may join later | Milestones in §12 stay sized for one developer; no plan change for now. Team growth is recorded as a possibility only |
| Q-2 | Public or invite-only sign-up for the demo? | **Public sign-up** | Abuse controls (FR-015) and per-tenant AI quotas (FR-122) are needed to protect cost; consider raising FR-015 to Must |
| Q-3 | UI languages at launch? | **English only** | Strings are still externalised (NFR-073) for later |
| Q-4 | Commercial billing in the MVP? | **No billing** | Usage quotas only; billing stays in §11 out of scope |

## 7. Functional requirements

### 7.1 Accounts and authentication
| ID | Requirement | Pri |
|---|---|---|
| FR-001 | Users shall sign up and log in with email and password. | M |
| FR-002 | Email addresses shall be verified before a user can access a workspace. | M |
| FR-003 | Users shall be able to reset a forgotten password through an emailed, expiring link. | M |
| FR-004 | Sessions shall be revocable, and users shall be able to log out of all devices. | S |
| FR-005 | Users shall be able to sign in with a third-party identity provider (social login). | C |
| FR-006 | Users shall be able to view and edit their profile and notification preferences. | M |

### 7.2 Tenancy and workspaces
| ID | Requirement | Pri |
|---|---|---|
| FR-010 | A visitor shall be able to create an organisation (tenant); the creator becomes its first admin. | M |
| FR-011 | All tenant data (users, tickets, KB, settings, AI runs) shall be isolated: no request may read or write another tenant's data. | M |
| FR-012 | Each tenant shall have its own customer portal address. | M |
| FR-013 | Admins shall be able to configure tenant settings: name, branding basics, business hours, categories, priorities. | M |
| FR-014 | A tenant shall be able to export its data and request deletion of its workspace. | S |
| FR-015 | The platform shall limit sign-ups and ticket creation per tenant and per IP to curb abuse. | M |

### 7.3 Team and roles
| ID | Requirement | Pri |
|---|---|---|
| FR-020 | Roles shall be Customer, Agent and Admin, enforced on the server for every operation. | M |
| FR-021 | Admins shall be able to invite agents and other admins by email and revoke their access. | M |
| FR-022 | Customers shall be able to register themselves on a tenant's portal, or raise a ticket as a verified guest by email. | M |
| FR-023 | Agents shall be able to set their availability (available / away) and the categories they handle. | M |
| FR-024 | A user shall only see the data their role permits; the UI shall reflect, but never be the source of, this enforcement. | M |

### 7.4 Ticket intake
| ID | Requirement | Pri |
|---|---|---|
| FR-030 | Customers shall be able to create a ticket with subject, description, and optional attachments through the portal. | M |
| FR-031 | Ticket creation shall return immediately; AI triage runs asynchronously and shall never block or fail the submission. | M |
| FR-032 | Before submission, the portal shall suggest relevant KB articles for the customer's text. | S |
| FR-033 | Inbound email to a tenant-specific address shall create a ticket, and replies to ticket emails shall append to the ticket thread. | S |
| FR-034 | A tenant shall be able to embed a ticket form/widget on its own site. | C |
| FR-035 | Attachments shall be limited in type and size, and scanned or safely served. | M |

### 7.5 Ticket lifecycle and collaboration
| ID | Requirement | Pri |
|---|---|---|
| FR-050 | A ticket shall have a defined status lifecycle: New → Open → Pending Customer → Resolved → Closed (with Reopen), and only valid transitions shall be allowed. | M |
| FR-051 | Agents and customers shall exchange **public replies**; agents shall also write **internal notes** that customers never see. | M |
| FR-052 | Every ticket shall have an activity history (status, assignment, priority, category and AI changes) with actor and time. | M |
| FR-053 | Agents shall be able to edit category, priority and assignee, and add tags. | M |
| FR-054 | Resolved tickets shall auto-close after a configurable period without customer response. | S |
| FR-055 | Customers shall be able to view their tickets and status, and reopen a resolved ticket. | M |
| FR-056 | Users shall be able to search and filter tickets (status, category, priority, assignee, date, free text). | M |
| FR-057 | Agents shall be able to use saved reply templates ("canned responses"). | C |
| FR-058 | Agents shall be able to merge duplicate tickets. | C |

### 7.6 AI triage
| ID | Requirement | Pri |
|---|---|---|
| FR-070 | For every new ticket the system shall produce: category, priority, a short summary, sentiment, detected language, and a confidence value for category and priority. Priority shall reflect urgency in the text, not only category. | M |
| FR-071 | If confidence is below a tenant-configurable threshold, or AI output is invalid or unavailable, the ticket shall be placed in a **Needs human triage** queue; it shall never be silently defaulted. | M |
| FR-072 | Agents shall be able to accept, correct or reject each AI triage result; the action shall be stored with the AI run. | M |
| FR-073 | Admins shall be able to define their own categories (with descriptions and examples) used to guide AI classification. | M |
| FR-074 | Admins shall be able to turn AI triage on or off per tenant, and set the confidence threshold. | M |
| FR-075 | AI-assigned fields shall be visibly marked as AI-generated and show their confidence. | M |
| FR-076 | The system shall flag likely duplicates or closely related past tickets at triage time. | C |

### 7.7 Routing and assignment
| ID | Requirement | Pri |
|---|---|---|
| FR-080 | The system shall automatically assign a triaged ticket to an available agent who handles its category, balancing open workload. | M |
| FR-081 | Admins shall be able to configure routing rules (category → team/agent, priority overrides). | S |
| FR-082 | If no eligible agent is available, the ticket shall stay unassigned in a visible queue and the tenant's admins shall be alerted; ticket creation shall not fail. | M |
| FR-083 | Agents and admins shall be able to reassign tickets manually. | M |

### 7.8 SLA management
| ID | Requirement | Pri |
|---|---|---|
| FR-060 | Admins shall define first-response and resolution targets per priority, within business hours. | S |
| FR-061 | Tickets shall display time remaining and be highlighted when at risk or breached. | S |
| FR-062 | Admins shall be notified of breaches; breach statistics shall appear in analytics. | S |

### 7.9 Knowledge base and AI reply assistance
| ID | Requirement | Pri |
|---|---|---|
| FR-090 | Admins and agents shall create and edit KB articles (rich text) per tenant. | M |
| FR-091 | Tenants shall be able to import KB content from uploaded documents (e.g. PDF, Markdown, text). | S |
| FR-092 | KB content shall be automatically indexed for retrieval; edits and deletions shall be reflected promptly. | M |
| FR-093 | For a ticket, an agent shall be able to request (and the system shall optionally auto-generate) a **draft reply** grounded in retrieved tenant KB passages and ticket context. | M |
| FR-094 | A draft shall cite the passages it used; if the KB does not support an answer, the system shall say so rather than invent one. | M |
| FR-095 | Drafts shall never be sent to a customer without an agent's explicit action in the MVP. | M |
| FR-096 | Agents shall be able to rate a draft (used as-is / edited / discarded) and report KB gaps; edits shall be recorded. | M |
| FR-097 | The system shall highlight frequently asked topics with no KB coverage to help admins write new articles. | C |

### 7.10 Real-time experience
| ID | Requirement | Pri |
|---|---|---|
| FR-100 | Agent queues and ticket views shall update live when tickets are created, assigned, replied to, or triaged. | S |
| FR-101 | The AI triage result and draft shall appear on the ticket as soon as they are ready, without a manual refresh. | S |

### 7.11 Analytics and reporting
| ID | Requirement | Pri |
|---|---|---|
| FR-110 | Dashboard shall show ticket volume over time, open backlog, status and category breakdowns. | M |
| FR-111 | Dashboard shall show first-response time and resolution time (average and median). | M |
| FR-112 | Dashboard shall show per-agent workload and throughput. | S |
| FR-113 | Dashboard shall show AI effectiveness: triage acceptance/correction rate, draft usage rate, deflection from suggested articles. | M |
| FR-114 | Analytics shall be filterable by date range and exportable as CSV. | S |

### 7.12 Admin, audit and AI governance
| ID | Requirement | Pri |
|---|---|---|
| FR-120 | Admins shall view an audit log of security- and configuration-relevant events (logins, role changes, settings, data export/delete). | M |
| FR-121 | Admins shall view AI usage per tenant: runs, tokens, estimated cost, errors. | S |
| FR-122 | Per-tenant usage quotas (AI runs, storage) shall be enforced, with clear messages when reached. | S |
| FR-123 | The platform operator shall be able to suspend a tenant and view platform-wide health, usage and cost. | S |

### 7.13 Notifications
| ID | Requirement | Pri |
|---|---|---|
| FR-130 | Customers shall receive email notifications for ticket creation, agent replies and resolution. | M |
| FR-131 | Agents shall receive notifications for assignment, customer replies, and SLA risk. | M |
| FR-132 | Users shall have in-app notifications and control which emails they receive. | S |
| FR-133 | Email delivery failures shall be recorded and retried; they shall not block ticket operations. | M |

### 7.14 Public API and integrations
| ID | Requirement | Pri |
|---|---|---|
| FR-140 | The platform shall expose a documented, versioned REST API for the same operations the web app uses. | M |
| FR-141 | Tenants shall be able to create API keys and webhooks for ticket events. | C |

### 7.15 Platform operations
| ID | Requirement | Pri |
|---|---|---|
| FR-150 | Significant actions on tickets and configuration shall be attributable to a user or to the system/AI. | M |

## 8. User stories and acceptance criteria

Acceptance criteria are written as Given / When / Then. Stories cover the Must requirements; Should/Could items get their criteria when they are scheduled.

**US-01 — Create a workspace** *(FR-010, FR-011, FR-013)*
As a support lead, I want to create an organisation workspace, so that my team can start handling tickets.
- *Given* a visitor with a valid, unused email, *when* they complete sign-up and verify their email, *then* a new tenant exists and they are its admin.
- *Given* two tenants, *when* an admin of one requests any resource ID from the other, *then* the response is "not found" and no data is revealed.

**US-02 — Invite my team** *(FR-021, FR-020)*
As an admin, I want to invite agents by email, so that they can work tickets.
- *Given* an admin sends an invite, *when* the invitee accepts, *then* they join with the Agent role only.
- *Given* an expired or revoked invite, *when* it is used, *then* it is rejected.

**US-03 — Raise a ticket** *(FR-030, FR-031, FR-035)*
As a customer, I want to describe my problem and submit it, so that someone helps me.
- *Given* a signed-in customer, *when* they submit subject and description, *then* the ticket is saved with status New and a confirmation is shown in under a second, even if the AI service is down.
- *Given* an oversized or disallowed attachment, *when* the customer submits, *then* a clear error is shown and no ticket is created with that file.

**US-04 — Get AI triage** *(FR-070, FR-071, FR-075)*
As an agent, I want each ticket categorised, prioritised and summarised, so that I can start work quickly.
- *Given* a new ticket, *when* triage completes, *then* category, priority, summary, sentiment, language and confidences appear, labelled as AI-generated.
- *Given* confidence below the tenant threshold, *when* triage completes, *then* the ticket appears in the Needs human triage queue.
- *Given* the AI provider returns malformed output or times out, *when* triage runs, *then* the failure is recorded, the ticket goes to Needs human triage, and no default category is applied.
- *Given* an urgent message ("production is down for all users"), *when* triaged, *then* its priority is higher than a routine message in the same category.

**US-05 — Correct the AI** *(FR-072, FR-053)*
As an agent, I want to correct a wrong category or priority, so that the ticket is handled properly and the AI can be measured.
- *Given* an AI-triaged ticket, *when* the agent changes a field, *then* the new value is saved, the history shows both values, and the AI run records the correction.

**US-06 — Automatic routing** *(FR-080, FR-082, FR-083)*
As an admin, I want tickets routed automatically, so that no ticket waits unassigned.
- *Given* two eligible agents with different workloads, *when* a ticket is triaged, *then* it is assigned to the one with fewer open tickets.
- *Given* no available agent for the category, *when* a ticket is triaged, *then* it remains unassigned in the queue, admins are alerted, and the customer's ticket is not rejected.

**US-07 — Reply and note** *(FR-051, FR-052, FR-130)*
As an agent, I want to reply to the customer and leave internal notes, so that I can resolve the issue and keep context for colleagues.
- *Given* an agent posts a public reply, *then* the customer sees it and receives an email, and the ticket moves to Pending Customer.
- *Given* an internal note, *then* it never appears in the customer's view, emails or API responses.

**US-08 — Draft reply from knowledge base** *(FR-093, FR-094, FR-095, FR-096)*
As an agent, I want a drafted reply based on our KB, so that I answer faster and consistently.
- *Given* the KB contains a relevant article, *when* the agent requests a draft, *then* the draft is shown with citations to the passages used.
- *Given* the KB has nothing relevant, *when* a draft is requested, *then* the system states that no supported answer was found and does not fabricate one.
- *Given* a draft, *then* nothing is sent to the customer until the agent explicitly sends it, and whether it was used, edited or discarded is recorded.

**US-09 — Tenant data stays private** *(FR-011, AI-006)*
As an admin, I want assurance my KB and tickets are never used for another organisation, so that I can trust the product.
- *Given* tenants A and B with different KB content, *when* any AI feature runs for A, *then* no passage from B is retrieved or cited (verified by an automated test on every build).

**US-10 — Track my tickets** *(FR-055, FR-130)*
As a customer, I want to see the status of my tickets and reply, so that I am never left guessing.
- *Given* a signed-in customer, *when* they open their tickets, *then* they see only their own, with status and the public conversation.
- *Given* a resolved ticket, *when* the customer replies or reopens, *then* the status returns to Open and the assignee is notified.

**US-11 — See how support is performing** *(FR-110, FR-111, FR-113)*
As an admin, I want a dashboard, so that I can manage workload and judge whether AI helps.
- *Given* tickets over a period, *when* the admin opens the dashboard, *then* volume, backlog, response and resolution times, and AI acceptance rates match the underlying data for the chosen date range.

**US-12 — Configure categories and AI** *(FR-073, FR-074)*
As an admin, I want to define my own categories and control the AI, so that triage fits my business.
- *Given* a new category with a description, *when* subsequent tickets are triaged, *then* that category is among the allowed outputs.
- *Given* AI triage is turned off, *when* tickets arrive, *then* they go straight to the human triage queue.

**US-13 — Audit** *(FR-120, FR-150)*
As an admin, I want an audit log, so that I can see who changed access and settings.
- *Given* a role change or settings update, *then* an audit entry exists with actor, action, target and time, and cannot be edited by tenant users.

## 9. Non-functional requirements

### 9.1 Performance
| ID | Requirement | Target | Pri |
|---|---|---|---|
| NFR-001 | Non-AI API reads/writes p95 latency | ≤ 300 ms at 100 concurrent users | M |
| NFR-002 | Ticket submission response (AI excluded) | ≤ 1 s p95 | M |
| NFR-003 | AI triage completion after ticket creation | ≤ 10 s p95 | S |
| NFR-004 | Draft reply generation | ≤ 15 s p95 (streamed so first text appears sooner) | S |
| NFR-005 | Initial page load of the agent app on broadband | LCP ≤ 2.5 s | S |

### 9.2 Scalability and capacity
| ID | Requirement | Target | Pri |
|---|---|---|---|
| NFR-010 | Design capacity | 50 tenants, 100 000 tickets per tenant, 50 concurrent agents per tenant | S |
| NFR-011 | Slow work (AI, email, indexing) shall run outside the request path and scale independently of the web API | — | M |
| NFR-012 | Backend services shall be stateless so they can run as multiple instances | — | M |

### 9.3 Security
| ID | Requirement | Pri |
|---|---|---|
| NFR-020 | Passwords shall be stored using an industry-standard adaptive hash; credentials and secrets are never logged or committed. | M |
| NFR-021 | Authorisation shall be enforced server-side on every endpoint by role and tenant. Automated tests shall cover cross-tenant and cross-role access attempts. | M |
| NFR-022 | All traffic shall use TLS; sessions/tokens shall expire and be revocable; cookies shall use secure attributes. | M |
| NFR-023 | The system shall be protected against the OWASP Top 10 classes (injection, XSS, CSRF, SSRF, broken access control), with input validation at every boundary. | M |
| NFR-024 | Login, password reset, sign-up and ticket creation shall be rate-limited. | M |
| NFR-025 | Dependencies shall be scanned for known vulnerabilities in CI. | S |
| NFR-026 | Uploaded files shall be validated, stored outside the application filesystem, and served with safe content types. | M |
| NFR-027 | Audit-relevant events shall be logged immutably from the tenant's perspective. | M |

### 9.4 Privacy and compliance
| ID | Requirement | Pri |
|---|---|---|
| NFR-030 | Personal data collected shall be minimal and documented; tenants shall be able to export and delete their data, and individual customers' data on request. | S |
| NFR-031 | Personally identifiable information shall be redacted from text before it is sent to an external AI provider, where practicable, and the provider shall be contractually/by-configuration barred from training on tenant data. | M |
| NFR-032 | Logs and traces shall not contain raw ticket content or secrets by default; content capture shall be opt-in and access-controlled. | M |
| NFR-033 | Data retention shall be configurable per tenant, with deletion that also removes derived data (search indexes, embeddings, AI run records). | S |
| NFR-034 | The design shall be compatible with GDPR-style obligations (lawful basis, access, erasure, breach notification process); formal certification is not an MVP goal. | S |

### 9.5 Reliability and availability
| ID | Requirement | Target | Pri |
|---|---|---|---|
| NFR-040 | AI failures (timeout, quota, invalid output, provider outage) shall degrade gracefully to manual workflows without data loss or user-facing errors on core ticket operations | — | M |
| NFR-041 | Background jobs shall be retryable and idempotent; failed jobs shall be visible and replayable | — | M |
| NFR-042 | Availability of the hosted demo | ≥ 99.5 % monthly (best effort) | C |
| NFR-043 | Backups with tested restore | RPO ≤ 24 h, RTO ≤ 4 h | S |
| NFR-044 | Schema changes shall be applied through versioned, repeatable migrations | — | M |

### 9.6 Observability and operability
| ID | Requirement | Pri |
|---|---|---|
| NFR-050 | Structured logs with a correlation ID across web, API, jobs and AI calls. | M |
| NFR-051 | Metrics for request rate, errors, latency, queue depth, and AI latency, tokens and cost; alerts on error-rate and cost anomalies. | S |
| NFR-052 | Distributed traces covering each AI run (prompt version, model, retrieved passages, output, latency, cost), viewable by the operator. | M |
| NFR-053 | Health and readiness endpoints for every service. | M |

### 9.7 Maintainability, portability and testability
| ID | Requirement | Pri |
|---|---|---|
| NFR-060 | Code shall be organised as a monorepo with clear module boundaries, typed Python and TypeScript, and enforced linting and formatting. | M |
| NFR-061 | LLM, embedding and email providers shall sit behind replaceable interfaces so that providers can be swapped by configuration. | M |
| NFR-062 | Automated tests: unit, API/integration, and a small end-to-end suite for critical journeys; backend core logic coverage ≥ 80 %. | M |
| NFR-063 | CI shall run lint, type-check, tests and AI evaluations on every pull request. | M |
| NFR-064 | The full system shall start locally with one command; deployment shall use containers and configuration through environment variables. | M |
| NFR-065 | API shall be described by an OpenAPI schema from which frontend types are generated or validated. | S |
| NFR-066 | Significant technical decisions shall be recorded as short architecture decision records. | S |

### 9.8 Usability, accessibility and localisation
| ID | Requirement | Pri |
|---|---|---|
| NFR-070 | UI shall conform to WCAG 2.1 AA for core flows (keyboard navigation, contrast, labels). | S |
| NFR-071 | UI shall be responsive; the customer portal shall be fully usable on mobile. | M |
| NFR-072 | Loading, empty and error states shall be designed for every list and action; AI-generated content shall always be labelled. | M |
| NFR-073 | UI strings shall be externalised so additional languages can be added later; English only at launch. | S |

### 9.9 Cost
| ID | Requirement | Pri |
|---|---|---|
| NFR-080 | Running the public demo shall stay within a defined monthly budget (to be set by the owner), enforced by per-tenant AI quotas and a global spending cap. | M |

## 10. AI requirements and evaluation

This section is the core of the AI-engineering showcase. It defines what the AI must do, how quality is proven, and which guardrails are mandatory.

### 10.1 AI capabilities
| ID | Capability | Input → Output | Pri |
|---|---|---|---|
| AI-001 | **Triage** | Ticket text (+ tenant categories) → category, priority, summary, sentiment, language, confidences, short rationale; schema-validated | M |
| AI-002 | **Grounded reply drafting (RAG)** | Ticket + retrieved tenant KB passages → draft reply with citations, or an explicit "insufficient information" | M |
| AI-003 | **Knowledge retrieval** | Query → ranked tenant KB passages (also powers suggestions in FR-032) | M |
| AI-004 | **Related/duplicate ticket detection** | Ticket → similar earlier tickets with scores | C |
| AI-005 | **Feedback capture** | Agent accept / edit / reject on every AI output, stored with the run | M |
| AI-006 | **Tenant isolation of AI data** | Retrieval, indexes and caches are scoped to the tenant in every code path | M |

### 10.2 Mandatory guardrails
| ID | Requirement | Pri |
|---|---|---|
| AI-010 | All model outputs expected as structured data shall be validated against a schema; invalid output shall trigger a bounded retry and then the defined fallback (human triage), never a silent default. | M |
| AI-011 | Ticket text, attachments' text and KB content are **untrusted input**. Prompts shall isolate them from instructions; a prompt-injection test suite shall be part of the evaluation. | M |
| AI-012 | Drafts shall be grounded: every factual claim about the tenant's product or policy shall be supported by a cited passage, otherwise the draft shall abstain. | M |
| AI-013 | PII redaction shall be applied before external model calls (see NFR-031). | M |
| AI-014 | AI output shall never trigger irreversible or customer-visible actions without human approval in the MVP. | M |
| AI-015 | Output shall be checked for leakage of system prompts, secrets and other tenants' data before display. | S |
| AI-016 | Per-tenant and global rate limits and spend caps shall apply to all AI calls. | M |

### 10.3 Evaluation requirements
| ID | Requirement | Pri |
|---|---|---|
| AI-020 | A versioned **golden dataset** shall exist for triage and for reply drafting, built from public support-ticket data plus synthetic tickets, labelled and reviewed by a human; no real customer data. | M |
| AI-021 | **Triage metrics:** category accuracy and macro-F1; priority exact and within-one-level agreement; calibration of confidence (does higher confidence mean higher accuracy); rate of fallbacks. | M |
| AI-022 | **Retrieval metrics:** recall@k and MRR on a labelled question → passage set. | M |
| AI-023 | **Reply metrics:** groundedness/faithfulness (claims supported by citations), answer relevance, correct abstention on unanswerable questions, and citation correctness. | M |
| AI-024 | Where an LLM is used as a judge, it shall be calibrated against a human-labelled sample, and the agreement rate reported. | S |
| AI-025 | **Safety metrics:** prompt-injection resistance, cross-tenant leakage (must be zero), refusal to fabricate. | M |
| AI-026 | The evaluation suite shall run in CI against a fixed set; a change that drops a tracked metric beyond a defined tolerance shall fail the build. Prompts, models and retrieval settings are versioned so results are comparable. | M |
| AI-027 | **Online signals** from production use (acceptance rate, edit distance of drafts, correction rate, deflection) shall be reported per prompt/model version. | S |
| AI-028 | An evaluation report (baseline, method, results, error analysis) shall be kept in the repository and updated at each release. | M |

### 10.4 Initial quality targets
Targets to be revalidated after the first baseline measurement.

| Metric | Initial target |
|---|---|
| Triage category accuracy / macro-F1 | ≥ 85 % / ≥ 0.80 |
| Priority within one level of human label | ≥ 85 % |
| High-confidence triage (above threshold) accuracy | ≥ 92 % |
| Retrieval recall@5 | ≥ 85 % |
| Reply faithfulness (claims supported by cited passages) | ≥ 90 % |
| Correct abstention on unanswerable questions | ≥ 90 % |
| Cross-tenant leakage in test suite | 0 |
| Prompt-injection suite pass rate | ≥ 95 % |
| Share of triage results needing fallback (invalid output/timeouts) | ≤ 2 % |

### 10.5 Cost and latency budgets
| Item | Initial budget |
|---|---|
| Triage cost per ticket | ≤ $0.005 |
| Reply draft cost per draft | ≤ $0.03 |
| Triage latency | ≤ 10 s p95 (see NFR-003) |
| Draft latency | ≤ 15 s p95, first token ≤ 3 s |
| Tenant default quota | Capped AI runs per month, configurable by the operator |

### 10.6 AI observability and change control
- Every AI run shall record: tenant, ticket, prompt version, model identifier, inputs (subject to NFR-032), retrieved passages, output, validation result, latency, tokens, cost, and agent feedback.
- Prompts, model choices and retrieval parameters shall be treated as versioned configuration. Changes ship only with an evaluation comparison against the current baseline.
- Provider or model changes shall be possible by configuration (NFR-061), and a secondary option shall be evaluated so an outage or deprecation does not stop the service.

## 11. Out of scope and roadmap

### 11.1 Out of scope for the MVP
- Paid plans, subscriptions and invoicing (usage quotas only).
- Autonomous AI that replies to customers, closes tickets or takes actions without a human decision.
- Voice, SMS, WhatsApp, social media and live-chat channels.
- Native mobile apps (responsive web only).
- Deep integrations with CRMs, billing systems or other helpdesks (beyond webhooks, if scheduled as Could).
- Fine-tuning or hosting custom models.
- Multi-language support of the UI and full multilingual AI quality (language is detected only).
- Custom workflow/automation builder, macros beyond simple reply templates.
- Enterprise SSO/SAML, SCIM, custom domains, data-residency choices, formal compliance certification.
- Customer satisfaction surveys and CSAT/NPS reporting.

### 11.2 Post-MVP roadmap
| Phase | Themes |
|---|---|
| **MVP+1** | Email-to-ticket hardening, embeddable widget, API keys and webhooks, SLA policies and escalations, duplicate detection and merging, KB-gap analytics |
| **MVP+2** | Agent-assist inside the reply editor (tone, translation, summarisation of long threads), CSAT surveys, automation rules, richer analytics and scheduled reports |
| **Later** | Billing and plans, SSO, more channels, multilingual support, controlled automation (AI resolves low-risk categories behind a per-tenant opt-in, with evaluation gates), fine-tuned or self-hosted models |

## 12. Release plan and milestones

Sized for one part-time developer (assumption A-1); durations are indicative, in weeks of effort, and are re-estimated at the end of each milestone. Each milestone ends in something demonstrable, and the AI evaluation harness starts early so quality is measured from the first model call.

| # | Milestone | Delivers (requirements) | Exit criteria | ≈ Weeks |
|---|---|---|---|---|
| **M0** | Foundation | Monorepo, CI, local one-command setup, base logging/health, conventions, ADR habit (NFR-050, 053, 060, 063, 064) | Empty app deploys locally and in CI with lint, types and tests green | 1–2 |
| **M1** | Identity and tenancy | FR-001–003, 006, 010–013, 020–024; NFR-020–024 | Sign-up → workspace → invite agent works; cross-tenant and cross-role tests pass (US-01, US-02) | 2–3 |
| **M2** | Core ticketing | FR-030, 031, 035, 050–053, 055, 056, 130, 133, 150, 082, 083 (manual assignment), 120; FR-110 (basic) | Customer raises ticket, agent replies, status lifecycle and history work end to end (US-03, 05 partly, 07, 10, 13) | 3–4 |
| **M3** | AI triage and evaluation harness | AI-001, 005, 010, 011, 013, 016, 020–021, 025–026; FR-070–075, 080, 082; NFR-011, 040–041, 052 | Triage runs asynchronously with fallback; golden-set baseline published; evals run in CI (US-04, 05, 06, 12) | 3–4 |
| **M4** | Knowledge base and grounded drafts | AI-002, 003, 006, 012, 022–023, 028; FR-090–096 | Draft replies with citations and abstention; retrieval and faithfulness metrics meet initial targets; zero cross-tenant leakage test (US-08, 09) | 3–4 |
| **M5** | Experience and insight | FR-100, 101, 110–113, 131, 132; Should items as capacity allows: FR-032, 033, 054, 060–062, 112, 114, 121–123 | Live-updating queues; dashboard incl. AI effectiveness (US-11); cost/usage visible | 2–3 |
| **M6** | Hardening and release | NFR-001–005, 021, 025, 030–034, 043, 070–072, 080; AI-024, 027; docs | Load and security checks done; public demo deployed with spend cap; evaluation report, architecture docs, demo script finished | 2–3 |

**Cut order if time is short:** drop Should items of M5, then FR-091 and FR-054; do not drop evaluation, guardrails, tenant isolation or graceful AI failure (these define the product's quality bar).

**Definition of done for a requirement:** implemented; covered by automated tests; behaviour matches its acceptance criteria; documented; any AI change accompanied by an evaluation comparison.

## 13. Risks and mitigations

| # | Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|---|
| R-1 | **Scope creep.** The MVP is ambitious for a solo build. | High | High | Strict MoSCoW list, milestone exit criteria, defined cut order (§12); change requests go through the spec. |
| R-2 | **LLM errors** (wrong category, hallucinated answers). | High | High | Confidence thresholds with human triage queue, grounded drafts with citations and abstention, human approval before send, continuous evaluation (AI-010–012, 021–026). |
| R-3 | **Prompt injection** via ticket text, attachments or KB content. | Medium | High | Treat inputs as untrusted, isolate instructions, output checks, injection test suite in CI (AI-011, 015, 025). |
| R-4 | **Cross-tenant data leakage** (database, retrieval, cache, logs). | Low–Medium | Critical | Tenant scoping at every data and retrieval path, automated isolation tests, no tenant content in shared logs (FR-011, AI-006, NFR-021, 032). |
| R-5 | **AI cost overrun** (abuse or runaway loops). | Medium | High | Per-tenant quotas, global spend cap, rate limits, cost per run recorded and alerted (AI-016, FR-122, NFR-080). |
| R-6 | **Provider outage, rate limits or deprecation.** | Medium | Medium | Graceful degradation to manual flows, provider abstraction, second provider evaluated (NFR-040, 061). |
| R-7 | **Personal data sent to external providers.** | Medium | High | PII redaction, no-training terms, minimal logging, documented data flows (NFR-030–032, C-3). |
| R-8 | **Weak evaluation data** (small, synthetic, unrepresentative). | Medium | Medium | Mix public and synthetic data, human review of labels, document limitations in the evaluation report, grow set from agent corrections. |
| R-9 | **Abuse of a public demo** (spam sign-ups, free LLM usage). | Medium | Medium | Rate limits, email verification, quotas, suspension tooling (FR-015, 123). |
| R-10 | **Over-engineering / premature infrastructure** delays the first usable release. | Medium | Medium | Build vertical slices per milestone; choose the simplest tooling that meets the NFRs; record decisions as ADRs. |
| R-11 | **Real-time and background-job complexity** (ordering, retries, duplicates). | Medium | Medium | Idempotent jobs, visible failures and replay (NFR-041); real-time features are Should and cuttable. |
| R-12 | **Email deliverability** (spam filtering, bounces). | Medium | Medium | Verified sending domain, delivery tracking and retries (FR-133); in-app notifications as backup. |

## 14. Glossary

| Term | Meaning |
|---|---|
| **Agent** | Tenant staff member who works on tickets. |
| **Admin** | Tenant user who manages the team and settings. |
| **AI run** | One recorded invocation of an AI capability (inputs, prompt/model version, output, cost, feedback). |
| **Abstention** | The AI explicitly declining to answer when evidence is insufficient. |
| **Audit log** | Tamper-resistant record of security- and configuration-relevant events. |
| **Canned response** | Saved reply template. |
| **Category** | Tenant-defined type of issue (e.g. billing, technical). |
| **Citation** | Reference from a drafted answer to the KB passage that supports it. |
| **Confidence** | Model-reported or derived certainty about a triage field, used to choose between automation and human review. |
| **Deflection** | A customer resolving their issue from a suggested article without raising a ticket. |
| **Embedding** | Numeric representation of text used for semantic search. |
| **Golden dataset** | Human-reviewed, versioned set of examples used to measure AI quality. |
| **Groundedness / faithfulness** | Degree to which an answer's claims are supported by the provided sources. |
| **Guardrail** | A control that constrains or checks AI behaviour (validation, redaction, abstention, approval). |
| **Human triage queue** | Where tickets go when AI is unsure, disabled or failed. |
| **Internal note** | Ticket comment visible to staff only. |
| **KB (Knowledge base)** | Tenant's collection of help articles and documents. |
| **LLM** | Large language model. |
| **LLM-as-judge** | Using an LLM to score another model's output, calibrated against human labels. |
| **MoSCoW** | Prioritisation scheme: Must, Should, Could, Won't (now). |
| **MRR / recall@k** | Retrieval metrics: mean reciprocal rank / share of relevant passages found in the top k results. |
| **PII** | Personally identifiable information. |
| **Prompt injection** | Malicious text that tries to override an AI system's instructions. |
| **Prompt version** | Identifier of a specific prompt template, tracked like code. |
| **RAG** | Retrieval-augmented generation: answering from retrieved source passages. |
| **RPO / RTO** | Recovery point / recovery time objective after an outage. |
| **SLA** | Service-level agreement: response and resolution time targets. |
| **Tenant** | An organisation with its own isolated workspace. |
| **Triage** | Classifying and prioritising a ticket and deciding who handles it. |
