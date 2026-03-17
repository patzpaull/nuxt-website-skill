# Nuxt 4 Website Architecture Skill

An opinionated architecture skill for Claude Code that guides Nuxt 4 marketing/landing website development. Covers SPA mode, section-based component organisation, shadcn-nuxt primitives, Tailwind CSS v4, vee-validate + Zod forms, Nitro server routes for secrets, SEO modules, and animation strategy.

Derived from the `bbtz_website_v5` production codebase (Baridi Baridi Tanzania).

## Compatibility

- Nuxt 4 (Vue 3, Node.js 20+)
- TypeScript 5+
- Tailwind CSS v4 (`@tailwindcss/vite`)
- shadcn-nuxt + reka-ui
- vee-validate 4 + Zod 3
- @nuxt/image, @nuxtjs/seo, @nuxtjs/sitemap, @nuxtjs/robots

## Installation

### Option 1 — Claude Code skills directory (recommended)

```bash
# Copy into your user-level Claude skills directory
cp -r nuxt-website-skill ~/.claude/skills/nuxt-website

# Or clone directly
git clone <repo-url> ~/.claude/skills/nuxt-website
```

### Option 2 — Project-local skill

```bash
# Add to your project's .claude/skills directory
mkdir -p .claude/skills
cp -r nuxt-website-skill .claude/skills/nuxt-website
```

## What It Covers

| File | Contents |
|------|----------|
| `SKILL.md` | Core architecture rules, project structure, layer responsibilities, key conventions |
| `references/decisions.md` | 11 architectural decisions with rationale, trade-offs, and rejected alternatives |
| `references/code-examples.md` | Full templates for every layer: nuxt.config, layout, pages, section components, server routes, plugins, CSS theme, carousel, header |
| `references/forms.md` | vee-validate + Zod patterns, dialog forms, loading states, time-based UI, toast setup, Zod schema recipes |
| `references/seo.md` | Global head config, per-page useHead/useSeoMeta, sitemap/robots automation, Google Fonts, JSON-LD, SEO checklist |

## When the Skill Activates

Claude will use this skill automatically when you're working on a Nuxt 4 website and:

- Asking about project structure, component organisation, or page composition
- Creating pages, layouts, section components, UI primitives, plugins, or server routes
- Working with forms (vee-validate, Zod, shadcn form components)
- Setting up or overriding SEO metadata
- Adding animations (Tailwind Motion, GSAP, carousels, marquees)
- Handling secrets, runtime config, or Nitro server API routes
- Referencing shadcn-nuxt, @nuxt/image, @nuxtjs/seo, or Tailwind CSS v4

## Key Principles

1. **Pages are orchestrators** — a page is a list of section components, nothing more
2. **Components colocate with their page** — `components/home/`, `components/about/`, not atomic design layers
3. **UI primitives are owned** — shadcn-nuxt generates into `components/ui/`; edit them freely
4. **Secrets stay server-side** — all API keys and webhook URLs live in `runtimeConfig` and are accessed only in `server/api/` routes
5. **Forms are typed end-to-end** — Zod schema → `toTypedSchema` → `useForm` → typed `handleSubmit`
6. **Animations are declarative first** — Tailwind CSS Motion utilities before reaching for GSAP scripting

## License

MIT — see [LICENSE](./LICENSE)
