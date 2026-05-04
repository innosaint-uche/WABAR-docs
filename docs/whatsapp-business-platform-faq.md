# WhatsApp Business Platform FAQ (WABAR)

This FAQ is written to support SEO, AEO, and generative search results while staying aligned with Meta's onboarding guidance and WABAR compliance rules.

## Quick Summary

WABAR helps businesses connect WhatsApp Business Platform (Cloud API) accounts safely. We enforce opt-in, policy compliance, and staged rollout (Foundations → Test & Learn → Scale) to protect quality and deliverability.

## FAQ

### What is the WhatsApp Business Platform?

The WhatsApp Business Platform (often called the WhatsApp Cloud API) is Meta's official API for medium and large businesses to send and receive WhatsApp messages at scale. It supports templates, media, automation, and integrations with CRMs and support tools.

### How is WhatsApp Business Platform different from the WhatsApp Business App?

The WhatsApp Business App is a standalone mobile app built for small businesses with limited automation. The Business Platform is an API that supports multiple agents, system integrations, and template-based business messaging.

### What is a WABA?

WABA stands for WhatsApp Business Account. It is the business identity that owns phone numbers, templates, and messaging permissions in the WhatsApp Business Platform.

### What is Embedded Signup?

Embedded Signup is Meta's official onboarding flow that connects a business's WhatsApp assets to a partner platform without sharing passwords. It collects the WABA, phone number, and permissions securely.

### Do I need opt-in before messaging customers?

Yes. WhatsApp requires explicit opt-in before business-initiated messaging. Messages should be expected, timely, and relevant to the user.

### What is the 24-hour customer service window?

If a user messages you, you have a 24-hour window to reply with free-form messages. After 24 hours, you must use approved templates to message the user.

### What are message templates and why are they required?

Templates are pre-approved message formats used for business-initiated messaging. They protect users from spam and ensure consistent quality.

### What template categories exist?

Common categories include Utility, Marketing, and Authentication. Each category has policy rules, and some tenants may be restricted from Marketing or Authentication templates.

### Why are authentication (OTP) templates restricted?

Authentication templates are sensitive and can be abused. WABAR only enables them for approved high-trust tenants and records audit trails.

### What are messaging limits?

New accounts start with limited message volume and expand based on quality. Meta evaluates account quality and user engagement to increase limits.

### Why is onboarding staged (Foundations → Test & Learn → Scale)?

Meta recommends a staged approach to maintain high quality and build trust before scaling message volume.

### What phone number requirements exist?

The phone number must be dedicated to the WABA. It cannot be actively used in the WhatsApp consumer app during onboarding.

### What display name requirements exist?

Display names must accurately represent the business. Meta reviews names for compliance and may reject mismatches.

### Can I transfer a number from another provider?

Yes, transfers are possible. WABAR supports transfer mode with Planner approval and audit logs to ensure compliance.

### Does WABAR store tokens?

Access tokens are stored encrypted server-side. Tokens are never stored client-side.

### How does WABAR handle compliance?

WABAR enforces tenant policies, opt-in checks, template category controls, and strict webhook verification.

### What if onboarding fails?

WABAR records an audit log and marks the connection as incomplete so the team can resolve issues safely.

### How do I scale messaging safely?

Start with approved utility templates, measure engagement, and only scale after quality signals remain strong.

### Does WABAR support bots or integrations?

Yes. WABAR supports self-hosted Botpress integrations and can connect to CRMs or ERPs via APIs.

### Where can I view analytics?

WABAR surfaces template performance and messaging analytics from the Meta APIs to support governance and optimization.

## Meta-Aligned Checklist

- Secure explicit opt-in before business-initiated messages.
- Use templates for outbound messages outside the 24-hour window.
- Ensure the phone number is dedicated and display name is compliant.
- Start with Foundations, then Test & Learn, then Scale.
- Monitor quality signals and adjust messaging volume responsibly.
