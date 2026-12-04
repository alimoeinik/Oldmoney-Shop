# Papyon

Papyon is a local, mobile-first PWA prototype for a Persian assisted-import shopping service. Customers can open SHEIN or SHEGLAM, paste a product link, enter its price in CNY and selected options, and compare estimated shipping methods.

## Run locally

Requirements: Node.js 18+.

```sh
npm start
```

Open <http://localhost:4173>. No package installation is needed. The service worker works on localhost; install prompts vary by browser and device.

## Prototype scope

The cart persists in the browser's local storage. Prices use demonstration values in `app.js`; currency-rate retrieval is not connected. Checkout is intentionally a demo message. There is no backend, admin panel, order approval, receipt upload, or payment gateway. The product URL does not populate automatically: the customer pastes the URL and manually enters the displayed CNY price and variant.

## Project files

- `index.html`, `styles.css`, `app.js`: Persian RTL customer experience and local cart.
- `manifest.webmanifest`, `sw.js`: PWA metadata and application-shell caching.
- `server.js`: dependency-free local static server.
- `AGENTS.md`: instructions and boundaries for coding agents.
- `docs/PRODUCT.md`: product behavior and current limitations.

## Before production

Implement a secured backend, administrator workflow, verified and timestamped exchange rates, server-controlled shipping and margin configuration, payment integration appropriate to the operating country, receipt storage, privacy/security controls, and automated tests. Never ship secrets in browser code.
