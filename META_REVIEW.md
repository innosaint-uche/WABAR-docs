# Meta App Review Documentation

This document contains the exact narratives and explanations required for Meta's App Review process, specifically tailored for the WABAR platform.

---

## 1. App Use Case Explanation
**Where to paste:** Use Case & Data Usage section in Meta App Dashboard.

> WABAR is a multi-tenant SaaS platform that helps businesses onboard and manage their own WhatsApp Business Accounts for customer communication, support, and marketing.
>
> Users can explore the product and view demonstrations without authentication.
> When a user decides to connect WhatsApp Business, they create an account in WABAR to manage their configuration and data.
>
> WhatsApp Embedded Signup is initiated only after the user explicitly chooses to connect their business.
> Each business connects and controls its own WhatsApp Business Account and phone numbers.
>
> WABAR does not send messages on behalf of businesses without their action.
> All messaging, templates, and analytics are initiated and managed by the business user.
>
> Webhooks are securely configured to receive WhatsApp message and status events for the purpose of displaying inbox conversations, delivery status, and analytics to the business user.
>
> WABAR validates all webhook requests using Meta’s signature verification and stores data securely with tenant isolation.
>
> The platform provides administrative access strictly for support, compliance, and troubleshooting purposes.

---

## 2. Data Usage Explanation
**Where to paste:** Data Usage/Permissions section.

> WABAR accesses WhatsApp Business data only after a business user explicitly connects their account through Embedded Signup.
>
> Data accessed includes:
>
> * Messages sent to and from the business
> * Message delivery and read statuses
> * Template status and analytics
>
> This data is used solely to:
>
> * Display conversations in the inbox
> * Provide delivery and performance analytics
> * Support customer service workflows
>
> WABAR does not sell, share, or repurpose WhatsApp data.

---

## 3. Demo Account / Review Instructions
**Where to provide:** Testing Instructions for Meta Reviewers.

- **Demo Route:** `https://your-domain.com/demo/ai` (Use this for "educational" review).
- **Hard Login Route:** `https://your-domain.com/login` (Required for operational review).
- **Lead Gate:** Explain that the Lead Form is a pre-qualification buffer for compliance and intent capture.

---

## 4. Compliance Checklist (Tech Provider)
- [x] Webhook Signature Verification implemented.
- [x] Multi-tenant data isolation verified.
- [x] Embedded Signup flow moved inside Auth boundary.
- [x] Lead Gate implemented for anonymous demo access.
