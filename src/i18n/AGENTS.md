# Internationalization (i18n) Guide - AGENTS.md

> **Multi-language System**
> This guide helps agents understand and work with the internationalization system.

## Overview

This project supports **3 languages**:
- **English (en)** - Default locale
- **Romanian (ro)**
- **Hungarian (hu)**

**Dual-layer i18n architecture:**
1. **Payload CMS localization** - For content (posts, pages, media)
2. **next-intl** - For frontend UI text and routing

**Key features:**
- Locale-aware routing (`/en/...`, `/ro/...`, `/hu/...`)
- Localized content fields in CMS
- Translation files for UI strings
- Language switcher component
- Fallback to default locale (English)

---

## Architecture

### File Structure

```
/src/i18n/
├── localization.ts           # Locale configuration (en, ro, hu)
├── routing.ts                # next-intl routing setup
├── request.ts                # Server-side i18n config
├── messages/                 # Translation files
│   ├── en.json              # English UI strings
│   ├── ro.json              # Romanian UI strings
│   └── hu.json              # Hungarian UI strings
└── AGENTS.md                # This file

/src/middleware.ts            # Next.js middleware (locale routing)
/src/payload.config.ts        # Payload CMS localization config
```

---

## Configuration Files

### 1. Localization Config

**File:** `src/i18n/localization.ts`

Defines available locales:

```typescript
const localization = {
  defaultLocale: 'en',
  fallback: true,  // Fall back to default locale if translation missing
  locales: [
    {
      code: 'en',
      label: 'English (EN)',
    },
    {
      code: 'ro',
      label: 'Română (RO)',
    },
    {
      code: 'hu',
      label: 'Magyar (HU)',
    },
  ],
}
```

**Used by:**
- Payload CMS (`payload.config.ts`)
- next-intl routing (`routing.ts`)
- Language selector component

---

### 2. Routing Config

**File:** `src/i18n/routing.ts`

Configures next-intl routing:

```typescript
import { defineRouting } from 'next-intl/routing'
import { createNavigation } from 'next-intl/navigation'
import localization from './localization'

export const routing = defineRouting({
  locales: ['en', 'ro', 'hu'],  // Extracted from localization.ts
  defaultLocale: 'en',
})

// Localized navigation helpers
export const { Link, redirect, usePathname, useRouter } = createNavigation(routing)
```

**Exports:**
- `routing` - Routing configuration
- `Link` - Locale-aware `<Link>` component
- `redirect` - Locale-aware redirect function
- `usePathname` - Get current pathname
- `useRouter` - Locale-aware router

---

### 3. Middleware

**File:** `src/middleware.ts`

Handles locale detection and routing:

```typescript
import createMiddleware from 'next-intl/middleware'
import { routing } from './i18n/routing'

export default createMiddleware(routing)

export const config = {
  matcher: [
    // Apply to all routes except:
    // - /api/*, /_next/*, /_vercel/*, /admin/*
    // - Files with extensions (favicon.ico, etc.)
    '/((?!api|_next|_vercel|admin|next|.*\\..*).*)',
  ],
}
```

**Behavior:**
- Detects user's preferred locale (from browser, cookies, or URL)
- Redirects `/` to `/{locale}/` (e.g., `/en/`)
- Preserves locale in navigation
- Does NOT apply to admin panel (`/admin`)

---

### 4. Payload CMS Config

**File:** `src/payload.config.ts`

Enables CMS localization:

```typescript
import localization from './i18n/localization'

export default buildConfig({
  localization: {
    locales: localization.locales.map((locale) => locale.code),
    defaultLocale: localization.defaultLocale,
    fallback: localization.fallback,
  },
  // ...
})
```

**Enables:**
- Localized fields in collections (`localized: true`)
- Language tabs in admin panel
- Locale-specific content storage

---

## Translation Files

### Structure

Translation files are JSON key-value pairs:

**File:** `src/i18n/messages/en.json`
```json
{
  "date-published": "Date Published",
  "author": "Author",
  "page-not-found": "This page could not be found.",
  "go-home": "Go home",
  "loading": "Loading, please wait...",
  "posts": "Posts",
  "post": "Post",
  "showing": "Showing",
  "of": "of",
  "search": "Search",
  "dashboard": "Dashboard",
  "previous": "Previous",
  "next": "Next",
  "more-pages": "More pages",
  "auto": "Auto",
  "light": "Light",
  "dark": "Dark"
}
```

