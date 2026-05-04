---
name: meta-whatsapp-platform
description: Expert guidance for building, operating, and scaling Meta Business Messaging and WhatsApp Business Platform (Cloud API) solutions, with WABAR-specific guardrails, onboarding/transfer flows, templates, webhooks, pricing, compliance, and agent/policy operations. Use when working on WhatsApp Cloud API, WABA onboarding, template/broadcast governance, webhook validation, Meta App Review/Facebook Login for Business, or WABAR tenant policy and opt-in enforcement.
---

# Meta WhatsApp Platform (WABAR)

## Overview
Provide a pragmatic playbook for building and operating WhatsApp Business Platform features in WABAR while enforcing policy, opt-in, and tenant controls.

## WABAR Hosting Baseline
- Frontend hosting is on VPS/Coolify (no Firebase Hosting).
- Firebase provides Auth, Firestore, Analytics, and Cloud Functions that serve only as the WhatsApp webhook bridge.
- Botpress remains self-hosted (Docker Compose). Botpress Cloud is explicitly out of scope.
- Prioritize open-source/free-tier tooling to keep infrastructure costs near zero until the platform scales beyond the free tier.

## Workflow Decision Tree

1. Clarify the task scope.
- If it is messaging, templates, broadcast, or onboarding, check WABAR guardrails first.
- If it is policy or compliance, read the WhatsApp Business Messaging Policy reference.
- If it is API or webhook implementation, read the Cloud API Postman reference and WABAR code map.
- If it is onboarding or number transfer, review the WABAR onboarding/transfer reference.
- If it is integrations or MCP, consult the MCP integrations reference.

2. Enforce WABAR safety gates before making changes.
- Do not send messages or enable broadcasts without Planner approval.
- Always verify opt-in status and tenant policy before any outbound message.

3. Select only the references needed for the work at hand; keep the context tight.

## Core Guardrails (WABAR)

- Always load the tenant policy before outbound messaging or broadcast sends.
- Always verify consent/opt-in before messaging.
- Never send marketing broadcasts, OTP templates (unless high-trust tenant), or make policy changes without Planner approval.
- Never hardcode secrets or expose tokens in code or repos.
- Log every automated decision or policy enforcement.

Read `AGENTS.md` and `AGENT_EXECUTION.md` for the full approval workflow.

## Execution Playbooks

### A. Webhook & Policy Gate
- Review `functions/index.js` webhook flow, signature verification, and async handling.
- Ensure `WHATSAPP_APP_SECRET` and `WHATSAPP_VERIFY_TOKEN` are configured where the function runs.
- Keep the 200 OK response fast and continue processing in the background.
- Improve logging without interrupting the WhatsApp webhook contract.

### B. Templates and Broadcasts
- Validate template categories via Meta before sending.
- Block authentication templates unless tenant policy explicitly allows them.
- Enforce marketing/broadcast gates, rate limits, and batch size limits from tenant policy.
- Record audit logs for policy changes and broadcast sends.

### C. Onboarding and Number Transfer
- Follow the onboarding/transfer checklist for new or migrating numbers (docs/WHATSAPP_ACCOUNT_TRANSFER_GUIDE.md).
- Capture the WABA ID, Phone Number ID, Business Manager ID, and encrypted access tokens.
- Confirm the number is no longer tied to the mobile app before onboarding.

### D. Botpress (Self-Hosted)
- Use the self-hosted Botpress `/converse` API bridge only; keep `BOTPRESS_MODE` set to `self_hosted`.
- Do not configure Botpress Cloud parameters such as `BOTPRESS_CHAT_API_URL` or `BOTPRESS_CHAT_ENCRYPTION_KEY`.
- Host Botpress on your VPS/Coolify instance behind SSL and ensure `BOTPRESS_URL` points to that endpoint.

## References

Use only what you need:
- `references/whatsapp-platform-faq.md` for Meta product positioning, pricing, and access guidance.
- `references/whatsapp-business-policy.md` for opt-in, prohibited content, and template rules.
- `references/whatsapp-cloud-api-postman.md` for Graph API endpoint sequences and payloads.
- `references/whatsapp-sample-apps.md` for official Botpress or Meta sample apps.
- `references/mcp-whatsapp-integrations.md` for third-party MCP research (caution: not production-grade).
- `references/wabar-guardrails.md` for WABAR approval gates and non-negotiables.
- `references/wabar-onboarding-transfer.md` for the onboarding/transfer checklist and customer expectations.
- `references/wabar-code-map.md` for key repo files and flows.
- `references/botpress-rowy-report.md` for Botpress self-hosted bridge notes.
- `references/facebook-login-business.md` for Facebook Login for Business requirements.
