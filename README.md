# Calculator 2026-05-26

A simple web calculator application with Playwright tests.

## Project Structure

- `calculator.html` - Main calculator UI
- `calculator.css` - Styling
- `calculator.js` - Calculator logic
- `tests/calculator.spec.js` - End-to-end tests

## Prerequisites

- Node.js 18+
- npm

## Install

```bash
npm install
```

## Run Locally

Open `calculator.html` directly in a browser, or serve the project root:

```bash
npx http-server .
```

Then open the URL shown in the terminal.

## Test

```bash
npx playwright test
```

## Notes

- Playwright configuration is in `playwright.config.js`.
- Test artifacts may be generated under `test-results/`.
