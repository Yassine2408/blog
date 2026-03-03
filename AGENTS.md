# AGENTS.md

## Cursor Cloud specific instructions

This is a frontend-only React + TypeScript SPA (no backend, no database). All content is static/hardcoded in components.

### Running the app

- `npm run dev` — starts Vite dev server on port **8080** (configured in `vite.config.ts`).
- `npm run build` — production build to `dist/`.
- `npm run lint` — ESLint. Pre-existing lint errors (3 errors, 7 warnings) are from generated shadcn/ui code; do not attempt to fix these unless specifically asked.

### Notes

- The site is Arabic (RTL). The Cairo font is loaded from Google Fonts CDN.
- Path alias `@/` maps to `./src/` (configured in both `tsconfig.json` and `vite.config.ts`).
- No automated test framework is configured in this project. There are no unit or integration tests.
- The `lovable-tagger` dev dependency is a Lovable platform integration plugin; it runs only in development mode.
