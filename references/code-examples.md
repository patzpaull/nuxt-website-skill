# Code Examples

Reference implementations for every layer of the Nuxt 4 website architecture. Pull from here when building any part of the site.

---

## nuxt.config.ts (Full Template)

```typescript
import tailwindcss from '@tailwindcss/vite'

export default defineNuxtConfig({
  compatibilityDate: '2025-05-15',
  devtools: { enabled: true },
  ssr: false,

  css: ['~/assets/css/tailwind.css'],

  vite: {
    plugins: [tailwindcss()],
  },

  runtimeConfig: {
    // Server-only secrets (never sent to browser)
    slackWebhookUrl: process.env.NUXT_SLACK_WEBHOOK_URL || '',
    // Public values go under public:
    // public: { apiBase: '/api' }
  },

  site: {
    url: 'https://example.co.tz',
    name: 'My Site',
  },

  modules: [
    'shadcn-nuxt',
    '@nuxt/icon',
    '@vueuse/nuxt',
    '@nuxt/image',
    '@nuxt/scripts',
    '@nuxtjs/google-fonts',
    '@nuxt/fonts',
    '@nuxtjs/sitemap',
    '@nuxtjs/robots',
  ],

  scripts: {
    registry: {
      googleAnalytics: { id: 'G-XXXXXXXXXX' },
    },
  },

  googleFonts: {
    families: { 'Noto Sans': '200..700' },
  },

  shadcn: {
    prefix: '',
    componentDir: './components/ui',
  },

  app: {
    layoutTransition: { name: 'slide', mode: 'out-in' },
    head: {
      title: 'My Site | Tagline',
      meta: [
        { charset: 'utf-8' },
        { name: 'viewport', content: 'width=device-width, initial-scale=1.0' },
        { name: 'robots', content: 'index, follow' },
        { name: 'description', content: 'Site description.' },
        { property: 'og:title', content: 'My Site | Tagline' },
        { property: 'og:type', content: 'website' },
        { property: 'og:image', content: '/img/og-thumbnail.png' },
        { name: 'twitter:card', content: 'summary_large_image' },
      ],
      link: [
        { rel: 'icon', type: 'image/x-icon', href: '/favicon.ico' },
        { rel: 'canonical', href: 'https://example.co.tz' },
        { rel: 'manifest', href: '/manifest.webmanifest' },
      ],
    },
  },
})
```

---

## app.vue

```vue
<template>
  <NuxtLoadingIndicator />
  <NuxtLayout>
    <NuxtPage />
  </NuxtLayout>
</template>

<style>
.layout-enter-active,
.layout-leave-active {
  transition: all 0.4s;
}
.layout-enter-from,
.layout-leave-to {
  filter: grayscale(1);
}
</style>
```

---

## layouts/default.vue

```vue
<template>
  <div class="flex flex-col min-h-screen">
    <app-header />
    <main class="grow">
      <slot />
    </main>
    <app-footer />

    <!-- Global floating CTA -->
    <div class="fixed z-50 bottom-6 left-1/2 -translate-x-1/2">
      <Dialog>
        <DialogTrigger as-child>
          <div class="bg-[#1482C1]/80 backdrop-blur-md rounded-full px-6 py-3 motion-preset-oscillate motion-duration-[3s] cursor-pointer shadow-2xl flex items-center gap-2">
            <Icon name="material-symbols-light:measuring-tape" class="w-6 h-6 text-white" />
            <span class="text-white font-medium">Free Size Check</span>
          </div>
        </DialogTrigger>
        <DialogContent class="sm:max-w-lg">
          <DialogHeader>
            <DialogTitle>Schedule Your Visit</DialogTitle>
            <DialogDescription>Book your free site assessment.</DialogDescription>
          </DialogHeader>
          <!-- Form here — see forms.md for full pattern -->
        </DialogContent>
      </Dialog>
    </div>

    <Toaster rich-colors position="bottom-right" />
  </div>
</template>

<script setup lang="ts">
import { Toaster } from 'vue-sonner'
import 'vue-sonner/style.css'
import { Dialog, DialogContent, DialogDescription, DialogHeader, DialogTitle, DialogTrigger } from '@/components/ui/dialog'
import { Button } from '@/components/ui/button'
</script>
```

