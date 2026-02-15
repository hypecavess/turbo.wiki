# CLI Reference

The project utilizes a powerful command-line interface logic powered by **Turborepo** and custom scripts. This reference covers the standard commands you will use daily.

## Core Workflow Commands

These commands are run from the project root using `pnpm` or the `turbo` binary.

| Command | Description | Scope |
| :--- | :--- | :--- |
| `pnpm dev` | Starts the entire development environment in watch mode. | Global |
| `pnpm build` | Builds all apps and packages for production. | Global |
| `pnpm lint` | Runs ESLint across all workspaces. | Global |
| `pnpm check-types` | Runs `tsc` to verify type integrity across the monorepo. | Global |
| `pnpm clean` | Deletes `node_modules`, `.turbo`, and dist folders to reset state. | Global |

## Filtering (Turbo Features)

You can run commands for specific apps using the `--filter` flag.

```bash
# Only run dev for the API
turbo run dev --filter=@repo/api

# Run build for web and its dependencies
turbo run build --filter=@repo/web...

# Run valid-check excluding docs
turbo run check-types --filter=!@repo/docs
```

## Scaffolding & Generators

We utilize a custom generator config (likely Plop.js or Turbo Gen) to effectively create new packages without manual boilerplate setup.

### `turbo run gen`

This interactive command launches the generator wizard.

**Use Case: Creating a new Package**
1.  Run `turbo run gen`.
2.  Select **"New Package"**.
3.  Enter the name (e.g., `logger`).
4.  The system will:
    *   Create `packages/logger`.
    *   Generate `package.json`, `tsconfig.json`, and `eslint.config.js`.
    *   configure it to extend the shared configurations automatically.

**Use Case: Adding a UI Component**
*(If configured)*
1.  Run `turbo run gen`.
2.  Select **"UI Component"**.
3.  Enter component name.
4.  It creates the component in `packages/ui/src/components` and exports it.

## Troubleshooting CLI

### Cache Issues
If builds feel "stuck" or show old errors despite code changes:
```bash
# Force fresh execution ignoring cache
turbo run build --force
```

### Graph Issues
To visualize dependencies:
```bash
turbo graph
```
*(Requires Graphviz installed on some systems)*