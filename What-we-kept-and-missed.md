# Heritage

Meridian is inspired by Polar Deep Insights (PDI), which began at USC IRDS. It is **not** a continuing USC IRDS project. Home: [chrismattmann/meridian](https://github.com/chrismattmann/meridian).

This page is what the rewrite kept from the old **Insight Visualizer** (AngularJS + nvd3 + Leaflet), **Insight Generator** (Tika + Stanford NER + GeoTopicParser + GROBID), and **facets-view**, and what it left behind on purpose.

Old UI source is still in git history: `kyle_extractor` and pre-rewrite `master` (`insight-visualizer/`, `insight-generator/`, `facets-view/`). Do not run that as the product.

## Same job, different stack

| PDI | Meridian |
| --- | --- |
| Tika text + MIME + metadata | Same, plus XHTML text-to-tag ratio |
| Concept aliases | `concepts.yaml`, rematch in-process |
| Place names + lat/lon | spaCy GPE/LOC + local GeoNames |
| Dates from NER | spaCy DATE + regex years/months |
| Measurements | quantulum3 (no GROBID) |
| Geographic distribution | D3 bubble map; click ORs a place; brush ORs a bbox |
| Date distribution | Ribbon, decade grid, year×month, decade area |
| Concept correlation | Co-occurrence graph + “also in these documents” |
| Popular people / orgs | Entities tab; not geocoded; name variants collapse |
| Filter AND/OR | Chips; URL is the cut |
| tf-idf on charts | **Distinctive** vs **Raw counts** |
| Stats: MIME, term counts | Documents view: yield, type–token, TTR, languages |
| Take the cut elsewhere | Export JSON or CSV zip |

## Left behind on purpose

Not coming back: Docker, Elasticsearch, Stanford CoreNLP (~14 GB), GROBID training, GeoTopicParser, Sparkler/Solr ingest, HDFS/S3 FUSE, a CB-Ograph ontology editor, a second Leaflet “regions of interest” map, a Solr-style facet browser, money/percent NER, measurement-interval eval harness, DOI extractor, 100k-doc ES aggregations.

GeoNames `cities15000` is the right laptop gazetteer. It will miss tiny polar toponyms under the 15k population cut.

polar.usc.edu advertised “higher-order conceptual inference.” That was NSF framing, not a working model in the Angular app. Topic modeling lived in [pdi-topics](https://github.com/USCDataScience/pdi-topics). Neither is in Meridian.

PDI’s own holes still apply if you care about polar-domain relevance scoring. See [Previous Work](Previous-Work).

## Better than PDI (do not regress)

- No Docker, no ES 2.4, no 14 GB CoreNLP, no GROBID train
- Documents view that shows yield, TTR, metadata, and text
- Honest empty years; year × month; Load more is a button
- Gazetteer with no network after the first download
- `bin/meridian` as the operator path
- A cut you can bookmark and export
