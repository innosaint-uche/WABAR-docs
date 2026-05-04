# Facebook Login for Business (Local Notes)

Source: `functions/facebook docu` (local captured doc excerpts).

## When to use
- Required for tech providers building integrations with Meta business tools.
- Use to request business permissions and assets during onboarding.

## Requirements
- App must be a business type app.
- Permissions must be granted by the user; include at least one supported permission beyond `email` and `public_profile`.
- Advanced Access is required for serving businesses you do not own or manage.
- Apps with Advanced Access may require ongoing reviews.

## Common permissions (non-exhaustive)
- `business_management`
- `ads_management`, `ads_read`
- `catalog_management`
- Instagram permissions (`instagram_basic`, `instagram_manage_messages`, etc.)

## Related links
- Use the official Meta developer docs for the latest requirements when available.
