# WhatsApp Cloud API (Postman Collection)

Source: Meta Postman documentation for WhatsApp Business Platform.

## What it provides
- End-to-end request examples for Cloud API tasks.
- Graph API base URL usage with versioned endpoints.
- Common flows: subscribe app to WABA, list phone numbers, register phone, send messages, and manage templates.

## Typical flow (high-level)
1. Use Graph API base URL with a versioned path (e.g., `v21.0`).
   - *Note: Check `functions/index.js` to confirm the version currently in use.*
2. Subscribe your app to the WABA.
3. List and register phone numbers for the WABA.
4. Send messages via the phone number ID.
5. Manage templates and media using the provided endpoints.

Use this as the authoritative request/response guide when wiring API calls.
