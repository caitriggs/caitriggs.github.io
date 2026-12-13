# Vendored map files

Loaded by `../index.html` with relative paths, so the page works at its
GitHub Pages subpath without any CDN.

| File | Source | License |
| --- | --- | --- |
| `d3-array.min.js` | d3-array 3.2.4, `dist/` from npm | ISC |
| `d3-geo.min.js` | d3-geo 3.1.1, `dist/` from npm | ISC (see licenses/) |
| `topojson-client.min.js` | topojson-client 3.1.0, `dist/` from npm | ISC |
| `states-10m.json` | us-atlas 3.0.1, unmodified (US Census cartographic boundaries) | ISC |
| `neighbors-50m.json` | world-atlas 2.0.2 `countries-50m.json` (Natural Earth 1:50m), cut down as below | ISC; Natural Earth is public domain |

`neighbors-50m.json` keeps only Canada (124) and Mexico (484), clipped in
lon/lat to -134..-102, 26..54 and rounded to 3 decimals, so the route map can
draw neighbouring land without shipping the 750 KB world file. It was made
once with topojson-client's `feature()`, d3-geo's `geoIdentity().clipExtent()`
and d3-geo-projection's `geoProject()`; nothing in the site builds it.

The mountains, deserts and lakes on the map are hand-placed decoration in
`index.html`, not data from these files.
