---
name: meta-whatsapp-platform
description: Expert guidance for building, operating, and scaling Meta Business Messaging and WhatsApp Business Platform (Cloud API) solutions, with WABAR-specific guardrails, onboarding/transfer flows, templates, webhooks, pricing, compliance, and integration options. Use when working on WhatsApp Cloud API, WABA onboarding, template/broadcast governance, webhook validation, Meta App Review/Facebook Login for Business, or WABAR tenant policy and opt-in enforcement.
---

# Meta WhatsApp Platform (WABAR)

## Overview
Provide a pragmatic playbook for building and operating WhatsApp Business Platform features in WABAR while enforcing policy, opt-in, and tenant controls.

## WABAR Hosting Baseline
- Frontend hosting is on VPS/Coolify (no Firebase Hosting).
- Firebase is used for Auth, Firestore, Analytics, and Cloud Functions (webhook bridge only).
- Botpress is **self-hosted only**. Botpress Cloud is out of scope.
- Prefer open-source/self-hosted tooling to stay within free tiers for MVP scale.

## Workflow Decision Tree

1. Clarify the task scope.
- If it is messaging, templates, broadcast, or onboarding, check WABAR guardrails first.
- If it is policy or compliance, read the WhatsApp Business Messaging Policy reference.
- If it is API or webhook implementation, read the Cloud API Postman reference and WABAR code map.
- If it is onboarding or number transfer, read the WABAR onboarding/transfer reference.
- If it is integrations or MCP, read the MCP integrations reference.

2. Enforce WABAR safety gates before making changes.
- Do not send messages or enable broadcasts without Planner approval.
- Always require opt-in verification and tenant policy checks.

3. Select the smallest set of references needed for the task.

## Core Guardrails (WABAR)

- Always load tenant policy before any outbound message or broadcast.
- Always verify opt-in status before outbound messaging.
- Never send marketing broadcasts, OTP templates, or policy changes without Planner approval.
- Never hardcode or expose secrets.
- Log automated decisions and policy blocks.

Read `AGENTS.md` and `AGENT_EXECUTION.md` for non-negotiable rules and approval gates.
- `functions/knowledge-base-helpers.js` for KB indexing helpers.

## Execution Playbooks

### A. Implement or adjust webhook handling
- Review `functions/index.js` webhook flow and signature validation.
- Confirm `WHATSAPP_APP_SECRET` and `WHATSAPP_VERIFY_TOKEN` are present.
- Ensure fast 200 response and async processing remain intact.
- Add logging for errors without breaking the webhook contract.

### B. Templates and broadcasts
- Validate template category against tenant policy.
- Block authentication templates unless allowed by policy.
- For broadcasts, enforce batch limits and stage gates.
- Record audit logs for policy changes and broadcast sends.

### C. Onboarding / number transfer
- Use the onboarding checklist and transfer options.
- Capture WABA ID, Phone Number ID, Business Manager ID, and encrypted access tokens.
- Confirm the number is not still tied to WhatsApp app.

### D. Botpress (Self-Hosted Only)
- Use the self-hosted Botpress converse API bridge.
- Keep Botpress Cloud disabled in code and config.
- Host Botpress on VPS/Coolify with a stable public URL.
- Do **not** add Botpress Cloud Chat API config (e.g., `const botpressChatApiUrlParam = defineString("BOTPRESS_CHAT_API_URL", { default: "https://chat.botpress.cloud" });`).

## References

Use only what you need:

- `references/whatsapp-platform-faq.md` for official platform FAQ, pricing, BSP vs direct.
- `references/whatsapp-business-policy.md` for opt-in, templates, and prohibited use cases.
- `references/whatsapp-cloud-api-postman.md` for endpoint sequences and payload examples.
- `references/whatsapp-sample-apps.md` for official sample apps and admin center integration samples.
- `references/mcp-whatsapp-integrations.md` for third-party MCP server options (use caution).
- `references/wabar-guardrails.md` for WABAR-specific approval gates and non-negotiables.
- `references/wabar-onboarding-transfer.md` for WABAR onboarding and transfer checklist.
- `references/wabar-code-map.md` for WABAR code navigation and key functions.
- `references/botpress-rowy-report.md` for Botpress self-hosted bridge notes.
- `references/facebook-login-business.md` for Facebook Login for Business requirements and permissions.