# AGENTS.md

> **Agent Guide for Payload CMS Localized Website Template**
> This file helps AI agents understand, navigate, and contribute to this project.

## Project Overview

This is a production-ready **Payload CMS website template** with **multi-language support** (English, Romanian, Hungarian). It combines:

- **Backend:** Payload CMS with PostgreSQL
- **Frontend:** Next.js 15 (App Router) + React 19
- **Languages:** TypeScript throughout
- **i18n:** next-intl for localized routing
- **Styling:** TailwindCSS + shadcn/ui components
- **Features:** SEO plugin, search, form builder, redirects, media management, layout builder

**Key Capabilities:**
- Multi-language content management (en, ro, hu)
- Draft/publish workflow with scheduled publishing
- Rich text editing (Lexical editor)
- Layout builder with reusable blocks
- Live preview, search, and SEO optimization

---

## Structure & Key Files

```
/
├── src/
│   ├── app/                          # Next.js App Router
│   │   ├── (frontend)/              # Public website (localized routes)
│   │   │   └── [locale]/            # Dynamic locale routes (en/ro/hu)
│   │   └── (payload)/               # Admin panel routes
│   │
│   ├── collections/                  # CMS Data Models → See src/collections/AGENTS.md
│   │   ├── Pages/                   # Pages with layout builder
│   │   ├── Posts/                   # Blog posts with categories
│   │   ├── Users.ts                 # Authentication
│   │   ├── Categories.ts            # Nested categories
│   │   └── Media.ts                 # Image/video uploads
│   │
│   ├── blocks/                       # Layout Builder Blocks → See src/blocks/AGENTS.md
│   │   ├── ArchiveBlock/            # Post/page listings
│   │   ├── Banner/                  # Hero banners
│   │   ├── CallToAction/            # CTA sections
│   │   ├── Content/                 # Rich text content
│   │   ├── MediaBlock/              # Images/videos
│   │   └── Form/                    # Form builder integration
│   │
│   ├── components/                   # React Components
│   │   ├── ui/                      # shadcn/ui primitives
│   │   ├── Media/                   # Image rendering
│   │   ├── RichText/                # Content renderer
│   │   ├── CollectionArchive/       # Archive listings
│   │   ├── LocaleSelector/          # Language switcher
│   │   └── Link/                    # Localized navigation
│   │
│   ├── i18n/                         # Internationalization → See src/i18n/AGENTS.md
│   │   ├── messages/                # Translation files (en.json, ro.json, hu.json)
│   │   ├── routing.ts               # Locale routing config
│   │   └── localization.ts          # i18n helpers
│   │
│   ├── heros/                        # Hero Section Variants
│   │   ├── HighImpact/              # Full-screen hero
│   │   ├── MediumImpact/            # Standard hero
│   │   └── LowImpact/               # Minimal hero
│   │
│   ├── globals/                      # Site-wide CMS Content
│   │   ├── Header/                  # Navigation config
│   │   └── Footer/                  # Footer config
│   │
│   ├── fields/                       # Reusable CMS Fields
│   │   ├── slug/                    # Auto-slug generation
│   │   └── defaultLexical.ts        # Rich text editor config
│   │
│   ├── access/                       # Access Control Rules
│   │   ├── authenticated.ts         # Requires login
│   │   ├── authenticatedOrPublished.ts  # Public or logged-in
│   │   └── anyone.ts                # Public access
│   │
│   ├── utilities/                    # Helper Functions
│   │   ├── generateMeta.ts          # SEO meta tags
│   │   ├── getURL.ts                # URL generation
│   │   ├── formatDateTime.ts        # Date formatting
│   │   └── cn.ts                    # Class name utility
│   │
│   ├── payload.config.ts             # **Main CMS Configuration**
│   ├── middleware.ts                 # Next.js i18n middleware
│   └── environment.d.ts              # Environment types
│
├── public/                           # Static assets
├── next.config.js                    # Next.js configuration
├── tailwind.config.mjs               # Tailwind CSS config
├── tsconfig.json                     # TypeScript config (path aliases: @/* → src/*)
└── package.json                      # Dependencies & scripts
```