**File:** `src/i18n/messages/ro.json`
```json
{
  "date-published": "Data Publicării",
  "author": "Autor",
  "page-not-found": "Această pagină nu a putut fi găsită.",
  "go-home": "Mergi acasă",
  "loading": "Se încarcă, vă rugăm așteptați...",
  "posts": "Postări",
  "post": "Postare",
  "showing": "Afișare",
  "of": "din",
  "search": "Căutare",
  "dashboard": "Tablou de bord",
  "previous": "Anterior",
  "next": "Următor",
  "more-pages": "Mai multe pagini",
  "auto": "Auto",
  "light": "Lumină",
  "dark": "Întuneric"
}
```

**File:** `src/i18n/messages/hu.json`
```json
{
  "date-published": "Közzététel Dátuma",
  "author": "Szerző",
  "page-not-found": "Ez az oldal nem található.",
  "go-home": "Menj haza",
  "loading": "Betöltés, kérlek várj...",
  "posts": "Bejegyzések",
  "post": "Bejegyzés",
  "showing": "Megjelenítés",
  "of": "ból",
  "search": "Keresés",
  "dashboard": "Irányítópult",
  "previous": "Előző",
  "next": "Következő",
  "more-pages": "További oldalak",
  "auto": "Auto",
  "light": "Világos",
  "dark": "Sötét"
}
```

---

## Using Translations

### In Server Components

```typescript
import { getTranslations } from 'next-intl/server'

export default async function Page() {
  const t = await getTranslations()

  return (
    <div>
      <h1>{t('page-not-found')}</h1>
      <p>{t('loading')}</p>
    </div>
  )
}
```

### In Client Components

```typescript
'use client'

import { useTranslations } from 'next-intl'

export default function Component() {
  const t = useTranslations()

  return (
    <button>{t('search')}</button>
  )
}
```

### With Parameters

```json
{
  "welcome": "Welcome, {name}!"
}
```

```typescript
t('welcome', { name: 'John' })
// Output: "Welcome, John!"
```

### Namespaced Translations

```json
{
  "nav": {
    "home": "Home",
    "about": "About"
  }
}
```

```typescript
const t = useTranslations('nav')
t('home')  // "Home"
t('about') // "About"
```

---

## Payload CMS Localization

### Localizing Collection Fields

Add `localized: true` to any field:

```typescript
// In collection config
fields: [
  {
    name: 'title',
    type: 'text',
    required: true,
    localized: true,  // ← Field varies by locale
  },
  {
    name: 'slug',
    type: 'text',
    localized: true,  // ← Slug varies by locale
  },
]
```

**Supported field types:**
- `text`, `textarea`, `richText`
- `upload` (for localized media)
- `relationship` (for localized relations)
- Fields inside blocks/arrays

### Admin Panel Behavior

When a field is localized:
1. Language tabs appear at the top
2. Switch between `en`, `ro`, `hu` tabs
3. Each tab shows locale-specific content
4. Save updates all locales simultaneously

### Querying Localized Content

**Using Payload Local API:**

```typescript
import { getPayload } from 'payload'

const payload = await getPayload({ config })

// Get content in specific locale
const post = await payload.findByID({
  collection: 'posts',
  id: '123',
  locale: 'ro',  // ← Specify locale
})

// Get content in all locales
const postAllLocales = await payload.findByID({
  collection: 'posts',
  id: '123',
  locale: 'all',  // ← Returns all locales
})
```

**In Next.js pages:**

```typescript
// src/app/(frontend)/[locale]/posts/[slug]/page.tsx
export default async function PostPage({
  params,
}: {
  params: Promise<{ locale: Locale; slug: string }>
}) {
  const { locale, slug } = await params
  const payload = await getPayload({ config })

  const post = await payload.find({
    collection: 'posts',
    where: { slug: { equals: slug } },
    locale: locale,  // ← Use locale from URL
  })

  return <div>{post.docs[0].title}</div>
}
```

---

## Routing & Navigation

### URL Structure

