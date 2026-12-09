# CS Septic & Services: homepage (studio style)

One-page homepage for CS Septic & Services, a South Carolina septic contractor. Static HTML/CSS/JS, no build step.

Open `index.html` through any static server, or publish with GitHub Pages (Settings → Pages → Source: GitHub Actions).

## Design
- Light page with dark only in the hero (photo background with overlay), the "Straight from the truck" job log and the footer.
- Type: Archivo (condensed, uppercase headings), Figtree (body), Caveat (handwritten accent). All self-hosted in `assets/fonts`.
- Colour: the logo's ink and chrome silver with one action blue (`#1f5bc4`).
- Interactive: job log with an SC map (pin counts per town, click to filter and zoom), town filter chips, "Load more jobs" in batches of 6 and a photo lightbox; selectable service-area towns, review carousel, animated FAQ, estimate form with validation (demo only, sends nothing).

## Placeholders to replace before launch
- Phone number `(555) 010-0123` (fake on purpose).
- Google rating "5.0 · 120+ Google reviews" and the six "Sample review" cards.
- The 12 "Sample job" entries in the job log: edit the `JOBS` array near the bottom of `index.html` (`title`, `town`, `service`, `photos`, `desc`, and an optional `date` that replaces the "Sample job" tag). Towns must match a map pin's `data-town`.
- Service-area towns, hours (Mon–Sat 7am–6pm) and the SC license number.
- Stock photos (Pexels) should be swapped for the client's own job photos.