**Critical Files:**
- `src/payload.config.ts` - CMS configuration (collections, plugins, localization)
- `src/app/(frontend)/[locale]/page.tsx` - Home page
- `src/app/(frontend)/[locale]/[slug]/page.tsx` - Dynamic pages
- `src/i18n/routing.ts` - Multi-language routing setup
- `next.config.js` - Next.js config with i18n plugin

---

## Agent Tasks

### When working with Collections (Data Models)
**→ See detailed guide:** `src/collections/AGENTS.md`

- **Read:** Understand collection schemas in `/src/collections/*`
- **Modify:** Update field definitions, add hooks, configure access control
- **Test:** Run `pnpm dev` and check admin panel at `/admin`
- **Types:** Run `pnpm generate:types` after schema changes

### When working with Blocks (Layout Builder)
**→ See detailed guide:** `src/blocks/AGENTS.md`

- **Read:** Explore block components in `/src/blocks/*`
- **Create:** Add new blocks following existing patterns (Component + Schema + Config)
- **Render:** Update `RenderBlocks.tsx` to include new blocks
- **Style:** Use Tailwind classes, follow design system

### When working with Internationalization
**→ See detailed guide:** `src/i18n/AGENTS.md`

- **Translations:** Edit JSON files in `/src/i18n/messages/`
- **Routing:** Configure locales in `/src/i18n/routing.ts`
- **CMS Fields:** Add `localized: true` to collection fields
- **Components:** Use `useTranslations()` hook from next-intl

### When working with Frontend (Pages/Components)
- **Pages:** Edit files in `/src/app/(frontend)/[locale]/`
- **Components:** Use Server Components by default, Client Components when needed
- **Data Fetching:** Use Payload Local API (`await getPayload()`)
- **Styling:** TailwindCSS + CSS variables (see `src/cssVariables.js`)
- **Images:** Use Next.js `<Image>` or custom `<Media>` component

### When working with CMS Configuration
- **Main Config:** `src/payload.config.ts`
- **Plugins:** Configure in `src/plugins/index.ts`
- **Database:** PostgreSQL via `@payloadcms/db-postgres`
- **Environment:** Set vars in `.env` (see `environment.d.ts` for required vars)

---

## Common Workflows

| User Need | Relevant Tools/Scripts | Key Files |
|-----------|------------------------|-----------|
| Start development server | `pnpm dev` | Opens Next.js dev server + Payload admin |
| Build for production | `pnpm build` | Compiles Next.js + generates types + sitemap |
| Generate TypeScript types | `pnpm generate:types` | Updates `payload-types.ts` |
| Lint code | `pnpm lint` or `pnpm lint:fix` | Runs ESLint |
| Access admin panel | Navigate to `/admin` | Requires authentication |
| Add a new language | 1. Add locale to `src/i18n/routing.ts`<br>2. Create translation file in `src/i18n/messages/`<br>3. Update Payload config localization | `routing.ts`, `payload.config.ts` |
| Add a new page | Create content via admin panel at `/admin/pages` | Uses Pages collection |
| Add a new blog post | Create content via admin panel at `/admin/posts` | Uses Posts collection |
| Add a new layout block | 1. Create component in `/src/blocks/`<br>2. Add schema to block config<br>3. Update `RenderBlocks.tsx` | See `src/blocks/AGENTS.md` |
| Modify navigation | Edit Header global in admin at `/admin/globals/header` | `src/globals/Header/` |
| Configure SEO | Use SEO plugin fields in pages/posts | `@payloadcms/plugin-seo` |
| Debug build issues | `pnpm dev:prod` - Clean build + start | Removes `.next` directory |
| Seed database | Access `/api/seed` endpoint | `src/endpoints/seed/` |

---

## Essential Guidelines

### Build & Development
```bash
# Install dependencies
pnpm install

# Start development
pnpm dev                  # http://localhost:3000 (frontend) + /admin (CMS)

# Build for production
pnpm build               # Compiles Next.js + generates sitemap
pnpm start               # Starts production server

# Type generation (run after CMS schema changes)
pnpm generate:types      # Updates payload-types.ts

# Linting
pnpm lint                # Check for issues
pnpm lint:fix            # Auto-fix issues
```

