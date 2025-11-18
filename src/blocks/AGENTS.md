# Blocks Guide - AGENTS.md

> **Layout Builder Blocks**
> This guide helps agents understand and work with Payload CMS blocks for the layout builder.

## Overview

**Blocks** are reusable, structured content sections used in the Pages collection's layout builder. They allow editors to build pages by combining different content types (CTAs, content, media, forms, etc.) in any order.

**Architecture:**
- **Config file** (`config.ts`): Defines CMS fields and schema
- **Component file** (`Component.tsx`): React component for rendering
- **Renderer** (`RenderBlocks.tsx`): Maps block types to components

---

## Available Blocks

| Block | Slug | Purpose | Key Fields |
|-------|------|---------|------------|
| **CallToAction** | `cta` | Action-oriented section with buttons | Rich text, links (max 2) |
| **Content** | `content` | Rich text content with columns | Rich text (2-column support) |
| **MediaBlock** | `mediaBlock` | Images/videos with captions | Media upload, position, caption |
| **ArchiveBlock** | `archive` | Post/page listings | Relation type, categories, limit, pagination |
| **FormBlock** | `formBlock` | Form builder integration | Form relationship, enable intro/outro |

---

## Block Structure

### Anatomy of a Block

Each block consists of two main files:

```
/src/blocks/BlockName/
├── config.ts          # CMS schema definition
└── Component.tsx      # React rendering component
```

### 1. Config File (`config.ts`)

Defines the CMS structure:

```typescript
import type { Block } from 'payload'

export const BlockName: Block = {
  slug: 'blockSlug',                    // Unique identifier
  interfaceName: 'BlockNameBlock',      // TypeScript interface name
  fields: [                             // CMS fields
    {
      name: 'fieldName',
      type: 'text',
      required: true,
      localized: true,                  // Enable localization
    },
  ],
  labels: {                             // Admin panel labels
    plural: 'Block Names',
    singular: 'Block Name',
  },
}
```

### 2. Component File (`Component.tsx`)

Renders the block on the frontend:

```typescript
import React from 'react'
import type { BlockNameBlock } from '@/payload-types'

export const BlockName: React.FC<BlockNameBlock> = ({ fieldName }) => {
  return (
    <div className="container">
      <p>{fieldName}</p>
    </div>
  )
}
```

### 3. Registration in RenderBlocks

Add to `src/blocks/RenderBlocks.tsx`:

```typescript
import { BlockName } from '@/blocks/BlockName/Component'

const blockComponents = {
  // ... existing blocks
  blockSlug: BlockName,  // Match slug from config
}
```

---

## Detailed Block Reference

### 1. CallToAction Block

**File:** `src/blocks/CallToAction/`

**Purpose:** Action-focused section with rich text and up to 2 call-to-action links

**Config Fields:**
```typescript
{
  richText: richText (Lexical editor)
  links: array (max 2)
    - link: group (linkGroup field)
      - type: 'reference' | 'custom'
      - reference: relationship
      - url: text
      - label: text
      - appearance: 'default' | 'outline'
}
```

**Component Features:**
- Responsive flex layout (column on mobile, row on desktop)
- Card background with border
- Rich text on left, links on right
- Supports 2 link styles (default/outline)

**Usage Example:**
- Newsletter signup CTA
- Product feature highlight with "Learn More" button
- Download section with multiple links

---

### 2. Content Block

**File:** `src/blocks/Content/`

**Purpose:** Rich text content with optional 2-column layout

**Config Fields:**
```typescript
{
  columns: array (rich text fields)
    - richText: richText (Lexical editor)
    - enableLink: checkbox
    - link: group (linkGroup field)

  Features enabled:
  - Headings (h2-h6)
  - Lists (ordered/unordered)
  - Inline blocks: Banner, Code, MediaBlock
  - Links, indentation
  - Upload feature for inline images
}
```

