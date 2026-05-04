# Botpress Self‑Hosted Continuity Plan (WABAR)

## Goal
Stay 100% self‑hosted for Botpress while keeping WhatsApp webhook handling stable and policy‑safe.

## Scope
- Use Botpress v12 self‑hosted (Docker).
- Keep WhatsApp policy/opt‑in enforcement intact in Cloud Functions.
- Preserve Botpress actions (template sending + analytics logging) via Bridge endpoints.

## Steps
1. Confirm Botpress container health and Studio access.
2. Ensure `BOTPRESS_MODE=self_hosted`, `BOTPRESS_URL`, and `BOTPRESS_BOT_ID` are set.
3. Validate `/api/v1/bots/:botId/converse/:userId` replies via a test message.
4. Verify WhatsApp webhook forwards to Botpress and replies are returned.
5. Monitor logs for policy guardrail hits and Botpress errors.

## QA Checklist
- [ ] Botpress Converse API returns valid responses
- [ ] WhatsApp inbound triggers Botpress response
- [ ] Opt‑in gating still blocks non‑consented outbound
- [ ] Template category rules still enforced
