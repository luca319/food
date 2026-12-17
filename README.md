# Food list

A phone-first list of places to eat: favourite and go-to spots, places to try, and food for
upcoming trips. It starts with Penang (the MICHELIN Guide Kuala Lumpur & Penang 2027 picks and
famous local dishes) and Ipoh.

Live page: https://luca319.github.io/food/

## How it works

- `site/` is the page that GitHub Pages serves: `index.html` plus the destination photos in `img/`,
  stored as base64 text (`.jpg.b64`) and turned back into JPEGs when the site is published.
- Each place card loads its Google rating, price range, type and photos live from the Google Places
  API as it scrolls into view. Google's terms don't allow storing that content, so nothing from Google
  is saved except place IDs (kept in the browser to save lookups).
- **Google Maps** opens the place's own Google Maps page (photos and reviews). **Waze** starts car
  navigation.
- Saved and "been here" places are kept in the phone's browser storage.

## The Google Maps key

The key lives in the repository secret `GMAPS_KEY` (Settings → Secrets and variables → Actions).
The workflow in `.github/workflows/pages.yml` writes it into the page when it deploys, so the key is
never committed. In Google Cloud the key is limited to this site's address and to the Maps
JavaScript API and Places API (New). Without the secret the page still works and shows drawings
instead of Google photos.