**Component Features:**
- Single-column or 2-column layout
- Grid system for columns
- Each column can have a link at the bottom
- Responsive (stacks on mobile)

**Usage Example:**
- Article content
- Feature comparison (2 columns)
- Text-heavy pages with sections

---

### 3. MediaBlock Block

**File:** `src/blocks/MediaBlock/`

**Purpose:** Display images or videos with captions

**Config Fields:**
```typescript
{
  media: upload (relation to media collection)
  position: select ('default' | 'fullscreen')
  caption: richText (optional)
}
```

**Component Features:**
- Default position: Contained within layout
- Fullscreen position: Full viewport width
- Caption support with rich text
- Uses custom `<Media>` component for optimization

**Usage Example:**
- Hero images
- Product photos
- Screenshot galleries
- Video embeds

---

### 4. ArchiveBlock Block

**File:** `src/blocks/ArchiveBlock/`

**Purpose:** Display listings of posts or pages with filtering and pagination

**Config Fields:**
```typescript
{
  introContent: richText (optional intro text)
  populateBy: select ('collection' | 'selection')
  relationTo: select ('posts' | 'pages')

  // If populateBy === 'collection'
  categories: relationship[] (to categories)
  limit: number (default: 10)

  // If populateBy === 'selection'
  selectedDocs: relationship[] (to posts/pages)

  populatedDocs: relationship[] (read-only, populated by hook)
  populatedDocsTotal: number (read-only)
}
```

**Component Features:**
- Intro content section
- Grid layout for cards (3 columns on desktop)
- Pagination support
- Category filtering
- Uses `CollectionArchive` component

**Populate Modes:**
1. **Collection:** Auto-populate from collection (with category filter)
2. **Selection:** Manually select specific posts/pages

**Usage Example:**
- Blog post listing page
- Featured posts section
- Case studies archive
- Team member directory

---

### 5. FormBlock Block

**File:** `src/blocks/Form/`

**Purpose:** Embed forms created with the Form Builder plugin

**Config Fields:**
```typescript
{
  form: relationship (to forms collection)
  enableIntro: checkbox
  introContent: richText (shown if enableIntro)
  enableOutro: checkbox
  outroContent: richText (shown if enableOutro)
}
```

**Component Features:**
- Integrates with `@payloadcms/plugin-form-builder`
- Optional intro/outro content
- Form submission handling
- Validation and error display

**Usage Example:**
- Contact forms
- Newsletter signups
- Survey forms
- Lead generation forms

---

## Creating a New Block

### Step-by-Step Guide

**1. Create block directory:**
```bash
mkdir src/blocks/MyNewBlock
touch src/blocks/MyNewBlock/config.ts
touch src/blocks/MyNewBlock/Component.tsx
```

**2. Define config (`config.ts`):**
```typescript
import type { Block } from 'payload'
import { lexicalEditor } from '@payloadcms/richtext-lexical'

export const MyNewBlock: Block = {
  slug: 'myNewBlock',
  interfaceName: 'MyNewBlockBlock',
  fields: [
    {
      name: 'heading',
      type: 'text',
      required: true,
      localized: true,
    },
    {
      name: 'description',
      type: 'richText',
      editor: lexicalEditor(),
      localized: true,
    },
    {
      name: 'backgroundColor',
      type: 'select',
      options: [
        { label: 'White', value: 'white' },
        { label: 'Gray', value: 'gray' },
        { label: 'Primary', value: 'primary' },
      ],
      defaultValue: 'white',
    },
  ],
  labels: {
    plural: 'My New Blocks',
    singular: 'My New Block',
  },
}
```

