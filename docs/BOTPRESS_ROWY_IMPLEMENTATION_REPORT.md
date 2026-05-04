# Botpress + Rowy Study & Implementation Report (WABAR)

## 1. Purpose
This report consolidates Botpress documentation study sources, maps them to the **current WABAR implementation**, and documents Rowy integration, with a focus on **free-tier sustainability** and **immediate wins**. It also notes the current git state and how to reconstruct the journey from the legacy branch reference.

---

## 2. Botpress Documentation Study Index (Sources to Track)
Use these as the canonical sources for Botpress platform knowledge. These are **study targets** that should remain pinned for ongoing reference:

- Botpress Docs (desk intro): https://botpress.com/docs/desk/introduction
- Botpress Integrations (get started): https://botpress.com/docs/integrations/get-started/introduction
- Botpress Docs Repository: https://github.com/botpress/docs
- Botpress Skills Repository: https://github.com/botpress/skills
- Botpress ADK: https://github.com/botpress/adk
- Botpress Public Cloud Solutions: https://github.com/botpress/public-cloud-solutions
- Botpress Growth: https://github.com/botpress/growth
- Botpress Docs Bot: https://github.com/botpress/docs-bot
- Botpress Tool Directory: https://www.soraia.io/tools/botpress

> **Note:** These links are included as study sources; this report summarizes how the **current WABAR codebase** aligns to Botpress architecture and integration patterns.

---

## 3. Current Botpress Implementation in WABAR (Local Repo)

### 3.1 Frontend (Embedded Studio)
- The Flow Builder embeds Botpress Studio via an iframe pointing to `http://localhost:3000/studio` (local container), with a header and quick templates UI. This is the primary in-app entry point for bot design and testing.【F:src/components/FlowBuilder.tsx†L1-L93】

### 3.2 Botpress Runtime (Docker)
- Botpress v12 is self-hosted via Docker Compose, exposing port 3000 and mounting custom actions in `./botpress-actions`. It defaults to SQLite storage (free-tier friendly) and can be upgraded to Postgres for production if needed.【F:docker-compose.yml†L1-L69】

### 3.3 Cloud Functions Bridge (WhatsApp ↔ Botpress)
- The WhatsApp webhook auto-reply path includes a **Botpress bridge** that forwards inbound text to Botpress’s `/converse` endpoint and maps Botpress responses back into WhatsApp replies. It short-circuits the Gemini fallback if Botpress handles the message successfully. The bot is currently referenced as `wabar-msme-bot` in code, but the product naming requirement is **Rad-Bot**, so the bot ID should be updated accordingly in the bridge and Botpress Studio configuration.【F:functions/index.js†L734-L809】

### 3.4 Botpress Training Proxy
- A callable Cloud Function `trainBot` proxies intent creation + training requests to Botpress. This allows UI-driven training without direct Botpress admin access in the browser.【F:functions/index.js†L2548-L2605】

### 3.5 Custom Botpress Actions
- A Botpress action (`sendWhatsAppTemplate`) is set up to send WhatsApp template messages via the Firebase bridge, passing `phoneId` for context derivation. This is mounted into the Botpress container via `docker-compose` volumes.【F:botpress-actions/sendWhatsAppTemplate.js†L1-L30】【F:docker-compose.yml†L35-L40】

### 3.6 Deployment & Ops Notes
- Deployment docs explicitly call out Botpress as bot logic, Docker setup, and the validation checklist for webhook and Flow Builder usage.【F:DEPLOYMENT.md†L1-L86】

---

## 4. Current Rowy Implementation (Local Repo)

### 4.1 Rowy Config (Tables + Seed State)
- `rowy-config.json` defines three core tables (`authors`, `blog_posts`, `blog_images`), their schemas, and seed status. This file is the authoritative local spec for Rowy CMS setup and automation expectations.【F:rowy-config.json†L1-L319】

### 4.2 Rowy CMS Setup Guide
- `ROWY_CONFIGURATION_GUIDE.md` documents the steps for configuring Rowy tables and linking them to the Firestore backend, including the Rowy action for AI blog generation.【F:ROWY_CONFIGURATION_GUIDE.md†L1-L190】

### 4.3 Firestore Rules for Rowy
- `firestore.rules` includes Rowy-specific collection access rules to ensure the CMS can read/write relevant collections securely (essential for Rowy to function).【F:firestore.rules†L94-L100】

