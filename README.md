# Ayurniriksha (latest)

Standalone deploy of the current `/ayurniriksha` stack from Vivid Garden.

## Routes

| Path | Page |
|------|------|
| `/` | Redirects to `/ayurniriksha` |
| `/ayurniriksha` | Version picker → opens current Ayurniriksha (`/ayurniriksha-v2`) |
| `/ayurniriksha-v2` | Current Health Screening |
| `/ayurniriksha-v1` | Legacy v1 |
| `/health-screening` | Alias for v2 |
| `/assessment` | Vikruti assessment |

## Local

```bash
npm install
npm run dev
```

## Vercel

Build: `npm run build` · Output: `dist` · SPA rewrites included in `vercel.json`.
