# Rastkilometer

Open here: https://anmarchio.github.io/rastkilometer/rastkilometer.html

A single-file, no-backend web app that solves two annoyances with turn-by-turn
navigation apps (Google Maps, Organic Maps, etc.) on long-distance drives
across the German Autobahn:

1. **Upcoming rest stops with food**, ordered by distance and estimated
   driving time — not just "nearest," but "what's coming up on this route."
2. **Cheapest fuel along the route** — including stations a few minutes off
   the Autobahn, ranked by live price, with a rough detour estimate.

Everything runs client-side in the browser. There's no server, no build
step, no install — just one HTML file.

<img src="https://img.shields.io/badge/stack-vanilla%20JS-blue"> <img src="https://img.shields.io/badge/backend-none-lightgrey">

## What it does

- Enter a start and destination, hit **Route berechnen**.
- Geocoding and routing via [Nominatim](https://nominatim.org/) and
  [OSRM](https://project-osrm.org/) (both OpenStreetMap-based, free, public).
- Draws the route on a map and lists every Autobahn service area
  (`highway=services`) and rest area (`highway=rest_area`) along it, pulled
  from [OpenStreetMap via the Overpass API](https://overpass-api.de/), each
  with a distance and ETA based on your set average speed.
- Optionally, with a free [Tankerkönig](https://creativecommons.tankerkoenig.de/)
  API key, shows live fuel prices (Diesel / E5 / E10) at stations along the
  route — including ones just off the Autobahn — ranked cheapest first.
- Every result is a tappable link (`geo:` URI) that hands off directly to
  your phone's default maps app.

## Quick start

The simplest way to use it: **host it somewhere with a real URL** rather than
opening the file directly from disk. See [Using it on your phone](#using-it-on-your-phone-android)
below for why, and the easiest way to do that.

For local development:

```bash
git clone https://github.com/<you>/<repo>.git
cd <repo>
python3 -m http.server
# then open http://localhost:8000/rastkilometer.html
```

Opening the file directly (`file:///...`) mostly works too, but some of the
community-run OpenStreetMap infrastructure (map tiles, Overpass mirrors)
applies anti-abuse filtering based on the browser's `Referer` header, which
`file://` pages never send. Serving it over `http://` avoids that.

## Using it on your phone (Android)

You don't need to run `python3 -m http.server` on the phone itself — the
easiest path is to **host the file once, for free, and just open the URL**:

1. Push this repo to GitHub.
2. In the repo settings, enable **GitHub Pages** (Settings → Pages → Deploy
   from branch → `main` → `/ (root)`).
3. GitHub gives you a URL like `https://<you>.github.io/<repo>/rastkilometer.html`.
4. Open that URL in your phone's browser and (optional) add it to your home
   screen — from Chrome: menu → *Add to Home screen*. It'll behave like a
   small app icon from then on, and it'll always be reachable, on mobile
   data, with no server to run.

This also sidesteps the `file://` referrer issue entirely, since GitHub
Pages serves it over regular `https://`.

**Alternatives**, if you'd rather not use GitHub Pages:

- **Any static host** works the same way — Netlify, Vercel, Cloudflare
  Pages, a personal server, etc. Drop the HTML file in and open the URL.
- **Local network only**: run `python3 -m http.server` on your laptop, find
  its LAN IP (`ip addr` / `ifconfig`), and open
  `http://<laptop-ip>:8000/rastkilometer.html` from your phone while both
  are on the same Wi-Fi. This stops working once you leave the house, so
  it's only useful for testing before a trip, not during one.
- **Run a server on the phone itself**: install [Termux](https://termux.dev/)
  from F-Droid, `pkg install python`, then `python -m http.server` inside
  the folder you copied the file to, and open `http://localhost:8000/...`
  in the phone's browser. Works fully offline for the page itself, though
  the route/fuel/rest-stop lookups still need an internet connection either
  way.

GitHub Pages is the least fuss of these for regular use.

## Getting a Tankerkönig API key (optional, free)

Live fuel prices need a free key from
[creativecommons.tankerkoenig.de](https://creativecommons.tankerkoenig.de/):
register, confirm the email, and paste the key into "Erweiterte
Einstellungen" in the app. It's used directly from your browser to
Tankerkönig's API and isn't stored anywhere — you'll need to re-enter it
each session unless you wire up your own persistence.

Without a key, the route map and rest-stop timeline still work fully; you
just won't see live fuel prices.

## Data sources

| Data | Source |
|---|---|
| Geocoding | [Nominatim](https://nominatim.org/) (OpenStreetMap) |
| Routing | [OSRM](https://project-osrm.org/) demo server |
| Map tiles | [CARTO](https://carto.com/basemaps) basemaps |
| Rest stops / service areas | [OpenStreetMap](https://www.openstreetmap.org/) via [Overpass API](https://overpass-api.de/) |
| Fuel prices | [Tankerkönig](https://creativecommons.tankerkoenig.de/) (built on Germany's official *Markttransparenzstelle für Kraftstoffe* data) |

## Known limitations

- All estimates (arrival time, detour time) are rough approximations, not
  turn-by-turn precision.
- Depends on free public infrastructure (Nominatim, OSRM demo server,
  Overpass mirrors) that can be slow or rate-limited under load. The app
  retries Overpass across a few mirrors, but all of them being down at once
  is possible.
- Not a replacement for your actual navigation app — it's a planning
  companion you check before or during a stop, not something to interact
  with while driving.

## License

Pick one for your repo (e.g. MIT) — not included by default here.
