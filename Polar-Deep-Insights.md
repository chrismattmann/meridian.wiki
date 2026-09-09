# Polar Deep Insights (legacy)

Meridian is the rewrite. This page is the 2016–2018 system: Insight Generator + Insight Visualizer, later a React facet browser, usually with Docker and Elasticsearch.

Code is still in git history (`insight-generator/`, `insight-visualizer/`, `facets-view/`, `Docker/`) on pre-rewrite `master` and `kyle_extractor`. Do not run it as the product.

## Two components

**Insight Generator** — Python walk of a directory (or FUSE-mounted S3/HDFS). Per file:

| Tool | Port | Extracted |
| --- | --- | --- |
| Apache Tika | 9998 | content, MIME, metadata |
| Stanford CoreNLP NER | 9000 | dates, locations, people, orgs, money, percent |
| Regex over `entities.txt` | — | ontology concepts |
| lucene-geo-gazetteer / GeoTopicParser | 8765 | lat/lon, admin1/admin2, country |
| GROBID Quantities | 8080 / 8060 | typed measurements and intervals |

Output was nested Elasticsearch documents (`dates`, `entities`, `locations`, `geo`, `mime-type`, occurrence/type counts, …).

**Insight Visualizer** — AngularJS SPA (`grunt serve`). Routes: `/config`, `/concept_editor`, `/query`. Query tabs:

- Stats
- Date Distribution (nvd3 + year slider, optional tf-idf)
- Geographic Distribution (IDF bubbles + sliders)
- Concept Correlation (bar + force graph)
- Popular Entities (places / orgs / people / time / money / percentages)
- Measurement Distribution (unit table → histogram modal)
- Regions of interest (Leaflet markers)

Filters: geo rectangles, date ranges, concepts — OR inside a filter, AND across filters.

**facets-view** — Create React App at `/pdi/facetview`, Elasticsearch facets over the same nested fields.

**Concept editor** — CB-Ograph. Export `entities.txt` into the generator.

## Ops

The [Docker page](Instructions-to-install-and-run-PDI-Docker) pulled `uscdatascience/pdi-generator` and `uscdatascience/polar-deep-insights`, exported mappings and 100k docs from `polar.usc.edu/elasticsearch`, and exposed Tika, GeoTopic, GROBID, ES 2.4.6, and Grunt.

Walkthrough video and the old site: [polar.usc.edu Deep Insights](https://polar.usc.edu/html/deep-insights.html), [wiki as of PDI](https://github.com/USCDataScience/meridian/wiki), instruction PDF on that site.

## Why it was replaced

Sidecars (CoreNLP ~14 GB RAM, GROBID train 20–30 min, GeoTopic Docker, ES 2.x) were the product. The visualizer could not start without a config blob and a precomputed ontology in localStorage. Meridian is `index` / `serve` on a laptop. Gaps vs this stack: [What we kept and missed](What-we-kept-and-missed).