### 4.4 Rowy-Triggered Actions
- A Rowy-triggered Cloud Function (`generateBlogWithKB`) is exported for AI blog generation using the knowledge base, tying Rowy’s UI actions to backend automation flows.【F:functions/index.js†L2618-L2624】

---

## 5. Git State & “Old WABAR” Journey

### 5.1 Local Git State
- This repo currently has **only a single local branch** (`work`) and **no remotes configured**, which means the historical ref `origin/old-wabar-by-radoss` is not available in this local checkout. (No remote refs are present to compare against.)

### 5.2 How to Rebuild the Journey
To compare against the legacy branch, the repository must be connected to its remote and fetched. Once a remote exists, the journey can be reconstructed via `git log` and `git diff` from `origin/old-wabar-by-radoss` to `work`.

---

## 6. Immediate Wins (Botpress + Rowy)

### Botpress
1. **Parameterize Botpress URL in frontend config**
   - The Flow Builder currently hardcodes `http://localhost:3000/studio`. Externalizing it to environment config will enable production hosting and multi-env deployments cleanly.【F:src/components/FlowBuilder.tsx†L7-L56】
2. **Enforce non-local Botpress URLs in production**
   - The webhook bridge explicitly refuses localhost Botpress URLs. Ensure prod env config includes a proper URL so Botpress is actually used before Gemini fallback.【F:functions/index.js†L746-L788】
3. **Standardize bot ID naming to Rad-Bot**
   - The bridge assumes bot ID `wabar-msme-bot`. Update the Botpress bot name and bridge references to **Rad-Bot** to align with product naming and avoid silent failures.【F:functions/index.js†L753-L766】

### Rowy
1. **Finalize Rowy table creation using `rowy-config.json`**
   - The JSON file already specifies schema + seed state, so the main win is to apply it in Rowy UI and validate rules align with the config file.【F:rowy-config.json†L1-L319】
2. **Validate Rowy CMS permissions**
   - Ensure Rowy service account can access `/_rowy_` and `/rowy_` collections as in security rules; this is essential for CMS workflows.【F:firestore.rules†L94-L100】

---

## 7. Low-Hanging Improvements (Free-Tier Friendly)

### Botpress
- **Stay on SQLite while under 50k users**: Docker Compose defaults to local storage, which reduces infrastructure cost until scale requires Postgres.【F:docker-compose.yml†L20-L28】
- **Reuse existing Botpress actions**: The `sendWhatsAppTemplate` action is already wired; expand only when use cases require to avoid extra infra complexity.【F:botpress-actions/sendWhatsAppTemplate.js†L1-L30】

### Rowy
- **Leverage existing Rowy action**: The `generateBlogWithKB` action is already exported; keep Rowy usage focused on content ops rather than heavy automation to reduce costs.【F:functions/index.js†L2618-L2624】
- **Keep cloud functions minimal**: Only the required scheduled + write triggers are listed in config; avoid adding extra periodic jobs unless absolutely needed for MVP.【F:rowy-config.json†L291-L316】

---

## 8. Core Knowledge & Skill Development Map (Botpress + Rowy)

### 8.1 Botpress Core Knowledge Checklist
- Botpress Studio basics: flow creation, intents, entities, and testing.
- Botpress Runtime: `/converse` API behaviors and response types.
- Botpress Actions: JS action lifecycle and env usage.
- NLU training & deployment workflow (mapped to `trainBot`).【F:functions/index.js†L2548-L2605】

### 8.2 Rowy Core Knowledge Checklist
- Rowy table configuration + schema enforcement using `rowy-config.json`.
- Rowy actions & webhook triggers (current `generateBlogWithKB`).【F:functions/index.js†L2618-L2624】
- Security rules alignment for Rowy service account operations.【F:firestore.rules†L94-L100】

---

## 9. Next Steps (Actionable)

1. **Reattach Git remote** to access `old-wabar-by-radoss` and generate a comparative history report.
2. **Configure Botpress URL** in production environment so the bridge is active.
3. **Apply Rowy table schema** using `rowy-config.json` and validate access rules.
4. **Document Botpress bot name conventions** to ensure the bridge calls the correct bot ID (Rad-Bot).

---

**Owner:** Radoss WABAR Team
