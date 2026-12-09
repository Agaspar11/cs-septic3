# CS Septic & Services: homepage (studio style)

One-page homepage for CS Septic & Services, a South Carolina septic contractor. Static HTML/CSS/JS, no build step.

Open `index.html` through any static server, or publish with GitHub Pages (Settings → Pages → Source: GitHub Actions).

## Design
- Light page with dark only in the hero (photo background with overlay) and the footer.
- Type: Archivo (condensed, uppercase headings), Figtree (body), Caveat (handwritten accent). All self-hosted in `assets/fonts`.
- Colour: the logo's ink and chrome silver with one action blue (`#1f5bc4`).
- "Straight from the truck" job log: a Leaflet map (self-hosted in `assets/vendor/leaflet`) drawn from US Census state and county outlines (`assets/vendor/geo`, from us-atlas), so it needs no tile server or API key. Pins show the job count per town; clicking one filters the cards and flies the map there. Cards load 6 at a time ("Show me more") and open a pop-up with a photo strip, write-up, optional review and a call button.
- Also interactive: selectable service-area towns, review carousel, animated FAQ, estimate form with validation (demo only, sends nothing).

## Placeholders to replace before launch
- Phone number `(555) 010-0123` (fake on purpose).
- Google rating "5.0 · 120+ Google reviews" and the six "Sample review" cards.
- The 12 "Sample job" entries in the job log: edit the `JOBS` array near the bottom of `index.html` (`title`, `town`, `service`, `photos`, `desc`, an optional `date` such as "2 days ago" that replaces the "Sample job" tag, and an optional `review: { q, by }`). A new town needs its coordinates added to `TOWNS` just above it.
- Service-area towns, hours (Mon–Sat 7am–6pm) and the SC license number.
- Stock photos (Pexels) should be swapped for the client's own job photos.
