# Filters and cuts

AND across axes, OR within an axis. Every view uses the same filtered document ids.

| Control | Meaning |
| --- | --- |
| Search text | SQLite FTS5 over filename + extracted text |
| Add concept | OR another concept id |
| Add place | OR another place name (case-insensitive) |
| From / To year + Add years | OR another inclusive year range |
| Add unit | OR another quantulum3 unit |
| Map click / draw region | OR a place or a bounding box (`west,south,east,north`) |
| Entities tab | OR a person or org (all collapsed name variants) |

Chips under the bar. × drops one. **Apply** / **Clear**.

People/org filters expand aliases: `person=Chris Mattmann` also matches `C. Mattmann`.

## URL

The query string is the cut. View, chips, and weighting round-trip:

```
/?view=concepts&concept=glacier&concept=climate&place=Alaska&year=2000-2009
```

`weight=raw` if you turned off Distinctive. Refresh, copy, send.

## Export

**Export JSON** — documents, places, people, orgs, concepts, measurements, and the filter dump.

**Export CSV** — zip of `documents.csv`, `places.csv`, `people.csv`, `orgs.csv`, `concepts.csv`, `measurements.csv`, `filters.json`.

`GET /api/export?fmt=json` and `GET /api/export?fmt=csv` take the same filter params as the rest of the API.

## Heritage

Polar Deep Insights chained filters the same way (OR inside a filter, AND across). Meridian does that without Elasticsearch. The old Leaflet rectangle UI is now D3 brush on the bubble map. See [Heritage](What-we-kept-and-missed).
