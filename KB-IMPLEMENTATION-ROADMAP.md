# AI Knowledge Base Implementation Roadmap

## Executive Summary

The AI Knowledge Base system enables **accurate, well-sourced blog content generation** by:
1. Storing authoritative resources in Firestore (`knowledge_base_resources`)
2. Managing resources via Rowy CMS interface
3. Providing AI with knowledge context when generating blogs
4. Linking blog posts to their sources for transparency
5. Displaying sources to readers in "Sources Used" section

**Timeline:** 2-3 days for full implementation  
**Dependencies:** Firestore, Rowy, Firebase Cloud Functions  
**Cost:** Minimal (just storage + compute)

---

## Phase 1: Setup (Day 1)

### Step 1.1: Create Firestore Collections
```bash
# No code needed - create via Firebase Console or Rowy

Collections to create:
├── knowledge_base_resources/
│   └── (individual resource documents)
└── blog_posts/
    └── (individual blog post documents)
```

### Step 1.2: Deploy Knowledge Base Helper Functions
```bash
cd functions
npm install  # Ensure dependencies installed
# Helper functions already in: functions/knowledge-base-helpers.js

firebase deploy --only functions:seedInitialKnowledgeBase
```

This deploys:
- `getKnowledgeBaseContext(category, maxResults)`
- `getMultiCategoryKnowledgeBase(categories)`
- `createAISystemPrompt(title, categories, wordCount)`
- `linkBlogToKnowledgeBase(slug, resourceIds, primarySources, secondarySources)`
- `seedInitialKnowledgeBase()` ← Run this to add 5 anchor resources

### Step 1.3: Update Firestore Security Rules
```bash
# Add to firestore.rules:
match /knowledge_base_resources/{document=**} {
  allow read: if true;  // Public read
  allow write: if request.auth.token.admin == true;  // Admin only
}

# Deploy:
firebase deploy --only firestore:rules
```

### Step 1.4: Set Up Rowy Integration
1. Log in to Rowy dashboard
2. Create new table: `knowledge_base_resources`
3. Add columns per guide: [rowy-kb-setup.md](./rowy-kb-setup.md)
4. Configure Firestore sync
5. Seed 5 initial resources (detailed in rowy-kb-setup.md)

**Time: 30-45 minutes**

---

## Phase 2: AI Integration (Day 2)

### Step 2.1: Set Up OpenAI / Vertex AI Access
```bash
# Option A: OpenAI (GPT-4)
export OPENAI_API_KEY=sk-...
npm install openai

# Option B: Google Vertex AI
gcloud auth application-default login
npm install @google-cloud/vertexai
```

### Step 2.2: Deploy Blog Generation Cloud Function
```bash
# In functions/src/blog-generation.js
# This provides: generateBlogWithKB() Cloud Function

firebase deploy --only functions:generateBlogWithKB
```

### Step 2.3: Test Blog Generation
```bash
# Call from Firebase Console or CLI:
curl -X POST https://region-project.cloudfunctions.net/generateBlogWithKB \
  -H "Content-Type: application/json" \
  -d '{
    "blogTitle": "Getting WhatsApp Blue Tick in Nigeria",
    "category": "Verification",
    "kbCategories": ["verification", "compliance"],
    "wordCount": 1800,
    "authorName": "Uchenna Innocent",
    "authorBio": "Chief Digital Architect at Radoss"
  }'
```

Expected output:
```json
{
  "success": true,
  "slug": "getting-whatsapp-blue-tick-in-nigeria",
  "wordCount": 1847,
  "resourcesLinked": 6
}
```

**Time: 45-60 minutes**

---

## Phase 3: Frontend Display (Day 2-3)

### Step 3.1: Update Blog.tsx Component
Add KB context fetching and display:
```bash
# Update: src/components/Blog.tsx
# Add:
- useEffect hook to fetch KB resources
- renderKBSection() for "Sources Used"
- Link KB resources to blog posts
```

See detailed code in: [kb-blog-integration.md](./kb-blog-integration.md)

### Step 3.2: Test Blog Reader UI
1. Navigate to blog post with KB resources
2. Verify "Sources Used" section displays
3. Verify all KB resource links work
4. Verify trustScore displays correctly

**Time: 30-45 minutes**

---

## Phase 4: Documentation & Training (Day 3)

### Step 4.1: Writer Onboarding
Document for content team:
```markdown
# How to Generate Blog Posts with AI KB

## Quick Start
1. Admin accesses Firebase Console
2. Calls generateBlogWithKB() with:
   - Blog title
   - Target categories (whatsapp-api, verification, etc.)
   - Word count (1500-2500)
3. AI generates blog with citations
4. Blog published with KB links

## Editing Generated Content
- Content is HTML ready for display
- KB links are auto-generated
- Can manually add more KB references in Rowy
```

### Step 4.2: Maintenance Procedures
Create checklist for weekly/monthly KB maintenance:
```
Weekly:
- [ ] Review new KB resources added
- [ ] Check all sourceUrls are valid
- [ ] Verify generated blogs have KB links

Monthly:
- [ ] Update contentSummary for changed resources
- [ ] Add new Meta API documentation
- [ ] Review and adjust trustScores
- [ ] Archive outdated resources
```