```
/en/                    → Home page (English)
/en/about               → About page (English)
/en/posts               → Posts listing (English)
/en/posts/my-post       → Single post (English)

/ro/                    → Home page (Romanian)
/ro/despre              → About page (Romanian, localized slug)
/ro/postări             → Posts listing (Romanian)
/ro/postări/postarea-mea → Single post (Romanian, localized slug)

/hu/                    → Home page (Hungarian)
/hu/rolunk              → About page (Hungarian)
/hu/bejegyzesek         → Posts listing (Hungarian)
/hu/bejegyzesek/sajat   → Single post (Hungarian)
```

### Using Localized Links

**Import from i18n routing:**

```typescript
import { Link } from '@/i18n/routing'

export default function Nav() {
  return (
    <nav>
      <Link href="/">Home</Link>
      <Link href="/about">About</Link>
      <Link href="/posts">Posts</Link>
    </nav>
  )
}
```

**Automatic locale injection:**
- Current locale is preserved in navigation
- If on `/ro/`, links go to `/ro/*`
- If on `/en/`, links go to `/en/*`

### Language Switcher

**Component:** `src/components/LocaleSelector/index.tsx`

```typescript
import localization from '@/i18n/localization'
import { usePathname, useRouter, Locale } from '@/i18n/routing'
import { useLocale } from 'next-intl'

export function LocaleSelector() {
  const router = useRouter()
  const pathname = usePathname()
  const locale = useLocale()

  const handleLocaleChange = (newLocale: Locale) => {
    router.replace(pathname, { locale: newLocale })
  }

  return (
    <select value={locale} onChange={(e) => handleLocaleChange(e.target.value)}>
      {localization.locales.map((loc) => (
        <option key={loc.code} value={loc.code}>
          {loc.label}
        </option>
      ))}
    </select>
  )
}
```

**Usage:**
- Add to header/footer
- Preserves current page path
- Switches to same page in new locale

---

## Adding a New Language

### Step-by-Step Guide

**1. Add locale to configuration:**

Edit `src/i18n/localization.ts`:
```typescript
const localization = {
  defaultLocale: 'en',
  fallback: true,
  locales: [
    { code: 'en', label: 'English (EN)' },
    { code: 'ro', label: 'Română (RO)' },
    { code: 'hu', label: 'Magyar (HU)' },
    { code: 'de', label: 'Deutsch (DE)' },  // ← Add new locale
  ],
}
```

**2. Create translation file:**

Create `src/i18n/messages/de.json`:
```json
{
  "date-published": "Veröffentlichungsdatum",
  "author": "Autor",
  "page-not-found": "Diese Seite konnte nicht gefunden werden.",
  "go-home": "Zur Startseite",
  "loading": "Lädt, bitte warten...",
  "posts": "Beiträge",
  "post": "Beitrag",
  "showing": "Anzeigen",
  "of": "von",
  "search": "Suchen",
  "dashboard": "Dashboard",
  "previous": "Zurück",
  "next": "Weiter",
  "more-pages": "Weitere Seiten",
  "auto": "Auto",
  "light": "Hell",
  "dark": "Dunkel"
}
```

**3. Update TypeScript types:**

The routing types will auto-update from `localization.ts`.

**4. Restart dev server:**

```bash
# Stop current server (Ctrl+C)
pnpm dev
```

**5. Test:**
- Navigate to `/de/`
- Check language switcher shows "Deutsch (DE)"
- Verify translations load correctly
- Create content in German via admin panel

---

## Common Tasks

### Task: Add a new translation key

**1. Add to all language files:**

`src/i18n/messages/en.json`:
```json
{
  "new-key": "New Feature"
}
```

`src/i18n/messages/ro.json`:
```json
{
  "new-key": "Caracteristică Nouă"
}
```

`src/i18n/messages/hu.json`:
```json
{
  "new-key": "Új Funkció"
}
```

**2. Use in component:**
```typescript
const t = useTranslations()
return <p>{t('new-key')}</p>
```

---

### Task: Change default locale

**Edit `src/i18n/localization.ts`:**
```typescript
const localization = {
  defaultLocale: 'ro',  // ← Change from 'en' to 'ro'
  // ...
}
```

**Restart server:**
```bash
pnpm dev
```

**Impact:**
- `/` redirects to `/ro/` instead of `/en/`
- Fallback locale changes to Romanian
- Admin panel defaults to Romanian

---

### Task: Make a field non-localized

Remove `localized: true` from field config:

