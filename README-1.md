# Quantum Leap Motors — Dealership Website

Single-file, self-contained website for Quantum Leap Motors (Plot 11, R82, De Deur, Gauteng).
No build step, no dependencies to install — `index.html` is the entire site (React via CDN,
in-browser Babel, all photos/video embedded as base64).

## Deploy it

Pick any static host and point it at `index.html`:

- **GitHub Pages** — push this repo, then Settings → Pages → Deploy from branch → `main` / root.
- **Netlify / Vercel** — drag-and-drop the folder, or connect the repo. No build command needed;
  output directory is `/`.
- **Any web server** — upload `index.html` as-is (e.g. via cPanel, FTP, S3 + CloudFront).

## ⚠️ Before you deploy: the AI features need a backend

This site calls the Anthropic API directly from the browser (`fetch("https://api.anthropic.com/v1/messages", ...)`)
for the AI trade-in valuation, the VIN decoder, and the AI coach chatbot. **That call only works
inside Claude.ai's own preview**, where Anthropic injects a key automatically. It will **not** work
once this file is hosted on its own domain — there's no key in the code (by design, so nobody can
steal it from "view source"), and browsers block direct calls to `api.anthropic.com` from arbitrary
sites anyway.

To make those AI features work on the live site, you need a small backend that holds your real
Anthropic API key and proxies the request. The usual approach:

1. Get an API key at [console.anthropic.com](https://console.anthropic.com).
2. Write a tiny serverless function (Vercel/Netlify function, Cloudflare Worker, or similar) that
   receives the request from the browser, adds your API key, and forwards it to
   `https://api.anthropic.com/v1/messages`.
3. In `index.html`, change the `fetch("https://api.anthropic.com/v1/messages", ...)` calls
   (search for `askClaude` and `VINDecoderService`) to point at your new function's URL instead.

Until that's wired up, the AI valuation will still work — it automatically falls back to
`LocalEstimateService`, an offline depreciation-based estimate, clearly marked as such to the
customer. Everything else on the site (inventory, trade-in leads, staff portal, finance calc,
booking, WhatsApp links) works with zero backend.

## What's inside

- `index.html` — the entire site: hero video, inventory, AI trade-in valuation engine, staff
  back-office portal (localStorage-based), finance calculator, test drive booking, and more.

## Staff / Back Office access

Reachable via the hamburger menu or footer → **Staff Portal**. Login credentials are set in the
`STAFF` constant near the top of the script — change these before going live, since this is a
client-side gate, not real authentication. (Swapping in Firebase Auth is the recommended next step
for genuine security — see the in-app notes for details.)

## Credit

This website was imagined and produced by [AutoSageAI](https://www.autosageai.co.za/).
