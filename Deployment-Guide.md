# Deployment Guide

This guide covers how to take the `@hypecavess/turbo` monorepo from development to a production environment.

## Build Pipelines

We use `turbo build` to run distinct build scripts for each application.

```bash
pnpm build
```

This command will:
1.  Build `@repo/ui` and other packages (transpiling TS to JS).
2.  Build `apps/web` (Next.js production build).
3.  Build `apps/api` (Transpile TS to JS, usually output to `dist/`).

## Deployment Strategies

### Strategy A: Vercel (Recommended for Web)
Since we use Next.js, **Vercel** is the easiest deployment target for `apps/web`.
1.  Connect your GitHub repository to Vercel.
2.  Vercel automatically detects the Monorepo (Turborepo).
3.  **Root Directory:** Leave as root.
4.  **Framework Preset:** Next.js.
5.  **Environment Variables:** Add your `.env` content here.
6.  **Build Command:** `cd apps/web && npx next build` (or let Turbo handle it).

### Strategy B: Docker (Recommended for API & Self-Hosting)
For the API (and optionally the Web app if self-hosting on VPS), Docker is the standard.

**General Dockerfile Approach:**
You need a "pruned" Dockerfile because monorepos have complex dependencies. Turborepo provides a command `turbo prune` to generate a lightweight slice of the monorepo for Docker builds.

*(Plan to add a `Dockerfile` to `apps/api`)*

Example steps for a production VPS:
1.  **Build the Image:**
    ```bash
    docker build -f apps/api/Dockerfile -t my-api .
    ```
2.  **Run the Container:**
    ```bash
    docker run -p 3001:3001 --env-file apps/api/.env my-api
    ```

## Environment Variables in Production

**CRITICAL:** Never commit `.env` files.
*   **Next.js (`apps/web`):** Variables prefixed with `NEXT_PUBLIC_` are baked into the JS bundle at build time. All others are server-only.
*   **Fastify (`apps/api`):** All variables are read at runtime. Ensure your hosting provider (Railway, Render, AWS) has these variables set in their dashboard.

## Health Checks
The API exposes a health check endpoint:
*   `GET /health` or `GET /api/health`
*   Use this for Load Balancer probes (AWS ALB, K8s Liveness Probe).
*   Response: `{"status": "ok"}`.
