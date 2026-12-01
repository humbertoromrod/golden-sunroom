# Golden Sunroom

Natasha's candle store — built custom, no template platform.

**Live page:** https://humbertoromrod.github.io/golden-sunroom/
(Auto-updates from this repo: every push to `main` republishes the page via GitHub Pages.)

## The page

One pinned scroll film: the visitor scrolls and a candle is made in front of them —
wooden wick, slow wax pour, scent notes that float in and settle, a 48-hour cure,
the house label and red seal — ending with the lit candle ("Ready to Burn"),
and only then the collection rail, gifting, and FAQ.

Design language, from Humberto's reference reels:
- GRID (waffle site): product pinned center, sections slide behind it, huge all-caps serif headlines, cream base.
- THE CURRENT: burgundy fields, floating elements that assemble into the finished product.
- Car-detailing site: two-line headlines (solid + outline), scroll as transformation, product sheet that slides in.
- Palette 60/30/10: cream / burgundy / one cherry red (#C8102E) — the house red, reserved for flame, seal, ribbon and buy buttons.

## Files

- `index.html` — the whole site (GSAP + ScrollTrigger via CDN).

## Status

Prototype v2 of the custom build — the scroll film now uses a photorealistic photo sequence of the actual candle being made (empty vessel, wick, pour, ingredients, cure, label + red GS seal, lit finale), generated as one chained photo series so it is the same candle throughout. Product data (names, prices, photos) is placeholder,
pending Natasha's real catalog. Checkout is not connected yet — the commerce layer
(Shopify / Stripe) plugs in underneath when decided.
