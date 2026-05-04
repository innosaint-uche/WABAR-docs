# Release Process

## 1) Branch flow

All product and infrastructure work must follow this flow:

1. Create a branch from `main` using `feature/*` naming (for example, `feature/opt-in-guardrails`).
2. Open a Pull Request (PR) into `main`.
3. PR must pass required status checks and required review approvals.
4. PR branch must be up-to-date with `main` before merge.
5. Merge into `main` only via PR merge (no direct pushes).

Flow summary: `feature/*` -> PR -> required checks/reviews -> `main`.

## 2) Required reviewers and approvers

Every PR to `main` requires:

- At least 1 code review approval from a maintainer (`Builder` or designated engineering maintainer).
- QA sign-off (`QA`) for changes affecting runtime behavior, webhooks, messaging, or integrations.
- **Planner gate (mandatory)** for policy/deploy-sensitive changes, including:
  - Messaging policy behavior, tenant policy logic, or broadcast constraints.
  - WABA connect/disconnect behavior.
  - OTP/template category restrictions.
  - Production deployment process or rollout configuration.

If a change is policy/deploy-sensitive, do not merge until Planner explicitly approves in the PR conversation/checklist.

## 3) No direct pushes to `main`

Direct pushes to `main` are prohibited.

- All changes must be introduced by PR.
- Admins should also follow PR flow unless emergency break-glass procedure is formally invoked and documented.

## 4) Post-merge deployment and rollback ownership

Post-merge behavior:

- Merge to `main` is the release candidate for deployment.
- Deployment should proceed via the standard CI/CD pipeline after merge.
- For deploy-sensitive changes, Planner approval must be recorded before production deployment.

Rollback owner:

- **Primary rollback owner:** Builder on-call (engineering maintainer).
- **Approval for rollback scope and messaging impact:** Planner.
- QA validates service health and policy compliance after rollback.

---

## GitHub Branch Protection: `main`

Configure branch protection on `main` with all of the following enabled:

- Require a pull request before merging.
- Require status checks to pass before merging.
- Require branches to be up-to-date before merging.
- Restrict force pushes.
- Restrict branch deletion.

### Recommended GitHub CLI command

> Requires repository admin permissions and authenticated `gh` CLI.

```bash
gh api \
  -X PUT \
  repos/:owner/:repo/branches/main/protection \
  -H "Accept: application/vnd.github+json" \
  -f required_status_checks.strict=true \
  -f enforce_admins=true \
  -f required_pull_request_reviews.required_approving_review_count=1 \
  -f required_pull_request_reviews.dismiss_stale_reviews=true \
  -f required_linear_history=true \
  -f allow_force_pushes=false \
  -f allow_deletions=false
```