**3. Create component (`Component.tsx`):**
```typescript
import React from 'react'
import type { MyNewBlockBlock } from '@/payload-types'
import RichText from '@/components/RichText'

export const MyNewBlock: React.FC<MyNewBlockBlock> = ({
  heading,
  description,
  backgroundColor,
}) => {
  const bgClasses = {
    white: 'bg-white',
    gray: 'bg-gray-100',
    primary: 'bg-primary text-white',
  }

  return (
    <div className={`container py-8 ${bgClasses[backgroundColor]}`}>
      <h2 className="text-3xl font-bold mb-4">{heading}</h2>
      {description && <RichText data={description} />}
    </div>
  )
}
```

**4. Register in RenderBlocks (`src/blocks/RenderBlocks.tsx`):**
```typescript
import { MyNewBlock } from '@/blocks/MyNewBlock/Component'

const blockComponents = {
  archive: ArchiveBlock,
  content: ContentBlock,
  cta: CallToActionBlock,
  formBlock: FormBlock,
  mediaBlock: MediaBlock,
  myNewBlock: MyNewBlock,  // ← Add here (key matches slug)
}
```

**5. Add to Pages collection (`src/collections/Pages/index.ts`):**
```typescript
import { MyNewBlock } from '../../blocks/MyNewBlock/config'

fields: [
  {
    name: 'layout',
    type: 'blocks',
    blocks: [
      CallToAction,
      Content,
      MediaBlock,
      Archive,
      FormBlock,
      MyNewBlock,  // ← Add here
    ],
  }
]
```

**6. Generate types:**
```bash
pnpm generate:types
```

**7. Test:**
- Start dev server: `pnpm dev`
- Go to `/admin/pages`
- Create/edit a page
- Add your new block to the layout
- Preview/publish the page

---

## Block Field Patterns

### Rich Text Field

```typescript
{
  name: 'richText',
  type: 'richText',
  editor: lexicalEditor({
    features: ({ rootFeatures }) => {
      return [
        ...rootFeatures,
        HeadingFeature({ enabledHeadingSizes: ['h2', 'h3', 'h4'] }),
        FixedToolbarFeature(),
        InlineToolbarFeature(),
      ]
    },
  }),
  localized: true,
}
```

### Media Upload Field

```typescript
{
  name: 'image',
  type: 'upload',
  relationTo: 'media',
  required: true,
  localized: true,
}
```

### Link Group Field

```typescript
import { linkGroup } from '@/fields/linkGroup'

fields: [
  linkGroup({
    appearances: ['default', 'outline'],
    overrides: {
      maxRows: 2,
    },
  }),
]
```

### Array Field (for multiple items)

```typescript
{
  name: 'items',
  type: 'array',
  fields: [
    {
      name: 'title',
      type: 'text',
      localized: true,
    },
    {
      name: 'icon',
      type: 'upload',
      relationTo: 'media',
    },
  ],
  minRows: 1,
  maxRows: 6,
}
```

### Relationship Field

```typescript
{
  name: 'relatedPosts',
  type: 'relationship',
  relationTo: 'posts',
  hasMany: true,
  localized: true,
}
```

---

## Localization in Blocks

**Making fields translatable:**

Add `localized: true` to any field that should vary by language:

```typescript
{
  name: 'heading',
  type: 'text',
  localized: true,  // ← Translatable across en/ro/hu
}
```

**Supported locales:** `en`, `ro`, `hu` (configured in `payload.config.ts`)

**In components:**
```typescript
// Payload automatically provides the correct locale value
export const MyBlock: React.FC<MyBlockBlock> = ({ heading }) => {
  // 'heading' is already in the correct locale
  return <h2>{heading}</h2>
}
```

---

## Styling Blocks

### Tailwind CSS Classes

Use Tailwind utility classes for styling:

```typescript
export const MyBlock: React.FC<MyBlockBlock> = ({ content }) => {
  return (
    <div className="container py-16">
      <div className="max-w-3xl mx-auto">
        <div className="bg-card rounded-lg border border-border p-8">
          {content}
        </div>
      </div>
    </div>
  )
}
```

### Design System Variables

