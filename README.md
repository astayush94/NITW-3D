# NITW-3D — NIT Warangal 3D campus

A browser-based 3D model of the NIT Warangal campus (Telangana, India). One self-contained `index.html`
(three.js r128 inlined from CDN, textures embedded) — open it in a browser, no server needed.

**Live artifact:** https://claude.ai/artifact/62DXDvHi7Nn7aQpm7oNfyN

## Modes
| Key / button | Mode |
|---|---|
| Walk | WASD, Shift to sprint, climb the library / admin / chemical-engineering steps |
| Ride | first-person e-bike / scooter / EV shuttle handlebar view, **C** toggles chase camera |
| Guided ride | 4.1 km loop from the Kakatiya gate, with Pause / Camera / Restart |
| Drone, Aerial | fly-through and orbit view (round minimap click also opens aerial) |
| 1–5 | switch mode · **N** cycles Day / Dusk / Night |

Top-left caption shows the nearest place; a facts card (bottom-right) opens within ~28 m of any of the 96 named places.

## What is modelled
OpenStreetMap footprints (1,240 buildings, 96 named landmarks), roads, footpaths, lawns, pitches, a solid boundary wall
(with gates), kerbs and cemented-block footpaths, the Admin Building entrance and fountain, Times Square (paved axis,
pink plaza with pond, red sandstone seating beds), Central Library, SAC, CSE department door and seating, food-street
shops, the ATR-72 aeroplane monument, the stadium and courts, and the Dr. V. A. Sastry Innovation & Incubation Centre.

## Repository layout
```
index.html          built app (what you open)
src/js/             app source, concatenated in this order by tools/build.py:
                    seg_pro3 (prologue + GEO data) → seg_head2 (renderer, sky) → seg_tex2 (embedded CC0 textures)
                    → seg_facts2 (place facts) → seg_world25 (world: roads, buildings, landmarks, trees, details)
                    → seg_veh5 (vehicles, people) → seg_rest9 (UI, modes, loop)
tools/build.py      python3 tools/build.py   →  index.html  (+ build/app.js)
tools/shell_v1.html HTML/CSS shell that build.py patches
data/map.osm        OpenStreetMap export used as the geometry source
data/geo3.json      geometry produced by the pipeline (embedded into the app)
pipeline/           osm1-7.py: map.osm → geo3.json (run from pipeline/; see CONTEXT.md)
tests/              headless Node checks (three r128 + DOM stubs):  cd tests && npm i && node run_all.js
docs/CONTEXT.md     full project history, decisions, coordinates, open items (read this first)
```

## Build
```
python3 tools/build.py          # needs Pillow only for the pipeline, not for the build
```
Rebuilding reproduces `index.html` byte-for-byte.

## Credits & licences
Map data © OpenStreetMap contributors (ODbL). Textures are CC0 from Poly Haven and ambientCG (resized/recoloured).
Place facts cite NITW pages, Wikipedia and other public sources (links are shown in the app). No Google Maps imagery is used.
No licence file is included yet — add the one you want before making the repo public.
