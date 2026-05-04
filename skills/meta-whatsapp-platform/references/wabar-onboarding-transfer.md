# WABAR Onboarding and Number Transfer

## Preconditions
- Verified Meta Business Account and documents.
- Active phone number with SMS/voice OTP access.
- Number ownership or authorization.

## Transfer options
- New to WhatsApp Business API: run WABAR onboarding link, grant permissions, verify phone via OTP.
- Migrating from WhatsApp Business App: back up chats, delete the app, wait, then run onboarding.
- Migrating from another provider: request release, confirm deregistration, then onboard (may take up to 24 hours).

## Customer expectations
- Personal chat history does not transfer to Business API.
- A phone number can be registered to one WhatsApp Business Account at a time.
- Short downtime may occur during transfer.

## What WABAR stores
- WABA ID, Phone Number ID, Business Manager ID.
- Display name.
- Encrypted access tokens (server-side).

## What WABAR does not store
- No Facebook passwords.
- No personal message access.

## Key artifacts
- Source doc: `docs/WHATSAPP_ACCOUNT_TRANSFER_GUIDE.md`.
