# Mindmate — Personal AI Assistant & Digital Brain

<sub>A multi-user, web-first personal AI assistant with a long-term memory ("Digital Brain") — one hardened, isolated agent container per user. Built by **[Broadmate Global](https://broadmate.org)**.</sub>

[![Status](https://img.shields.io/badge/status-design%20complete%20%E2%80%A2%20build%20in%20progress-orange)](#status)
[![Open source](https://img.shields.io/badge/open%20source-code%20coming%20soon-blue)](#status)

> **This repository is the public home of Mindmate.** The product design, architecture and
> plan are finished; the implementation is being built in a private repository and the
> source will be published here once it is ready to open up. Watch / star this repo to follow along.

**Live product:** [mindmate.broadmate.org](https://mindmate.broadmate.org)

---

## What is Mindmate?

Most assistants forget you between chats. Mindmate remembers your *work*, not your chat logs.

It is one assistant that lives in an **installable web app with push notifications** — and, only
if you want, on **Telegram**, **your own WhatsApp number**, or a **`mm` command-line client**. It
reads your mailboxes and calendars, greets you each morning with a **Daily Brief** that says in one
line what actually needs a reply (with drafts already prepared), keeps a **Digital Brain** of your
projects, people, decisions and documents, and acts on your behalf — always behind approvals you
can verify.

Two ideas shape everything:

1. **Isolation by default.** Every user gets their own hardened container (a *cell*): no Docker
   socket, no published ports, no provider API keys inside, read-only config. A compromised
   conversation cannot reach another user, or the host.
2. **Trust you can check.** Approvals are bound to the exact call being made, revoking a connection
   actually revokes it (with a receipt), and untrusted content (web pages, emails) only reaches the
   agent through a quarantined extractor.

## Features

### Assistant & channels
- **Web app + push** as the default channel — installable PWA, delivery receipts, offline shell
- **Telegram** (optional) and **WhatsApp** (opt-in, your own number, linked by QR behind a clear risk card)
- **`mm` CLI** — every write action in the product has a CLI verb
- **Live voice** in the web app through a cascaded speech-to-text → assistant → text-to-speech pipeline
- **Modes & autonomy levels** (Personal / Developer / Business …) enforced server-side, per-workspace isolation

### Digital Brain (memory & knowledge)
- Facts are **bi-temporal** — superseded, never silently deleted; explainable ("why do you think that?"); 30-day undo
- **Knowledge & RAG**: ingest → parse → chunk → embed → hybrid vector + full-text search → rerank → cited answers
- Projects, people and decisions graph, item memory ("where's my passport?"), import memories from other assistants
- **Locker**: sealed items that never reach a model

### Inbox, calendar & proactivity
- **Unified inbox** across IMAP/SMTP mailboxes, Microsoft 365 (Graph), calendars (ICS), and notification-email bridges — classified into *Needs reply · Important · FYI*
- **Daily Brief** (nine sections) by push, on Home and at `/briefing`; one **Scheduled** page for every recurring thing
- Email intake: forward or CC to save, schedule or draft — drafts are prepared ahead and **never auto-sent**
- **Mindmate never pays**: web actions (forms, cancellations, bookings) run only *up to* the payment step, behind an exact preview and TOTP

### Connectors (MCP)
- An **MCP Control Center**: connection cards with test / reconnect / logs / disable, tool explorer, risk classes per tool, tools pinned by hash
- Add remote MCP servers by URL; everything local/containerised is served by a separate central **MCP Gateway**
- Approval Center for anything with side effects, with three approval tiers and undoable runs

### Automation
- Automations & recipes (evening summary, weekly report, meeting prep, follow-ups), email-triggered rules
- **Bot Studio** — one-line task bots and durable background runs with hand-offs and deliverables (docx, xlsx, pptx, pdf)
- Visual **workflow builder** (versioned graphs, dry-run, per-node cost history), and a **Builder** to generate skills/agents with preview → lint → approval

### Business plumbing
- Multi-tenant SaaS: plans, trials, coupons, GST tax invoices, UPI-based prepaid billing, admin console with a needs-attention queue
- Per-user cost truth: every answer shows the model that ran and what it cost

## Architecture

```
   Telegram · WhatsApp (opt-in)      Browser / PWA + push          `mm` CLI
              │                              │                        │
              └──────────────► Reverse proxy (TLS, one origin) ◄──────┘
                                             │
              ┌──────────────────────────────┼──────────────────────────────┐
              │                              │                              │
           mm-web                         mm-api                       Model Router
        (Next.js PWA)                    (Fastify)              (sole holder of provider keys,
                                             │                    budgets, capability checks)
                                             │
        ┌────────────────────────────────────┼─────────────────────────────────┐
        │                                    │                                 │
    mm-worker                        mm-cell-manager                     Brain MCP
 (durable jobs: ingest,        (creates / stops / updates             (memory & knowledge
  mail sync, billing,           one isolated cell per user)            tools for the agent)
  backups, briefs)                          │
        │                       ┌───────────┴───────────┐
        │                  User cell (OpenClaw)    Owner worker (Hermes)
        │                  hardened, 1 GB, no keys  long-running tasks
        ▼
   PostgreSQL 15 + pgvector  ·  object storage  ·  auth (shared identity)
   (row-level security, per-service roles, everything tenant-scoped)

   Central MCP Gateway (separate product) ── connectors, approvals, audit
```

**Design principles**

- **Keys never enter a cell.** All model traffic goes through the Model Router, which is the only holder of provider credentials, enforces budgets atomically, and whitelists request shapes.
- **Tenant isolation in the database**, not in prompts: row-level security on every table, least-privilege roles per service, workspace-scoped keys.
- **Durable by design.** Jobs run on a database-backed queue with an outbox pattern; long, approval-gated work uses durable workflows so a restart never loses a run.
- **Boring, inspectable infrastructure.** Containers on a single VPS orchestrated with Coolify, Postgres for state, no exotic services.

## Tech stack

| Layer | Technology |
|---|---|
| Web app | Next.js (React, PWA, Web Push), TypeScript |
| API | Fastify, TypeScript |
| Agent runtime | OpenClaw cells (one hardened container per user), Hermes Agent worker |
| Models | OpenRouter Model Router (BYOK or managed), Decisions API for batched classification, speech-to-text / text-to-speech through the router |
| Tools & connectors | Model Context Protocol (MCP 2025-11-25 and 2026-07-28), central MCP Gateway |
| Data | PostgreSQL 15 with pgvector (HNSW + full-text, RRF), row-level security |
| Jobs & workflows | pg-boss queue + DBOS durable workflows, transactional outbox |
| Identity & storage | Self-hosted Supabase (GoTrue auth, private object storage) |
| Observability | OpenTelemetry spans, Langfuse (optional) |
| Delivery | Docker, Coolify, Traefik; pnpm monorepo, GitHub Actions CI |
| Channels | Web push, Telegram Bot API, WhatsApp (linked device), `mm` CLI |

## Plans

| Plan | Price / month | AI |
|---|---|---|
| **Pro** | ₹999 | Bring your own OpenRouter key |
| **Managed** | ₹2,499 | Platform key with a monthly usage allowance |
| **Trial** | Free for 7 days | Managed key, capped |

Prices are GST-inclusive and prepaid, with no auto-renewal.

## Status

| Phase | Scope | State |
|---|---|---|
| Design & documentation | Product, architecture, security rules, plan, decision register | ✅ Complete |
| P0 — Foundations | Spikes on the cell runtime, gateway contract, voice, parsing, DB workflows | 🟡 Finish line |
| P1 → P5 | Control plane, assistant room, Brain, connectors, automation, web actions | ⬜ Planned |
| Public source release | Code published here once the private build is ready | ⬜ Coming |

## Repository layout (planned)

```
apps/        web · api · worker · cell-manager · auth-broker · cli
packages/    contracts · db · jobs · policy · runtime-adapters · openclaw-plugin-mindmate-core · ui · …
infra/       deployment and host tooling
docs/        product · architecture · rules & security · runbooks
```

## Roadmap

1. Ship the control plane and Assistant Room for the owner cell
2. Digital Brain with memory governance and cited RAG
3. Connectors via the MCP Gateway, unified inbox, Daily Brief
4. Automations, Bot Studio, live voice
5. Guarded web actions, then open-source release of the full codebase

## Follow along

- Star / watch this repository for the open-source release
- Product: [mindmate.broadmate.org](https://mindmate.broadmate.org)
- Company: [broadmate.org](https://broadmate.org) · support@broadmate.org

## License

The license for the source release will be announced with the code. Until then this repository
contains documentation only.

---

Built by **[Nitish Jha Vats](https://github.com/nitishjhavats)** at **[Broadmate Global](https://broadmate.org)**.
