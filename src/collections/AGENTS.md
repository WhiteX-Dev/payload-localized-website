# Collections Guide - AGENTS.md

> **Data Models & CMS Configuration**
> This guide helps agents understand and work with Payload CMS collections (data models).

## Overview

Collections are Payload CMS data models that define content types. This project has 5 main collections:

| Collection | Purpose | Key Features |
|------------|---------|--------------|
| **Pages** | Static pages with layout builder | Hero variants, blocks, SEO, drafts |
| **Posts** | Blog posts with categories | Authors, categories, rich text, SEO |
| **Users** | Authentication & authorship | Login credentials, roles |
| **Categories** | Nested post categorization | Hierarchical structure (nested-docs) |
| **Media** | Image/video uploads | Multiple sizes, focal point, alt text |

---

## Collection Structure

### Basic Collection Anatomy

```typescript
import type { CollectionConfig } from 'payload'

export const CollectionName: CollectionConfig<'collection-slug'> = {
  slug: 'collection-slug',           // URL slug for API
  access: { ... },                   // Access control rules
  fields: [ ... ],                   // Field definitions
  hooks: { ... },                    // Lifecycle hooks
  admin: { ... },                    // Admin panel config
  versions: { ... },                 // Versioning/drafts
}
```

---

## Key Collections

### 1. Pages Collection
**File:** `src/collections/Pages/index.ts`

**Purpose:** Content pages with flexible layout builder

**Features:**
- Hero section (HighImpact, MediumImpact, LowImpact)
- Layout builder with reusable blocks:
  - CallToAction
  - Content (rich text)
  - MediaBlock
  - Archive (post listings)
  - FormBlock
- SEO fields (meta title, description, image)
- Draft/publish workflow
- Scheduled publishing
- Live preview
- Localized content (title, slug, content)

**Key Fields:**
```typescript
{
  title: text (localized, required)
  hero: group (type, richText, media, links)
  layout: blocks[] (CallToAction, Content, MediaBlock, Archive, FormBlock)
  meta: group (SEO fields)
  publishedAt: date
  slug: text (auto-generated, localized)
}
```

**Access Control:**
- Create/Update/Delete: Authenticated users only
- Read: Published content OR authenticated users

**Hooks:**
- `afterChange`: Revalidates Next.js cache for the page
- `beforeChange`: Auto-populates `publishedAt` on publish
- `afterDelete`: Revalidates cache on deletion

---

### 2. Posts Collection
**File:** `src/collections/Posts/index.ts`

**Purpose:** Blog posts with categories and authors

**Features:**
- Rich text content with Lexical editor
- Inline blocks (Banner, Code, MediaBlock)
- Author relationships (multiple authors)
- Category relationships (multiple categories)
- Related posts suggestions
- Hero image
- SEO fields
- Draft/publish workflow
- Live preview
- Localized content

**Key Fields:**
```typescript
{
  title: text (localized, required)
  heroImage: upload (relation to media, localized)
  content: richText (Lexical editor, localized)
    - Supports inline blocks: Banner, Code, MediaBlock
  categories: relationship[] (to categories, localized)
  relatedPosts: relationship[] (to posts)
  authors: relationship[] (to users)
  populatedAuthors: array (read-only, auto-populated)
  meta: group (SEO fields)
  publishedAt: date (auto-populated on publish)
  slug: text (auto-generated, localized)
}
```

**Lexical Editor Features:**
- Headings (h1-h4)
- Inline blocks (Banner, Code, MediaBlock) - all localized
- Fixed toolbar
- Inline toolbar
- Horizontal rules

**Hooks:**
- `afterChange`: Revalidates post page cache
- `afterRead`: Populates author details
- `afterDelete`: Revalidates cache on deletion

---

### 3. Users Collection
**File:** `src/collections/Users.ts`

**Purpose:** Authentication and author management

**Features:**
- Email/password authentication
- Name field for author attribution
- Admin panel access

**Key Fields:**
```typescript
{
  name: text
  email: email (unique, required)
  password: password (required)
  roles: select[] (admin, user)
}
```

**Access Control:**
- Create: Anyone (for registration)
- Read/Update: Self or admin
- Delete: Admin only

---

### 4. Categories Collection
**File:** `src/collections/Categories.ts`

**Purpose:** Hierarchical categorization for posts

**Features:**
- Nested structure (using `@payloadcms/plugin-nested-docs`)
- Parent-child relationships
- Breadcrumb navigation

**Key Fields:**
```typescript
{
  title: text (required)
  parent: relationship (to categories)
  breadcrumbs: array (auto-generated)
}
```

**Plugin:** Nested Docs Plugin
- Enables hierarchical structure
- Auto-generates breadcrumbs
- Supports infinite nesting levels

