# Botpress + Rowy Report (Key Notes)

- Botpress bridge: WhatsApp webhook forwards inbound text to Botpress `/converse` and maps replies back to WhatsApp; if Botpress handles the message, Gemini fallback is skipped.
- Botpress bot naming: default bot ID should be **rad-bot** (`BOTPRESS_BOT_ID`).
- Flow Builder embeds Botpress Studio at `http://localhost:3000/studio` for local development.
- Botpress v12 runs via Docker Compose and mounts custom actions from `botpress-actions/`.
- Botpress Cloud is out of scope; keep integrations self-hosted only.

Source doc: `docs/BOTPRESS_ROWY_IMPLEMENTATION_REPORT.md`.
