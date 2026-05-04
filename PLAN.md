# WABAR Deployment Recovery Plan (RAD-5)

**Issue**: RAD-5 — Back on deployment  
**Planner**: Uchenna Innocent (InnoSaint)  
**Execution Lead**: cto.new  
**Last Updated**: 2026-02-15

---

## Objective

Restore deployment momentum with a clear timeline, deliverables, and task ownership using WABAR's specialized agent model (Planner, Builder, UX, QA, Copilot).

---

## Agent Assignment Model

| Agent | Primary Owner | Responsibility | Linear Assignment Rule |
|---|---|---|---|
| 🎯 Planner | Uchenna Innocent | Approvals, policy gates, final sign-off | Assign approval-gated tasks to Planner review state |
| 🔧 Builder | cto.new | Backend/frontend implementation, refactors | Assign all implementation tickets to cto.new |
| 🎨 UX | cto.new (acting UX) | Onboarding and blog-reader UI improvements | Assign UX subtasks to cto.new with UX label |
| ✅ QA | cto.new (acting QA) | Emulator/integration tests and validation | Assign QA subtasks to cto.new with QA label |
| 🤖 Copilot | cto.new (with Codex support) | Documentation, test scaffolds, checklists | Assign supporting subtasks to cto.new with Copilot label |

> Current team has one active engineer, so all delivery work is assigned to **cto.new**, with **Planner approval gates** preserved.

---

## Timeline (3-Week Delivery Window)

| Week | Milestone | Outcome |
|---|---|---|
| Week 1 | Messaging & policy stabilization | Webhook hardening, image flow, interactive messaging, policy checks |
| Week 2 | Knowledge base + data integrity | KB generation pipeline live, schema repair/cleanup completed |
| Week 3 | Deployment readiness | Security hardening, CI/testing, deployment runbook finalized |

---

## Task List and Assignment

## Milestone 1 — Messaging & Policy Stabilization (Week 1)

| ID | Task | Deliverable | Owner | Priority | Dependency | Gate |
|---|---|---|---|---|---|---|
| M1-1 | Implement Botpress image support in webhook flow | Inbound/outbound image handling with storage path + logs | 🔧 Builder | High | None | 🎯 Planner |
| M1-2 | Complete `sendInteractiveMessage` list/button support in backend and frontend service | Interactive payload validation (max 3 quick replies) + frontend callable support | 🔧 Builder | High | M1-1 | 🎯 Planner |
| M1-3 | Improve webhook error handling and signature rejection logging | Structured error paths for invalid signatures and unknown events | 🔧 Builder | High | None | ✅ QA |
| M1-4 | Validate tenant policy edge cases (`DEFAULT_TENANT_POLICY`, kill switch, category checks) | Policy matrix with pass/fail outcomes | ✅ QA | High | M1-2, M1-3 | 🎯 Planner |
| M1-5 | Add rate-limit escalation notifications (email/Slack hooks placeholder + metrics) | Violation alert pipeline and ops notes | 🔧 Builder | Medium | M1-4 | 🎯 Planner |

## Milestone 2 — Knowledge Base + Data Integrity (Week 2)

| ID | Task | Deliverable | Owner | Priority | Dependency | Gate |
|---|---|---|---|---|---|---|
| M2-1 | Create/verify `knowledge_base_resources` and `blog_posts` with security rules | Firestore collections + secured read/write policy | 🔧 Builder | High | None | 🎯 Planner |
| M2-2 | Deploy and seed `knowledge-base-helpers` anchor resources | Seed report showing 5 baseline KB resources | 🔧 Builder | High | M2-1 | ✅ QA |
| M2-3 | Configure AI provider secrets + deploy `generateBlogWithKB` | Callable function available with tested generation output | 🔧 Builder | High | M2-2 | 🎯 Planner |
| M2-4 | Update `src/components/Blog.tsx` to render “Sources Used” with trust metadata | Responsive source cards for blog reader | 🎨 UX | Medium | M2-3 | ✅ QA |
| M2-5 | Run `repairDatabase` and `cleanBlogSchema` with protected execution | Post-maintenance integrity report and rollback notes | 🔧 Builder | High | None | 🎯 Planner |

## Milestone 3 — Deployment Readiness (Week 3)

| ID | Task | Deliverable | Owner | Priority | Dependency | Gate |
|---|---|---|---|---|---|---|
| M3-1 | Audit encryption/key management and move sensitive config to Secret Manager | Security checklist + key-handling updates | 🔧 Builder | High | None | 🎯 Planner |
| M3-2 | Harden webhook replay/timestamp protections | Verified anti-replay checks and rejection paths | 🔧 Builder | High | M1-3 | ✅ QA |
| M3-3 | Add function tests (webhook, messaging, KB helpers) with emulator workflow | `functions/__tests__/` suite with run instructions | ✅ QA | High | M3-2, M2-3 | 🎯 Planner |
| M3-4 | Create CI pipeline for lint/test/build + deployment checks | GitHub Actions workflow with status badges | 🤖 Copilot | Medium | M3-3 | 🎯 Planner |
| M3-5 | Consolidate deployment runbook (`BACKEND_GUIDE.md` + `.env.example`) | Single source deployment guide and required env matrix | 🤖 Copilot | Medium | M3-4 | 🎯 Planner |

