# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.0] - 2026-03-17

### Added

- Core `SKILL.md` with opinionated section-oriented architecture for Nuxt 4 marketing/landing websites
- Full project structure definition covering pages, layouts, section components, UI primitives, plugins, server API routes, assets, and public directory
- Layer rules for pages (orchestrators), layouts (global chrome), section components (self-contained), UI primitives (shadcn-nuxt owned), server routes (secrets proxy), and plugins (browser-only isolation)
- SPA mode guidance (`ssr: false`) with rationale for content-only marketing sites
- Component colocation by page section (`components/home/`, `components/about/`, etc.) over atomic design
- shadcn-nuxt pattern: generating primitives into `components/ui/` as owned, editable code
- Tailwind CSS v4 CSS-first configuration: `@tailwindcss/vite` plugin, `@theme inline` tokens, CSS custom properties for color/radius/animation
- Animation layering strategy: Tailwind CSS Motion utilities → custom `@keyframes` → GSAP scripting
- Runtime config pattern: server-only secrets via `runtimeConfig`, no `public:` prefix for sensitive values
- Auto-import convention: Nuxt composables (`useFetch`, `useHead`, `useRouter`) and Vue APIs (`ref`, `computed`) require no manual import
- File naming conventions: PascalCase components, kebab-case pages, `[name].client.ts` browser-only plugins, `[name].[method].ts` server routes
- `references/decisions.md` — 11 architectural decisions with rationale, trade-offs, and rejected alternatives
- `references/code-examples.md` — full templates for `nuxt.config.ts`, `app.vue`, default layout, pages, section components, server API routes, plugins, Tailwind CSS theme, `lib/utils.ts`, marquee animation, carousel, and `AppHeader.vue`
- `references/forms.md` — complete vee-validate + Zod patterns: standard form, dialog-modal form, loading state, time-based conditional display, toast notification setup, Zod schema patterns, and required imports checklist
- `references/seo.md` — site-wide baseline in `nuxt.config.ts`, per-page `useHead` overrides, `useSeoMeta`, automatic sitemap/robots via modules, Google Fonts via `@nuxtjs/google-fonts`, JSON-LD structured data, and per-page SEO checklist
- MIT `LICENSE`
- `README.md` with compatibility table, installation options, reference file index, activation triggers, and key principles
