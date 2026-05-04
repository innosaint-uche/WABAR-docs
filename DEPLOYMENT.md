# WABAR Deployment Guide (Canonical Source of Truth)

This document is the **single source of truth** for deploying WABAR components.

Use this guide for all deploy operations, and treat `BACKEND_GUIDE.md` and `LOCAL_DEPLOY.md` as companion references that link back here.

## Architecture Overview

- **Frontend**: React + Vite (Dashboard UI) hosted on VPS (Coolify)
- **Bot logic**: Botpress v12 (self-hosted Docker)
- **Bridge**: Firebase Cloud Functions (`functions/index.js`) for webhook + policy enforcement
- **Data**: Firestore (logs, analytics)
- **Auth**: Firebase Auth
- **Channels**: WhatsApp Cloud API

## Prerequisites

- Docker & Docker Compose
- **Node.js 20.x** (standard for this repository)
- npm 9+
- Firebase CLI (`npm install -g firebase-tools`)
- Meta Developer Account (WhatsApp Cloud API)
- VPS + Coolify configured for deployments

## 1. Environment & Secret Configuration (Required)

Copy `.env.example` to `.env` for local app/runtime configuration:

```bash
cp .env.example .env
```

### Required secret handling policy

- Do **not** hardcode tokens, verify tokens, or app secrets in source code or documentation.
- Configure sensitive values in managed environment/secret systems only (Firebase parameters/secrets, Coolify/VPS secret vars, CI secret store).
- Never commit plaintext credentials.

### Critical variables

- `FIREBASE_PROJECT_ID`
- `WHATSAPP_VERIFY_TOKEN`
- `WHATSAPP_APP_SECRET`
- `WA_TOKEN`
- `BP_ENCRYPTION_KEY`
- `BRIDGE_SECRET`
- `BOTPRESS_MODE=self_hosted`
- `BOTPRESS_URL`
- `BOTPRESS_BOT_ID`

## 2. Install Dependencies

From repository root:

```bash
npm install
cd functions
npm install
cd ..
```

## 3. Deploy Botpress (Docker)

Deploy the self-hosted Botpress v12 instance:

```bash
docker compose up -d
```

- Access Studio: `http://localhost:3000`
- Create an admin account
- Import bot flows from `botpress-flows/` (if used)

## 4. Deploy Cloud Functions (Webhook Bridge)

From repository root, run:

```bash
cd functions
npm install
cd ..
firebase deploy --only functions
```

Notes:
- Cloud Functions entry point is `functions/index.js`.
- Ensure required secrets/params are configured before deploy.
- Record the deployed `webhook` URL, e.g. `https://us-central1-YOURPROJECT.cloudfunctions.net/webhook`.

## 5. Configure WhatsApp Webhook

1. Go to [Meta Developers Portal](https://developers.facebook.com/).
2. Select your app -> WhatsApp -> Configuration.
3. Edit Webhook:
   - **Callback URL**: The deployed `webhook` URL from Step 4.
   - **Verify Token**: Value from your configured `WHATSAPP_VERIFY_TOKEN` secret/parameter.
4. Subscribe to `messages` field.

## 6. Build & Deploy Frontend (Coolify)

Build the React dashboard for production:

```bash
npm run build
```

Deploy the `dist/` output to your VPS via Coolify (or your preferred VPS workflow). No Firebase Hosting is used.

## 7. Verification Checklist

- [ ] Webhook receives and processes test inbound messages.
- [ ] Webhook signature validation uses configured `WHATSAPP_APP_SECRET`.
- [ ] Dashboard login and analytics render correctly.
- [ ] Botpress bridge endpoints (`sendTemplate`, `logEvent`) work with configured secrets.

## Cross-References

- Backend implementation details: `BACKEND_GUIDE.md`
- Local machine deployment walkthrough: `LOCAL_DEPLOY.md`

---
**Radoss WABAR Team**
