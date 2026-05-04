# Local Deployment Guide for WABAR

This guide is for running deployment from your machine and preserves your current WABAR project-specific setup.

> Canonical deploy path: `DEPLOYMENT.md` is the source of truth for deployment commands and requirements. Use this document as a local execution companion.

## Prerequisites

Ensure you have the standardized runtime:

- **Node.js 20.x**
- npm 9+
- Firebase CLI available (`firebase --version`)

Check Node version:

```bash
node -v
```

## Step 1: Install Dependencies

Install dependencies for both root project and functions:

```bash
npm install
cd functions
npm install
cd ..
```

## Step 2: Login to Firebase

Authenticate Firebase CLI:

```bash
firebase login
firebase use default
```

(If `default` is not configured, run `firebase use wabar-by-radoss` or your active project alias/id.)

## Step 3: Configure Environment/Secrets (No Hardcoded Tokens)

Do **not** paste real tokens into docs, source files, or committed config.

Configure required values (`WHATSAPP_VERIFY_TOKEN`, `WHATSAPP_APP_SECRET`, and related credentials) using Firebase-managed environment/secret configuration only.

If you've already configured these in your environment, keep your existing setup.

For exact secret setup flow and required variables, follow `DEPLOYMENT.md`.

## Step 4: Deploy Functions

Use the same canonical command path:

```bash
cd functions
npm install
cd ..
firebase deploy --only functions
```

Cloud Functions entry point is `functions/index.js`.

## Step 5: Verify Deployment

After deployment, your webhook URL for this project is typically:

`https://us-central1-wabar-by-radoss.cloudfunctions.net/webhook`

For token verification testing, keep using your existing webhook endpoint and pass the token from your configured secret value (not hardcoded in docs), for example:

`https://us-central1-wabar-by-radoss.cloudfunctions.net/webhook?hub.mode=subscribe&hub.verify_token=<WHATSAPP_VERIFY_TOKEN_FROM_SECRET>&hub.challenge=12345`

If the token value is correct, the function should return `12345`.

## Troubleshooting Common Errors

- **Permission errors (403)**:
  - Verify IAM roles for Cloud Build / Compute service accounts.
- **Dependency/runtime mismatch**:
  - Confirm Node 20.x and reinstall dependencies:
    ```bash
    rm -rf node_modules functions/node_modules
    npm install
    cd functions && npm install && cd ..
    ```
- **Webhook verification mismatch**:
  - Ensure Meta Verify Token matches your configured `WHATSAPP_VERIFY_TOKEN` secret.
