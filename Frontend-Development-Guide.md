# Frontend Development Guide

The frontend application (`apps/web`) is a **Next.js 15** application. It serves as the primary interface for users, consuming the API and utilizing the shared design system.

## Tech Stack & Patterns

*   **App Router:** We use the `app/` directory structure.
    *   `page.tsx`: Route UI.
    *   `layout.tsx`: Wrappers for layouts (Navigation, Footer).
    *   `loading.tsx`: Suspense fallbacks.
*   **React Server Components (RSC):** By default, all components are server-side. Use `"use client"` directive only when you need hooks (`useState`, `useEffect`) or event listeners (`onClick`).

## using the Design System (`@repo/ui`)

Do NOT create generic UI components (Buttons, Inputs, Cards) inside `apps/web/components`. Strict separation of concerns is enforced.

**Correct Usage:**
```tsx
import { Button } from "@repo/ui/button";
import { Card, CardHeader } from "@repo/ui/card";

export default function LoginPage() {
  return (
    <Card>
      <CardHeader>Login</CardHeader>
      <Button variant="default">Sign In</Button>
    </Card>
  );
}
```

**Adding New UI Components:**
If you need a new primitive (e.g., a "Modal"):
1.  Go to `packages/ui`.
2.  Add the component code in `src/components`.
3.  Export it in `package.json` exports map.
4.  Run `pnpm install` usually to refresh workspace links.

## Fetching Data from API

Since the API is separate (`apps/api`), we fetch data over HTTP.

### Server-Side Fetching (Recommended)
In `page.tsx` (Server Component):
```tsx
async function getData() {
  const res = await fetch(`${process.env.API_URL}/api/users`, {
    cache: 'no-store', // or 'force-cache' for SSG
  });
  return res.json();
}

export default async function Page() {
  const data = await getData();
  return <div>{data.name}</div>
}
```
*Note: Ensure `API_URL` is defined in `.env`.*

## Styling

We use **Tailwind CSS v4**.
*   **Configuration:** The tailwind config is shared via `@repo/config-tailwind`.
*   **CSS Variables:** Global theme variables (colors for dark/light mode) are defined in `apps/web/src/app/globals.css`.

## State Management
*   **Server State:** React Query is NOT strictly necessary if using RSC effectively, but acceptable for client-heavy interaction.
*   **URL State:** Use query parameters for filter/search state (e.g., `?page=1&sort=desc`). Puts state in the URL, making it shareable.
