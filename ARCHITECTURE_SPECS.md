# WABAR Architecture Specifications (Phase 0 Lock)

**Version:** 1.0
**Status:** APPROVED (Phase 0)
**Scope:** Architecture, Data Model, Roles, and Webhook Strategy.

---

## 1. System Overview

WABAR is a **Business Messaging Partner Platform** acting as a system of record for multi-tenant WhatsApp Business Accounts (WABAs). It enforces Meta's quality, policy, and scaling rules while providing both self-service and managed-service capabilities.

### Core Architecture

*   **Frontend:** React / Web UI (Dashboards for Admin, Client, Agent).
*   **Backend:** Firebase Cloud Functions (Node.js 20).
    *   **Responsibility:** Webhooks, Token Security, Signature Validation, Data Persistence.
*   **Database:** Firestore (Multi-tenant schema).
*   **Security:** Secret Manager (Meta tokens), HTTPS, SHA256 Signature Validation.

---

## 2. User & Role Model

This model addresses the "Invisible Account" issue by separating Users from Organizations.

### Entity Relationships
*   **User:** Authentication entity (email/password, OAuth). Belongs to 0 or more Organizations.
*   **Organization:** The business entity. Holds the WABA reference.
*   **WABA Reference:** The link to Meta's WhatsApp Business Account.

### Role Matrix

| Role | Scope | Key Capabilities |
| :--- | :--- | :--- |
| **Super Admin** | System-wide | Full access to all Tenants/Orgs, Billing, System Config. |
| **Admin (Ops)** | System-wide | Support, QA, View-only access to client data for debugging. |
| **Client (Self-Service)** | Single Org | Create templates, Send campaigns, View analytics. **Cannot** override quality/safety limits. |
| **Client (Managed)** | Single Org | View analytics, Approve content. **No destructive access.** |
| **Agent** | Single Org | Messaging only (Inbox access). No configuration access. |

---

## 3. Data Model (Firestore Schema)

### Core Collections

#### `organizations/{orgId}`
*   `name`: string
*   `waba_id`: string (Indexed)
*   `phone_number_id`: string
*   `business_manager_id`: string
*   `access_token_ref`: string (Reference to Secret Manager or encrypted storage - NEVER plain text)
*   `tier`: "self-service" | "managed"
*   `status`: "active" | "suspended" | "pending"
*   `created_at`: timestamp

#### `users/{userId}`
*   `email`: string
*   `displayName`: string
*   `roles`: Map<OrgId, Role>  (e.g., `{ "org_123": "client_admin" }`)
*   `global_role`: "super_admin" | "none"

#### `messages/{messageId}`
*   `org_id`: string (Indexed)
*   `waba_id`: string
*   `phone_number_id`: string
*   `from`: string (Sender phone)
*   `to`: string (Recipient phone)
*   `type`: "text" | "image" | "template" | ...
*   `direction`: "incoming" | "outgoing"
*   `status`: "sent" | "delivered" | "read" | "failed"
*   `timestamp`: timestamp
*   `conversation_id`: string

#### `templates/{templateId}`
*   `org_id`: string
*   `waba_id`: string
*   `name`: string
*   `status`: "approved" | "rejected" | "pending"
*   `components`: array (Header, Body, Footer, Buttons)

#### `analytics/{docId}`
*   Stores aggregated data for reporting (cost, quality, volume).

#### `leads/{leadId}`
*   Used for Demo/Pilot gating.

---

## 4. Onboarding Flow (Embedded Signup)

**Strict Requirement:** No manual WABA connecting. All onboards via Embedded Signup.

1.  **User Action:** Clicks "Connect WhatsApp" in WABAR Dashboard.
2.  **SDK:** Triggers `FB.login` with `whatsapp_business_management` scope.
3.  **Meta Flow:** User selects Business Manager, WABA, and Phone Number.
4.  **Callback:** Meta returns `code` or `accessToken` + IDs.
5.  **Backend Exchange:**
    *   WABAR Backend exchanges code for Long-Lived User Access Token.
    *   Fetches WABA ID and Phone Number ID.
    *   **CRITICAL:** Subscribes WABA to WABAR's Webhooks immediately.
    *   Creates/Updates `organizations` record.
    *   Updates `users` record with permissions.
106. **Security:** Tokens are stored encrypted with AES-256-CBC.
107. **Coexistence:** System checks `on_behalf_of_business_info` to identify shared accounts.

---

## 5. Webhook Strategy

**Endpoint:** `POST /webhook`

### Mandatory Subscriptions
*   `messages`: Incoming text/media.
*   `message_template_status_update`: Template approval events.
*   `messages` (statuses): Sent/Delivered/Read receipts.
*   `account_update`: Quality rating changes, bans.
*   `phone_number_quality_update`: Flagging events.

### Security
*   **Verification:** `GET /webhook` checks `hub.verify_token`.
*   **Ingestion:** `POST /webhook` validates `X-Hub-Signature-256` using `APP_SECRET`.

---

## 6. Analytics API
**Function:** `getWabaAnalytics` (Firebase onCall)
**Security:** Requires valid session, organization membership check, and internal token decryption.
**Capabilities:**
*   Messaging analytics (sent, delivered, read).
*   Conversation analytics (types, costs).
*   User-defined granularity (DAY, MONTH).

---

## 7. Token Maintenance Plan
**Function:** `maintainTokens` (Firebase onSchedule)
**Frequency:** Every 24 hours (Midnight UTC).
**Logic:**
1.  Iterate through all `organizations`.
2.  Decrypt and validate the `encrypted_access_token` via `/debug_token`.
3.  If `is_valid` is false, mark organization status as `disconnected`.
4.  If token expires in `< 7 days`, execute `fb_exchange_token` flow to obtain a fresh long-lived token and re-encrypt.

*   **Phase 0:** Architecture Lock (Completed via this spec).
*   **Phase 1:** Embedded Signup Implementation (Live).
*   **Phase 2:** Webhook Verification & Event Ingestion (In Progress).
*   **Phase 3:** Admin Control Plane & Org Visibility.
*   **Phase 4:** Messaging Engine.
*   **Phase 5:** Analytics.
