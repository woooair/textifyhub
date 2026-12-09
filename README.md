# TextifyHub

Privacy-first static text utility site with 355 generated tools and 80 articles. This full-index build allows every tool and guide to be independently indexed, with canonical URLs, dedicated explanations, checklists and FAQ content.

## Local development
1. Install Node.js 18 or newer.
2. Run `npm run build`.
3. Run `npm run serve` or use any static file server.

## Cloudflare Pages
- Framework preset: None
- Build command: `npm run build`
- Output directory: `/`
- Node version: 18 or newer

## Required replacements
1. Replace all `ca-pub-XXXXXXXXXXXXXXXX` values with your AdSense publisher ID.
2. Replace `pub-XXXXXXXXXXXXXXXX` in ads.txt.
3. Replace `YOUR_WEB3FORMS_KEY` with your Web3Forms access key.
4. Replace affiliate placeholder cards with approved offers and disclosures.
5. Add real Stripe, Paddle, PayPal or USDT payment links; never commit private API keys.

## SEO files
- sitemap.xml
- robots.txt
- llms.txt
- canonical tags
- SoftwareApplication, FAQPage and Article Schema
- Open Graph and Twitter cards
- Cloudflare _headers and _redirects

## Automated tests
1. Run `npm install`.
2. Run `npx playwright install --with-deps chromium` if needed.
3. Run `npm test`.

## Consent and analytics
AdSense loads only after the local consent choice is accepted. Enable Cloudflare Web Analytics in the Cloudflare dashboard and add the generated beacon token if you want privacy-friendly dashboard metrics.

## Privacy model
Tool inputs remain in the browser tab. The included service worker caches same-origin static assets for repeat visits and offline use. It does not cache form submissions or cross-origin advertising requests. Core tool pages include local SVG Open Graph assets in `assets/og/`.
