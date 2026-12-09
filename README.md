# Gold's Gym Iloilo — Official Production Website (`goldsgym-iloilo-website`)

> **Live Production Site:** [https://www.goldsgym-iloilo.com](https://www.goldsgym-iloilo.com)  
> **Stack:** Next.js 16 (App Router · Cache Components) · React 19 · TypeScript 5 · Tailwind CSS v4 · Vercel Web Analytics · Node `node:test` (`71/71` passing)

Official high-contrast editorial website for **Gold's Gym Iloilo**, migrated from Framer to a fast, zero-Framer-dependency Next.js 16 codebase with structured local SEO, interactive facility showcase, verified coaches directory, and direct member contact drawer.

---

## Screenshots

| Home Hero (`/`) | Why Gold's Gym & Facility Zones (`/why-gold-s-gym`) |
| :---: | :---: |
| ![Gold's Gym Iloilo Home](docs/screenshots/01-home.png) | ![Why Gold's Gym Iloilo](docs/screenshots/02-why-golds-gym.png) |

| Verified Coaches (`/coaches`) | Reviews & FAQ (`/reviews-faq`) |
| :---: | :---: |
| ![Gold's Gym Iloilo Coaches](docs/screenshots/03-coaches.png) | ![Gold's Gym Iloilo Reviews & FAQ](docs/screenshots/04-reviews-faq.png) |

---

## Key Features

- **Interactive 12-Photo "See the Floor" Gallery:** Keyboard arrow-key navigation, smooth cross-fade with neighbor preloading, covering Gym80 equipment, functional training, parking, showers, lockers, and smart CRs.
- **Verified Iloilo Coaches Showcase (`/coaches`):** Dedicated profiles for the facility's verified coaches synced cleanly from typed content files (`src/content/coaches.ts`).
- **Contact Us Slide-Over Drawer:** Accessible native `<dialog>` slide-over offering 1-click SMS, Email / Gmail compose, and Copy Message actions from every CTA.
- **Live Operating Hours Badge:** Real-time `Asia/Manila` Open/Closed status badge isolated in a client component (`OpenBadge`) for Next.js 16 Cache Components compatibility.
- **Full Technical & Local SEO Stack:**
  - `WebSite`, `HealthClub` (with `logo`, multi-photo `image` array & `amenityFeature`), `FAQPage`, and `BreadcrumbList` JSON-LD structured data.
  - Dynamic `/llms.txt` generated directly from `src/content/` (`app/llms.txt/route.ts`), `robots.txt` (`max-image-preview: large`), `sitemap.xml`, `192×192` transparent `icon.png`, and full-bleed `1200×630` hero OG share card.
  - `data-nosnippet` on footer/ticker/hours tables for clean Google Search snippets, verified in Google Search Console & Bing Webmaster Tools.
- **Performance & Analytics:** Self-hosted optimized web imagery (`npm run images`), zero Framer runtime dependencies, `@vercel/analytics/next` (`<Analytics />`), and **71/71 automated tests**.

---

## Tech Stack

| Layer | Technology |
| --- | --- |
| **Framework & UI** | Next.js 16 (App Router, Cache Components), React 19, TypeScript 5, Tailwind CSS v4 |
| **Content & SEO** | Typed `src/content/*` modules, JSON-LD schemas (`HealthClub`, `FAQPage`, `BreadcrumbList`), dynamic `/llms.txt`, `sitemap.ts`, `robots.ts` |
| **Analytics & Hosting** | Vercel Hosting (`goldsgym-iloilo.com`, apex 308 → `www`), `@vercel/analytics/next` |
| **Testing & Quality** | Node built-in test runner (`node:test`, 71/71 tests), `tsc --noEmit`, ESLint |

---

## Architecture Overview

```mermaid
flowchart LR
  V["Gym Visitor / Search Engine"] --> Edge["Vercel Edge (goldsgym-iloilo.com)"]
  Edge --> App["Next.js 16 App Router"]
  Content["src/content/* (Zones, Coaches, FAQ, Tour)"] --> App
  Content --> LLMS["/llms.txt (Dynamic Route)"]
  Content --> SEO["JSON-LD (HealthClub, FAQPage, BreadcrumbList)"]
  App --> Home["/ (Hero, Floor Gallery, Contact Drawer)"]
  App --> Sub["/why-gold-s-gym · /coaches · /reviews-faq"]
  App --> Hours["OpenBadge (Asia/Manila Client Clock)"]
```

---

## Project Structure

- `src/app/` — Routes `/`, `/why-gold-s-gym`, `/coaches`, `/reviews-faq`, `/llms.txt`, `sitemap.ts`, `robots.ts`, `not-found.tsx`
- `src/content/` — Single source of truth for zones, coaches, reviews, FAQ, SEO metadata, and tour gallery photos
- `src/lib/hours.ts` — Opening-hours logic and live `Asia/Manila` Open/Closed computation
- `src/components/ui/sheet.tsx` — Shared accessible native `<dialog>` slide-over for Contact Us & See the Floor gallery

---

## Commands

| Command | What it does |
| --- | --- |
| `npm run dev` | Local development server (`http://localhost:3000`) |
| `npm run typecheck` | TypeScript strict check (`tsc --noEmit`) |
| `npm run lint` | ESLint |
| `npm test` | Unit & content integrity tests (`node:test`, 71/71 passing) |
| `npm run build` | Production build |
| `npm run images` | Rebuild optimized `public/images/` from source assets |
