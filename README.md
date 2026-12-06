# Warren website

The promo website for **Warren**, a personal finance app that links spending to the day you had (steps, shifts, workouts) and points to where the same basket is cheaper. Made for the AI Hackathon 2026.

The app itself lives in [matebau/warren](https://github.com/matebau/warren). This repo holds only the website, so it can be deployed on its own.

## Stack

Next.js 16.5 (App Router) · React 19 · Tailwind CSS 4 · Motion · Vitest. English and Hungarian (`/en`, `/hu`). Fully static apart from the language redirect on `/`.

## Run it

```bash
npm install
npm run dev
```

Checks: `npm run typecheck`, `npm run lint`, `npx vitest run`, `npm run build`.

## Where things are

- Pages: `src/app/[locale]/` (home, about, contact, privacy, legal, test)
- Text: `src/i18n/en/` and `src/i18n/hu/` (Hungarian: informal "te" on the site, formal "Ön" on the legal pages)
- Legal texts: `src/content/legal/`; contact email and address: `src/lib/site.ts`
- In-browser demo (synthetic data only): `src/components/demo/`, `src/data/demo/`
- Design system: [DESIGN.md](DESIGN.md)

## Deploy

On Vercel, import this repo with the default Next.js settings; no environment variables are needed. Set `SITE_ORIGIN` only if a custom domain is added later.

The official iPhone bezel image (`public/device/iphone-18.png`) is git-ignored because Apple's artwork may not be redistributed in a public repo. Without it the site draws its own phone frame.