---

### 5. Media Collection
**File:** `src/collections/Media.ts`

**Purpose:** Image and video upload management

**Features:**
- Multiple image sizes (thumbnail, small, medium, large, xlarge, og)
- Focal point selection
- Alt text for accessibility
- Rich text captions
- Public access for reading

**Image Sizes:**
- `thumbnail`: 300px
- `square`: 500x500px
- `small`: 600px
- `medium`: 900px
- `large`: 1400px
- `xlarge`: 1920px
- `og`: 1200x630px (for social sharing)

**Storage:** `public/media/` directory

**Access Control:**
- Create/Update/Delete: Authenticated users
- Read: Public (anyone)

---

## Working with Collections

### Adding a New Collection

1. **Create collection file:**
   ```bash
   # For simple collection
   touch src/collections/NewCollection.ts

   # For complex collection with hooks/components
   mkdir src/collections/NewCollection
   touch src/collections/NewCollection/index.ts
   touch src/collections/NewCollection/hooks/hookName.ts
   ```

2. **Define collection structure:**
   ```typescript
   import type { CollectionConfig } from 'payload'
   import { authenticated } from '../access/authenticated'

   export const NewCollection: CollectionConfig = {
     slug: 'new-collection',
     access: {
       create: authenticated,
       read: () => true,
       update: authenticated,
       delete: authenticated,
     },
     fields: [
       {
         name: 'title',
         type: 'text',
         required: true,
         localized: true, // Enable localization
       },
       // Add more fields...
     ],
   }
   ```

3. **Register in payload.config.ts:**
   ```typescript
   import { NewCollection } from './collections/NewCollection'

   export default buildConfig({
     collections: [
       Pages,
       Posts,
       Media,
       Categories,
       Users,
       NewCollection, // Add here
     ],
     // ...
   })
   ```

4. **Generate TypeScript types:**
   ```bash
   pnpm generate:types
   ```

---

### Adding Localization to Fields

To make a field translatable across languages:

```typescript
{
  name: 'fieldName',
  type: 'text', // or any field type
  localized: true, // ← Enable localization
}
```

**Supported locales:** `en`, `ro`, `hu` (configured in `payload.config.ts`)

**Localized field types:**
- `text`, `textarea`, `richText`
- `upload` (for localized media)
- `relationship` (for localized relations)
- Block fields (inside blocks)

---

### Access Control Patterns

**Pre-built access functions** (located in `/src/access/`):

1. **`authenticated`** - Requires login
   ```typescript
   import { authenticated } from '../access/authenticated'

   access: {
     create: authenticated,
     update: authenticated,
     delete: authenticated,
   }
   ```

2. **`authenticatedOrPublished`** - Public if published, otherwise requires login
   ```typescript
   import { authenticatedOrPublished } from '../access/authenticatedOrPublished'

   access: {
     read: authenticatedOrPublished,
   }
   ```

3. **`anyone`** - Public access
   ```typescript
   import { anyone } from '../access/anyone'

   access: {
     read: anyone,
   }
   ```

4. **Custom access function:**
   ```typescript
   access: {
     read: ({ req: { user } }) => {
       if (user?.role === 'admin') return true
       return { owner: { equals: user?.id } }
     }
   }
   ```

---

### Using Hooks

**Common hook types:**

1. **`beforeChange`** - Modify data before saving
   ```typescript
   hooks: {
     beforeChange: [
       ({ data, operation }) => {
         if (operation === 'create') {
           data.createdBy = req.user.id
         }
         return data
       }
     ]
   }
   ```

2. **`afterChange`** - Trigger actions after saving (e.g., cache revalidation)
   ```typescript
   hooks: {
     afterChange: [revalidatePage]
   }
   ```

3. **`afterRead`** - Transform data when reading
   ```typescript
   hooks: {
     afterRead: [populateAuthors]
   }
   ```

4. **`afterDelete`** - Cleanup after deletion
   ```typescript
   hooks: {
     afterDelete: [revalidateDelete]
   }
   ```

**Hook files location:** `src/collections/[CollectionName]/hooks/`

---

### SEO Fields Integration

The `@payloadcms/plugin-seo` provides pre-built SEO fields:

```typescript
import {
  MetaDescriptionField,
  MetaImageField,
  MetaTitleField,
  OverviewField,
  PreviewField,
} from '@payloadcms/plugin-seo/fields'

fields: [
  {
    name: 'meta',
    label: 'SEO',
    fields: [
      OverviewField({
        titlePath: 'meta.title',
        descriptionPath: 'meta.description',
        imagePath: 'meta.image',
      }),
      MetaTitleField({ hasGenerateFn: true }),
      MetaImageField({ relationTo: 'media' }),
      MetaDescriptionField({}),
      PreviewField({
        hasGenerateFn: true,
        titlePath: 'meta.title',
        descriptionPath: 'meta.description',
      }),
    ],
  }
]
```

