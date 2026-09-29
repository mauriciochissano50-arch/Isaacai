# Base44 Dev Environment

## Overview
PWA Starter — a Vite + Lit + TypeScript progressive web app (no backend, no database, no external services).

## Running
- `docker compose -f docker-compose.base44.yml up -d` starts the Vite dev server on host port 3000.
- Dependencies install via `npm ci` on container startup (node_modules is an anonymous volume, not bind-mounted).
- Live reload is active; edits to source appear in the preview automatically.

## Notes
- `vite.config.ts` has `server.host: true` and `server.allowedHosts: true` so the preview proxy host is accepted.
- No secrets or external credentials are required.
- The Vite PWA plugin runs in dev mode (`devOptions.enabled: true`), so a service worker is registered in dev.
