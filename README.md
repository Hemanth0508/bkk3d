# Bangkok massing and zoning feasibility

Pick a plot, the road it faces and a building type. The tool shows the planning rules that apply, the 3D space a building may fill, and three massing options with pass/fail checklists, on real OpenStreetMap buildings and roads around BTS Phrom Phong, Bangkok.

**Live:** https://bkk3d.vercel.app/

## What it does

- **Any plot shape.** Draw the plot on the map, drag corners, add or delete them, and click edges to mark road frontage. Corner plots work.
- **Real site.** OpenStreetMap buildings, roads and parks, shown in 3D around the plot.
- **Rules you can read.** Every rule has a plain-English card, a VERIFIED or ASSUMPTION badge, and a source. The Rule Book tab explains each one for a first-time reader.
- **Allowed space.** Setbacks, sky plane, height cap and the 10 m road rule each change the envelope, and each can be switched off to see what it costs.
- **Three massing options.** A tower on a podium, a rear slab, and a full-envelope stress test. Each has a pass/fail checklist (required versus actual) and a floor-by-floor use breakdown.
- **Live.** Change the plot, road or building type and everything updates without a reload.
- **Location.** The plot's coordinates, a button that opens its exact location on a real map, and a box to load any Bangkok coordinate.
- **Honest results.** A rule switched off, an edited value, an unconfirmed zone or a plot outside the loaded area marks the result "provisional".

## Files

    Gerneral Machine.html    the whole tool (HTML, CSS, JavaScript; three.js loaded from a CDN)
    site.json                saved OpenStreetMap snapshot: 112 buildings, 88 roads, 1 park, within 300 m of BTS Phrom Phong
    README.md                this file

## Run it

It is one static page with no build step. Serve the folder and open it:

    python3 -m http.server 8000     # then open http://localhost:8000

Opening `General Machine.html` straight from disk can block loading `site.json`.

## Deploy

Upload the three files to the top level of a repo, then import it in Vercel (framework preset: Other) or enable GitHub Pages. No backend is needed.

## Data

`site.json` is loaded first. If it is missing, the page fetches live data from four Overpass servers. "Live OSM" refetches, "Import" loads a saved file or raw Overpass or GeoJSON export, and "Go" loads any Bangkok coordinate. "Export site.json" saves what is loaded. Many OSM buildings have no height tag. Those are drawn at 15 m and counted as estimated in the header (90 of 112 in the bundled snapshot).

## Rules: what is and is not verified

| Rule | Status |
|---|---|
| Zone พ.5 at FAR 10:1 (2013 Bangkok plan) | Verified. That this plot is in พ.5 is an assumption. |
| Tall building needs a road of at least 10 m (MR 33, clause 2) | Verified |
| Open space ratio, setbacks, sky plane ratio, height cap, 23 m high-rise line, parking, FAR bonus | Assumption. Confirm against the Thai regulations. |

The tool uses the 2013 plan. The fourth revision is in public notice and is expected to take effect around mid-2027.

## How the allowed space is computed

A 1 m grid over the plot polygon. Each cell must be inside the plot, clear of every edge by the setback for its height band (up to 23 m, and above), and under the lowest of the sky plane, the height cap and 23 m if the road is under 10 m. This works on concave plots, where a simple inward offset breaks. Designs are built only from allowed cells, so they cannot leave the envelope.

## Tests

Tests tab, "Run tests": 20 in-page tests. They cover area maths, setbacks on rectangular and concave plots, the sky plane, volume integration, the coordinate round-trip, bowtie rejection, zero-capacity plots, area reconciliation, a seeded fuzz of 150 random plots, 13 extreme cases, flagging of rules switched off, plots outside the map or on a road, and nonsense values.

## Known limits

- The envelope is stepped at 1 m, not smooth.
- The plot's zone is assumed until you confirm it.
- Road width is the OSM tarmac width, not the legal right of way.
- The default plot is an illustrative generated lot, not a surveyed parcel.
- GFA exemptions (cores, parking, balconies) are not modelled.
- One zone only.
- The 3D view has not been profiled across browsers and devices.
"# bkk3d" 
