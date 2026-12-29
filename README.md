# Iran — A Nation in Motion (1953–2026)

Interactive animated history: real Iran province map (geoBoundaries ADM1), 62 sourced
events from the 1953 Mosaddegh coup through the 2025–26 crisis. Pure procedural
canvas rendering — no libraries, no fetch, double-click friendly.

## Open it
Double-click `index.html`, or serve:
```
python serve.py   # or: python -m http.server 8080  →  http://127.0.0.1:8080
```

## Controls
- **Play/pause**: button or `Space`
- **Scrubber**: drag to any date; event ticks colored by type on the track
- **Speed**: 0.5× / 1× / 2× / 4×
- **Chapter jumps**: chips above the scrubber
- **← / →**: previous / next event

## What's rendered
- Province heat map (calm slate → amber → red) driven by unrest intensity, decaying over time
- Expanding ripple rings at real cities per event (ring count = intensity)
- War/strike arc flows with travelling warheads (Iraq invasion 1980, 2025 12-Day War, 2026 strikes)
- Pulsing dashed sanction halo during sanction windows
- Live log-scale rial-per-dollar sparkline (85 → 1.5M)
- Event cards with date, type badge, and "as reported" tags on 2025–26 events

## Data
- `data/iran_geo.js` — Iran's 31 provinces (geoBoundaries IRN ADM1, simplified)
- `data/neighbors.js` — 17 neighbor countries (Natural Earth 110m)
- `data/events.js` — the timeline dataset (edit here; dates are decimal years)
- 2025–26 events are labeled "as reported" per current press coverage (Wikipedia/Britannica/Carnegie).

## Regenerate geo data
```
curl -L -o data/irn_adm1.geojson https://github.com/wmgeolab/geoBoundaries/raw/9469f09/releaseData/gbOpen/IRN/ADM1/geoBoundaries-IRN-ADM1_simplified.geojson
python - <<'EOF'
import json
d=json.load(open('data/irn_adm1.geojson'))
open('data/iran_geo.js','w').write('window.IRAN_GEO = '+json.dumps(d,separators=(',',':')))
EOF
```
