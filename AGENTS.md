# Agent Guide

## Project Overview
Papyon is a Persian, right-to-left progressive web app prototype for assisted purchases from external fashion and beauty stores. The current build is a client-side demonstration, not a production ordering or payment system.

## Run Locally
- Requires Node.js 18 or newer; no third-party packages are required.
- Run `npm start` and open `http://localhost:4173`.
- A secure context is required for service worker installation; localhost qualifies.

## Architecture
- `index.html`: semantic application structure and Persian copy.
- `styles.css`: design tokens, responsive UI, and shared component styling.
- `app.js`: client-side cart, estimate calculations, and local persistence.
- `server.js`: minimal static development server.
- `sw.js` and `manifest.webmanifest`: basic installability and cache shell.

## Product and Data Notes
- The customer manually enters a product URL, Chinese yuan price, variant, and quantity.
- Exchange rate, margin, shipping prices, and delivery ranges in `app.js` are demonstration constants. They must be replaced with an authenticated server-side configuration and a verified exchange-rate provider before real use.
- Product sites open externally. This prototype does not scrape those sites or import shared links automatically.
- Checkout, user accounts, admin approval, receipt upload, and payment are not implemented. Do not represent the displayed estimate as a final quote.

## Engineering Rules
- Keep the UI Persian and RTL. Use CSS variables for colors, spacing, and shared visual decisions.
- Keep dependencies minimal. Validate and escape all user-provided data before rendering.
- Never store secrets in client code. Any payment or exchange-rate integration must use a server-side adapter and environment variables.
- Document user-visible changes in `CHANGELOG.md` and technical decisions in `docs/`.
- Use Conventional Commit messages and Semantic Versioning.
