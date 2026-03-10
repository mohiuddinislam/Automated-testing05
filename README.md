# Automated Testing Assignment - Dog Image API

This project delivers a full suite of 5 tests for a Dog Image API, covering both API-level and end-to-end scenarios.

## Implemented Tests (10 points total)

### API Tests (Vitest + Supertest) - 4 points
- **Test 1 (2 pts)**: Happy-path API test — GET `/api/dogs/random` should return HTTP 200 with `success=true` and a valid `imageUrl`
- **Test 2 (2 pts)**: Unhappy-path API test — GET `/api/dogs/invalid` should return an HTTP 404 error response

### End-to-End Tests (Playwright) - 6 points
- **Test 3 (2 pts)**: Initial load — verifies a dog image is fetched automatically when the page first renders, with HTTPS URL validation
- **Test 4 (2 pts)**: Button interaction — confirms a new dog image loads after the user clicks "Load Random Dog", with HTTPS URL validation
- **Test 5 (2 pts)**: Error state — checks that an appropriate error message is shown when the API request fails

## Directory Layout

```
server/
├── src/
│   ├── app.ts              # Express app entry point
│   ├── controllers/
│   │   └── dogController.ts
│   ├── routes/
│   │   └── dogRoutes.ts
│   └── services/
│       └── dogService.ts
├── tests/
│   └── api.test.ts         # Tests 1 & 2 (API-level)
├── e2e/
│   └── dogApp.spec.ts      # Tests 3, 4 & 5 (E2E)
├── public/
│   └── index.html          # Browser-facing UI
├── test.rest               # Manual REST requests
├── vitest.config.ts        # Vitest configuration
└── playwright.config.ts    # Playwright configuration
```

## Getting Started

```bash
cd server
npm install
```

## How to Run Tests

### API Tests (Tests 1 & 2)
```bash
npm run test:run
```

### E2E Tests (Tests 3, 4 & 5)
```bash
npm run test:e2e
```

### Open Playwright Report
```bash
npx playwright show-report
```

### Launch the Server
```bash
npm start
```
The server listens on `http://localhost:5050`

## Available API Endpoints

- `GET /api/dogs/random` — Retrieves a random dog image URL (HTTPS)
- `GET /api/health` — Returns a health check status

## Verifying Test Results

### REST Client (Tests 1 & 2)
Open `test.rest` in VS Code and use the "Send Request" links:
- TEST 1: Expect an HTTP 200 response containing `success=true` and an `imageUrl`
- TEST 2: Expect an HTTP 404 error response

### Playwright Report (Tests 3, 4 & 5)
Execute `npx playwright show-report` to browse the full E2E results across Chromium, Firefox, and WebKit

### Manual Browser Testing
Navigate to `http://localhost:5050` to interact with the UI directly:
- A dog image should appear automatically on page load
- Clicking "Load Random Dog" should fetch and display a new image
- An error message should appear if the API becomes unavailable

## Key Dependencies

- **Express.js** — HTTP server and routing
- **TypeScript** — Static typing for JavaScript
- **Vitest** — Fast unit and integration testing
- **Supertest** — HTTP request assertions in tests
- **Playwright** — Cross-browser end-to-end testing
- **TSX** — Runs TypeScript files directly
