# API Development Guide

The backend service lives in `apps/api` and is built on **Fastify**. It prioritizes type safety, speed, and strict input validation.

## Directory Structure (`apps/api/src`)

*   **`server.ts`**: Entry point. Bootstraps the server.
*   **`app.ts`**: Main application factory. Registers plugins and routes.
*   **`plugins/`**: Encapsulated logic (Auth, Error Handling, DB Connection).
*   **`routes/`**: Route definitions grouped by feature (e.g., `users/`, `auth/`).
*   **`db/`**: Drizzle ORM schema definitions and migration scripts.
*   **`config.ts`**: Environment variable parsing and validation.

## Plugin Architecture

We strictly follow Fastify's encapsulation model. Key plugins:

### 1. Error Handler (`plugins/error-handler.ts`)
Global exception catcher. It normalizes errors (Zod validation errors, Database constraints) into a standard JSON error response format:
```json
{
  "statusCode": 400,
  "error": "Bad Request",
  "message": "Invalid email format"
}
```

### 2. Auth Plugin (`plugins/auth.ts`)
Handles JWT verification. It likely uses `@fastify/jwt`.
*   **Usage:** It decorates the `fastify` instance. Protected routes use a `onRequest: [fastify.authenticate]` hook.

## Creating a New Route

To add a new feature (e.g., "Posts"):

1.  **Define Schema:**
    Create request/response schemas in `@repo/types` (preferable) or locally if private.
2.  **Create Route File:**
    Create `apps/api/src/routes/posts/index.ts`.
    ```typescript
    import { FastifyPluginAsync } from "fastify";

    export const postsRoutes: FastifyPluginAsync = async (fastify) => {
      fastify.get("/", async (request, reply) => {
        return { posts: [] };
      });
    };
    ```
3.  **Register Route:**
    Import and register in `apps/api/src/app.ts`.
    ```typescript
    await app.register(postsRoutes, { prefix: "/api/posts" });
    ```

## Database & Drizzle ORM

We use **Drizzle ORM** with **SQLite** (`better-sqlite3`).

### Schema Definition
Located in `apps/api/src/db/schema.ts`.
```typescript
import { sqliteTable, text, integer } from "drizzle-orm/sqlite-core";

export const users = sqliteTable('users', {
  id: integer('id').primaryKey(),
  email: text('email').notNull().unique(),
});
```

### Migrations
When you change the schema:
1.  Run `pnpm drizzle-kit generate` (checks schema changes).
2.  Run `pnpm drizzle-kit migrate` (applies changes to local DB).

*Check `package.json` scripts for the exact migration commands configured.*

## Security Best Practices

*   **CORS:** Configured in `app.ts` via `@fastify/cors`. Only allows origins defined in `.env`.
*   **Validation:** NEVER trust user input. All route handlers must have a Zod schema for `body`, `querystring`, or `params`. Fastify will automatically reject invalid requests with 400.