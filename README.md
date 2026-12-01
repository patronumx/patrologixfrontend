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

## Scripts

- `npm run dev` · development server
- `npm run build` · production build to `dist/`
- `npm run lint` · ESLint
