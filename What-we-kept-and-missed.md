# What we kept and missed

Read against the old Polar Deep Insights **Insight Visualizer** (AngularJS + nvd3 + Leaflet), **Insight Generator** (Tika + Stanford NER + GeoTopicParser + GROBID), and **facets-view** (React + Elasticsearch facets). Source of truth for the old UI is still on git: `origin/kyle_extractor` and pre-rewrite `master` (`insight-visualizer/`, `insight-generator/`, `facets-view/`).

This is not a backlog commitment. It is what the rewrite dropped on purpose, what it still owes if you want PDI-parity, and what it already does better.

## Kept (same job, different stack)

| PDI | Meridian |
| --- | --- |
| Tika text + MIME + metadata | Same, plus XHTML text-to-tag ratio |
| Concept aliases driving extraction | `concepts.yaml`, rematch in-process |
| Place names + lat/lon | spaCy GPE/LOC + local GeoNames (no Docker gazetteer) |
| Dates from NER | spaCy DATE + regex years/months |
| Measurements | quantulum3 (no GROBID train/Jetty) |
| Geographic distribution | D3 bubble map, click stays on the map |
| Date distribution | Ribbon + decade grid + year×month heatmap + decade volume |
| Measurement table + histogram | Pie, bars, histogram, surface search |
| Stats: MIME, term counts | Documents view: yield, type–token, TTR, languages |

## Missed — visualizer

These tabs and interactions existed in `insight-visualizer/app/scripts/components/analytics/`:

1. **Concept correlation / co-occurrence.** “In documents about glacier retreat, what else shows up?” Bar of other concepts plus a force graph of ontology relations. Meridian bars are independent hit counts. No co-occurrence matrix, no graph.

2. **Ontology graph editor (CB-Ograph).** Nodes, relations, aliases, localStorage persist, ES upload/download, export `entities.txt`. Meridian is a flat add-a-row form.

3. **Filter chaining.** AND across filters, OR inside a filter. Multiple map rectangles, multiple date windows, multiple concepts. Meridian is one concept, one place, one year min/max, one unit.

4. **Geo filter as drawn regions.** Leaflet rectangles `(R1 or R2 or R3)`. No bbox, no polygon, no radius.

5. **Popular entities by NER type.** Places, organizations, people, times, money, percentages. Meridian does not extract PERSON, ORG, MONEY, or PERCENT, and dropped spaCy FAC on purpose (it geocoded junk like “Viterbi”).

6. **tf-idf switch on charts.** Time, geo, and concept aggregations could plot tf-idf instead of raw count. Meridian is mention/document counts.

7. **Regions of interest.** Second geo tab: Leaflet markers, not the IDF bubble layer. We have one map.

8. **IDF location map sliders.** Count threshold + scale on the geographic distribution layer.

9. **Config page / named indexes.** Point the SPA at “NSIDC-Crawl” vs TREC-DD, download ontology + precomputed entity counts from Elasticsearch. Meridian is always the local `data/meridian.sqlite`.

10. **Facet browser.** `facets-view` faceted over dates, entities, geo, MIME, money, orgs, people, percentages, places, occurrence/type counts. Not ported.

## Missed — generator / extractors

1. **Stanford CoreNLP NER** (people, orgs, money, percent, locations, dates) vs spaCy `en_core_web_sm` GPE/LOC + DATE only.

2. **GeoTopicParser / lucene-geo-gazetteer** on :8765, with admin1/admin2/country on every hit. Replaced by GeoNames `cities15000` + in-document country/admin1 scoring. Better operationally; worse for tiny places and some polar toponyms below the 15k population cut.

3. **GROBID Quantities** — typed measurements, intervals (`7 to 11 cm`), unit families. quantulum3 is value+unit+surface only.

4. **Measurement extraction evaluation** (`evaluate_measurements.py` + `insight-generator/html`). No harness in v1.

5. **DOI extraction** (`insight-generator/util/doi.py`).

6. **Sparkler / Solr crawl ingest.** Docker expected `data/sparkler/raw`. Meridian indexes local files only.

7. **HDFS / S3 via FUSE** as the generator’s input.

8. **100k-doc Elasticsearch aggregations.** SQLite is the right size for a laptop corpus, not a polar.usc.edu crawl.

## Missed — product promises that PDI itself barely shipped

polar.usc.edu “Deep Insights” also advertised *semantic search and prediction* and *higher-order conceptual inference*. That was not a working model in the Angular app; it was the NSF framing. Topic modeling lived in a sibling repo, [pdi-topics](https://github.com/USCDataScience/pdi-topics) (LDA, ScatterText). Neither is in Meridian.

[Previous Work](Previous-Work) already called out PDI’s own holes: extraction quality vs the polar domain, no document-relevance score, only a slice of the crawl. Those are still holes.

## Better than PDI (do not regress)

- No Docker, no ES 2.4, no 14 GB CoreNLP server, no GROBID training
- Documents view that actually shows yield, TTR, metadata, and text
- Honest empty years on the timeline; year × month; Load more is a button
- Gazetteer with no network after the first download
- `bin/meridian` as the operator path

## If we pick three gaps next

The ones that change what you can *ask*:

1. Concept co-occurrence (the correlation tab)
2. Filter OR/AND chaining, including a bbox on the map
3. PERSON/ORG as first-class lists (not geocoded), so “popular entities” has somewhere to live
