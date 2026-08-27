# GP Satisfaction by LSOA — England 2025

An interactive choropleth map of GP patient satisfaction across all 33,755 Lower
Layer Super Output Areas (LSOAs) in England, built from the NHS GP Patient
Survey 2025. Live at: **https://12snek.github.io/gp-satisfaction-map/**

![screenshot](screenshot.png)

## What it shows

Each LSOA is coloured by the estimated share of its residents who rated their
GP practice "Good" or "Very Good". Because the GP Patient Survey reports
results per *practice* rather than per area, each LSOA's score is a
registration-weighted average across every practice serving that area — see
`data/lsoa_satisfaction.json`, produced from NHS England's practice–LSOA
registration extract.

A companion analysis (not included in this repo, see the main project) models
this satisfaction measure against the Index of Multiple Deprivation 2025 — see
the in-page "About & methodology" panel for a summary of findings and
limitations.

## Data sources

- NHS England / Ipsos, *GP Patient Survey 2025* — practice-level results (weighted)
- NHS England, *GP Registered Patients by LSOA*, April 2026 extract
- ONS Open Geography Portal — LSOA (December 2021) boundaries. Contains OS
  data © Crown copyright and database right, and National Statistics data
  © Crown copyright, used under the Open Government Licence v3.0.

## Tech

Static site, no build step, no backend:

- [Leaflet](https://leafletjs.com/) 1.9.4 (vendored in `vendor/leaflet/`, no
  external CDN dependency)
- Boundary geometry and satisfaction scores are separate JSON files fetched
  at runtime (`data/`), rendered with `L.canvas()` for performance across
  ~33.8k polygons, with a real loading-progress indicator on first paint
- Basemap: [MapLibre GL JS](https://maplibre.org/) 4.7.1 + the
  [`@maplibre/maplibre-gl-leaflet`](https://github.com/maplibre/maplibre-gl-leaflet)
  binding (both vendored in `vendor/maplibre/`), rendering
  [OpenFreeMap](https://openfreemap.org/)'s `dark` vector style — genuinely
  free, unlimited, no API key, no signup. (CARTO's raster basemaps, used
  originally, now require a free API key; OpenFreeMap's style is a
  descendant of the same open-source Positron/Dark Matter cartography CARTO
  used before that change.) Swap the `style` URL in `index.html` for any
  other MapLibre-compatible style if you ever want a different look.

## Running locally

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

Any static file server works — there's no server-side logic.

## Deploying

This is set up for GitHub Pages: push to a repo, enable Pages on the `main`
branch (root), done. See the repo settings for the exact URL, or the CNAME
file if a custom domain is configured.

## License

Code (HTML/CSS/JS in this repo) is MIT-licensed — see `LICENSE`. The
underlying government data is not owned by this project and remains subject
to the Open Government Licence v3.0; retain the attributions above if you
reuse it.
