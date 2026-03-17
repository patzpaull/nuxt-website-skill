---
name: nuxt-website-architecture
description: >
  Opinionated architecture decisions, patterns, and project structure for Nuxt 4 marketing/landing websites.
  Use when the user asks about project structure, component organization, page composition, form handling,
  SEO, animations, image handling, server API routes, runtime config, or any Nuxt-specific patterns.
  Also trigger when the user is creating pages, layouts, components, composables, plugins, server routes,
  or referencing shadcn-nuxt, vee-validate, Tailwind CSS v4, @nuxt/image, or @nuxtjs/seo.
  Even if the user doesn't say "architecture," use this skill whenever structural or organizational
  decisions are being made in a Nuxt 4 website codebase.
---

# Nuxt 4 Website Architecture

Opinionated, section-oriented architecture for Nuxt 4 marketing/landing websites. SPA mode, Tailwind CSS v4, shadcn-nuxt primitives, vee-validate + Zod forms, Nitro server routes for secrets.

## Core Philosophy

1. **Pages are orchestrators** — a page composes named section components in order. Zero logic, zero styling in the page file itself.
2. **Components colocate with their page** — `components/home/`, `components/about/`. Not atomic design folders.
3. **UI primitives are owned** — shadcn-nuxt generates components into `components/ui/`. Modify them freely; they're your code.
4. **Secrets stay server-side** — any API key, webhook URL, or token lives in `runtimeConfig` (server-only) and is accessed only in `server/api/` routes.
5. **Forms are typed end-to-end** — Zod schema → `toTypedSchema` → `useForm` → `handleSubmit`. No untyped `v-model` sprawl.
6. **Animations are declarative first** — Tailwind CSS Motion utility classes before reaching for GSAP scripting.

## When to Read Reference Files

**Instruction:** When this skill activates, immediately read the relevant reference file(s) for the task at hand using the Read tool *before* generating any output.

- **Architecture decisions & rationale** → Read `references/decisions.md`
- **Code examples for all patterns** → Read `references/code-examples.md`
- **Form patterns (vee-validate + Zod)** → Read `references/forms.md`
- **SEO patterns** → Read `references/seo.md`

## Project Structure

```
nuxt.config.ts                 # Framework config, modules, runtimeConfig, site URL
app.vue                        # Root: NuxtLoadingIndicator + NuxtLayout + NuxtPage + layout transition
app.config.ts                  # App-level config (icon library settings)
components.json                # shadcn-nuxt configuration

assets/
├── css/
│   └── tailwind.css           # Tailwind v4 entry: @import + @theme + CSS custom properties
└── imgs/                      # Images used in Vue templates (via ~/assets/imgs/...)
    ├── home_page/
    ├── about_page/
    └── [page_name]/           # Organized by page, not by type

public/                        # Served as-is (favicon, PDFs, OG images, manifest)
│   ├── img/                   # Promotional images referenced in CSS or og:image
│   └── pdf/

components/
├── AppHeader.vue              # Global nav — one file, not a folder
├── AppFooter.vue              # Global footer — one file, not a folder
├── home/                      # Sections for pages/index.vue
│   ├── HeroSection.vue
│   ├── Statistics.vue
│   └── ...
├── about/                     # Sections for pages/about.vue
├── contact/                   # Sections for pages/contact-us.vue
│   └── cost-simulation/       # Sub-components of a complex section get a subfolder
│       ├── Small.vue
│       ├── Medium.vue
│       └── Large.vue
├── price/
├── product/
├── jobs/
└── ui/                        # shadcn-nuxt primitives (auto-generated, owned by you)
    ├── button/
    │   ├── Button.vue
    │   └── index.ts
    ├── form/
    │   ├── FormField.vue
    │   ├── FormItem.vue
    │   ├── FormLabel.vue
    │   ├── FormControl.vue
    │   ├── FormMessage.vue
    │   ├── index.ts
    │   ├── injectionKeys.ts
    │   └── useFormField.ts
    └── [component]/

pages/
├── index.vue                  # Home
├── about.vue
├── contact-us.vue
├── prices.vue
├── product.vue
└── jobs.vue

layouts/
└── default.vue                # Header + <slot /> + Footer + floating CTA

plugins/
└── gsap.client.ts             # .client.ts = browser-only; provides $gsap and $ScrollTrigger

server/
└── api/
    └── slack.post.ts          # Nitro route: POST /api/slack (accesses runtimeConfig)

lib/
└── utils.ts                   # cn() utility: twMerge + clsx
```

