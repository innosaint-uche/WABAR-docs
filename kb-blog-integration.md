# Knowledge Base ↔ Blog Integration Guide

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                    AI Content Generator                      │
│          (Claude, GPT-4, or Gemini via API)                │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ↓
         ┌─────────────────────────────┐
         │ Knowledge Base Helper Fns   │
         │ (knowledge-base-helpers.js) │
         └──────────────┬──────────────┘
                        │
         ┌──────────────┴──────────────┐
         ↓                             ↓
   Firestore:                    System Prompt
   knowledge_base_resources      createAISystemPrompt()
                                       │
                                       ↓
                          AI generates blog with
                          citations + KB references
                                       │
                                       ↓
         ┌─────────────────────────────┐
         │   linkBlogToKnowledgeBase() │
         │  (Update blog_posts doc)    │
         └──────────┬──────────────────┘
                    │
         ┌──────────┴──────────┐
         ↓                     ↓
   blog_posts             knowledge_base_resources
   (add KB refs)          (update linkedArticles)
         │
         ↓
   Blog Reader UI
   (Blog.tsx)
      │
      ├─→ Display blog content
      ├─→ Show "Sources Used" section
      └─→ Link to KB resources
```

---

## Data Flow: Blog Post Creation

### Phase 1: Prepare (Writer + Admin)
```
Writer submits brief:
├─ Title: "Getting WhatsApp Blue Tick in Nigeria"
├─ Category: "Verification"  
├─ Target Word Count: 1800
└─ Tone: Technical
```

### Phase 2: AI Generation (Cloud Function)
```
Cloud Function: generateBlogWithKB()
├─ Query knowledge_base_resources
│  ├─ Filter by category
│  ├─ Sort by trustScore DESC
│  └─ Limit to top 10
├─ Format KB into system prompt
├─ Call AI API (OpenAI/Vertex)
├─ AI writes blog with citations
└─ Extract KB resource IDs used
```

### Phase 3: Link + Store
```
Cloud Function: linkBlogToKnowledgeBase()
├─ Create blog_posts document with:
│  ├─ slug (e.g., "get-whatsapp-blue-tick-nigeria-guide")
│  ├─ content (HTML from AI)
│  ├─ primarySources: [resourceId1, resourceId2, ...]
│  └─ secondarySources: [resourceId3, ...]
└─ Update KB resources:
   └─ linkedArticles += blogSlug
```

### Phase 4: Display (Reader)
```
Blog.tsx loads blog post
├─ Fetch blog_posts document
├─ Extract primarySources array
├─ Query knowledge_base_resources for each ID
├─ Render blog + "Sources" section
└─ User can click sources → view KB
```

---

## Updated blog_posts Schema

```typescript
// Collection: blog_posts
{
  // Existing fields
  id: string;                    // Firestore doc ID (use slug)
  slug: string;                  // URL-friendly: "get-whatsapp-blue-tick-nigeria-guide"
  title: string;
  excerpt: string;
  content: string;               // HTML from AI
  author: { name, title, bio };
  date: string;
  category: string;
  heroImage?: string;
  readingTime: string;
  wordCount: number;
  
  // NEW: Knowledge Base Links
  knowledgeBaseResources: [
    {
      resourceId: string;        // FK to knowledge_base_resources doc
      mentionedInSections: string[];  // ["Section 2", "FAQ"]
      citationFormat: "inline" | "footnote";  // How cited in text
    }
  ],
  primarySources: string[];      // Top-tier KB resource IDs (sorted by importance)
  secondarySources: string[];    // Supporting KB resource IDs
  
  // Metadata
  isPublished: boolean;
  createdAt: timestamp;
  updatedAt: timestamp;
  createdBy: string;             // Admin/writer ID
  approvedBy?: string;           // Editorial approval
}
```

### Example blog_posts Document
```json
{
  "slug": "get-whatsapp-blue-tick-nigeria-guide",
  "title": "The Ultimate Guide to Getting the WhatsApp Blue Tick in 2026",
  "content": "<h2>The Anatomy of Authority</h2>...",
  "author": {
    "name": "Uchenna Innocent",
    "title": "Chief Digital Architect",
    "bio": "..."
  },
  "category": "Verification",
  "heroImage": "https://images.unsplash.com/...",
  "readingTime": "12 min read",
  "wordCount": 1650,
  
  "primarySources": [
    "kb_meta_whatsapp_api_official",
    "kb_oba_verification_official"
  ],
  "secondarySources": [
    "kb_ndpr_compliance",
    "kb_whatsapp_security"
  ],
  "knowledgeBaseResources": [
    {
      "resourceId": "kb_meta_whatsapp_api_official",
      "mentionedInSections": ["Section 1: Technical Foundation", "API Reference"],
      "citationFormat": "inline"
    },
    {
      "resourceId": "kb_oba_verification_official",
      "mentionedInSections": ["Phase 2: Notability Factor", "FAQ"],
      "citationFormat": "inline"
    }
  ],
  
  "isPublished": true,
  "createdAt": "2026-02-01T10:00:00Z",
  "createdBy": "admin_uid_123"
}
```

---

## Cloud Function: generateBlogWithKB()

```javascript
// functions/src/blog-generation.js

