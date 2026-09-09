# Views

All six views share the same filter set. Changing a filter reloads stats, documents, places, timeline, concepts, entities, and measurements together.

**Distinctive** (default) sizes concept bars, the co-occurrence graph, and map bubbles by a tf–idf-style score so a rare concept is not buried by “climate”. **Raw counts** is mention volume.

## Documents

MIME pie, languages, extraction yield (text/file, metadata/file), word count, unique terms, **type–token** (unique/tokens), **TTR** (text-to-tag: visible text characters / Tika XHTML tags). List is 25 at a time with an explicit Load more button. Open a row for Tika metadata and extracted text.

## Map

D3 Mercator bubble map. Bubbles are places in the *current document set*, sized by distinctive score (or raw count). Click a circle to **OR** that place into the filter. **Draw region** and drag a box to OR a bounding box. If any places are selected, only those show on the map; co-mentions list 25 at a time. Unresolved names (not in the gazetteer) do not get a bubble.

## Timeline

Extracted dates, not publication year.

- **Full span** — one cell per year from min to max, empty years stay visible.
- **Decades with dates** — year-in-decade grid.
- **Year × month** — newest first, 50 years, Load more toward 1500. Month `0` is year-only dates.
- **Mentions by decade** — area on a time axis; Y is a symmetric log. Click a decade to OR that year range into the filter.

## Concepts

Hit bars (distinctive or raw), co-occurrence graph of concepts that share documents, and — once a concept is in the filter — an “also in these documents” bar. Click a node or bar to OR that concept. The form appends to `concepts.yaml` and rematches. Flat alias list, not the old CB-Ograph editor.

## Entities

People and organizations from spaCy. **Not geocoded, not on the map.** Variants collapse (`C. Mattmann` / `Chris Mattmann` / `Chris A. Mattmann`). Click to OR into the filter. Load more is 25 at a time.

## Measurements

Unit share pie, unit count bars, per-unit histogram, table (count, docs, min, max, average). Search unit/surface/value. Click a unit to OR it into the filter.
