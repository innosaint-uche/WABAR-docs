# Rowy Table Configuration Guide

This guide provides step-by-step instructions to configure all 3 Rowy tables for the WABAR blog system with AI content generation.

---

## Prerequisites

1. **Rowy Account:** Make sure you have access to Rowy dashboard
2. **Firestore Connection:** Rowy connected to `wabar-by-radoss` Firebase project
3. **Permissions:** Admin access to create/edit tables

---

## Table 1: `blog_posts` (31 Columns)

### Purpose
Manage blog posts with AI content generation. Users create a row, enter title/excerpt, select author, then click "Generate Blog with AI" to populate all content.

### Column Configuration

#### **Basic Info Section**

| Column Name | Type | Config | Required | Default |
|-------------|------|--------|----------|---------|
| `id` | Short Text | Auto from slug | Yes | - |
| `slug` | Short Text | Derivative from title | Yes | Lowercase, hyphenated |
| `title` | Short Text | **USER INPUT** | Yes | - |
| `content` | Long Text (Markdown) | AI Generated (read-only) | Yes | Empty until AI runs |
| `excerpt` | Long Text | **USER INPUT** | Yes | Max 200 chars |

**How to Configure `slug` (Derivative):**
```javascript
// Runs when title changes
const title = row.ref.title || '';
return title
  .toLowerCase()
  .replace(/[^a-z0-9]+/g, '-')
  .replace(/^-+|-+$/g, '')
  .substring(0, 60);
```

#### **Publication Control Section**

| Column Name | Type | Config | Required | Default |
|-------------|------|--------|----------|---------|
| `isPublished` | Toggle | User Control | Yes | `false` |
| `publishedAt` | Timestamp | Auto (on publish) | No | `null` |
| `updatedAt` | Timestamp | Auto | Yes | `_updatedAt` |
| `createdAt` | Timestamp | Auto | Yes | `_createdAt` |
| `createdBy` | Short Text | Auto | Yes | `_createdBy.email` |
| `date` | Short Text (ISO) | Derivative | Yes | From createdAt |

**How to Configure `date` (Derivative):**
```javascript
// Runs when createdAt or publishedAt changes
const timestamp = row.ref.publishedAt || row.ref.createdAt;
if (!timestamp) return new Date().toISOString();
return timestamp.toDate().toISOString();
```

#### **Author Section**

| Column Name | Type | Config | Required | Default |
|-------------|------|--------|----------|---------|
| `authorId` | **Connector** | **Link to `authors` table** | Yes | - |
| `author` | JSON | Derivative from authorId | Yes | Auto-copied |
| `authorName` | Short Text | Derivative from authorId | Yes | Auto-copied |
| `authorTitle` | Short Text | Derivative from authorId | Yes | Auto-copied |
| `authorBio` | Long Text | Derivative from authorId | Yes | Auto-copied |
| `authorCredentials` | Short Text | Derivative from authorId | No | Auto-copied |

**How to Configure `authorId` (Connector):**
- Type: **Connector**
- Collection: `authors`
- Primary Field: `name`
- Tracked Fields: `name`, `title`, `bio`, `credentials`

**How to Configure `authorName` (Derivative):**
```javascript
// Auto-pulls from connected author
if (!row.ref.authorId) return '';
const authorSnap = await db.collection('authors').doc(row.ref.authorId).get();
const author = authorSnap.data();
return author?.name || '';
```

#### **Media Section**

| Column Name | Type | Config | Required | Default |
|-------------|------|--------|----------|---------|
| `heroImage` | Image Upload | User can upload or enter URL | No | Empty |
| `videoUrl` | URL | User Input (optional) | No | Empty |

#### **Taxonomy Section**

| Column Name | Type | Config | Required | Default |
|-------------|------|--------|----------|---------|
| `category` | Single Select | **USER SELECT** | Yes | - |
| `tags` | Multi-Select (Free Tags) | **USER INPUT** | No | `[]` |

**Category Options:**
- API
- Verification
- Security
- Automation
- Pricing
- WhatsApp API
- Integration

#### **Metrics Section**

| Column Name | Type | Config | Required | Default |
|-------------|------|--------|----------|---------|
| `wordCount` | Number | **AI Generated** | Yes | 0 |
| `readingTime` | Short Text | **AI Generated** | Yes | "0 min read" |

#### **Knowledge Base Section**

| Column Name | Type | Config | Required | Default |
|-------------|------|--------|----------|---------|
| `primarySources` | JSON (Array) | **AI Generated** | Yes | `[]` |
| `secondarySources` | JSON (Array) | **AI Generated** | Yes | `[]` |
| `knowledgeBaseResources` | JSON (Array) | **AI Generated** | Yes | `[]` |

#### **Metadata Section**

| Column Name | Type | Config | Required | Default |
|-------------|------|--------|----------|---------|
| `source` | Single Select | Auto | Yes | `ai_generated` |
| `bg` | Color Picker | Optional | No | `null` |
| `color` | Color Picker | Optional | No | `null` |
| `iconName` | Short Text | Optional (Lucide icon name) | No | `null` |
| `downloads` | Array of Objects | User Input | No | `[]` |

