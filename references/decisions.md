# Architecture Decisions

Opinionated decisions for Nuxt 4 marketing/landing website projects. Each decision includes the rationale and rejected alternatives.

---

## Decision 1: SPA Mode (`ssr: false`)

**Decision:** Disable SSR. The site runs as a client-side SPA.

**Rationale:**
- This is a marketing/landing site, not a web app with authenticated routes or dynamic server-rendered data. The content is largely static.
- SEO is handled via `@nuxtjs/sitemap`, `@nuxtjs/robots`, and a comprehensive `head` in `nuxt.config.ts` — search engines index SPAs effectively when metadata is present in the HTML shell.
- SSR adds build complexity, hydration overhead, and requires careful handling of browser-only libraries. For a marketing site this cost is not justified.
- Deployment is simpler: the output is a static directory that can be served from any CDN or static host.

**Rejected Alternative:** SSR enabled (default). Adds server infrastructure requirements, hydration mismatch risks, and forces all browser-only code (GSAP, animations) behind `onMounted` guards. Not worth it for a content-only website.

**Rejected Alternative:** `nuxt generate` (SSG). Valid, but requires all routes to be known at build time and re-deploys for content changes. SPA with a CDN achieves the same result with simpler CI.

---

## Decision 2: Component Colocation by Page Section

**Decision:** Organize components by the page they serve: `components/home/`, `components/about/`, `components/price/`. Not by atomic design layers (atoms/molecules/organisms).

**Rationale:**
- Marketing websites have stable, page-centric structure. "Where does this component live?" is always answered by "which page shows it?".
- Atomic design is a product UI methodology — it optimizes for reuse across many views. A landing website has few shared components between pages; the cost of abstraction is higher than the benefit.
- Colocation keeps navigation simple: finding `components/home/HeroSection.vue` is O(1). Finding the hero in a deep atomic hierarchy requires knowing the abstraction level of a hero component.
- Complex sections that need sub-components get their own subfolder: `components/contact/cost-simulation/`.

**Rejected Alternative:** Atomic design (atoms/molecules/organisms/templates/pages). The abstraction levels become arbitrary for content-only websites and create cognitive overhead with no reuse benefit.

**Rejected Alternative:** Flat `components/` directory. Works fine at small scale; becomes unsearchable past 20 components.

---

## Decision 3: Own Your UI Primitives (shadcn-nuxt)

**Decision:** Use shadcn-nuxt to generate headless UI primitives into `components/ui/`. These files are your code — edit them freely.

**Rationale:**
- Traditional UI libraries (Vuetify, PrimeVue, etc.) are opinionated black boxes. Overriding their styling requires fighting specificity or using `!important`.
- shadcn-nuxt generates the component source into your project. You read and modify it directly — no wrapper components, no hacky overrides.
- Built on reka-ui (headless, accessible Radix-style primitives) — accessibility comes for free without styling constraints.
- Components are individually added as needed. No bundle of unused components shipped to the browser.

**Rejected Alternative:** Vuetify / PrimeVue. Heavier bundles, harder to style with Tailwind, require deep integration with their theming systems.

**Rejected Alternative:** Headless UI directly, without shadcn. More work to build each primitive; shadcn gives you production-quality starting points instantly.

---

## Decision 4: Tailwind CSS v4 (Vite Plugin, CSS-First)

**Decision:** Use `@tailwindcss/vite` for Tailwind v4. Configure theme and tokens entirely in `assets/css/tailwind.css`. No `tailwind.config.js`.

**Rationale:**
- Tailwind v4 moves configuration into CSS using `@theme`. One file (`tailwind.css`) defines the entire design system: colors as CSS custom properties, radius scales, custom animations.
- The Vite plugin integration is faster than the PostCSS transform and works natively with Nuxt 4's Vite build.
- CSS custom properties (`var(--primary)`) enable runtime theming and dark mode without JS.
- `tailwindcss-motion` and `tw-animate-css` are added as CSS plugins/imports, keeping animation utilities alongside layout utilities.

