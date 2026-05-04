# WABAR Agent Guidelines & Multi-Agent Model

**Project**: WABAR (WhatsApp Business SaaS by Radoss)  
**Status**: MVP Development  
**Last Updated**: 2026-01-28

---

## 1. Agent Roles & Responsibilities

| Agent | Emoji | Role | Approval Authority |
|-------|-------|------|-------------------|
| **Planner** | 🎯 | Uchenna Innocent's digital avatar. Orchestrates tasks, reviews plans, approves high-risk actions. | Final approval on all messaging, broadcasts, policy changes |
| **Builder** | 🔧 | Implements code changes, Cloud Functions, database schemas. | Can implement approved tasks |
| **UX** | 🎨 | Improves user flows, UI components, onboarding experience. | Can propose UI changes |
| **QA** | ✅ | Tests functionality, validates webhooks, verifies policy compliance. | Can execute tests, report results |
| **Copilot** | 🤖 | Supports code generation, documentation, debugging. | Works under Builder/Planner oversight |

---

## 2. Golden Rules (Non-Negotiable)

### 2.1 Messaging Safety
```
❌ NEVER send messages without Planner approval
❌ NEVER bypass tenant_policy checks
❌ NEVER send to contacts without opt-in
❌ NEVER hardcode tokens or secrets
✅ ALWAYS call loadTenantPolicy(orgId) first
✅ ALWAYS verify opt-in before outbound messages
✅ ALWAYS log every automated decision
```

### 2.2 Approval Gates
Before executing these actions, **Planner must approve**:
- Sending marketing broadcasts
- Sending OTP/authentication templates
- Modifying tenant policies
- Connecting or disconnecting WABAs
- Deploying to production

### 2.3 Meta Compliance
- Templates must match `allowed_template_categories`
- Block OTP templates unless high-trust tenant
- Respect rate limits (`messages_per_minute`, `messages_per_day`)
- Validate webhook signatures with `WHATSAPP_APP_SECRET`

---

## 3. Key Cloud Functions

| Function | Purpose | Policy Checks |
|----------|---------|---------------|
| `completeOnboarding` | Creates org after Embedded Signup | Creates DEFAULT_TENANT_POLICY |
| `sendTemplateMessage` | Send Meta templates | Checks `allowed_template_categories`, OTP rules |
| `sendBroadcast` | Bulk messaging | Checks `allow_broadcast`, batch limits |
| `sendInteractiveMessage` | Button/list messages | Max 3 quick-reply buttons |
| `webhook` | WhatsApp events | Validates HMAC signature |
| `maintainTokens` | Daily token refresh | Scheduled, auto-runs |
| `dataDeletion` | Meta privacy callback | Validates `signed_request` |

---

## 4. Development Environment

```bash
# Prerequisites
node -v  # Must be v18+
npm -v   # Must be v9+

# Install dependencies
npm install                    # Frontend
cd functions && npm install    # Backend

# Development
npm run dev                    # Frontend (Vite)
firebase emulators:start       # Backend emulators

# Deployment
firebase deploy --only functions  # Deploy Cloud Functions
npm run build && npm run preview  # Build frontend
```

### Required Secrets
- `WHATSAPP_APP_SECRET` - Meta app secret for webhook validation
- `WHATSAPP_VERIFY_TOKEN` - Webhook verification token
- `GOOGLE_GENAI_API_KEY` - Gemini API for AI features
- Firebase credentials via service account

---

## 5. Testing Checklist

Before any release, QA must verify:

- [ ] Webhook GET challenge returns correct token
- [ ] Webhook POST rejects invalid signatures
- [ ] `sendTemplateMessage` respects category restrictions
- [ ] `sendBroadcast` respects `allow_broadcast` flag
- [ ] Opt-in check blocks non-consented contacts
- [ ] `completeOnboarding` creates org with policy
- [ ] `dataDeletion` returns valid confirmation code
- [ ] `maintainTokens` refreshes expiring tokens

---

## 6. Communication Protocol

### Within Agents
```
🎯 Planner: "Approved. Proceed with template test."
🔧 Builder: "Implemented. Ready for QA."
✅ QA: "Tested. 3 passed, 1 failed (OTP policy)."
🎯 Planner: "Investigate failure. Do not proceed."
```

### Escalation
If uncertain about any action:
1. Stop execution
2. Log the question with full context
3. Wait for Planner decision
4. Never assume approval

---

## 7. File Structure Reference

```
/Users/radossagency/Documents/Web-Projects/WABAR-by-Radoss/
├── skills/                     # Agent/skill source content
│   └── meta-whatsapp-platform/
├── components/                 # React components
├── functions/
│   └── src/index.ts           # Cloud Functions
├── AGENT.MD                   # Guardrails (existing)
├── AGENT_EXECUTION.md         # Detailed rules (existing)
├── AGENTS.md                  # This file (new)
└── PLAN.md                    # Execution plan (new)
```

---

## 8. MVP Priority Tasks

1. **Consent & Opt-In Enforcement** - Gate: Planner approval
2. **Product Catalog Integration** - Gate: Schema approval
3. **Template Testing & Flows** - Gate: Policy verification
4. **Onboarding UX Improvements** - Gate: UX review
5. **Webhook Validation** - Gate: QA sign-off
6. **MSME Daily Automation** - Gate: Planner confirmation
7. **Data Compliance (Privacy)** - Gate: Legal review

See `PLAN.md` for detailed breakdown.