---

## Deliverables by End of RAD-5

1. **Deployment Task Board** with Milestones M1–M3 and explicit owners.  
2. **Policy-Safe Messaging Core** (webhook hardening, interactive + image support, tenant policy verification).  
3. **Knowledge-Base Publishing Path** (seeded resources, AI generation, source rendering in blog UI).  
4. **Data Integrity Baseline** (repair and cleanup completed with report).  
5. **Deployment Readiness Pack** (security checks, CI tests, environment/deployment documentation).

---

## Linear Issue Creation Template

Use this for each task above:

- **Title**: `[RAD-5][M#-#] <task name>`
- **Assignee**: `cto.new`
- **Labels**: one of `Builder`, `UX`, `QA`, `Copilot`, plus `RAD-5`
- **State**: `Backlog` → `In Progress` → `In Review` → `Done`
- **Estimate**: High (8), Medium (5), Low (3)
- **Checklist**:
  - Scope confirmed
  - Tests executed (or documented limitation)
  - Planner gate satisfied
  - Documentation updated

---

## What Next (Immediate Execution Plan)

### Next 48 Hours

1. **Create the Linear tickets from M1-1 to M1-5** using the template above and assign all to `cto.new`.
2. **Start M1-3 first** (webhook error handling + signature rejection logs) because it unblocks safer debugging for all message flows.
3. **Run QA checkpoint for webhook security**:
   - GET challenge success
   - POST invalid signature rejected
   - unknown event logged without crash
4. **Move M1-1 and M1-2 into In Progress** once webhook safety checks pass.
5. **Planner review gate**: share short evidence pack (logs, test output, changed files) before any production deployment action.

### This Week's Definition of Done (Week 1)

Week 1 is complete only when all below are true:

- M1-1 through M1-5 are moved to **Done** with QA evidence attached.
- `sendInteractiveMessage` enforces max 3 quick replies and rejects invalid payloads.
- Webhook signature failures return explicit non-2xx responses and are logged.
- Tenant policy edge-case matrix is attached to RAD-5.
- Planner gate sign-off is recorded in Linear comments.

### Weekly Sync Format (for RAD-5 updates)

Use this status format in Linear every 24 hours:

- **Yesterday:** completed task IDs
- **Today:** active task IDs
- **Blocked:** dependency or approval needed
- **Risk:** policy/compliance/deployment risk
- **Needs Planner:** yes/no


---

## Approval and Escalation Rules

- Any broadcast/OTP/policy change/WABA connection/deployment-to-production requires **Planner explicit approval**.
- If uncertainty exists, stop and escalate to Planner with context and risk summary.
- No task is marked Done until QA evidence is attached and gate status is recorded.


---

## Ready-to-Create Linear Issues (Assigned)

Copy/paste these into Linear. All are assigned to **cto.new** and linked to **RAD-5**.

### M1-1 — Implement Botpress image support in webhook flow
- **Title**: `[RAD-5][M1-1] Implement Botpress image support in webhook flow`
- **Assignee**: `cto.new`
- **Labels**: `Builder`, `RAD-5`
- **Estimate**: `8`
- **Description**:
  - Add inbound/outbound image handling for WhatsApp↔Botpress bridge.
  - Support media URL fetch/download, storage path tracking, and structured logging.
  - Ensure message metadata is persisted for traceability.
- **Acceptance Criteria**:
  - Image events are parsed without breaking text flow.
  - Outbound image message payloads are valid and logged.
  - Failure paths return safe errors and write diagnostic logs.

### M1-2 — Complete sendInteractiveMessage support
- **Title**: `[RAD-5][M1-2] Complete sendInteractiveMessage list/button support`
- **Assignee**: `cto.new`
- **Labels**: `Builder`, `RAD-5`
- **Estimate**: `8`
- **Description**:
  - Finalize list/button support in backend function and frontend service wrapper.
  - Enforce quick-reply button max count (3).
- **Acceptance Criteria**:
  - Valid list/button messages send successfully.
  - 4+ quick replies are rejected with explicit validation error.
  - Frontend service exposes typed call pattern for interactive send.

### M1-3 — Improve webhook error handling + signature logging
- **Title**: `[RAD-5][M1-3] Harden webhook error handling and signature rejection logging`
- **Assignee**: `cto.new`
- **Labels**: `Builder`, `QA`, `RAD-5`
- **Estimate**: `8`
- **Description**:
  - Improve invalid signature handling and unknown event fallback.
  - Add structured logs for reject reasons and event type handling.
- **Acceptance Criteria**:
  - Invalid signatures return non-2xx and are logged.
  - Unknown event types do not crash processing.
  - QA can identify rejection reason from logs.