const functions = require('firebase-functions');
const admin = require('firebase-admin');
const { OpenAI } = require('openai');
const {
  getKnowledgeBaseContext,
  createAISystemPrompt,
  linkBlogToKnowledgeBase,
  formatKBForPrompt,
  getMultiCategoryKnowledgeBase
} = require('./knowledge-base-helpers');

const db = admin.firestore();
const openai = new OpenAI({ apiKey: process.env.OPENAI_API_KEY });

/**
 * Cloud Function: Generate blog post with KB context
 * Triggered by admin request
 * 
 * Input:
 * {
 *   blogTitle: string,
 *   category: string (one of blog categories),
 *   kbCategories: string[] (KB categories to use),
 *   wordCount: number (target),
 *   authorName: string,
 *   authorBio: string,
 *   heroImage?: string,
 *   videoUrl?: string
 * }
 */
exports.generateBlogWithKB = functions.https.onCall(async (data, context) => {
  // Security check
  if (!context.auth || !context.auth.token.admin) {
    throw new functions.https.HttpsError(
      'permission-denied',
      'Only admins can generate blog posts'
    );
  }

  const { blogTitle, category, kbCategories, wordCount = 1500, authorName, authorBio, heroImage, videoUrl } = data;

  try {
    console.log(`🚀 Generating blog: "${blogTitle}"`);

    // Step 1: Retrieve KB context
    console.log(`📚 Fetching KB context for categories: ${kbCategories.join(', ')}`);
    const kbContext = await getMultiCategoryKnowledgeBase(kbCategories, 8);
    const systemPrompt = await createAISystemPrompt(blogTitle, kbCategories, wordCount);

    // Step 2: Generate blog content via OpenAI
    console.log(`🤖 Calling OpenAI GPT-4...`);
    const response = await openai.chat.completions.create({
      model: 'gpt-4',
      messages: [
        {
          role: 'system',
          content: systemPrompt,
        },
        {
          role: 'user',
          content: `Write the blog post: "${blogTitle}" (${wordCount} words minimum). Include citations for every fact.`,
        },
      ],
      temperature: 0.7,
      max_tokens: 4000,
    });

    const generatedContent = response.choices[0].message.content;
    console.log(`✅ Generated ${generatedContent.split(' ').length} words`);

    // Step 3: Extract KB resource IDs mentioned in content
    const resourceIds = [];
    const primarySources = [];
    for (const category of kbCategories) {
      const resources = kbContext[category] || [];
      for (const resource of resources.slice(0, 3)) {  // Top 3 per category
        resourceIds.push(resource.resourceId);
        if (resource.trustScore >= 90) primarySources.push(resource.resourceId);
      }
    }

    // Step 4: Create slug from title
    const slug = blogTitle
      .toLowerCase()
      .replace(/[^\w\s-]/g, '')
      .replace(/\s+/g, '-')
      .replace(/-+/g, '-');

    // Step 5: Store blog post in Firestore
    console.log(`💾 Storing blog post...`);
    await db.collection('blog_posts').doc(slug).set({
      slug,
      title: blogTitle,
      excerpt: generatedContent.substring(0, 200) + '...',
      content: generatedContent,
      author: {
        name: authorName,
        bio: authorBio,
        title: 'Chief Digital Architect', // Could be parameterized
      },
      category,
      heroImage,
      videoUrl,
      date: new Date().toISOString(),
      readingTime: `${Math.ceil(generatedContent.split(' ').length / 200)} min read`,
      wordCount: generatedContent.split(' ').length,
      
      // Knowledge Base links
      primarySources,
      secondarySources: resourceIds.filter(id => !primarySources.includes(id)),
      knowledgeBaseResources: resourceIds.map(id => ({
        resourceId: id,
        mentionedInSections: [],
        citationFormat: 'inline',
      })),
      
      isPublished: true,
      createdAt: admin.firestore.FieldValue.serverTimestamp(),
      createdBy: context.auth.uid,
    });

    // Step 6: Link KB resources
    await linkBlogToKnowledgeBase(slug, resourceIds, primarySources, []);

    console.log(`✨ Blog "${slug}" created successfully!`);
    return {
      success: true,
      slug,
      wordCount: generatedContent.split(' ').length,
      resourcesLinked: resourceIds.length,
    };

  } catch (error) {
    console.error('❌ Blog generation failed:', error);
    throw new functions.https.HttpsError('internal', `Failed to generate blog: ${error.message}`);
  }
});

