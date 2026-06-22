# CHARMÉ — Essential

A presentation-quality, **frontend-only** luxury fragrance experience.
Built with Next.js 15 · TypeScript · Tailwind CSS · Framer Motion · Swiper.

> Phase 1 scope: **Essential** experience only. No backend, payments, auth, or
> admin — all data is dummy data in [`lib/data.ts`](lib/data.ts).

## Run it

```bash
npm install
npm run dev      # http://localhost:3000 (or next free port)
npm run build    # production build — all routes prerender statically
```

## Routes

| Path | Page |
| --- | --- |
| `/` | Cinematic **Entry Selection** — Essential vs Premium split-screen |
| `/essential` | Homepage (hero, featured, best sellers, video reviews, discovery, story, reviews, instagram, newsletter) |
| `/essential/collections` | Collections index |
| `/essential/collections/[slug]` | Collection detail + filtered grid |
| `/essential/products` | Product listing with live filter & sort |
| `/essential/products/[slug]` | Product detail — gallery, note pyramid, longevity/projection meters, sticky add-to-cart, video & related |
| `/essential/discovery-set` | Discovery Set landing |
| `/essential/about` | Brand story |

## Notes

- **Brand colours**: logo black `#000000`, sub-line `#3A3A3A`, gold `#EBCB53`, canvas `#F3F3F3`, bone `#FAF8F3`
  (tokens in [`tailwind.config.ts`](tailwind.config.ts)).
- **Cart** is a client-side demo (React context) with a slide-out drawer — no checkout backend.
- **Logo**: rendered as a typographic CHARMÉ wordmark in
  [`components/Logo.tsx`](components/Logo.tsx). To use a supplied logo asset,
  drop it in `public/` and swap the text for `next/image` there.
- **Imagery** uses Unsplash placeholders (allow-listed in
  [`next.config.mjs`](next.config.mjs)) — replace with real product photography
  before launch.
- **Premium** is intentionally locked ("Opening 2026") per Phase 1.