**Source Options:**
- ai_generated
- manual
- external_webhook

### Rowy Action: "Generate Blog with AI"

**Action Configuration:**

1. **Action Type:** Cloud Function (Callable)
2. **Function Name:** `generateBlogWithKB`
3. **Icon:** ✨ Sparkles
4. **Button Text:** "Generate Blog with AI"
5. **Confirmation:** "This will use your KB resources and OpenAI credits. Continue?"
6. **Runs When:** Single row selected

**Action Code (Rowy):**
```javascript
const generateBlogWithKB = httpsCallable(functions, 'generateBlogWithKB');

const run = async ({ row, callableFunction }) => {
  // Validation
  if (!row.title || !row.excerpt || !row.authorId || !row.category) {
    throw new Error('Please fill: title, excerpt, authorId, category first');
  }

  // Call Cloud Function
  const result = await callableFunction({
    title: row.title,
    excerpt: row.excerpt,
    authorId: row.authorId,
    category: row.category,
    tags: row.tags || [],
    wordCount: 1800,
    heroImage: row.heroImage || ''
  });

  return {
    success: true,
    message: result.data.message,
    undo: false,
    cellsToUpdate: {
      slug: result.data.slug,
      id: result.data.id
    }
  };
};
```

**User Workflow:**
1. Click "Add Row" in Rowy
2. Fill required fields:
   - Title: "How to Send Bulk WhatsApp Messages"
   - Excerpt: "Learn the compliant way to send marketing messages via WhatsApp Business API"
   - Author: Select "Uchenna Innocent" from dropdown
   - Category: Select "API"
   - Tags: ["bulk-messaging", "marketing"]
3. Click ✨ "Generate Blog with AI"
4. Wait 20-40 seconds
5. Content auto-populates:
   - `content` (1800-word Markdown article)
   - `wordCount` (e.g., 1847)
   - `readingTime` (e.g., "9 min read")
   - `primarySources` ([kb_fb_..., kb_fb_...])
   - `knowledgeBaseResources` ([...])
6. User reviews content
7. User toggles `isPublished: true` when ready to go live

---

## Table 2: `authors` (9 Columns)

### Purpose
Store author profiles. Blog posts link to authors via `authorId` connector.

### Column Configuration

| Column Name | Type | Config | Required | Default |
|-------------|------|--------|----------|---------|
| `id` | Short Text | Manual (e.g., uchenna-innocent) | Yes | - |
| `name` | Short Text | **USER INPUT** | Yes | - |
| `title` | Short Text | **USER INPUT** | Yes | - |
| `bio` | Long Text | **USER INPUT** | Yes | - |
| `credentials` | Short Text | Optional (e.g., "PhD, MBA") | No | Empty |
| `image` | Image Upload | Optional headshot | No | `null` |
| `socialLinks` | JSON | Object with keys | No | `{}` |
| `articleCount` | Number | **Derivative** | Yes | 0 |
| `publishedArticles` | Number | **Derivative** | Yes | 0 |

**How to Configure `socialLinks` (JSON):**
Default Value:
```json
{
  "website": "https://",
  "linkedin": "https://linkedin.com/in/",
  "twitter": "https://twitter.com/"
}
```

**How to Configure `articleCount` (Derivative):**
```javascript
// Count all blog_posts with this authorId
const postsSnap = await db
  .collection('blog_posts')
  .where('authorId', '==', row.id)
  .get();
return postsSnap.size;
```

**How to Configure `publishedArticles` (Derivative):**
```javascript
// Count published blog_posts with this authorId
const postsSnap = await db
  .collection('blog_posts')
  .where('authorId', '==', row.id)
  .where('isPublished', '==', true)
  .get();
return postsSnap.size;
```

### Seed Data (Existing Author)

```javascript
{
  id: 'uchenna-innocent',
  name: 'Uchenna Innocent',
  title: 'Chief Digital Architect',
  bio: 'Uchenna leads conversational strategy at Radoss, engineering Meta Business ecosystems for over 5,000 African SMEs. He is a primary specialist in API compliance and high-scale automation.',
  credentials: '',
  image: null,
  socialLinks: {
    website: 'https://uchennainnocent.com',
    linkedin: 'https://linkedin.com/in/uchenna-innocent',
    twitter: 'https://twitter.com/uchennainnocent'
  }
}
```

---

## Table 3: `knowledge_base_resources` (14 Columns + 3 Derivative)

### Purpose
Store authoritative sources that AI uses when generating blog content.

### Column Configuration