---

## Page (Orchestrator)

```vue
<!-- pages/about.vue -->
<template>
  <about-hero />
  <about-why-we-started />
  <about-our-vision />
  <about-our-team />
</template>

<script setup lang="ts">
useHead({
  title: 'About Us | My Site',
  link: [{ rel: 'canonical', href: 'https://example.co.tz/about/' }],
})
</script>
```

---

## Section Component

```vue
<!-- components/home/HeroSection.vue -->
<template>
  <section class="relative min-h-screen flex items-center">
    <div class="max-w-(--ui-container) mx-auto px-4 grid grid-cols-1 lg:grid-cols-2 gap-12">
      <div>
        <h1 class="text-4xl lg:text-6xl font-bold lg:motion-blur-in-sm lg:motion-duration-[1s]">
          Your Headline Here
        </h1>
        <p class="mt-4 text-muted-foreground text-lg">
          Supporting copy that explains your value proposition.
        </p>
        <div class="mt-8 flex gap-4 lg:motion-translate-y-in-100 lg:motion-duration-[1s]">
          <Button size="lg" as-child>
            <NuxtLink to="/contact-us">Get Started</NuxtLink>
          </Button>
          <Button size="lg" variant="outline" as-child>
            <NuxtLink to="/prices">See Pricing</NuxtLink>
          </Button>
        </div>
      </div>
      <div>
        <NuxtImg
          src="~/assets/imgs/home_page/hero.webp"
          alt="Hero image"
          width="600"
          height="500"
          loading="eager"
          class="w-full rounded-xl"
        />
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { Button } from '@/components/ui/button'
</script>

<style scoped></style>
```

---

## Section with Sub-Components

```vue
<!-- components/contact/CostSimulation.vue -->
<template>
  <section class="py-16">
    <div class="max-w-(--ui-container) mx-auto px-4">
      <h2 class="text-3xl font-bold text-center mb-8">Estimate Your Cost</h2>
      <Tabs default-value="small">
        <TabsList class="grid w-full grid-cols-3">
          <TabsTrigger value="small">Small</TabsTrigger>
          <TabsTrigger value="medium">Medium</TabsTrigger>
          <TabsTrigger value="large">Large</TabsTrigger>
        </TabsList>
        <TabsContent value="small"><contact-cost-simulation-small /></TabsContent>
        <TabsContent value="medium"><contact-cost-simulation-medium /></TabsContent>
        <TabsContent value="large"><contact-cost-simulation-large /></TabsContent>
      </Tabs>
    </div>
  </section>
</template>

<script setup lang="ts">
import { Tabs, TabsContent, TabsList, TabsTrigger } from '@/components/ui/tabs'
</script>

<style scoped></style>
```

---

## Server API Route