### M1-4 — Tenant policy edge-case matrix validation
- **Title**: `[RAD-5][M1-4] Validate tenant policy edge cases and enforcement matrix`
- **Assignee**: `cto.new`
- **Labels**: `QA`, `RAD-5`
- **Estimate**: `8`
- **Description**:
  - Validate daily/weekly caps, category restrictions, and kill-switch behavior.
  - Produce pass/fail matrix for `DEFAULT_TENANT_POLICY` and enforcement logic.
- **Acceptance Criteria**:
  - Matrix attached to ticket with evidence.
  - Violations are logged and correctly blocked.
  - Planner gate comment recorded.

### M1-5 — Rate-limit escalation notifications
- **Title**: `[RAD-5][M1-5] Add rate-limit escalation notifications and metrics hooks`
- **Assignee**: `cto.new`
- **Labels**: `Builder`, `RAD-5`
- **Estimate**: `5`
- **Description**:
  - Add notification hooks (email/Slack placeholder) and metric events for throttling.
- **Acceptance Criteria**:
  - Violation path emits notification event.
  - Metric/log breadcrumbs exist for ops triage.

### M2-1 — KB collections + security rules
- **Title**: `[RAD-5][M2-1] Create/verify KB collections and Firestore security rules`
- **Assignee**: `cto.new`
- **Labels**: `Builder`, `RAD-5`
- **Estimate**: `8`
- **Acceptance Criteria**:
  - `knowledge_base_resources` and `blog_posts` verified.
  - Read/write policy implemented per plan.

### M2-2 — Deploy + seed KB helpers
- **Title**: `[RAD-5][M2-2] Deploy knowledge-base helpers and seed anchor resources`
- **Assignee**: `cto.new`
- **Labels**: `Builder`, `QA`, `RAD-5`
- **Estimate**: `8`
- **Acceptance Criteria**:
  - Seed run produces baseline anchor resources.
  - Seed evidence attached (count + IDs/logs).

### M2-3 — AI provider config + generateBlogWithKB
- **Title**: `[RAD-5][M2-3] Configure AI provider secrets and deploy generateBlogWithKB`
- **Assignee**: `cto.new`
- **Labels**: `Builder`, `RAD-5`
- **Estimate**: `8`
- **Acceptance Criteria**:
  - Secret configuration documented and validated.
  - Callable function responds in test invocation.

### M2-4 — Blog “Sources Used” UX
- **Title**: `[RAD-5][M2-4] Add Sources Used section to blog reader`
- **Assignee**: `cto.new`
- **Labels**: `UX`, `RAD-5`
- **Estimate**: `5`
- **Acceptance Criteria**:
  - Source entries render title/source/trust data.
  - UI is responsive on mobile and desktop.

### M2-5 — repairDatabase + cleanBlogSchema protected run
- **Title**: `[RAD-5][M2-5] Execute protected repairDatabase and cleanBlogSchema runs`
- **Assignee**: `cto.new`
- **Labels**: `Builder`, `QA`, `RAD-5`
- **Estimate**: `8`
- **Acceptance Criteria**:
  - Maintenance run report includes before/after counts.
  - Rollback notes and execution guard are documented.

### M3-1 — Encryption/key management audit
- **Title**: `[RAD-5][M3-1] Audit encryption helpers and key management`
- **Assignee**: `cto.new`
- **Labels**: `Builder`, `RAD-5`
- **Estimate**: `8`
- **Acceptance Criteria**:
  - Secret handling checklist completed.
  - Sensitive key material removed from unsafe paths.

### M3-2 — Webhook replay/timestamp hardening
- **Title**: `[RAD-5][M3-2] Add replay/timestamp protections to webhook validation`
- **Assignee**: `cto.new`
- **Labels**: `Builder`, `QA`, `RAD-5`
- **Estimate**: `8`
- **Acceptance Criteria**:
  - Replay attempts are rejected.
  - Timestamp drift policy is enforced and logged.

### M3-3 — Function test suite (emulator)
- **Title**: `[RAD-5][M3-3] Add emulator-backed tests for webhook/messaging/KB helpers`
- **Assignee**: `cto.new`
- **Labels**: `QA`, `RAD-5`
- **Estimate**: `8`
- **Acceptance Criteria**:
  - Test directory and run instructions are present.
  - Core policy and webhook paths have automated coverage.

### M3-4 — CI workflow for lint/test/build
- **Title**: `[RAD-5][M3-4] Add CI workflow for lint, test, build, deployment checks`
- **Assignee**: `cto.new`
- **Labels**: `Copilot`, `RAD-5`
- **Estimate**: `5`
- **Acceptance Criteria**:
  - Pipeline triggers on PR and main branch updates.
  - Failing checks block merge.

### M3-5 — Unified deployment runbook
- **Title**: `[RAD-5][M3-5] Consolidate deployment runbook and env matrix`
- **Assignee**: `cto.new`
- **Labels**: `Copilot`, `RAD-5`
- **Estimate**: `5`
- **Acceptance Criteria**:
  - Single runbook references build, deploy, secrets, rollback.
  - `.env.example` (or equivalent config matrix) is documented.
