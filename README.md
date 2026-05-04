# WABAR — Public Documentation Portal

**WABAR** is a **Business Messaging Partner Platform** by Radoss Agency. It is a multi-tenant gateway and management plane for the **WhatsApp Business API (WABA)** that lets organizations automate messaging via AI-integrated bots, manage Meta compliance, and track analytics — all while enforcing Meta's quality, policy, and scaling rules.

This repository is the **public documentation portal** for WABAR. It contains architecture specs, deployment guides, the agent operating model, and the AI knowledge-base design. It does **not** contain source code, configuration, or any credentials. The implementation lives in a separate private repository.

> Looking for live code, Cloud Functions, or infrastructure config? Those remain private. This repo is intended for any developer, partner, or stakeholder who needs to understand how WABAR is designed and operated.

---

## At a Glance

| | |
| :--- | :--- |
| **Product** | WABAR — WhatsApp Business Messaging Partner Platform |
| **Frontend** | React 19 + TypeScript + Vite + Tailwind CSS |
| **Backend** | Firebase Cloud Functions (Node.js 20), Firestore |
| **Messaging** | Meta Graph API (WhatsApp Cloud API), Botpress v12 (self-hosted) |
| **AI** | Google Gemini, OpenAI (knowledge-base RAG for blog generation) |
| **Admin CMS** | Rowy (low-code Firestore UI) |
| **Status** | MVP development |

---

## Quick Navigation

Pick a doc based on your role:

- **Project manager / decision maker** → [`KB-DELIVERY-SUMMARY.md`](./KB-DELIVERY-SUMMARY.md)
- **Backend / DevOps engineer** → [`BACKEND_GUIDE.md`](./BACKEND_GUIDE.md), [`DEPLOYMENT.md`](./DEPLOYMENT.md)
- **Frontend developer** → [`ARCHITECTURE_SPECS.md`](./ARCHITECTURE_SPECS.md), [`PLAN.md`](./PLAN.md)
- **Database / data architect** → [`ai-knowledge-base.md`](./ai-knowledge-base.md), [`kb-blog-integration.md`](./kb-blog-integration.md)
- **CMS administrator** → [`ROWY_CONFIGURATION_GUIDE.md`](./ROWY_CONFIGURATION_GUIDE.md)
- **Local development setup** → [`LOCAL_DEPLOY.md`](./LOCAL_DEPLOY.md)
- **AI / agent author** → [`AGENT.MD`](./AGENT.MD), [`AGENTS.md`](./AGENTS.md), [`skills/`](./skills/)
- **Meta / compliance reviewer** → [`META_REVIEW.md`](./META_REVIEW.md), [`docs/whatsapp-business-platform-faq.md`](./docs/whatsapp-business-platform-faq.md)

---

## Document Index

### Architecture & Planning

| Document | Description |
| :--- | :--- |
| [`ARCHITECTURE_SPECS.md`](./ARCHITECTURE_SPECS.md) | Phase-0-locked system architecture: tenancy model, role matrix, webhook strategy, token maintenance, data model. |
| [`PLAN.md`](./PLAN.md) | Master execution plan covering MVP priorities, gates, milestones, and operational phases. |
| [`META_REVIEW.md`](./META_REVIEW.md) | Meta tech-provider review checklist and compliance posture. |

### Backend, Deployment & Operations

| Document | Description |
| :--- | :--- |
| [`BACKEND_GUIDE.md`](./BACKEND_GUIDE.md) | Cloud Functions overview, secret-handling policy, and backend conventions. |
| [`DEPLOYMENT.md`](./DEPLOYMENT.md) | Production deployment guide for the frontend, Cloud Functions, and Botpress bridge. |
| [`LOCAL_DEPLOY.md`](./LOCAL_DEPLOY.md) | Local emulator + self-hosted Botpress workflow for development. |
| [`ROWY_CONFIGURATION_GUIDE.md`](./ROWY_CONFIGURATION_GUIDE.md) | Step-by-step Rowy CMS schema and automation-trigger configuration. |
| [`docs/release-process.md`](./docs/release-process.md) | Release/versioning process. |
| [`docs/botpress-self-hosted-plan.md`](./docs/botpress-self-hosted-plan.md) | Self-hosted Botpress v12 deployment plan. |
| [`docs/BOTPRESS_ROWY_IMPLEMENTATION_REPORT.md`](./docs/BOTPRESS_ROWY_IMPLEMENTATION_REPORT.md) | Implementation report on the Botpress + Rowy integration. |
| [`docs/WHATSAPP_ACCOUNT_TRANSFER_GUIDE.md`](./docs/WHATSAPP_ACCOUNT_TRANSFER_GUIDE.md) | Operator guide for transferring WhatsApp Business Accounts between BSPs. |

