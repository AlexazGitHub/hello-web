# Tasks

## 1. Project Setup

- [x] 1.1 Initialize package.json with express dependency and start script, verify `npm install` succeeds
- [x] 1.2 Create `public/` directory and verify folder structure is correct

## 2. Server Implementation

- [x] 2.1 Create `server.js` with Express app, static middleware for `public/`, and verify server starts on port 3000
- [x] 2.2 Add `GET /api/hello` route returning `{ "message": "Hello, World!" }` with JSON content-type, verify with `curl http://localhost:3000/api/hello`

## 3. Front-end Implementation

- [x] 3.1 Create `public/index.html` with fetch call to `/api/hello` on page load and display the message, verify in browser that the page shows "Hello, World!"