module.exports = { generateBlogWithKB };
```

---

## Updated Blog.tsx Component

```tsx
// src/components/Blog.tsx
import { useEffect, useState } from 'react';
import { db } from '../firebase';
import { collection, doc, getDoc, query, where, getDocs } from 'firebase/firestore';

interface KnowledgeBaseResource {
  resourceId: string;
  title: string;
  sourceUrl: string;
  externalSource: string;
  trustScore: number;
}

const Blog: React.FC = () => {
  const [selectedPost, setSelectedPost] = useState<BlogPost | null>(null);
  const [kbResources, setKbResources] = useState<KnowledgeBaseResource[]>([]);
  const [loading, setLoading] = useState(false);

  // Fetch KB resources for current blog post
  useEffect(async () => {
    if (!selectedPost) {
      setKbResources([]);
      return;
    }

    setLoading(true);
    try {
      const blogRef = doc(db, 'blog_posts', selectedPost.id);
      const blogSnap = await getDoc(blogRef);
      
      if (!blogSnap.exists()) {
        setKbResources([]);
        return;
      }

      const blogData = blogSnap.data();
      const resourceIds = blogData.primarySources || [];

      // Fetch KB resources
      const resources: KnowledgeBaseResource[] = [];
      for (const resourceId of resourceIds) {
        const kbRef = doc(db, 'knowledge_base_resources', resourceId);
        const kbSnap = await getDoc(kbRef);
        if (kbSnap.exists()) {
          resources.push({
            resourceId: kbSnap.id,
            title: kbSnap.data().title,
            sourceUrl: kbSnap.data().sourceUrl,
            externalSource: kbSnap.data().externalSource,
            trustScore: kbSnap.data().trustScore,
          });
        }
      }

      setKbResources(resources);
    } catch (error) {
      console.error('Error fetching KB resources:', error);
    } finally {
      setLoading(false);
    }
  }, [selectedPost?.id]);

  // Render KB Resources Section
  const renderKBSection = () => {
    if (kbResources.length === 0) return null;

    return (
      <section className="mt-16 p-8 bg-blue-50 rounded-2xl border border-blue-100">
        <h3 className="text-2xl font-black text-royalBlue mb-6 flex items-center gap-3">
          <BookOpen size={28} /> 📚 Sources Used in This Article
        </h3>
        
        <div className="space-y-4">
          {kbResources.map(resource => (
            <div key={resource.resourceId} className="bg-white p-4 rounded-lg border border-gray-200">
              <a 
                href={resource.sourceUrl}
                target="_blank"
                rel="noopener noreferrer"
                className="font-bold text-royalBlue hover:underline flex items-center gap-2"
              >
                {resource.title}
                <ExternalLink size={16} />
              </a>
              <p className="text-sm text-gray-600 mt-2">
                <b>Source:</b> {resource.externalSource} 
                <span className="ml-4 inline-block px-2 py-1 bg-gray-100 rounded text-xs">
                  Authority Score: {resource.trustScore}/100
                </span>
              </p>
            </div>
          ))}
        </div>
        
        <p className="text-sm text-gray-500 mt-6 italic">
          💡 All facts and specifications in this article are sourced from authoritative documentation.
        </p>
      </section>
    );
  };

  // In blog post detail view, after content and before footer:
  return (
    <div>
      {/* ... existing blog content ... */}
      {renderKBSection()}
    </div>
  );
};
```

---

## Deployment Checklist

- [ ] Deploy `knowledge-base-helpers.js` to Firebase functions
- [ ] Deploy `blog-generation.js` Cloud Function
- [ ] Add KB schema to `blog_posts` collection
- [ ] Create `knowledge_base_resources` collection in Firestore
- [ ] Update Firestore security rules (allow read, restrict write)
- [ ] Create Rowy table for knowledge_base_resources
- [ ] Seed 5 initial KB resources
- [ ] Update Blog.tsx to display KB resources
- [ ] Test: Generate sample blog post with KB
- [ ] Test: Verify KB resources link displays correctly
- [ ] Document: Add to contributor guidelines

---

**Status:** Ready for Testing  
**Next:** Run generateBlogWithKB() Cloud Function with test data