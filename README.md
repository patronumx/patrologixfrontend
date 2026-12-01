# Patrologix Frontend

React + Vite portal for the Patrologix medical billing workflow (marketing site, staff login and the
role-based dashboards for Operations, Billing, Payment Posting, AR/Denial and Admin).

## Run locally

```powershell
npm install
npm run dev
```

Opens on http://localhost:5173 and talks to the API at http://localhost:8000 by default.

## Configuration

| Variable | Purpose |
| --- | --- |
| `VITE_API_URL` | Base URL of the backend, without `/api` (e.g. `https://patrologix-api.onrender.com`) |

## Deploy to Vercel

1. Import this repository in Vercel (framework preset: **Vite**).
2. Add the environment variable `VITE_API_URL` = your Render API URL.
3. Deploy. `vercel.json` rewrites all routes to `index.html` so client-side routes work on refresh.
4. Add the resulting Vercel URL to the backend's `CORS_ALLOWED_ORIGINS` on Render.

## Search engines and AI agents

The React app renders in the browser, so crawlers that don't run JavaScript would see an empty page. `npm run build`
therefore runs `scripts/prerender.mjs` after Vite, which reads the page text in `content/pages/*.md` and writes:

- `dist/_html/<page>.html`: the real HTML each public URL serves (full text, meta tags, JSON-LD). React replaces it on load.
- `dist/_md/<page>.md`: the same page as Markdown, served when a request sends `Accept: text/markdown`
- `llms.txt`, `llms-full.txt`, `sitemap.xml`, `robots.txt`, and a `404.html` that returns a real HTTP 404

`vercel.json` maps the public URLs to those files. **When you change wording on a public page, update the matching
file in `content/pages/` too.** When you add a public page, add a Markdown file there and its name to the route
lists in `vercel.json` (the build fails if you forget). Set `SITE_URL` in Vercel if the site moves to a custom domain.

## Scripts

- `npm run dev` · development server
- `npm run build` · production build to `dist/`
- `npm run lint` · ESLint