### AI Knowledge Base (RAG-backed Blog Generation)

| Document | Description |
| :--- | :--- |
| [`KB-INDEX.md`](./KB-INDEX.md) | Master index for the KB system, organized by reader role. |
| [`KB-DELIVERY-SUMMARY.md`](./KB-DELIVERY-SUMMARY.md) | What was built, deliverables checklist, and how the system works end-to-end. |
| [`KB-IMPLEMENTATION-ROADMAP.md`](./KB-IMPLEMENTATION-ROADMAP.md) | 4-phase implementation plan, complete checklist, success metrics, rollback plan. |
| [`ai-knowledge-base.md`](./ai-knowledge-base.md) | Core schema for `knowledge_base_resources`, trust-score model, citation rules. |
| [`kb-blog-integration.md`](./kb-blog-integration.md) | Cloud Function and React-component design for blog ↔ KB linking. |

### Agent & Operating Model

| Document | Description |
| :--- | :--- |
| [`AGENT.MD`](./AGENT.MD) | Execution guardrails & anti-hallucination protocol for any AI agent operating within WABAR. |
| [`AGENTS.md`](./AGENTS.md) | Multi-agent role model (Planner, Builder, UX, QA, Copilot), golden rules, and approval gates. |
| [`skills/`](./skills/) | Reference skills and curated knowledge for Meta/WhatsApp platform work. |

### Reference & API

| Document | Description |
| :--- | :--- |
| [`docs/api/whatsapp-business-management-api.md`](./docs/api/whatsapp-business-management-api.md) | WhatsApp Business Management API reference notes. |
| [`docs/whatsapp-business-platform-faq.md`](./docs/whatsapp-business-platform-faq.md) | FAQ covering Embedded Signup, token storage, and partner-platform behavior. |

---

## Key Concepts

A short glossary to help readers navigate the docs:

- **Tenant Policy** — per-org governance rules covering rate limits, allowed template categories, broadcast permissions, and billing stage.
- **WABA** — WhatsApp Business Account managed via the Meta Graph API.
- **Bridge** — middleware connecting Botpress to Firebase Functions and the WhatsApp Cloud API.
- **Knowledge Base (KB)** — RAG corpus used to ground AI-generated blog content with citations.
- **Trust Score** — 0–100 reliability rating for a KB resource (100 = Meta/regulator official).
- **Hard / Soft Violation** — rate-limit breach severities; hard violations can auto-pause a tenant.
- **Graduation** — process of increasing a tenant's messaging volume tier per Meta's scaling rules.
- **OBA** — Official Business Account ("green tick") status with Meta.
- **24-hour Window** — Meta's customer-service session pricing window.
- **Rowy** — low-code admin UI mapped onto Firestore.
- **Rad-BOT** — internal AI agent persona used for automated responses.

For a more complete glossary, see the [Wiki](../../wiki).

---

## Wiki

A longer-form, browsable reference is published as a GitHub Wiki on this repo:
**[github.com/innosaint-uche/WABAR-docs/wiki](../../wiki)**

The wiki covers System Architecture, Backend, Frontend, Data Layer, Infrastructure, the Agent Model, Developer Tooling, Testing, and a Glossary.

---

## What's Not Here

This repository intentionally **does not contain**:

- Application source code (`src/`, `functions/`)
- Firebase or Firestore configuration (`firebase.json`, `.firebaserc`, security rules, indexes)
- Build / tooling config (`vite.config.ts`, `tailwind.config.js`, etc.)
- Seed scripts (`seed_firestore*.js`, `import_seed_data.sh`)
- Environment files (`.env*`) or any credentials

All of the above live in a separate **private** implementation repository owned by Radoss Agency.

---

## Contributing & Feedback

This repo is read-mostly. Documentation updates are mirrored from the private implementation repo via an automated workflow. If you spot something out of date or have feedback, please open an Issue.

---

## License

Documentation © Radoss Agency. All rights reserved unless otherwise noted in a specific document.