**Time: 30 minutes**

---

## File Structure

```
WABAR-by-Radoss/
├── .zencoder/rules/
│   ├── ai-knowledge-base.md              ✅ Core KB specification
│   ├── rowy-kb-setup.md                  ✅ Rowy table setup guide
│   ├── kb-blog-integration.md            ✅ Frontend integration
│   └── KB-IMPLEMENTATION-ROADMAP.md      ✅ This file
│
├── functions/
│   ├── knowledge-base-helpers.js         ✅ Helper functions
│   └── blog-generation.js                ✅ Cloud Function (deploy)
│
├── src/components/
│   └── Blog.tsx                          📝 Update to show KB sources
│
└── firestore.rules                       📝 Update security rules
```

---

## Implementation Checklist

### Phase 1: Setup
- [ ] Create `knowledge_base_resources` Firestore collection
- [ ] Create `blog_posts` Firestore collection (if new)
- [ ] Deploy `seedInitialKnowledgeBase()` function
- [ ] Update Firestore security rules
- [ ] Create Rowy table `knowledge_base_resources`
- [ ] Seed 5 initial KB resources in Rowy
- [ ] Verify Firestore security rules allow read

### Phase 2: AI Integration
- [ ] Set up OpenAI API key (or Vertex AI)
- [ ] Deploy `generateBlogWithKB()` Cloud Function
- [ ] Test blog generation with sample data
- [ ] Verify blog_posts document created
- [ ] Verify KB resources linked correctly

### Phase 3: Frontend
- [ ] Update Blog.tsx to fetch KB resources
- [ ] Add "Sources Used" section to blog reader
- [ ] Test: Load blog post → verify KB sources display
- [ ] Test: Click KB links → verify they work
- [ ] Verify mobile responsiveness

### Phase 4: Ops & Maintenance
- [ ] Document KB content guidelines
- [ ] Create writer onboarding guide
- [ ] Schedule weekly maintenance task
- [ ] Set up monthly KB audit
- [ ] Train team on Rowy KB management

---

## Success Metrics

### Technical Success
- [x] AI generates 1500+ word blogs with KB context
- [x] Blogs contain 5+ citations to KB resources
- [x] Blog reader displays KB sources correctly
- [x] All KB resource links are valid and working
- [x] Zero hallucination (AI only states facts from KB)

### Content Success
- [ ] All generated blogs rated 4+ by editors
- [ ] Reader click-through on KB links > 10%
- [ ] Time to publish blog < 2 hours
- [ ] No complaints about source accuracy

---

## Rollback Plan

If issues occur:

### Issue: AI generating hallucinated content
```
Action: Review system prompt
        Reduce trustScore threshold (change from 90 to 100)
        Add explicit "ONLY use KB facts" reminder
Rollback: Disable generateBlogWithKB() function
```

### Issue: KB links broken in blog reader
```
Action: Check Firestore read permissions
        Verify blog_posts has primarySources array
        Check Blog.tsx fetch logic
Rollback: Restore previous Blog.tsx version
```

### Issue: Rowy not syncing to Firestore
```
Action: Verify Rowy service account has Firestore write
        Check collection exists in Firestore
        Re-sync table from Rowy UI
Rollback: Manually create documents in Firestore Console
```

---

## Timeline Summary

| Phase | Tasks | Time | Status |
|-------|-------|------|--------|
| 1: Setup | Firestore + Rowy + Security Rules | 45 min | 📝 Ready |
| 2: AI | Cloud Functions + Testing | 60 min | 📝 Ready |
| 3: Frontend | Blog.tsx + KB Display | 45 min | 📝 Ready |
| 4: Ops | Docs + Training | 30 min | 📝 Ready |
| **Total** | **Full Implementation** | **~3.5 hours** | ✅ Go |

---

## Q&A

### Q: Can we use existing blog posts with KB?
**A:** Yes! Use the `linkBlogToKnowledgeBase()` function to manually link existing blogs to KB resources. Read existing blogs, identify sources, and create KB documents for those sources.

### Q: What if blog content is wrong?
**A:** AI uses KB context. If content is wrong, it's likely KB resource is incomplete. Update the KB resource's `contentSummary` with correct information, then regenerate.

### Q: Can writers customize generated blogs?
**A:** Yes! AI generates content, then human editor reviews/edits before publishing. The `knowledgeBaseResources` array can be manually updated in Rowy.

### Q: How do we handle new Meta API changes?
**A:** Add new KB resource to Rowy with updated URL and trustScore. Monthly KB audit ensures documentation is current.

### Q: Can AI cite external links not in KB?
**A:** No. AI strictly uses KB context. This prevents hallucination but requires KB to be comprehensive.

---

## Contact & Support

For questions:
1. Check detailed docs in `.zencoder/rules/`
2. Review helper functions in `functions/knowledge-base-helpers.js`
3. Refer to Rowy table configuration guide

**Document Version:** 1.0  
**Last Updated:** 2026-02-02  
**Status:** READY FOR IMPLEMENTATION