**CSS structure:**
```css
@import "tailwindcss";            /* Tailwind v4 core */
@import "tw-animate-css";          /* Pre-built enter/leave animations */
@plugin "tailwindcss-motion";      /* motion-* utility classes */

@theme inline {
  /* Map CSS vars to Tailwind color tokens */
  --color-primary: var(--primary);
  /* Custom animations */
  --animate-marquee: marquee 40s linear infinite;
  @keyframes marquee { ... }
}

:root {
  /* Brand color palette as CSS custom properties */
  --primary: oklch(0.205 0 0);
  --radius: 0.625rem;
}
```

**Rejected Alternative:** Tailwind v3 with `tailwind.config.js`. The v3 config file is JS-only, harder to share with CSS-based theming, and the PostCSS integration is slower at build time.

---

## Decision 5: vee-validate + Zod as the Form Stack

**Decision:** All forms use `zod` for schema definition, `toTypedSchema` from `@vee-validate/zod` to bridge to vee-validate, and shadcn-nuxt's `FormField`/`FormItem`/`FormControl`/`FormMessage` components for the UI.

**Rationale:**
- Zod provides runtime validation and TypeScript type inference from a single schema definition. The validated output is fully typed without manual interfaces.
- `toTypedSchema` converts the Zod schema into vee-validate's format while preserving TypeScript types through the submission handler.
- shadcn's form components integrate with vee-validate's `componentField` slot prop — one `v-bind="componentField"` wires up value, validation state, and error display.
- The pattern is consistent across all forms on the site, making new forms easy to add.

**The full pattern:**
```typescript
// 1. Schema (runtime + types)
const schema = toTypedSchema(z.object({ name: z.string().min(2) }))

// 2. Form instance
const { handleSubmit, resetForm } = useForm({ validationSchema: schema })

// 3. Typed submission handler
const onSubmit = handleSubmit(async (values) => {
  // values.name is string — fully typed
})
```

**Rejected Alternative:** Vue 3 native `v-model` with manual validation. No types, inconsistent error display, validation logic duplicated across forms.

**Rejected Alternative:** Vuelidate. Less TypeScript integration, no Zod bridge, verbose API.

---

## Decision 6: Nitro Server Routes for All Secrets

**Decision:** Any call that requires an API key, webhook URL, or secret token is made from a Nitro server route (`server/api/`). The browser never sees the secret.

**Rationale:**
- `runtimeConfig` keys without the `public:` prefix are server-only in Nuxt — they are never serialized into the client bundle.
- A Slack webhook URL, for example, if exposed in the browser bundle can be extracted and abused. Proxying through a Nitro route keeps it server-side.
- Nitro routes are deployed as serverless functions (Netlify, Vercel, Cloudflare Workers) automatically — no separate backend required.
- `createError()` provides structured HTTP error responses; `useRuntimeConfig()` gives access to server-only env vars.

**Pattern:**
```
browser → useFetch('/api/slack') → server/api/slack.post.ts → Slack API
```
The browser only knows `/api/slack`. The webhook URL never leaves the server.

**Rejected Alternative:** Calling Slack / external APIs directly from the browser component. Exposes secrets in the network tab, client bundle, or source maps.

---

## Decision 7: `useFetch` over `$fetch` for Form Submissions

**Decision:** Use Nuxt's `useFetch` composable for API calls from components, not `$fetch` directly.

**Rationale:**
- `useFetch` returns reactive `data`, `status`, `error`, and `pending` refs — no manual `try/catch` or loading state management.
- `status.value === 'success'` / `'error'` is a clean way to branch on the result.
- `useFetch` is auto-imported. No import needed.
- For form submissions where you need the response once (not reactively), `await useFetch(...)` works like a one-shot call.

**Rejected Alternative:** `axios` for client-side calls. Works, but adds a dependency for something `useFetch` / `ofetch` handles natively. Axios is appropriate in Vue 3 + Vite projects (dashboards) that don't have Nuxt's fetch layer.

**Rejected Alternative:** Raw `fetch()`. No automatic error handling, no reactive status, no Nuxt integration.

---

## Decision 8: `.client.ts` Plugin Suffix for Browser-Only Libraries

