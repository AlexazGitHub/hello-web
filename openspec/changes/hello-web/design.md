# Design

## Context

Greenfield project. No existing codebase or dependencies. Node.js runtime is available.

## Goals / Non-Goals

**Goals:**
- Minimal Express server with API and static file serving
- Simple front-end that demonstrates client-side API consumption via `fetch`

**Non-Goals:**
- Authentication, authorization, or user management
- Database or persistent storage
- Testing infrastructure
- Deployment or containerization

## Decisions

1. **Express.js for the server** — Widely used, minimal boilerplate, built-in JSON middleware. Alternatives considered: Fastify (more performant but heavier), raw `http` module (more code, no benefit for this scope).

2. **`public/` directory for static files** — Express `express.static()` middleware serves files directly. `index.html` is the default file for `GET /`.

3. **Vanilla JavaScript for the front-end** — No framework needed for a single-page fetch-and-display pattern. `fetch` API is available in all modern browsers.

4. **`server.js` as the entry point** — Single-file server keeps the project simple. `package.json` with a `start` script runs it.

## Risks / Trade-offs

- [Risk] Port 3000 may conflict with other local services → Mitigation: documented in README; can be configured via environment variable if needed.
- [Risk] No CORS configuration needed since server and front-end share the same origin → No trade-off, but noted for future reference if separation occurs.

## Migration Plan

N/A — greenfield project.

## Open Questions

None.
