# WhatsApp Business Management API (Postman Collection Scope)

## Overview
This reference is derived from the provided Postman collection named **“WhatsApp Business Management API”**. It captures every endpoint in the collection and maps it to how WABAR should use, extend, and govern the scope. This document is intended to be the canonical local reference for API capabilities and safe usage.

**Source collection:** `45704712-828ec2a9-b14f-4529-9eb0-d651cc087ded` (Postman).  
**Collection schema:** `https://schema.getpostman.com/json/collection/v2.1.0/collection.json`.

> ✅ IMPORTANT: Do not store tokens or secrets in this file. Use environment variables and Secret Manager.

---

## Authentication & Base Variables
All requests are against the Meta Graph API and require a valid access token.

**Base URL**
```
https://graph.facebook.com/{{api-version}}/
```

**Required variables**
- `api-version` (e.g., `v21.0`)
- `waba-id` (WhatsApp Business Account ID)
- `business-account-id` (Meta Business ID)
- `business-phone-number-id` (Phone Number ID)
- `app-id` (Meta App ID)

**Headers**
```
Authorization: Bearer <ACCESS_TOKEN>
Content-Type: application/json
```

**Token sources**
- System User token (server-side only)
- WABA access token from Embedded Signup (server-side only)

---

## Endpoints by Domain (Full Collection Scope)

### Analytics
- **Get analytics** `GET`  
  `https://graph.facebook.com/{{api-version}}/{{waba-id}}?fields=analytics.start(1680503760).end(1680564980).granularity(DAY).phone_numbers([]).country_codes(["US", "BR"])`
- **Get conversation analytics** `GET`  
  `https://graph.facebook.com/{{api-version}}/{{waba-id}}?fields=conversation_analytics.start(1656661480).end(1674859480).granularity(MONTHLY).conversation_directions(["business_initiated"]).dimensions(["conversation_type", "conversation_direction"])`

### Billing
- **Get credit lines** `GET`  
  `https://graph.facebook.com/{{api-version}}/{{business-account-id}}/extendedcredits`

### Business Accounts
- **Get business account (specific fields)** `GET`  
  `https://graph.facebook.com/{{api-version}}/{{business-account-id}}?fields=id,name,timezone_id`

### Commerce
- **Get commerce settings** `GET`  
  `https://graph.facebook.com/{{api-version}}/{{business-phone-number-id}}/whatsapp_commerce_settings`
- **Set or update commerce settings** `POST`  
  `https://graph.facebook.com/{{api-version}}/{{business-phone-number-id}}/whatsapp_commerce_settings?is_cart_enabled=true&is_catalog_visible=true`

### Media
- **Upload media (Step 1 of 2): Create session** `POST`  
  `https://graph.facebook.com/{{api-version}}/{{app-id}}/uploads?file_length=<FILE_SIZE>&file_type=<MIME_TYPE>`
- **Upload media (Step 2 of 2): Initiate upload** `POST`  
  `https://graph.facebook.com/{{api-version}}/<SESSION_ID>`

### Phone Numbers
- **Get business phone number** `GET`  
  `https://graph.facebook.com/{{api-version}}/{{business-phone-number-id}}`
- **Get business phone number display name status (beta)** `GET`  
  `https://graph.facebook.com/{{api-version}}/{{business-phone-number-id}}?fields=id,display_phone_number,name_status`
- **Get all business phone numbers** `GET`  
  `https://graph.facebook.com/{{api-version}}/{{waba-id}}/phone_numbers`
- **Get all business phone numbers w/ filtering (beta)** `GET`  
  `https://graph.facebook.com/{{api-version}}/{{waba-id}}/phone_numbers?fields=id,is_official_business_account,display_phone_number,verified_name&filtering=[{'field':'account_mode','operator':'EQUAL','value':'SANDBOX'}]`

### QR Codes
- **Get QR code** `GET`  
  `https://graph.facebook.com/{{api-version}}/{{business-phone-number-id}}/message_qrdls/<QR_CODE_ID>`
- **Get all QR codes (default fields)** `GET`  
  `https://graph.facebook.com/{{api-version}}/{{business-phone-number-id}}/message_qrdls`
- **Get all QR codes (specific fields)** `GET`  
  `https://graph.facebook.com/{{api-version}}/{{business-phone-number-id}}/message_qrdls?fields=code,prefilled_message,qr_image_url.format(SVG)`
- **Get QR code SVG image URL** `GET`  
  `https://graph.facebook.com/{{api-version}}/{{business-phone-number-id}}/message_qrdls?fields=prefilled_message,deep_link_url,qr_image_url.format(SVG)&code=<QR_CODE_ID>`
- **Get QR code PNG image URL** `GET`  
  `https://graph.facebook.com/{{api-version}}/{{business-phone-number-id}}/message_qrdls?fields=prefilled_message,deep_link_url,qr_image_url.format(PNG)&code=<QR_CODE_ID>`
- **Create QR code** `POST`  
  `https://graph.facebook.com/{{api-version}}/{{business-phone-number-id}}/message_qrdls`
- **Update Message QR Code** `POST`  
  `https://graph.facebook.com/{{api-version}}/{{business-phone-number-id}}/message_qrdls`
- **Delete QR code** `DELETE`  
  `https://graph.facebook.com/{{api-version}}/{{business-phone-number-id}}/message_qrdls/<QR_CODE_ID>`

### Templates
- **Get template by ID (default fields)** `GET`  
  `https://graph.facebook.com/{{api-version}}/<TEMPLATE_ID>`
