# Portfolio — Pyie Sone Aung

Personal portfolio page: Cloud Infrastructure & SRE Leader.

Static site (single `index.html`), configured for deployment on **Vercel** with **Node.js 26.x** (see `engines` in `package.json` and `.nvmrc`).

## Deploy on Vercel

1. Go to [vercel.com/new](https://vercel.com/new) and import this repository.
2. Framework preset: **Other** (no build step needed — `vercel.json` already sets this).
3. Node.js version: **26.x** (Project Settings → General → Node.js Version, if you ever need to change it).
4. Click **Deploy**.

Every push to `main` triggers a new production deployment automatically.

## Run locally

```bash
npx serve .
```

Then open http://localhost:3000
