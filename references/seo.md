# SEO Patterns

Two-layer SEO: site-wide baseline in `nuxt.config.ts`, per-page canonical/overrides in the page component. Automated sitemap and robots.txt via modules.

---

## Layer 1: Site-Wide Baseline (`nuxt.config.ts`)

Every page inherits this metadata automatically:

```typescript
// nuxt.config.ts
export default defineNuxtConfig({
  site: {
    url: 'https://example.co.tz',
    name: 'My Site Name',
  },

  modules: [
    '@nuxtjs/sitemap',   // auto-generates /sitemap.xml
    '@nuxtjs/robots',    // auto-generates /robots.txt
    '@nuxt/scripts',     // analytics (Google Analytics, etc.)
  ],

  scripts: {
    registry: {
      googleAnalytics: { id: 'G-XXXXXXXXXX' },
    },
  },

  app: {
    head: {
      title: 'My Site | Tagline',

      meta: [
        { charset: 'utf-8' },
        { name: 'viewport', content: 'width=device-width, initial-scale=1.0' },
        { name: 'robots', content: 'index, follow' },
        { name: 'theme-color', content: '#3367D6' },
        { name: 'description', content: 'Your site description (150–160 chars).' },
        { name: 'keywords', content: 'keyword1, keyword2, ...' },

        // Search console verification
        { name: 'google-site-verification', content: 'YOUR_VERIFICATION_CODE' },
        { name: 'msvalidate.01', content: 'YOUR_BING_CODE' },

        // Open Graph
        { property: 'og:title', content: 'My Site | Tagline' },
        { property: 'og:description', content: 'Your site description.' },
        { property: 'og:type', content: 'website' },
        { property: 'og:image', content: '/img/og-thumbnail.png' },
        { property: 'og:url', content: 'https://example.co.tz' },

        // Twitter card
        { name: 'twitter:card', content: 'summary_large_image' },
        { name: 'twitter:title', content: 'My Site | Tagline' },
        { name: 'twitter:description', content: 'Your site description.' },
        { name: 'twitter:image', content: '/img/og-thumbnail.png' },
        { name: 'twitter:site', content: '@yourtwitterhandle' },
      ],

      link: [
        { rel: 'icon', type: 'image/x-icon', href: '/favicon.ico' },
        { rel: 'canonical', href: 'https://example.co.tz' },  // home page canonical
        { rel: 'manifest', href: '/manifest.webmanifest' },
      ],
    },
  },
})
```

**OG image:** Place at `public/img/og-thumbnail.png`. Recommended size: 1200×630px. This path is served as-is from `public/`.

---

## Layer 2: Per-Page Overrides (`useHead`)

Every non-home page must declare its canonical URL. Optionally override the title:

```typescript
// pages/contact-us.vue
useHead({
  title: 'Contact Us | My Site',
  link: [
    { rel: 'canonical', href: 'https://example.co.tz/contact-us/' },
  ],
})
```

```typescript
// pages/about.vue
useHead({
  title: 'About Us | My Site',
  link: [
    { rel: 'canonical', href: 'https://example.co.tz/about/' },
  ],
  meta: [
    { name: 'description', content: 'Page-specific description overriding the global one.' },
  ],
})
```

**Rule:** Always include a trailing slash in canonical URLs for consistency.

---

## useSeoMeta (Alternative to useHead)

`useSeoMeta` is a typed helper for common meta tags — use it when setting OG/Twitter tags per page:

```typescript
useSeoMeta({
  title: 'About Us | My Site',
  description: 'Learn about our company.',
  ogTitle: 'About Us | My Site',
  ogDescription: 'Learn about our company.',
  ogImage: 'https://example.co.tz/img/about-og.png',
  twitterCard: 'summary_large_image',
})
```

`useSeoMeta` and `useHead` can be used together in the same page — they merge.

---

## Sitemap & Robots (Automatic)

With `@nuxtjs/sitemap` and `@nuxtjs/robots` installed and `site.url` set, both files are generated automatically at build time. No configuration needed for standard cases.

**Default robots.txt output:**
```
User-agent: *
Allow: /
Sitemap: https://example.co.tz/sitemap.xml
```

**To block a specific route from indexing:**
```typescript
// pages/testing.vue
useHead({
  meta: [{ name: 'robots', content: 'noindex, nofollow' }],
})
```

---

## Google Fonts

Loaded via `@nuxtjs/google-fonts` (not a `<link>` tag in head):

```typescript
// nuxt.config.ts
googleFonts: {
  families: {
    'Noto Sans': '200..700',   // variable weight range
  },
},
```

This generates optimized font loading with preconnect and preload automatically. Do not add manual Google Fonts `<link>` tags in `app.head`.

---

## Structured Data (JSON-LD)

For local businesses, add JSON-LD in `nuxt.config.ts` or a page's `useHead`:

```typescript
useHead({
  script: [
    {
      type: 'application/ld+json',
      innerHTML: JSON.stringify({
        '@context': 'https://schema.org',
        '@type': 'LocalBusiness',
        name: 'My Business Name',
        url: 'https://example.co.tz',
        telephone: '+255XXX XXX XXX',
        address: {
          '@type': 'PostalAddress',
          addressLocality: 'Dar es Salaam',
          addressCountry: 'TZ',
        },
      }),
    },
  ],
})
```

---

## SEO Checklist per Page

- [ ] `useHead` with `canonical` link
- [ ] Unique `title` (50–60 chars)
- [ ] Unique `description` meta (150–160 chars) — or relies on global
- [ ] `og:image` resolves to a real accessible URL
- [ ] Page not accidentally blocked with `noindex`
- [ ] Route appears in the auto-generated `sitemap.xml`