```typescript
// server/api/slack.post.ts  →  POST /api/slack
import https from 'node:https'

export default defineEventHandler(async (event) => {
  const config = useRuntimeConfig()
  const body = await readBody(event)

  if (!config.slackWebhookUrl) {
    console.error('NUXT_SLACK_WEBHOOK_URL is not set')
    throw createError({
      statusCode: 500,
      statusMessage: 'Server configuration error',
    })
  }

  const payload = {
    blocks: [
      {
        type: 'section',
        text: { type: 'mrkdwn', text: '<!channel> *New inquiry from website*' },
      },
      { type: 'divider' },
      {
        type: 'section',
        fields: [
          { type: 'mrkdwn', text: `*Name:*\n${body.fullname || 'N/A'}` },
          { type: 'mrkdwn', text: `*Phone:*\n${body.phone || 'N/A'}` },
          { type: 'mrkdwn', text: `*Service:*\n${body.service || 'N/A'}` },
        ],
      },
      {
        type: 'section',
        text: { type: 'mrkdwn', text: `*Message:*\n${body.message || '_No message_'}` },
      },
      {
        type: 'context',
        elements: [{ type: 'mrkdwn', text: `Time: ${new Date().toLocaleString()}` }],
      },
    ],
  }

  return await new Promise((resolve, reject) => {
    const url = new URL(config.slackWebhookUrl)
    const postData = JSON.stringify(payload)

    const req = https.request(
      {
        hostname: url.hostname,
        port: 443,
        path: url.pathname + url.search,
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          'Content-Length': Buffer.byteLength(postData),
        },
      },
      (res) => {
        let data = ''
        res.on('data', (chunk) => { data += chunk })
        res.on('end', () => {
          if (res.statusCode && res.statusCode >= 200 && res.statusCode < 300) {
            resolve({ success: true })
          } else {
            reject(new Error(`Slack error ${res.statusCode}: ${data}`))
          }
        })
      }
    )

    req.on('error', reject)
    req.setTimeout(10_000, () => {
      req.destroy()
      reject(new Error('Slack request timed out'))
    })
    req.write(postData)
    req.end()
  })
})
```

---

## Plugin (Browser-Only Library)

```typescript
// plugins/gsap.client.ts
import { gsap } from 'gsap'
import { ScrollTrigger } from 'gsap/all'

export default defineNuxtPlugin(() => {
  gsap.registerPlugin(ScrollTrigger)
  return {
    provide: { gsap, ScrollTrigger },
  }
})
```

Usage in a component:

```typescript
const { $gsap, $ScrollTrigger } = useNuxtApp()
const el = ref<HTMLElement | null>(null)

onMounted(() => {
  $gsap.from(el.value, {
    opacity: 0,
    y: 60,
    scrollTrigger: {
      trigger: el.value,
      start: 'top 80%',
    },
  })
})
```

---

## assets/css/tailwind.css (Theme Template)

```css
@import "tailwindcss";
@import "tw-animate-css";
@plugin "tailwindcss-motion";

@custom-variant dark (&:is(.dark *));

@theme inline {
  /* Map CSS vars to Tailwind color tokens */
  --color-background: var(--background);
  --color-foreground: var(--foreground);
  --color-primary: var(--primary);
  --color-primary-foreground: var(--primary-foreground);
  --color-muted: var(--muted);
  --color-muted-foreground: var(--muted-foreground);
  --color-border: var(--border);
  --color-input: var(--input);

  /* Layout tokens */
  --ui-header-height: 4rem;
  --ui-container: 90rem;  /* max-width for content: max-w-(--ui-container) */

  /* Radius scale */
  --radius-sm: calc(var(--radius) - 4px);
  --radius-md: calc(var(--radius) - 2px);
  --radius-lg: var(--radius);

  /* Custom animations */
  --animate-marquee: marquee 40s linear infinite;

  @keyframes marquee {
    0% { transform: translateX(0%); }
    100% { transform: translateX(-100%); }
  }
}

:root {
  --background: oklch(1 0 0);
  --foreground: oklch(0.145 0 0);
  --primary: oklch(0.205 0 0);
  --primary-foreground: oklch(0.985 0 0);
  --muted: oklch(0.97 0 0);
  --muted-foreground: oklch(0.556 0 0);
  --border: oklch(0.922 0 0);
  --input: oklch(0.922 0 0);
  --radius: 0.625rem;
}

.dark {
  --background: oklch(0.145 0 0);
  --foreground: oklch(0.985 0 0);
  /* ... dark overrides */
}
```

---

## lib/utils.ts

```typescript
import { type ClassValue, clsx } from 'clsx'
import { twMerge } from 'tailwind-merge'

export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}
```