```typescript
// Before
{
  name: 'publishedAt',
  type: 'date',
  localized: true,  // ← Remove this
}

// After
{
  name: 'publishedAt',
  type: 'date',
  // Same value across all locales
}
```

**Run:**
```bash
pnpm generate:types
```

---

## Best Practices

### Translation Keys

✅ **Do:**
- Use kebab-case for keys: `page-not-found`, `date-published`
- Keep keys descriptive and semantic
- Group related keys with namespaces
- Add all keys to all language files (consistency)

❌ **Don't:**
- Use generic keys: `text1`, `label2`
- Mix naming conventions
- Leave keys untranslated (use fallback if needed)

---

### Content Localization

✅ **Do:**
- Mark user-facing text fields as `localized: true`
- Localize slugs for SEO
- Localize media captions
- Localize relationship fields when content varies by locale

❌ **Don't:**
- Localize internal IDs or system fields
- Localize dates/numbers (use formatters instead)
- Over-localize (e.g., timestamps, metadata)

---

### Routing

✅ **Do:**
- Use `Link` from `@/i18n/routing`
- Use `useRouter` from `@/i18n/routing`
- Preserve locale in navigation
- Use `[locale]` dynamic route segments

❌ **Don't:**
- Use Next.js `Link` directly (loses locale context)
- Hard-code locale in URLs
- Use `useRouter` from `next/navigation` (use i18n version)

---

## Testing i18n

### Manual Testing Checklist

- [ ] All 3 locales render correctly (`/en/`, `/ro/`, `/hu/`)
- [ ] Language switcher changes locale
- [ ] Current page path preserved when switching locales
- [ ] CMS content shows correct locale in admin panel
- [ ] Slugs are localized (e.g., `/en/about` vs `/ro/despre`)
- [ ] Translation keys load (no missing translations)
- [ ] Fallback to default locale works (if translation missing)
- [ ] SEO meta tags use correct locale
- [ ] Date/time formats match locale conventions

### Testing Translation Files

**Check for missing keys:**

```bash
# Compare keys across files
diff <(jq -r 'keys[]' src/i18n/messages/en.json | sort) \
     <(jq -r 'keys[]' src/i18n/messages/ro.json | sort)
```

---

## Troubleshooting

### Issue: Translations not loading

**Check:**
1. Translation file exists: `src/i18n/messages/{locale}.json`
2. JSON is valid (no syntax errors)
3. Key exists in translation file
4. Server restarted after adding translations

**Solution:**
```bash
# Validate JSON
cat src/i18n/messages/en.json | jq .

# Restart server
pnpm dev
```

---

### Issue: Locale not in URL

**Check:**
1. Middleware is configured: `src/middleware.ts`
2. Matcher pattern includes the route
3. Route is not excluded (`/admin`, `/api`, etc.)

**Solution:**
Verify matcher pattern in `middleware.ts`:
```typescript
matcher: ['/((?!api|_next|_vercel|admin|next|.*\\..*).*)',]
```

---

### Issue: Wrong locale in admin panel

**Note:** Admin panel (`/admin`) is **not localized** by default.

Admin panel uses Payload's built-in localization (language tabs for content), but the UI is in English.

To localize admin UI, configure `@payloadcms/translations`:
```typescript
import { translations } from '@payloadcms/translations/languages/ro'

export default buildConfig({
  i18n: {
    translations,
  },
})
```

---

## Related Files

- **Routing:** `src/i18n/routing.ts` - next-intl routing config
- **Middleware:** `src/middleware.ts` - Locale detection
- **Config:** `src/payload.config.ts` - CMS localization
- **Messages:** `src/i18n/messages/*.json` - Translation files
- **Component:** `src/components/LocaleSelector/` - Language switcher
- **Link Component:** `src/components/Link/` - Locale-aware links

---

## Resources

### Documentation
- **next-intl Docs:** https://next-intl.dev/docs
- **Payload Localization:** https://payloadcms.com/docs/configuration/localization
- **Next.js i18n Routing:** https://nextjs.org/docs/app/building-your-application/routing/internationalization

### Standards
- **ISO 639-1 Language Codes:** https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes
- **BCP 47 Language Tags:** https://www.w3.org/International/articles/language-tags/

---

**Next:** See also `src/collections/AGENTS.md` for localized field configuration and `src/blocks/AGENTS.md` for localized block content.
