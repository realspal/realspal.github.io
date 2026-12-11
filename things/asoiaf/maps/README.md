# Known World Maps — master atlas

Static noncommercial fan map, using the supplied `got-world-v2.pmtiles` and GOT-Inspired-Map GIS archive. No backend, API keys, third-party runtime scripts or build step.

## Deploy
Extract the ZIP. Put the contents (including `.nojekyll`) in the root of a GitHub repository, push with Git (not web upload), then enable Settings → Pages → Deploy from a branch → main / root. The full site is approximately 470 MB. Each raster pack is at most 4 MiB. Do not upload the ZIP itself or the original 463 MB PMTiles to GitHub. GitHub Pages serves the individual static assets. To test locally, run `python -m http.server 8000` in the extracted folder, then visit `http://localhost:8000`. Do not double-click `index.html` because browsers block local fetches.

## Data
- Original PMTiles raster tile payload preserved byte for byte; 76,746 addressed tiles, 62,998 directory entries, 62,071 unique tile contents, native zoom 0–14 (sparse high zoom). The index uses PMTiles v3 Hilbert tile IDs and references 111 four-MiB packs. Missing detailed tiles use ancestor tiles. Zoom to 19 is overscaling, not additional surveyed imagery.
- All 11 source GeoJSON datasets included unmodified, plus source archive and original license. Normal and political layers use source geometry; normal view transitions into desaturated relief at high zoom. Satellite and terrain are different presentations of the same illustrated relief, not aerial photographs. 
- Search includes source settlements and named geography, plus marked approximate supplemental references from the earlier atlas. Great Grass Sea aliases Dothraki Sea. The supplied source does not map Asshai, Yi Ti, or all eastern Essos; approximate markers beyond the supplied map are not surveyed locations. The Red Keep, Great Sept and Dragonpit markers are interpreted from supplied raster symbols. King's Landing marker is aligned to raster artwork; original GIS coordinate retained in data.
- Optional interpretive city plans from earlier work are separately toggled, not portrayed as source geography.
- The Open Historia scenarios main branch contains no additional ASOIAF map or city layout; its README is retained as provenance. Unrelated Earth and Fallout scenarios are excluded. Its detailed-map format is the supplied PMTiles archive.
- Routing uses a simplified grid derived from source land/water polygons and known road corridors. Dragon direct; horse and walking land-grid; boat water-grid with approximate shore connectors. Travel times and distance estimates are fictional, not authoritative. Roads/individual building entrances are not an exhaustive navigable street graph. Distances use a rough scale factor; GIS README specifically warns that its projection and scale are speculative.
- Local storage is used for saved places and history. Shared map links encode view position in a hash.

## Licensing
Map geometry and derived map imagery: CC BY-NC-SA 3.0, original creators cadaei, theMountainGoat, Tear and Mapbox contribution. Source raster metadata credits game-icons.net (CC BY 3.0) and George R. R. Martin's ASOIAF copyright. Noncommercial fan use only. See `sources/` and the in-app attribution. No affiliation with Google.
