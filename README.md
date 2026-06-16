# Capstone: E‑Commerce Product Catalog

Production-ready full-stack web application demonstrating a modular frontend, client-side routing, optimized assets, and a deployable backend API.

## Live Demo
- Live Demo: Replace this placeholder with your deployed URL: https://example.com

## Expected Outcome
- A public, production-ready site that showcases browsing, searching, and viewing product details.
- Modular frontend with client-side routing and route-based code-splitting.
- Optimized assets and build pipeline for fast page loads.
- Stable backend API serving product data and ready for deployment.

## Repo Structure
- `client/` — Vite + React frontend
- `server/` — Express REST API serving product data
- `README.md` — This file

## Quick Start (local)
1. Install dependencies for both services:

```bash
cd client
npm install

cd ../server
npm install
```

2. Run the server (ports shown):

```bash
cd server
npm run start
# server runs on http://localhost:5000
```

3. Run the client dev server:

```bash
cd client
npm run dev
# client runs on http://localhost:5173 by default
```

4. Open the client and it will call the API at `http://localhost:5000/api`.

## Build for production
1. Build the client:

```bash
cd client
npm run build
```

2. Serve the built assets with any static host (Vercel/Netlify/Render) or combine with the server.

## Deployment Guidance
- Vercel: Deploy the `client` as a static app (set build command `npm run build`, output `dist`). Deploy the `server` as a separate project (or convert endpoints to serverless functions). Vercel supports monorepo setups — configure each project in the dashboard.
- Netlify: Deploy `client` as a static site. For serverless API, use Netlify Functions or host `server` on Render/Heroku.
- Render: Create two services — a static site (or web service serving the built client) and a web service for the Express API. Use a `Dockerfile` or direct Node service.

## Optimization Notes
- Use `srcset` and responsive images; serve modern formats (WebP/AVIF) where possible.
- Enable gzip/brotli compression on the server or host.
- Use code-splitting and lazy-loading for route-level components.
- Set caching headers for static assets.

## Further Improvements
- Add database-backed persistence and authentication.
- Add CI (GitHub Actions) to run tests and deploy on merge.
- Add analytics, monitoring, and automated smoke tests.

---
If you want, I can (1) customize this scaffold for a chosen framework variant, (2) add Docker + Render/Vercel config, or (3) create a production deploy for you with step-by-step commands.

## Deployment Configs (included)
This repo includes example configuration files and guidance for deploying the client and server across common hosting providers.

- Vercel: [vercel.json](vercel.json) — monorepo configuration to build the `client` as a static site and deploy the `server` as a Node function. Replace any placeholder values in the Vercel dashboard as needed.

- Netlify: [netlify.toml](netlify.toml) — builds the `client` and publishes `client/dist`. API requests are proxied to an external server URL; update the `to` value with your API host.

- Render: [render.yaml](render.yaml) — example service definitions for deploying the `server` (web service) and `client` (static site). Replace `<YOUR_REPO_GIT_URL>` with your repository URL.

### Quick Deploy Steps

Vercel (recommended for monorepo):
1. Install Vercel CLI or use the Vercel dashboard.
2. Import the repository and create two projects or use the monorepo setup.
3. For the client project, set build command: `npm --prefix client run build` and publish directory: `client/dist`.
4. For the server project, set the runtime to Node and ensure environment variables are configured.

Netlify (client only + external API):
1. In Netlify, connect the repo and set the build command to `npm --prefix client run build`.
2. Set the publish directory to `client/dist`.
3. Update `netlify.toml` redirect `to` URL to point at your API host.

Render (both services):
1. Add two services in Render (a Web Service for the server and a Static Site for the client).
2. Use the build commands in `render.yaml` and point each service to the corresponding `path`.
3. Set environment variables and deploy.

### Environment variables
- Create a `.env` or set provider secrets for any production API keys, DB URLs, or credentials. Add `.env.example` to the repo listing the expected variables.

---
Deployment help: tell me which provider you prefer (Vercel, Netlify, or Render) and whether you want me to create CI (GitHub Actions) or Docker files, and I will add the exact configs and step-by-step deploy commands.