Use inside UI primitives for conditional class merging:

```vue
<button :class="cn('base-class px-4 py-2', props.class, { 'opacity-50': disabled })">
```

---

## Marquee Animation

```vue
<!-- components/home/Clients.vue -->
<template>
  <section class="overflow-hidden py-12">
    <div class="flex">
      <!-- Duplicate list for seamless loop -->
      <ul class="flex shrink-0 animate-marquee [&_li]:mx-8">
        <li v-for="logo in logos" :key="logo.name">
          <NuxtImg :src="logo.src" :alt="logo.name" width="120" height="40" />
        </li>
      </ul>
      <ul class="flex shrink-0 animate-marquee [&_li]:mx-8" aria-hidden="true">
        <li v-for="logo in logos" :key="logo.name + '-dup'">
          <NuxtImg :src="logo.src" :alt="logo.name" width="120" height="40" />
        </li>
      </ul>
    </div>
  </section>
</template>
```

The `animate-marquee` class uses the `--animate-marquee` token defined in `tailwind.css`.

---

## Carousel (Testimonials)

```vue
<template>
  <Carousel :plugins="[Autoplay({ delay: 6000 })]" class="w-full">
    <CarouselContent>
      <CarouselItem v-for="item in testimonials" :key="item.id" class="md:basis-1/2 lg:basis-1/3">
        <Card>
          <CardContent class="p-6">
            <p class="text-muted-foreground">{{ item.quote }}</p>
            <p class="mt-4 font-semibold">{{ item.name }}</p>
          </CardContent>
        </Card>
      </CarouselItem>
    </CarouselContent>
    <CarouselPrevious />
    <CarouselNext />
  </Carousel>
</template>

<script setup lang="ts">
import Autoplay from 'embla-carousel-autoplay'
import { Carousel, CarouselContent, CarouselItem, CarouselNext, CarouselPrevious } from '@/components/ui/carousel'
import { Card, CardContent } from '@/components/ui/card'
</script>
```

---

## AppHeader.vue (Nav Pattern)

```vue
<template>
  <header class="sticky top-0 z-40 bg-white/90 backdrop-blur-md border-b border-border">
    <nav class="max-w-(--ui-container) mx-auto px-4 h-(--ui-header-height) flex items-center justify-between">
      <!-- Logo -->
      <NuxtLink to="/" class="flex items-center gap-2">
        <NuxtImg src="~/assets/icons/logo.svg" alt="Logo" width="120" height="40" />
      </NuxtLink>

      <!-- Desktop nav -->
      <ul class="hidden lg:flex items-center gap-8 text-sm font-medium">
        <li v-for="link in navLinks" :key="link.href">
          <NuxtLink
            :to="link.href"
            class="text-foreground/70 hover:text-foreground transition-colors"
            active-class="text-foreground"
          >
            {{ link.label }}
          </NuxtLink>
        </li>
      </ul>

      <!-- Mobile nav (Sheet) -->
      <Sheet>
        <SheetTrigger as-child class="lg:hidden">
          <Button variant="ghost" size="icon">
            <Icon name="material-symbols:menu" class="w-6 h-6" />
          </Button>
        </SheetTrigger>
        <SheetContent side="right">
          <nav class="flex flex-col gap-4 mt-8">
            <NuxtLink v-for="link in navLinks" :key="link.href" :to="link.href" class="text-lg font-medium">
              {{ link.label }}
            </NuxtLink>
          </nav>
        </SheetContent>
      </Sheet>
    </nav>
  </header>
</template>

<script setup lang="ts">
import { Button } from '@/components/ui/button'
import { Sheet, SheetContent, SheetTrigger } from '@/components/ui/sheet'

const navLinks = [
  { href: '/', label: 'Home' },
  { href: '/about', label: 'About' },
  { href: '/prices', label: 'Pricing' },
  { href: '/contact-us', label: 'Contact' },
]
</script>

<style scoped></style>
```
