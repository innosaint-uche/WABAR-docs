# AI Knowledge Base System for Blog Content Generation

## Overview
The AI Knowledge Base is a structured resource library that AI agents use to generate accurate, sourced blog content. It integrates Rowy (CMS interface) with Firestore (backend storage).

---

## Firestore Collection: `knowledge_base_resources`

### Document Schema
```typescript
{
  resourceId: string;           // Auto-generated
  title: string;                // "WhatsApp Business API - Official Docs"
  resourceType: string;         // OFFICIAL_DOC | ARTICLE | VIDEO | PDF | SPREADSHEET | CASE_STUDY
  category: string;             // whatsapp-api | verification | security | compliance | integration
  sourceUrl: string;            // Direct URL to resource
  externalSource: string;       // "Meta Developers" | "TechCabal" | "NITDA"
  description: string;          // 200-char summary
  keyPoints: string[];          // ["Feature 1", "Feature 2"]
  contentSummary: string;       // Full text for AI context
  fileUrl?: string;             // Cloud Storage URL if PDF/DOCX
  videoUrl?: string;            // YouTube URL
  linkedArticles: string[];     // Blog post slugs using this resource
  trustScore: number;           // 0-100 (Meta=100, Community=40)
  isActive: boolean;            // true = available for AI
  tags: string[];               // Searchable labels
  publishedDate?: string;       // ISO date
  addedToKB: timestamp;
}
```

---

## Rowy Table: `knowledge_base_resources`

### Column Configuration

| Field | Type | Required | Purpose |
|-------|------|----------|---------|
| `title` | Short Text | ✅ | Resource name |
| `resourceType` | Select | ✅ | OFFICIAL_DOC, ARTICLE, VIDEO, PDF, SPREADSHEET, CASE_STUDY |
| `category` | Select | ✅ | whatsapp-api, verification, security, compliance, integration |
| `sourceUrl` | Long Text (URL) | ✅ | Direct link |
| `externalSource` | Short Text | ✅ | Publisher (e.g., Meta, TechCabal, NITDA) |
| `description` | Long Text | ✅ | 200-char summary |
| `keyPoints` | Array | ✅ | 3-5 bullet points |
| `contentSummary` | Rich Text Editor | ❌ | Full extracted text |
| `fileUrl` | URL | ❌ | Cloud Storage link |
| `videoUrl` | URL | ❌ | YouTube embed |
| `linkedArticles` | Array (Lookup) | ❌ | Blog posts using this |
| `trustScore` | Number (0-100) | ✅ | Authority rating |
| `isActive` | Toggle | ✅ | Available for AI |
| `tags` | Array | ✅ | Searchable labels |

---

## Blog Post Knowledge Base Links

### Updated Blog Post Schema

```typescript
{
  slug: string;
  title: string;
  content: string;
  
  // NEW: Knowledge Base References
  knowledgeBaseResources: [
    {
      resourceId: string;           // FK to KB resource
      mentionedInSections: string[];
      citationFormat: "inline" | "footnote" | "attribution";
    }
  ],
  primarySources: string[];         // Main references
  secondarySources: string[];       // Supporting sources
}
```

---

## AI Content Generation Flow

### 1. Writer Provides Brief
```
Title: "Getting WhatsApp Blue Tick in Nigeria"
Target Audience: SME owners
Word Count: 1800+
Tone: Technical but accessible
```

### 2. AI Retrieves KB Context
Firestore query returns top 10 resources by trustScore filtered by category.

### 3. AI Generates with Citations
- Uses only KB sources (no hallucination)
- Cites inline: "According to [Source](url)"
- Includes 1500+ verified words

### 4. Link Blog to KB Resources
Blog post updated with `primarySources` and `secondarySources` array.

---

## Initial Knowledge Base Resources

### 1. Meta WhatsApp Business Platform Docs
```
Title: WhatsApp Business Platform - Official Documentation
ResourceType: OFFICIAL_DOC
Category: whatsapp-api
TrustScore: 100
SourceUrl: https://developers.facebook.com/docs/whatsapp
```

### 2. Nigeria Data Protection Regulation (NDPR)
```
Title: NDPR Guidelines - NITDA
ResourceType: ARTICLE
Category: compliance
TrustScore: 95
SourceUrl: https://nitda.gov.ng/ndpr/
```

### 3. Official Business Account Requirements
```
Title: Official Business Account (OBA) Verification Standards
ResourceType: OFFICIAL_DOC
Category: verification
TrustScore: 100
SourceUrl: https://www.whatsapp.com/business/guide/verification/
```

### 4. WhatsApp Security & Encryption
```
Title: End-to-End Encryption (Signal Protocol) in WhatsApp
ResourceType: OFFICIAL_DOC
Category: security
TrustScore: 100
SourceUrl: https://developers.facebook.com/docs/whatsapp/cloud-api/reference/messages#encryption
```

### 5. Webhook Integration Guide
```
Title: WhatsApp Cloud API Webhooks
ResourceType: OFFICIAL_DOC
Category: whatsapp-api
TrustScore: 100
SourceUrl: https://developers.facebook.com/docs/whatsapp/cloud-api/webhooks/
```

---

## Firestore Security Rules

```javascript
match /knowledge_base_resources/{document=**} {
  allow read: if true;  // Public (for blog display)
  allow write: if request.auth.token.admin == true;  // Admins only
  allow update: if request.auth.uid in [ROWY_SERVICE_ACCOUNT];
}
```

---

## System Prompt for AI

```
You are a technical authority on WhatsApp Business in Nigeria.

RULES:
1. ONLY use provided Knowledge Base sources
2. Cite inline: "According to [Title](url)"
3. Do NOT invent specifications
4. Prioritize trustScore >= 90 sources
5. Add Nigerian market context
6. Target: SME owners + tech teams
7. Minimum 1500 words

Generate blog post with full source attribution.
```

---

## Setup Checklist

- [ ] Create `knowledge_base_resources` collection in Firestore
- [ ] Create Rowy table with above columns
- [ ] Add 5 initial KB resources (use examples above)
- [ ] Create Firestore security rules
- [ ] Test: Query KB resources from blog component
- [ ] Configure AI prompt system
- [ ] Add KB citation links to blog reader UI
- [ ] Document maintenance process (monthly audit)

---

**Status:** Ready for Rowy Implementation  
**Next:** Configure Rowy table structure and seed initial resources