### File Naming

- Vue components: `PascalCase.vue` — `HeroSection.vue`, `AppHeader.vue`
- Pages: `kebab-case.vue` — `contact-us.vue`, `how-to-pay-installment.vue`
- Plugins: `name.client.ts` for browser-only, `name.ts` for universal
- Server routes: `[name].[method].ts` — `slack.post.ts` → `POST /api/slack`

## Layer Rules

### Pages

Pages are pure orchestrators. No logic, no computed properties, no API calls. Just section components in order:

```vue
<!-- pages/index.vue -->
<template>
  <home-hero-section />
  <home-statistics />
  <home-clients />
  <home-our-services />
  <contact-cost-simulation />
  <home-get-ac />
  <home-testimonials />
</template>

<script setup lang="ts"></script>
```

**Rules:**
- One page per route. File name = URL segment.
- Use auto-imported component names: `<home-hero-section />` resolves to `components/home/HeroSection.vue`.
- Per-page SEO (canonical URL, overriding title) goes here, not in the section components.
- If a section appears on multiple pages (e.g., `<contact-cost-simulation>`), it lives in its origin page's folder.

### Layouts

One default layout. It holds global chrome (header, footer) and any floating UI (sticky CTAs):

```vue
<!-- layouts/default.vue -->
<template>
  <div class="flex flex-col min-h-screen">
    <app-header />
    <main class="grow">
      <slot />
    </main>
    <app-footer />
    <!-- Floating CTAs, dialogs triggered from layout go here -->
  </div>
</template>
```

**Rules:**
- Global interactive elements (floating form triggers, global dialogs) live in the layout, not in individual pages.
- The layout should not contain data-fetching logic.

### Section Components

Each component owns one section of a page. Self-contained, stateless (props from parent if needed, but prefer zero props for static content):

```vue
<!-- components/home/HeroSection.vue -->
<template>
  <section class="...">
    <!-- Markup -->
  </section>
</template>

<script setup lang="ts">
// Import only what this section needs
</script>

<style scoped></style>
```

**Rules:**
- One section per file.
- Sub-components of a complex section go in a subfolder: `components/contact/cost-simulation/Small.vue`.
- `<style scoped>` block always present (even if empty) — signals intent that styles are local.
- Never call `useFetch` / make API calls in a section component. Data fetching belongs in pages or layouts.

### UI Primitives (components/ui/)

shadcn-nuxt generates these. You **own** them — edit freely:

```typescript
// components/ui/button/index.ts
export { default as Button } from './Button.vue'
```

Import directly from the component file:
```typescript
import { Button } from '@/components/ui/button'
import { Input } from '@/components/ui/input'
```

**Rules:**
- Never install a new UI component library when you can add a shadcn component with `npx shadcn-vue@latest add [component]`.
- Do not put business content in UI primitives — they are structural shells, not section components.
- `cn()` from `~/lib/utils` for conditional class merging inside primitives.

### Server API Routes

All secrets and webhook calls live here. Never in the browser:

```typescript
// server/api/slack.post.ts  →  POST /api/slack
export default defineEventHandler(async (event) => {
  const config = useRuntimeConfig()
  const body = await readBody(event)

  if (!config.slackWebhookUrl) {
    throw createError({ statusCode: 500, statusMessage: 'Slack not configured' })
  }

  // ... call external service using config.slackWebhookUrl
})
```

