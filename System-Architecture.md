# System Architecture

This project is structured as a **Monorepo** managed by [Turborepo](https://turbo.build/repo). This architecture allows us to share code, configurations, and types seamlessly between multiple applications while ensuring fast, cached builds.

## High-Level Structure

```text
.
├── apps/               # Deployable applications
│   ├── api/            # Backend REST API (Fastify)
│   ├── web/            # Frontend User Interface (Next.js)
│   └── docs/           # Documentation Site (Nextra)
├── packages/           # Shared internal libraries
│   ├── ui/             # Design System & Components
│   ├── types/          # Shared Zod schemas & TS Interfaces
│   ├── utils/          # Common helper functions
│   ├── cli/            # Custom CLI & Scripts
│   └── config-*/       # Shared configurations (ESLint, TS, Tailwind)
└── turbo.json          # Build pipeline definitions
```

## Apps vs. Packages

### Apps (`apps/*`)
*   **Purpose:** These are the actual products that get deployed to production.
*   **Characteristics:** They have their own `build`, `start`, and `dev` scripts. They consume libraries from `packages/`.
*   **Examples:**
    *   `apps/web`: The Next.js dashboard used by end-users.
    *   `apps/api`: The standalone Fastify server providing data.

### Packages (`packages/*`)
*   **Purpose:** Reusable code modules shared across apps.
*   **Characteristics:** They are usually not deployed independently. They are transpiled or bundled into the apps.
*   **internal-packages:** We use `workspace:*` versioning to link these locally.

## Technology Stack

### Backend Layer (`apps/api`)
*   **Framework:** **Fastify v5**. Chosen for its extreme performance (low overhead) and encapsulation model.
*   **Language:** TypeScript (Strict).
*   **Database:** **SQLite** (via `better-sqlite3`) for simplicity and performance in average workloads.
*   **ORM:** **Drizzle ORM**. Provides a type-safe SQL-like API without the runtime overhead of class-based ORMs.
*   **Validation:** **Zod**. Used for validating environment variables and HTTP request bodies.

### Frontend Layer (`apps/web`)
*   **Framework:** **Next.js 15 (App Router)**. Utilizing React Server Components (RSC) for optimal initial load performance.
*   **Styling:** **Tailwind CSS v4**.
*   **State Management:** URL-based state (Nuqs) and React Context for global UI state.

### Shared UI (`packages/ui`)
*   **Pattern:** Headless UI components styled with Tailwind.
*   **Base:** Based on **shadcn/ui** architecture (copy-paste-able resource, but here properly packaged).
*   **Exports:** Components are exported cleanly so both `web` and `docs` can use the exact same button/card styles.

## Data Flow

1.  **Request:** User interacts with `apps/web`.
2.  **API Call:** Next.js Server Actions or Client Components make Fetch requests to `apps/api`.
3.  **Validation:** `apps/api` receives request. Fastify validates body against Shared Zod Schemas (`@repo/types`).
4.  **Persistence:** Drizzle ORM translates request to SQL and queries SQLite.
5.  **Response:** Configured JSON response is sent back.

## Key Design Patterns

*   **Config Presets:** We don't copy-paste `tsconfig.json`. All apps extend `@repo/config-typescript/next` or `@repo/config-typescript/base`.
*   **Type Sharing:** The API Validation schemas (Zod) are defined in `@repo/types`. The Frontend imports *these exact schemas* to validate forms. This ensures the Frontend form validation never drifts from the Backend API validation.