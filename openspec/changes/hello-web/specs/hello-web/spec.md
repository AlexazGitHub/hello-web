# Spec Delta

## Purpose

Provides a web application with a JSON API endpoint and a static front-end page that consumes the API and displays the response.

## ADDED Requirements

### Requirement: Server listens on port 3000

The system SHALL start an HTTP server that listens on port 3000.

#### Scenario: Server starts on port 3000

- **WHEN** the application is started
- **THEN** the server listens on port 3000

### Requirement: Hello API endpoint

The system SHALL expose a `GET /api/hello` endpoint that returns a JSON response with a `message` field.

#### Scenario: Successful hello response

- **WHEN** a `GET /api/hello` request is made
- **THEN** the server responds with HTTP 200 and JSON body `{ "message": "Hello, World!" }`
- **AND** the `Content-Type` header is `application/json`

### Requirement: Static file serving

The system SHALL serve static files from the `public/` directory.

#### Scenario: Serve index.html from root

- **WHEN** a `GET /` request is made
- **THEN** the server responds with the contents of `public/index.html`
- **AND** the `Content-Type` header is `text/html`

### Requirement: Front-end displays API message

The system SHALL provide a front-end page that fetches the `/api/hello` endpoint and displays the message.

#### Scenario: Page loads and fetches API

- **WHEN** `index.html` is loaded in a browser
- **THEN** the page sends a `fetch` request to `/api/hello`
- **AND** the page displays the `message` value from the JSON response on the page
