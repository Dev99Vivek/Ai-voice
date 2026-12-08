# SHADOW — Android AI Assistant Workspace

SHADOW is a multi-package workspace for an Android AI-assistant concept. The repository contains a web landing experience, an Expo mobile companion, and an API/database workspace.

## Workspace stack

- pnpm workspaces and TypeScript
- React, Vite, Tailwind CSS and Framer Motion for the web experience
- Expo / React Native for the mobile companion
- Express API server
- PostgreSQL with Drizzle ORM
- Zod validation and OpenAPI-based API code generation

## Main areas

- `artifacts/shadow-web/` — web landing experience.
- `artifacts/shadow-mobile/` — Expo mobile companion app.
- `artifacts/api-server/` — API server.
- `lib/api-spec/` — OpenAPI contract.
- `lib/db/` — database schema and access layer.

## Requirements

- Node.js 24 (workspace configuration)
- pnpm
- PostgreSQL for API/database development
- Expo development environment for the mobile companion

## Install and verify

From the repository root:

```bash
pnpm install
pnpm run typecheck
pnpm run build
```

Run individual workspace services:

```bash
pnpm --filter @workspace/api-server run dev
pnpm --filter @workspace/shadow-web run dev
pnpm --filter @workspace/shadow-mobile run dev
```

The database workspace requires a server-side `DATABASE_URL`. Keep all credentials in deployment environment variables; never commit them.

## Product scope and limitations

The mobile package is described as a companion/demo app. It should not be presented as proof that the full native Android accessibility/automation layer is implemented or available. Validate each claimed device-control feature on a physical Android device before release.

The workspace notes describe a seeded download-count offset for the landing page. Treat that displayed count as demo data, not verified downloads or real user analytics. Replace it with measured events before using it as a public metric.

## Release checklist

- Add real screenshots and a device-recorded demo.
- Verify API routes and database migrations from a clean environment.
- Remove demo counters and use actual analytics.
- Document Android permissions and the limits of accessibility-based automation.
- Add tests for API routes and mobile flows.
- Publish signed APKs only after a reproducible release build.

This repository is a development workspace. Run the build and device checks before calling it production-ready.