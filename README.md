# IS117 Web Server

Minimal Express 5 HTTP server built for IS117 (Intro to Website Development) at NJIT, with Jest integration tests.

## Routes

| Method | Path | Status | Response |
| :--- | :--- | :--- | :--- |
| `GET` | `/` | `200` | `Hello, IS117! Your web server is working.` |
| `GET` | `/about` | `200` | `A web server receives a request and sends a response.` |
| `*` | Any other path | `404` | `Page not found.` |

## Run & Test

```sh
npm install
npm start       # http://localhost:3000
npm test        # runs Jest integration tests against an ephemeral localhost port
```

`index.js` exports the Express `app` so `tests/server.test.js` can bind it to port `0` during tests and close all connections cleanly afterward.
