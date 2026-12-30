# Auto Status SPA Instructions

This file governs this SPA. Explicitly read the workspace [AGENTS.md](../AGENTS.md), including when starting inside this Git repository. Setup and directory navigation are in [README.md](README.md); available commands and engines are in [package.json](package.json).

## API and resource URL boundary

- Components, hooks, utilities, and domain modules must not call `fetch`, `XMLHttpRequest`, or `EventSource` directly. Put network I/O in `src/services`.
- Treat every backend-provided `*_url`, `content_url`, `preview_url`, and `download_url` as potentially relative. Resolve requests through `API_BASE_URL` or a service wrapper that uses it; never resolve a protected API path against `window.location` or the SPA origin.
- Protected previews, downloads, and binary content must be fetched with credentials by a service helper. Do not bind a protected relative API URL directly to `src`, `href`, `window.open`, or a parser.
- Binary consumers must reject HTML/JSON success responses before parsing and validate a file signature when one exists. A Vite `/api` proxy proves only development behavior; every new resource URL requires a production-style regression with different SPA and API origins.

## Change validation

- For implementation changes, run `npm run type-check`, `npm run build`, and the affected tests listed in `package.json`. Check changed UI interactions in light/dark themes and relevant responsive widths.
- For identity, roles, routes, buttons or authorization behavior, follow the [canonical three-state gate](../docs/07-decisions/policies/permission-three-state-regression.md); mock evidence does not establish backend or real IDaaS acceptance.
- For documentation-only changes, run the workspace documentation and instruction gates from the workspace root; application builds are not required. Follow [document governance](../docs/00-index/governance/document-governance.md), keeping executable API contracts in backend `api/`.
