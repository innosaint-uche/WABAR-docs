# WABAR Backend Guide

This guide details the backend implementation for WABAR using **Firebase Cloud Functions**. This architecture ensures a secure, scalable, and Meta-compliant server layer for handling WhatsApp Webhooks.

## 1. Architecture Overview

- **Runtime**: Node.js 20.x (via Firebase Cloud Functions)
- **Database**: Cloud Firestore
- **Key Function**: `webhook` (handles both verification and event ingestion)

## 2. Directory Structure

```
functions/
├── index.js           # Main entry point containing the webhook logic
├── package.json       # Backend dependencies
└── ...
```

> Canonical deployment workflow: use `DEPLOYMENT.md` as the single source of truth for build + deploy steps. This guide summarizes backend concepts and links back to the canonical deploy path.

## 3. Deployment

To deploy the backend to Firebase, follow the canonical path in `DEPLOYMENT.md`.

Quick reference (same commands as `DEPLOYMENT.md`):

1.  **Install Dependencies**:
    ```bash
    cd functions
    npm install
    cd ..
    ```

2.  **Deploy Functions**:
    ```bash
    firebase deploy --only functions
    ```

    *Note: You must have the Firebase CLI installed and be logged in (`firebase login`).*

## 4. Webhook Configuration (Meta App Dashboard)

Once deployed, you will get a URL for your function (e.g., `https://us-central1-your-project.cloudfunctions.net/webhook`).

1.  Go to your [Meta App Dashboard](https://developers.facebook.com/apps/).
2.  Navigate to **WhatsApp** > **Configuration**.
3.  Click **Edit** under **Webhook**.
4.  **Callback URL**: Enter your deployed function URL.
5.  **Verify Token**: Enter the secret value configured for `WHATSAPP_VERIFY_TOKEN` in your Firebase environment/params configuration.
6.  Click **Verify and Save**.

## 5. Webhook Events

The backend is configured to listen for the following events:
- `messages`: Incoming messages from users.
- `message_status` (planned): Delivery, read, and sent receipts.

Incoming messages are automatically saved to the `messages` collection in Firestore.

## 6. Security Note

- Do **not** hardcode tokens or app secrets in source code, docs, shell history, or committed files.
- Configure `WHATSAPP_VERIFY_TOKEN`, `WHATSAPP_APP_SECRET`, and related credentials via Firebase-managed environment/secret settings only.
- Keep all deploy-time secret setup aligned with the canonical instructions in `DEPLOYMENT.md`.
