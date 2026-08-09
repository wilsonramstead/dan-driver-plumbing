# Dan Driver Plumbing — demo site

Single-page marketing site (pitch demo) for Dan Driver Plumbing, an owner-operated plumbing contractor in Dunedin, FL (Pinellas County). Static `index.html` with inline CSS + minimal JS, self-hosted images in `assets/` — no build tools; opens straight from `file://`.

- Tier 1 (Clean Slate). Palette: deep navy / copper / cool gray. Fonts: Ancizar Serif (display) + Ancizar Sans (body).
- Phone: (727) 530-4099. Address: 407 Harris Ct, Dunedin, FL 34698. Rating shown: 4.9 / 34 Google reviews.
- HOURS ANOMALY: this lead's GBP lists NO hours. The site intentionally omits any hours block, uses "Call for availability", and the JSON-LD contains NO `openingHoursSpecification`. Do not add hours without confirming them with the business.

Before launch: remove the `noindex` meta tag (flagged with an HTML comment) and register/point a real domain; update the `og:url`/`og:image` absolute URLs if the final host differs.

## Self-hosted image IDs (Unsplash) — for cross-wave dedup

All images downloaded from Unsplash and re-encoded (PIL, progressive JPEG, ≤350KB). IDs recorded here because self-hosted files hide their IDs from index.html.

- assets/hero.jpg — photo-1610276099118-c929abaaa80a (kitchen marble island + stainless gooseneck faucet) — hero bg + CTA band bg + og:image
- assets/why.jpg — photo-1754788358645-d6e6cca12e25 (marble bath surround, soap dispensers, warm tiled wall)
- assets/pipes.jpg — photo-1650551182956-47efa0f90b64 (pipes, valves, gauges, pump) — tagline divider bg
- assets/shower.jpg — photo-1722650271096-bf3af586c406 (white-tiled walk-in shower, chrome fixture)
- assets/vanity.jpg — photo-1782805123115-6d96d31f6b4e (vanity, vessel sink, brass faucet, mirror)
- assets/bathroom.jpg — photo-1721824320926-3d4f13d9b5e8 (full bathroom: toilet, glass shower, vanity)
- assets/tub.jpg — photo-1776482128011-c707121f081a (freestanding soaking tub by a large window)