Call from client components using `useFetch`:
```typescript
const { status } = await useFetch('/api/slack', { method: 'POST', body: payload })
```

**Rules:**
- Every secret is a `runtimeConfig` key (server-only, no `public:` prefix).
- Validate that secrets are present before using them — throw a `500` if missing, never silently fail.
- Use `createError()` for all error responses, never `throw new Error()`.
- HTTP method is part of the filename: `.post.ts`, `.get.ts`, `.delete.ts`.

### Plugins

```typescript
// plugins/gsap.client.ts  — .client.ts = runs only in the browser
import { gsap } from 'gsap'
import { ScrollTrigger } from 'gsap/all'

export default defineNuxtPlugin(() => {
  gsap.registerPlugin(ScrollTrigger)
  return {
    provide: {
      gsap,
      ScrollTrigger,
    },
  }
})
```

**Rules:**
- Any library that accesses `window`, `document`, or browser APIs: use `.client.ts` suffix.
- Libraries safe for SSR: use `.ts` suffix (universal).
- Provide values via `provide:` return — access in components as `const { $gsap } = useNuxtApp()`.

## Key Conventions

1. **`ssr: false`** — this site is SPA mode. No hydration, no SSR complexity.
2. **Tailwind CSS v4** — configured via `@tailwindcss/vite` plugin and `assets/css/tailwind.css`. No `tailwind.config.js`.
3. **CSS custom properties for theming** — colors and radii defined as CSS vars in `tailwind.css`, mapped to Tailwind tokens via `@theme inline`.
4. **`cn()` for conditional classes** — always use `cn(baseClasses, conditionalClasses)` inside UI primitives. In section components, Tailwind classes can be inline.
5. **Auto-import** — Nuxt auto-imports composables (`useHead`, `useFetch`, `useRouter`), Vue APIs (`ref`, `computed`), and components. Do not manually import these.
6. **Assets vs public** — source images referenced in Vue templates go in `assets/imgs/`. Static files served as-is (PDFs, OG images, favicon) go in `public/`.
7. **No Pinia** — this is a static marketing site. State management is not needed. If a page needs to share state between sections, use provide/inject or props.
8. **Toast notifications** — use `vue-sonner` for all user feedback on form submission. Import `Toaster` in the layout, use `toast.success()` / `toast.error()` in submission handlers.

## Runtime Config Pattern

```typescript
// nuxt.config.ts
runtimeConfig: {
  slackWebhookUrl: process.env.NUXT_SLACK_WEBHOOK_URL || '',
  // Public values (exposed to client) go under public:
  // public: { apiBase: '/api' }
}
```

Server-only keys (no `public:` prefix) are **never** sent to the browser. Access only in `server/` files via `useRuntimeConfig()`.

## Animation Strategy

Layer animations from simplest to most complex. Stop at the layer that meets the need:

1. **Tailwind CSS Motion** (`motion-*` classes) — entry animations, oscillation, translate loops. Zero JavaScript.
2. **`tw-animate-css` + custom `@keyframes`** — CSS-only marquees, continuous loops.
3. **GSAP** (`$gsap`, `$ScrollTrigger` from plugin) — scroll-driven animations, complex timelines. Use only when CSS cannot achieve the effect.

```html
<!-- Layer 1: Tailwind Motion — prefer this -->
<div class="motion-translate-y-in-100 motion-duration-[1s]">Fade in from below</div>

<!-- Layer 2: Custom keyframe (defined in tailwind.css) -->
<ul class="animate-marquee">logos...</ul>

<!-- Layer 3: GSAP — only when necessary -->
<script setup lang="ts">
const { $gsap, $ScrollTrigger } = useNuxtApp()
onMounted(() => { $gsap.from(el.value, { opacity: 0, scrollTrigger: {...} }) })
</script>
```
