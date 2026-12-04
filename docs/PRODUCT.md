# Product Notes

## Audience and journey

The target audience is teenagers shopping for fashion and beauty products. A customer opens a supported reference store, selects a product, then returns to Papyon and enters its URL, yuan price, variant, and quantity. Papyon displays estimates for three shipping methods. The customer submits a request in a future release; an administrator must confirm availability and the final amount before payment and fulfillment.

## Design direction

Use a playful but readable visual style with lavender, pink, generous rounded surfaces, Persian RTL typography, and a mobile-first layout. The current prototype loads Vazirmatn from Google Fonts when online and falls back to system fonts.

## Current calculation (demo only)

`estimated total = (item CNY × demo CNY/IRR rate × demo margin × quantity) + selected demo shipping fee`

All figures are illustrative constants in `app.js`, not live rates or a customer quote. Delivery ranges are estimates and are not guaranteed.

## Decision record

- Local-first prototype: chosen to make the customer journey testable without accounts or external credentials.
- Manual product details: chosen because product-site embedding, scraping, and automatic product extraction are not established for the reference sites.
- No real checkout: payment requires a production backend, business-specific provider credentials, and server-side order verification.
