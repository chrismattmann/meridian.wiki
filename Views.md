# Views

All five views share the same filter set. Changing a filter reloads stats, documents, places, timeline, concepts, and measurements together.

## Documents

MIME pie, languages, extraction yield (text/file, metadata/file), word count, unique terms, **type–token** (unique/tokens), **TTR** (text-to-tag: visible text characters / Tika XHTML tags). List is 25 at a time with an explicit Load more button. Open a row for Tika metadata and extracted text.

## Map

D3 Mercator bubble map. Bubbles are places in the *current document set*, sized by mention count. Click a place: stay on the map, keep those documents, draw only that place on the map, list co-mentions 25 at a time. Unresolved names (not in the gazetteer) do not get a bubble.

## Timeline

Extracted dates, not publication year.

- **Full span** — one cell per year from min to max, empty years stay visible.
- **Decades with dates** — year-in-decade grid.
- **Year × month** — newest first, 50 years, Load more toward 1500. Month `0` is year-only dates.
- **Mentions by decade** — volume per decade; click a decade to set the year filter.

## Concepts

Bar of hit counts. Click a label to filter. The form appends to `concepts.yaml` and rematches the catalog. This is a **flat alias list**, not the old CB-Ograph ontology editor.

## Measurements

Unit share pie, unit count bars, per-unit histogram, table (count, docs, min, max, average). Search unit/surface/value. Click a unit to filter the rest of the app.