### Code Conventions
- **TypeScript:** Strict mode enabled, use proper types
- **Path Aliases:** Use `@/*` for imports (e.g., `@/components/ui/button`)
- **Naming:**
  - Collections: PascalCase (e.g., `Posts`, `Categories`)
  - Components: PascalCase (e.g., `RichText`, `MediaBlock`)
  - Utilities: camelCase (e.g., `generateMeta`, `formatDateTime`)
  - Files: Match export name
- **Components:**
  - Prefer Server Components (default in Next.js App Router)
  - Use `'use client'` directive only when needed (state, effects, browser APIs)
  - Extract reusable logic to utilities
- **Styling:**
  - Use Tailwind utility classes
  - Use `cn()` utility for conditional classes
  - Follow design system in `tailwind.config.mjs`
  - Use CSS variables from `src/cssVariables.js`

### Testing
- **Manual Testing:** Run `pnpm dev` and test in browser
- **Admin Panel:** Test CMS functionality at `/admin`
- **Multi-language:** Test all locales (en, ro, hu)
- **Build Test:** Run `pnpm build` to check for errors

### Safety Practices
- **Environment Variables:** Never commit `.env` files
- **Database:** Use PostgreSQL connection string in `DATABASE_URI`
- **Secrets:** Keep `PAYLOAD_SECRET` secure
- **Access Control:** Use appropriate access functions from `/src/access/`
- **Validation:** Add field validation in collection schemas
- **Image Optimization:** Use Sharp for image processing (configured)
- **XSS Prevention:** Sanitize user input, use Lexical editor's built-in sanitization

### Common Pitfalls
❌ **Don't:**
- Modify `payload-types.ts` manually (auto-generated)
- Use Client Components unnecessarily (impacts performance)
- Forget to run `pnpm generate:types` after schema changes
- Hard-code URLs (use `getURL()` utility)
- Bypass access control in collections

✅ **Do:**
- Run type generation after CMS changes
- Use Server Components for data fetching
- Follow existing patterns in collections/blocks
- Test in all supported locales
- Use TypeScript types from `payload-types.ts`

---

## Quick Resources

### Documentation
- **Payload CMS Docs:** https://payloadcms.com/docs
- **Next.js 15 Docs:** https://nextjs.org/docs
- **next-intl Docs:** https://next-intl.dev/docs
- **Tailwind CSS Docs:** https://tailwindcss.com/docs
- **shadcn/ui Docs:** https://ui.shadcn.com/

### Key Plugins
- **Form Builder:** https://payloadcms.com/docs/plugins/form-builder
- **SEO Plugin:** https://payloadcms.com/docs/plugins/seo
- **Search Plugin:** https://payloadcms.com/docs/plugins/search
- **Redirects Plugin:** https://payloadcms.com/docs/plugins/redirects
- **Nested Docs:** https://payloadcms.com/docs/plugins/nested-docs

### Internal Guides
- **Collections Guide:** `src/collections/AGENTS.md`
- **Blocks Guide:** `src/blocks/AGENTS.md`
- **i18n Guide:** `src/i18n/AGENTS.md`

### Package Manager
- **pnpm Version:** 10.6.3 (required)
- **Node Version:** ^18.20.2 || >=20.9.0

---

## Quick Start for Agents

1. **Understand the request:** Identify which component/area is affected
2. **Check sub-guides:** Look for area-specific AGENTS.md files
3. **Read existing code:** Understand patterns before modifying
4. **Make changes:** Follow conventions and existing patterns
5. **Test locally:** Run `pnpm dev` and verify changes
6. **Generate types:** Run `pnpm generate:types` if CMS schemas changed
7. **Build test:** Run `pnpm build` to ensure no errors
8. **Document:** Update AGENTS.md files if architecture changes

---

**Last Updated:** 2025-11-18
**Project Type:** Payload CMS + Next.js Website Template
**Locales:** English (en), Romanian (ro), Hungarian (hu)