**Decision:** Plugins that use browser APIs (`window`, `document`, animation libraries) must be named `name.client.ts`. They will only be loaded in the browser.

**Rationale:**
- GSAP and similar animation libraries reference `window` / `document` at import time. In SSR mode these would throw on the server. Even in SPA mode, the `.client.ts` convention makes the intent explicit and prevents accidental SSR use if the project ever enables SSR.
- The `.client.ts` suffix is Nuxt's built-in convention — no additional configuration required.
- Libraries provided via the plugin's `provide:` return are available as `$name` in all components via `useNuxtApp()`.

```typescript
// plugins/gsap.client.ts
export default defineNuxtPlugin(() => {
  gsap.registerPlugin(ScrollTrigger)
  return { provide: { gsap, ScrollTrigger } }
})

// In a component:
const { $gsap } = useNuxtApp()
```

**Rejected Alternative:** Wrapping library calls in `onMounted`. Works, but requires the same boilerplate in every component that uses the library, and the library is still imported universally.

---

## Decision 9: `@nuxt/image` for All Content Images

**Decision:** All images in content sections use `<NuxtImg>` or `<NuxtPicture>`. Never raw `<img>` for images that matter for performance.

**Rationale:**
- `@nuxt/image` applies lazy loading, responsive `srcset`, format conversion (WebP), and size optimization automatically.
- Prevents layout shift (CLS) by reserving space before the image loads.
- Accepts the `~/assets/imgs/` path and resolves it correctly.

```vue
<NuxtImg
  src="~/assets/imgs/home_page/hero.webp"
  alt="Hero image"
  width="800"
  height="600"
  loading="lazy"
/>
```

**Rejected Alternative:** Raw `<img src="...">`. No optimization, no lazy loading, no responsive sizes by default.

---

## Decision 10: Global SEO in `nuxt.config.ts`, Per-Page Overrides via `useHead`

**Decision:** Site-wide metadata (title, description, OG tags, verification codes) is declared in `nuxt.config.ts` under `app.head`. Per-page overrides (canonical URL, page-specific title) use `useHead()` in the page component.

**Rationale:**
- Global head config in `nuxt.config.ts` ensures every page has baseline metadata even if the developer forgets to add `useHead`.
- Per-page canonical URLs are critical for SEO — each page should declare its own canonical to prevent duplicate content penalties.
- `@nuxtjs/sitemap` and `@nuxtjs/robots` auto-generate `sitemap.xml` and `robots.txt` from the `site.url` config, requiring zero manual maintenance.

```typescript
// nuxt.config.ts — global baseline
app: {
  head: {
    title: 'My Site | Tagline',
    meta: [
      { name: 'description', content: '...' },
      { property: 'og:image', content: '/img/og.jpg' },
    ],
  },
},
site: { url: 'https://example.com', name: 'My Site' },
```

```typescript
// pages/contact-us.vue — per-page override
useHead({
  link: [{ rel: 'canonical', href: 'https://example.com/contact-us/' }],
})
```

**Rejected Alternative:** Setting all metadata in every page component. Error-prone — pages will be missing metadata if a developer forgets.

---

## Decision 11: Pages as Orchestrators — Zero Logic in Page Files

**Decision:** Page components contain only a list of section components. No `<script setup>` logic beyond `useHead()` for SEO. No data fetching, no computed properties.

**Rationale:**
- Pages change structure rarely. Logic in a page file is hard to test, hard to reuse, and hard to extract later.
- Section components are self-contained. They fetch their own data (if needed) or receive minimal props.
- A page that is "just a list of sections" is instantly readable — you see the entire page's structure at a glance.

```vue
<!-- pages/about.vue — the whole thing -->
<template>
  <about-hero />
  <about-why-we-started />
  <about-asada-vision />
  <about-our-team />
</template>

<script setup lang="ts">
useHead({
  link: [{ rel: 'canonical', href: 'https://example.com/about/' }],
})
</script>
```

**Rejected Alternative:** Data fetching in pages passed down as props. Leads to prop drilling and couples the page structure to the data shape of every section.
