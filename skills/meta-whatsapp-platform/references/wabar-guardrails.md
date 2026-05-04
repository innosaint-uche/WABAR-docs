# WABAR Guardrails and Approval Gates

Use this as the first checkpoint before any messaging or policy change.

## Non-negotiable safety rules
- Never send messages without Planner approval.
- Never bypass tenant policy checks.
- Never message contacts without opt-in.
- Never hardcode tokens or secrets.
- Always call `loadTenantPolicy(orgId)` before outbound messaging.
- Always verify opt-in before outbound messaging.
- Always log automated decisions.

## Planner approval required
- Marketing broadcasts.
- OTP/authentication templates.
- Tenant policy modifications.
- WABA connect/disconnect.
- Production deployments.

## Meta compliance reminders
- Templates must match allowed template categories.
- OTP templates are blocked unless the tenant is high-trust.
- Respect rate limits (per-minute, per-day, and batch limits).
- Interactive messages allow a max of 3 quick-reply buttons.
- Validate webhook signatures with `WHATSAPP_APP_SECRET`.

## QA checklist highlights
- Webhook GET challenge and POST signature validation.
- `sendTemplateMessage` category restrictions.
- `sendBroadcast` allow_broadcast gate.
- Opt-in enforcement blocks non-consented contacts.
- `completeOnboarding` creates default tenant policy.
- `dataDeletion` returns confirmation code.
- `maintainTokens` refreshes expiring tokens.