| Column Name | Type | Config | Required | Default |
|-------------|------|--------|----------|---------|
| `title` | Short Text | **USER INPUT** | Yes | - |
| `resourceType` | Single Select | **USER SELECT** | Yes | - |
| `category` | Single Select | **USER SELECT** | Yes | - |
| `sourceUrl` | URL | **USER INPUT** | Yes | - |
| `externalSource` | Short Text | **USER INPUT** | Yes | - |
| `description` | Long Text | **USER INPUT** | No | - |
| `keyPoints` | JSON (Array of strings) | **USER INPUT** | No | `[]` |
| `contentSummary` | Rich Text | **USER INPUT** | No | - |
| `fileUrl` | URL | For uploaded PDFs | No | `null` |
| `videoUrl` | URL | For video resources | No | `null` |
| `linkedArticles` | JSON (Array) | Auto-updated by AI | No | `[]` |
| `trustScore` | Number (0-100) | **USER INPUT** | Yes | 100 |
| `isActive` | Toggle | **USER CONTROL** | Yes | `true` |
| `tags` | Multi-Select (Free Tags) | **USER INPUT** | No | `[]` |

**Derivative columns (auto-calculated):** `addedToKB`, `articleCount`, `categoryLabel`

**Resource Type Options:**
- OFFICIAL_DOC
- ARTICLE
- VIDEO
- PDF
- API_REFERENCE
- WHITEPAPER
- CASE_STUDY

**Category Options:**
- api-reference
- compliance
- security
- integration
- automation
- verification
- development
- testing

**Example KB Resource:**

```javascript
{
  id: 'kb_meta_whatsapp_business_api_docs',
  title: 'WhatsApp Business Platform API Documentation',
  resourceType: 'OFFICIAL_DOC',
  category: 'api-reference',
  sourceUrl: 'https://developers.facebook.com/docs/whatsapp',
  externalSource: 'Meta Developers',
  description: 'Official Meta documentation for WhatsApp Business API',
  keyPoints: [
    'Message templates',
    'Webhooks',
    'Send API',
    'Cloud API vs On-Premises'
  ],
  contentSummary: 'Comprehensive guide to WhatsApp Business API covering all endpoints, webhook events, and best practices...',
  fileUrl: null,
  videoUrl: null,
  linkedArticles: [], // Auto-populated by generateBlogWithKB
  trustScore: 100,
  isActive: true,
  tags: ['whatsapp', 'api', 'official']
}
```

---

## Rowy Setup Checklist

### Step 1: Connect Rowy to Firestore
- [ ] Sign in to Rowy
- [ ] Connect to `wabar-by-radoss` project
- [ ] Verify read/write permissions

### Step 2: Create `authors` Table
- [ ] Create table: `authors`
- [ ] Add 9 columns as specified above
- [ ] Configure derivative columns (`articleCount`, `publishedArticles`)
- [ ] Add existing author: Uchenna Innocent

### Step 3: Create `knowledge_base_resources` Table
- [ ] Create table: `knowledge_base_resources`
- [ ] Add 14 primary columns as specified
- [ ] Verify existing 11 Facebook KB resources appear
- [ ] (Optional) Add WhatsApp-specific KB resources

### Step 4: Create `blog_posts` Table
- [ ] Create table: `blog_posts`
- [ ] Add all 31 columns as specified
- [ ] Configure Connector field for `authorId` → `authors`
- [ ] Add derivative columns (slug, date, author fields)
- [ ] Verify existing 7 posts appear (all unpublished)

### Step 5: Add "Generate Blog with AI" Action
- [ ] Go to Rowy Extensions
- [ ] Add new Cloud Function action
- [ ] Name: "Generate Blog with AI"
- [ ] Function: `generateBlogWithKB`
- [ ] Add confirmation prompt
- [ ] Test with sample data

### Step 6: Test Workflow
- [ ] Create new blog post row
- [ ] Fill: title, excerpt, author (dropdown), category
- [ ] Click ✨ "Generate Blog with AI"
- [ ] Wait for function to complete
- [ ] Verify all fields auto-populate
- [ ] Check KB resources were linked
- [ ] Review generated content quality

---

## Common Issues & Solutions

### Issue: Derivative columns not updating
**Solution:** In Rowy, go to column settings → Re-evaluate all rows

### Issue: Author connector not showing authors
**Solution:** Ensure `authors` table exists and has `name` field as primary

### Issue: AI generation fails
**Solution:** 
1. Check Firebase Console → Functions → Logs
2. Verify OPENAI_API_KEY secret is set
3. Check if KB resources exist for selected category

### Issue: Generated content has no KB citations
**Solution:** Ensure KB resources exist with matching category

---

## Next Steps After Rowy Setup

1. **Populate KB:** Add 5-10 WhatsApp-specific KB resources
2. **Test AI Generation:** Create 1 test blog post via Rowy
3. **Update Frontend:** Ensure `Blog.tsx` displays social icons and "Sources Used"
4. **Train Team:** Document workflow for content creators
5. **Set Permissions:** Restrict who can publish posts

---

## Support

**Rowy Docs:** https://docs.rowy.io/
**Firebase Functions:** https://firebase.google.com/docs/functions
**Contact:** Check Rowy Slack for help with table setup
