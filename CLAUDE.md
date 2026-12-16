# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Personal portfolio website for Dr. Amol Prakash, deployed via GitHub Pages at [https://dramolprakash.github.io](https://dramolprakash.github.io). Built with Next.js 14 (App Router, static export) and Tailwind CSS.

## Commands

```bash
npm run dev      # Local dev server at http://localhost:3000
npm run build    # Static export to out/ (GitHub Pages artifact)
npm run lint     # ESLint
```

Deployment is fully automated: push to `main` → GitHub Actions builds → deploys to GitHub Pages via `actions/deploy-pages`. You must enable **GitHub Pages → Source: GitHub Actions** in the repo settings for this to work.

## Architecture

### Tech Stack
- **Next.js 14** App Router with `output: 'export'` (static site, no server)
- **Tailwind CSS** for all styling
- **`@lucasmarkes/hairline`** — provides the `<Terrain>` and `<Slow>` decorative animated widgets

### File Layout

```
src/
  app/
    page.tsx          # Entire site in one file — nav, hero, projects, apps, certs, footer
    layout.tsx        # Root layout with <head> metadata and Google Fonts (Inter)
    globals.css       # Minimal global styles: body font/color, Tailwind directives
  lib/
    data.ts           # ALL site content (personal info, projects, certifications, etc.)
                      #   Edit here to update text without touching page.tsx
public/
  assets/
    headshot_circle.png   # Headshot used in Hero section
    resume.pdf            # Resume PDF served at /assets/resume.pdf
  .nojekyll             # Prevents GitHub Pages from running Jekyll
```

There is **no components directory** — everything is inline in `page.tsx`. Two local component functions live at the top of `page.tsx`:
- `ProjectCard` — renders a single project row (arrow, title, github link, demo badge, tools, metric)
- `CertCard` — renders a single certification row (arrow, name, verify badge, issuer, year)

### Design System
White/manila theme — no dark mode:
- Background: `#EBDBBC` (manila/warm white)
- Text: `#3D2B1F` (dark brown)
- Borders: `black/[0.12]` (subtle)
- Hover states: `black/[0.05]` background, `[#3D2B1F]/50` border
- Font: Inter (loaded from Google Fonts in `layout.tsx`)

### Cursor Animation
The blinking `_` cursor after the name cycles through `CURSOR_COLORS` every tick (530 ms interval). To change colors, edit the `CURSOR_COLORS` array in `page.tsx`.

### Content Updates
All editable content lives in `src/lib/data.ts`. Imports used by `page.tsx`: `personal`, `projects`, `certifications`.

The file also exports `stats`, `skills`, `experience`, `education`, `awards`, `testimonials`, and `navLinks` — these are **not currently rendered** but contain complete data for future sections.

### Key Resume/Contact Links
Update these in `src/lib/data.ts → personal`:
- `resumeUrl` — path to resume PDF (currently `/assets/resume.pdf`)
- `calendlyUrl` — Calendly link (currently `'#'` placeholder, not shown on site)