- **Get template by name (default fields)** `GET`  
  `https://graph.facebook.com/{{api-version}}/{{waba-id}}/message_templates?name=<TEMPLATE_NAME>`
- **Get all templates (default fields)** `GET`  
  `https://graph.facebook.com/{{api-version}}/{{waba-id}}/message_templates`
- **Get namespace** `GET`  
  `https://graph.facebook.com/{{api-version}}/{{waba-id}}?fields=message_template_namespace`
- **Create authentication template w/ OTP copy code button** `POST`  
  `https://graph.facebook.com/{{api-version}}/{{waba-id}}/message_templates`
- **Create authentication template w/ OTP one-tap autofill button** `POST`  
  `https://graph.facebook.com/{{api-version}}/{{waba-id}}/message_templates`
- **Create catalog template** `POST`  
  `https://graph.facebook.com/{{api-version}}/{{waba-id}}/message_templates`
- **Create multi-product message template** `POST`  
  `https://graph.facebook.com/{{api-version}}/{{waba-id}}/message_templates`
- **Create template w/ text header, text body, text footer, and 2 quick reply buttons** `POST`  
  `https://graph.facebook.com/{{api-version}}/{{waba-id}}/message_templates`
- **Create template w/ image header, text body, text footer, and 2 call-to-action buttons** `POST`  
  `https://graph.facebook.com/{{api-version}}/{{waba-id}}/message_templates`
- **Create template w/ location header, text body, text footer, and a website buttons** `POST`  
  `https://graph.facebook.com/{{api-version}}/{{waba-id}}/message_templates`
- **Create template w/ document header, text body, a phone number button, and a URL button** `POST`  
  `https://graph.facebook.com/{{api-version}}/{{waba-id}}/message_templates`
- **Edit template** `POST`  
  `https://graph.facebook.com/{{api-version}}/<TEMPLATE_ID>`
- **Delete template by name** `DELETE`  
  `https://graph.facebook.com/{{api-version}}/{{waba-id}}/message_templates?name=<TEMPLATE_NAME>`
- **Delete template by ID** `DELETE`  
  `https://graph.facebook.com/{{api-version}}/{{waba-id}}/message_templates?hsm_id=<HSM_ID>&name=<NAME>`

### Webhooks
- **Get all apps subscribed to WABA's webhooks** `GET`  
  `https://graph.facebook.com/{{api-version}}/{{waba-id}}/subscribed_apps`
- **Subscribe app to WABA's webhooks** `POST`  
  `https://graph.facebook.com/{{api-version}}/{{waba-id}}/subscribed_apps`
- **Unsubscribe app from WABA's webhooks** `DELETE`  
  `https://graph.facebook.com/{{api-version}}/{{waba-id}}/subscribed_apps`

### WhatsApp Business Accounts (WABA)
- **Get WABA** `GET`  
  `https://graph.facebook.com/{{api-version}}/{{waba-id}}`
- **Get all shared WABAs** `GET`  
  `https://graph.facebook.com/{{api-version}}/{{business-account-id}}/client_whatsapp_business_accounts`
- **Get all owned WABAs** `GET`  
  `https://graph.facebook.com/{{api-version}}/{{business-account-id}}/owned_whatsapp_business_accounts`

---

## Easy Usage (Postman + Curl + WABAR)

### Postman (recommended for discovery)
1. Import the collection JSON into Postman.
2. Set collection variables: `api-version`, `waba-id`, `business-account-id`, `business-phone-number-id`, `app-id`.
3. Add `Authorization: Bearer <ACCESS_TOKEN>` to the collection auth.
4. Send requests and verify the response structure before implementing in WABAR.

### Curl (quick verification)
```bash
curl -X GET \
  "https://graph.facebook.com/v20.0/<WABA_ID>/phone_numbers" \
  -H "Authorization: Bearer $WABA_ACCESS_TOKEN"
```

### WABAR (safe production usage)
- Always run calls server-side (Firebase Functions or trusted backend).
- Gate every action by `tenant_policy` and opt-in rules.
- Log request metadata (workspace, action type, correlation ID).

---

## Product Scope Update Checklist (WABAR)
Use this checklist whenever you expand API usage in the product scope:

1. **Policy**: confirm `tenant_policy` allows the action (template category, rate limit, opt-in).
2. **Backend**: add or extend a cloud function for the new endpoint.
3. **Security**: ensure tokens are server-side only; never store secrets in Firestore.
4. **Audit**: log the action with workspace scope and policy snapshot.
5. **UX**: add UI affordances only after the backend is ready.
6. **QA**: add regression tests or manual checks for the new endpoint.
7. **Docs**: update this file and the .agent guide to include the new scope.

---

## WABAR Integration Map (Current Code Touchpoints)
These are the known WABAR entry points to map Meta API usage:

- **Messaging & Templates**: `src/services/whatsappService.ts` (frontend client), backed by Cloud Functions.  
- **Media + Profile + Analytics**: `src/services/whatsappService.ts` functions.  
- **Webhook ingestion**: `functions/webhooks` (server-side).  

> If you add new API domains (Commerce, QR codes, Billing), add a corresponding function and record it in this file.

---

## Guardrails (Non‑Negotiable)
- No client-side tokens.
- No outbound sends without template + opt-in.
- No bypassing `tenant_policy`.
- Log every automated decision.

---

## Next Steps
- Store a local snapshot of the collection JSON under `docs/api/postman-collection.json` if you need offline review.
- Add backend endpoints for **Commerce** and **QR Codes** once policy approvals are in place.
- Align billing reads with internal cost dashboards before enabling any spend views.
