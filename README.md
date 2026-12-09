# CS Septic & Services: homepage (studio style)

One-page homepage for CS Septic & Services, a South Carolina septic contractor. Static HTML/CSS/JS, no build step.

Open `index.html` through any static server, or publish with GitHub Pages (Settings → Pages → Source: GitHub Actions).

## Design
- Light page with dark only in the hero (photo background with overlay) and the footer.
- Type: Archivo (condensed, uppercase headings), Figtree (body), Caveat (handwritten accent). All self-hosted in `assets/fonts`.
- Colour: the logo's ink and chrome silver with one action blue (`#1f5bc4`).
- "Straight from the truck" job log, laid out like the reference site's: a Leaflet map (self-hosted in `assets/vendor/leaflet`) with house pins sized by job count and a review badge; hovering shows "Town · N jobs"; clicking a pin opens that town's jobs in a pop-up (reviewed first, "Show more", each job opens with a back link). Below the map, a feed of job cards with date chips ("Yesterday", "3 days ago") that loads 6 at a time, and a job pop-up with a photo strip, write-up, review and call button.
- Map background: set `CARTO_KEY` in `index.html` to a free CARTO basemap key (carto.com/basemaps/apikey) for the street-level light map. Left empty, the map draws South Carolina from US Census outlines bundled in `assets/vendor/geo`, so it works with no key.
- Also interactive: selectable service-area towns, review carousel, animated FAQ, estimate form with validation (demo only, sends nothing).

## Placeholders to replace before launch
- Phone number `(555) 010-0123` (fake on purpose).
- Google rating "5.0 · 120+ Google reviews" and the six "Sample review" cards.
- The 12 "Sample job" entries in the job log: edit the `JOBS` array near the bottom of `index.html` (`title`, `town`, `service`, `photos`, `desc`, an optional `date` as `YYYY-MM-DD` that shows as "Yesterday", "3 days ago" and so on in place of the "Sample job" tag, and an optional `review: { q, by }`). A new town needs its coordinates added to `TOWNS` just above it.
- Service-area towns, hours (Mon–Sat 7am–6pm) and the SC license number.
- Stock photos (Pexels) should be swapped for the client's own job photos.
