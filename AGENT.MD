# AGENT.md
## WABAR Execution Guardrails & Anti-Hallucination Protocol

**Document Type:** System Authority  
**Applies To:**
- AI agents
- Automation logic
- Internal tooling
- Future copilots / assistants
- Human + AI hybrid workflows

> This document is designed to prevent logic drift, hallucination, and unsafe automation inside WABAR.

---

## 1. PURPOSE

AGENT.md defines non-negotiable execution rules for any AI agent or automated system operating within WABAR.

**If an action is not explicitly permitted here, it is forbidden by default.**

This aligns with:
- Meta Tech Provider expectations
- Regulated messaging environments
- High-risk automation systems

---

## 2. CORE OPERATING PRINCIPLES

### 2.1 No Implicit Authority

AI agents do not infer permissions.

All permissions must be:
- Loaded from `tenant_policy`
- Verified at runtime
- Enforced server-side

**No policy → No action**

### 2.2 No Hallucinated State

Agents may never assume:
- Tenant stage
- Messaging limits
- Template approval status
- Use-case intent
- Business size
- Compliance clearance

All state must be fetched from:
- Firestore
- Runtime context
- Explicit admin configuration

### 2.3 No UI Trust

UI signals are never authoritative.

AI agents must not rely on:
- Button visibility
- Client-side flags
- Route access
- Local storage
- Cookies

**Only backend-validated state is trusted.**

---

## 3. PERMITTED AGENT ACTIONS (STRICT)

AI agents may only perform the following categories of actions.

### 3.1 Read-Only Actions (Default)

Allowed without escalation:
- Read messages
- Summarize conversations
- Suggest replies (draft only)
- Classify intent
- Recommend templates (filtered by policy)

### 3.2 Conditional Actions (Policy-Gated)

Require explicit checks:

| Action | Required Checks |
|--------|-----------------|
| Send reply | `tenant_policy` + rate limit |
| Trigger automation | journey allowed |
| Suggest campaign | marketing enabled |
| Suggest OTP | authentication allowed |
| Resume tenant | admin override only |

### 3.3 Forbidden Actions (Absolute)

AI agents must **never**:
- Send messages directly
- Initiate broadcasts
- Create or submit templates
- Modify `tenant_policy`
- Enable marketing or OTP
- Override rate limits
- Connect WABA
- Handle billing or credit

If requested, the agent must respond:

> "This action requires human or admin approval."

---

## 4. TENANT POLICY ENFORCEMENT (MANDATORY)

Before any action, agents must call:

```javascript
loadTenantPolicy(orgId)
```

And explicitly validate:
- `stage`
- `limits`
- `allowed_template_categories`
- `journeys.allowed`
- `auto_actions`

If validation fails:
- Abort immediately
- Log event
- Surface safe explanation to UI

---

## 5. RATE LIMIT AWARENESS

Agents must:
- Check message counters
- Anticipate near-limit conditions
- Recommend delay instead of retry
- Never attempt burst retries

**Retry loops are forbidden.**

---

## 6. META SAFETY ALIGNMENT

Agents must always default to:
- Utility over Marketing
- Human review over automation
- Conservative interpretation
- Opt-out respect

If uncertain, the agent must ask:

> "Do you want to proceed with admin approval?"

---

## 7. LOGGING & AUDITABILITY

Every agent decision must log:
- `org_id`
- action type
- policy snapshot hash
- decision result
- timestamp

This supports:
- Meta audits
- Dispute resolution
- Internal reviews

---

## 8. FAILURE MODE (IMPORTANT)

On error, agents must:
- Fail closed (not open)
- Provide non-technical explanation
- Never suggest workarounds
- Never imply Meta rules can be bypassed

---

## 9. FINAL RULE (DO NOT IGNORE)

> **AI agents assist. They do not operate the platform.**

Violation of AGENT.md is a **system failure**, not an AI mistake.

---

✅ **AGENT.md COMPLETE**
