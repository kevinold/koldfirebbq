# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev      # Start dev server at localhost:4321
npm run build    # Build production site to ./dist/
npm run preview  # Preview production build locally
```

## Architecture

This is an Astro 5 site (koldfirebbq.com) using the basics starter template.

**Key directories:**
- `src/pages/` - File-based routing (`.astro` files become pages)
- `src/layouts/` - Page layouts with `<slot />` for content
- `src/components/` - Reusable Astro components
- `src/assets/` - Images and assets processed by Astro
- `public/` - Static assets served as-is

**Astro component structure:**
```astro
---
// Frontmatter: runs at build time (server-side)
import Component from './Component.astro';
const data = await fetchData();
---
<!-- Template: HTML with component syntax -->
<Component />

<style>
  /* Scoped styles by default */
</style>
```

TypeScript is configured with Astro's strict preset.
