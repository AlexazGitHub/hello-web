# Proposal

## Why

Create a minimal web application that demonstrates a Node.js/Express server with a JSON API endpoint and a static front-end page that consumes it.

## What Changes

- Add an Express.js server running on port 3000
- Implement `GET /api/hello` returning JSON `{ "message": "Hello, World!" }`
- Serve static files from the `public/` directory
- Provide `public/index.html` that fetches `/api/hello` on load and displays the message

## Capabilities

### New Capabilities

- `hello-web`: Express server with `/api/hello` JSON endpoint and static front-end page that consumes the API

### Modified Capabilities

<!-- None — greenfield project -->

## Impact

- New dependencies: `express`
- New files: `server.js`, `package.json`, `public/index.html`
- New API endpoint: `GET /api/hello`
- New HTTP route: static file serving from `public/`
