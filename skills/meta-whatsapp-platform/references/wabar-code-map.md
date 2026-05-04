# WABAR Code Map (WhatsApp Core)

Use this to jump to the right file fast.

## Cloud Functions
- `functions/index.js` (compiled) contains:
  - `webhook` (GET verify, POST signature validation, async processing, Botpress **self-hosted** bridge + Gemini fallback).
  - `completeOnboarding` (Embedded Signup org creation + DEFAULT_TENANT_POLICY).
  - `sendMessage` (text messaging with policy + opt-in).
  - `sendTemplateMessage` (template category enforcement, OTP gate).
  - `sendBroadcast` (batch limits, marketing/OTP blocks).
  - `sendInteractiveMessage` (buttons/lists; max 3 quick-reply buttons).
  - `getTemplates`, `getMediaUrl`, `getBusinessProfile`, `updateBusinessProfile`, `getWabaAnalytics`.
  - `updateTenantPolicy` (super-admin kill switch, audit logs).
  - `maintainTokens` (scheduled refresh) and `dataDeletion`.

## Frontend callable services
- `src/services/whatsappService.ts` defines request shapes for:
  - `sendMessage`, `sendTemplateMessage`, `sendInteractiveMessage`.
  - `getTemplates`, `getMediaUrl`.
  - `getBusinessProfile`, `updateBusinessProfile`.
  - `getWabaAnalytics`.

## Knowledge base seeding
- `functions/seedWhatsAppKB.js` (HTTP function) seeds official docs and policy links.
- `scripts/seed_whatsapp_kb.cjs` (local script) seeds the same KB.
- `functions/knowledge-base-helpers.js` contains KB indexing helpers.