**Features:**
- Auto-generates meta title from page title
- Social media preview
- Image optimization for og:image
- Character count validation

---

### Versioning & Drafts

Enable draft/publish workflow:

```typescript
versions: {
  drafts: {
    autosave: {
      interval: 100, // ms between autosaves
    },
    schedulePublish: true, // Allow scheduling
  },
  maxPerDoc: 50, // Max version history
}
```

**Status values:**
- `draft` - Not published
- `published` - Live content

**Scheduled publishing:**
- Set `publishedAt` date in the future
- Payload automatically publishes at that time

---

### Live Preview

Enable live preview for real-time content editing:

```typescript
admin: {
  livePreview: {
    url: ({ data, req }) => {
      const path = generatePreviewPath({
        slug: typeof data?.slug === 'string' ? data.slug : '',
        collection: 'pages',
        req,
      })
      return path
    },
  },
}
```

**Preview endpoint:** Next.js preview mode in `src/app/(frontend)/next/preview/route.ts`

---

## Common Tasks

### Task: Add a new field to existing collection

1. **Edit collection file** (e.g., `src/collections/Posts/index.ts`):
   ```typescript
   fields: [
     // Existing fields...
     {
       name: 'newField',
       type: 'text',
       required: false,
       localized: true, // If translatable
     },
   ]
   ```

2. **Generate types:**
   ```bash
   pnpm generate:types
   ```

3. **Update frontend components** to use the new field

---

### Task: Add a relationship field

```typescript
{
  name: 'relatedItems',
  type: 'relationship',
  relationTo: 'other-collection', // Collection slug
  hasMany: true, // Multiple relations
  localized: true, // If relation varies by locale
  filterOptions: ({ id }) => {
    // Exclude current document
    return { id: { not_in: [id] } }
  },
}
```

---

### Task: Add a custom validation

```typescript
{
  name: 'email',
  type: 'email',
  required: true,
  validate: (value) => {
    if (!value.includes('@company.com')) {
      return 'Must use company email'
    }
    return true
  }
}
```

---

### Task: Add a conditional field

```typescript
{
  name: 'showAuthor',
  type: 'checkbox',
  defaultValue: true,
},
{
  name: 'authorName',
  type: 'text',
  admin: {
    condition: (data) => data.showAuthor === true,
  },
}
```

---

## TypeScript Types

After running `pnpm generate:types`, use generated types:

```typescript
import type { Post, Page, Media } from '@/payload-types'

// In your frontend components
const post: Post = await fetchPost()
const page: Page = await fetchPage()
```

**Type location:** `src/payload-types.ts` (auto-generated, do not edit manually)

---

## Testing Collections

1. **Start dev server:**
   ```bash
   pnpm dev
   ```

2. **Access admin panel:**
   - URL: `http://localhost:3000/admin`
   - Create/edit/delete entries
   - Test localization by switching languages

3. **Test API endpoints:**
   ```bash
   # Get all posts
   GET http://localhost:3000/api/posts

   # Get single post
   GET http://localhost:3000/api/posts/:id

   # Create post (requires auth)
   POST http://localhost:3000/api/posts
   ```

4. **Check type generation:**
   ```bash
   pnpm generate:types
   # Check src/payload-types.ts for new types
   ```

---

## Best Practices

✅ **Do:**
- Always add `localized: true` to translatable content fields
- Use pre-built access control functions
- Add SEO fields to public-facing collections
- Enable drafts for content collections (Pages, Posts)
- Use relationships for connected data
- Run `pnpm generate:types` after schema changes
- Add hooks for cache revalidation (Next.js)
- Use `slugField` helper for auto-slug generation

❌ **Don't:**
- Edit `payload-types.ts` manually
- Skip type generation after schema changes
- Use overly complex access control (prefer simple functions)
- Forget to revalidate cache in `afterChange` hooks
- Add unnecessary fields (keep it lean)

---

## Related Files

- **Access Control:** `/src/access/` - Reusable access functions
- **Fields:** `/src/fields/` - Reusable field definitions (slug, lexical)
- **Hooks:** `/src/collections/[Collection]/hooks/` - Collection-specific hooks
- **Config:** `/src/payload.config.ts` - Main Payload configuration
- **Types:** `/src/payload-types.ts` - Generated TypeScript types

---

**Next:** See also `src/blocks/AGENTS.md` for layout builder blocks used in Pages collection.
