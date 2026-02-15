# Getting Started

This guide will walk you through setting up the **@hypecavess/turbo** monorepo on your local machine. We follow strict version requirements to ensure stability across the workspace.

## Prerequisites

Before cloning the repository, ensure your environment meets these exact specifications. The project enforces these versions via `package.json` engines.

### 1. Node.js (Active LTS)
*   **Required Version:** `v20.0.0` or higher.
*   **Recommendation:** Use [nvm](https://github.com/nvm-sh/nvm) (macOS/Linux) or [nvm-windows](https://github.com/coreybutler/nvm-windows) to manage node versions.
    ```bash
    nvm install 20
    nvm use 20
    ```

### 2. Package Manager (pnpm)
*   **Required Version:** `v10.0.0` or higher.
*   **Why pnpm?** We rely on pnpm's efficient workspace dependency resolution and content-addressable storage for fast installations.
    ```bash
    npm install -g pnpm@latest
    ```

## Installation

### 1. Clone the Repository
```bash
git clone https://github.com/hypecavess/turbo.git
cd turbo
```

### 2. Install Dependencies
Run this command in the root directory. It will recursively install dependencies for all apps and packages.
```bash
pnpm install
```
> **Note:** If you encounter `ELIFECYCLE` errors, ensure you are not using `npm` or `yarn`. This is a `pnpm`-only workspace.

### 3. Environment Configuration
The project uses strict environment validation. You usually cannot run the apps without valid `.env` files. We provide example files for this purpose.

**Backend (API):**
```bash
cp apps/api/.env.example apps/api/.env
```
_Edit `apps/api/.env` if you need to change port settings or secrets._

**Frontend (Web):**
```bash
cp apps/web/.env.example apps/web/.env
```
_Edit `apps/web/.env` to point to your local API instance._

## Running the Project

We use a custom CLI wrapper to orchestrate the dev server.

### Start Development Server
This command starts **all** applications (`web`, `api`, `docs`) in parallel using Turborepo.
```bash
pnpm dev
# OR
turbo run dev
```

*   **Web App:** [http://localhost:3000](http://localhost:3000)
*   **API Health:** [http://localhost:3001/health](http://localhost:3001/health) (Port depends on default config)
*   **Docs:** [http://localhost:3002](http://localhost:3002)

### Running Specific Apps
If you only want to work on one part of the stack, you can filter the scope:
```bash
turbo run dev --filter=@repo/web
turbo run dev --filter=@repo/api
```

## Troubleshooting Setup

*   **"Command not found: turbo"**: If the global CLI isn't installed, use `pnpm turbo run dev` or install the CLI package globally.
*   **Type Errors**: Run `pnpm check-types` to ensure all shared packages are built and types are generated correctly.
*   **Port Conflicts**: Check `.env` files if ports 3000-3002 are already in use on your machine.