Use CSS variables from `src/cssVariables.js`:
- `bg-card` - Card background
- `border-border` - Border color
- `text-primary` - Primary text color
- `bg-primary` - Primary background

### Responsive Design

```typescript
<div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
  {/* Mobile: 1 col, Tablet: 2 cols, Desktop: 3 cols */}
</div>
```

---

## Component Patterns

### Using RichText Component

```typescript
import RichText from '@/components/RichText'

export const MyBlock: React.FC<MyBlockBlock> = ({ richText }) => {
  return (
    <div className="container">
      <RichText data={richText} enableGutter={true} />
    </div>
  )
}
```

### Using Media Component

```typescript
import { Media } from '@/components/Media'

export const MyBlock: React.FC<MyBlockBlock> = ({ image }) => {
  return (
    <div className="container">
      <Media resource={image} />
    </div>
  )
}
```

### Using CMSLink Component

```typescript
import { CMSLink } from '@/components/Link'

export const MyBlock: React.FC<MyBlockBlock> = ({ links }) => {
  return (
    <div className="container">
      {links?.map((item, i) => (
        <CMSLink key={i} {...item.link} />
      ))}
    </div>
  )
}
```

---

## Block Hooks

Blocks can use Payload hooks for advanced functionality:

**Example: Populate related data**

In `src/blocks/MyNewBlock/config.ts`:
```typescript
import type { Block } from 'payload'

export const MyNewBlock: Block = {
  slug: 'myNewBlock',
  fields: [ /* ... */ ],
  hooks: {
    beforeChange: [
      ({ data }) => {
        // Modify data before saving
        data.processedAt = new Date()
        return data
      }
    ]
  }
}
```

---

## Testing Blocks

**1. Visual testing:**
```bash
pnpm dev
# Navigate to /admin/pages
# Create a test page with your block
# Preview the page
```

**2. Component testing:**
```typescript
// Verify TypeScript types
import type { MyNewBlockBlock } from '@/payload-types'

// Use in component
const block: MyNewBlockBlock = {
  blockType: 'myNewBlock',
  heading: 'Test',
  description: null,
}
```

**3. Build testing:**
```bash
pnpm build
# Check for TypeScript errors
```

---

## Common Pitfalls

❌ **Don't:**
- Forget to add block to `RenderBlocks.tsx`
- Forget to add block to Pages collection fields
- Use inconsistent slug naming (use camelCase)
- Skip type generation after creating blocks
- Hard-code locale strings (use `localized: true` instead)
- Create overly complex blocks (split into multiple blocks)

✅ **Do:**
- Run `pnpm generate:types` after creating blocks
- Use existing components (`RichText`, `Media`, `CMSLink`)
- Follow Tailwind CSS conventions
- Add localization to content fields
- Use semantic HTML
- Test in all supported locales (en, ro, hu)
- Keep blocks focused on single purposes

---

## Block Best Practices

1. **Single Responsibility:** Each block should do one thing well
2. **Reusable Components:** Use shared components from `/src/components/`
3. **Responsive Design:** Always test on mobile, tablet, desktop
4. **Accessibility:** Use semantic HTML, alt text, ARIA labels
5. **Performance:** Optimize images, lazy load when possible
6. **Localization:** Mark all user-facing text as `localized: true`
7. **TypeScript:** Use generated types from `payload-types.ts`
8. **Validation:** Add field validation in config when needed

---

## Related Files

- **RenderBlocks:** `src/blocks/RenderBlocks.tsx` - Block renderer
- **Pages Collection:** `src/collections/Pages/index.ts` - Uses blocks
- **Components:** `src/components/` - Shared UI components
- **Fields:** `src/fields/linkGroup.ts` - Reusable field definitions
- **Types:** `src/payload-types.ts` - Generated TypeScript types

---

**Next:** See also `src/collections/AGENTS.md` for collection configuration and `src/i18n/AGENTS.md` for internationalization.
