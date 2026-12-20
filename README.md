# Astro bio page

A one-page bio / link page built with [Astro](https://astro.build).

## Make it yours

Edit **`src/data/profile.ts`**: name, bio, links, interests, facts.
Put your own picture in `public/` (for example `public/avatar.png`) and point `avatar` at `/avatar.png`.

## Run it

```bash
npm install
npm run dev      # local preview at http://localhost:4321
npm run build    # static site goes to dist/
```

## Deploy

Upload the `dist/` folder or connect the repo to Netlify, Vercel, Cloudflare Pages or GitHub Pages.
It's a fully static site, no server needed.

## Structure

```
public/            favicon + avatar (served as-is)
src/data/          profile.ts (your content)
src/components/    LinkButton.astro
src/layouts/       Layout.astro (html shell)
src/pages/         index.astro (the page)
src/styles/        global.css
```
