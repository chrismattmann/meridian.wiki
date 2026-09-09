Meridian
========

Point it at a corpus. Cut it on **concept, place, and time**.

Tika extracts text. spaCy finds GPE/LOC names and dates. quantulum3 finds quantities. Places resolve against a **local GeoNames gazetteer**. Concepts live in `concepts.yaml`. Everything lands in SQLite. A Vue 3 UI filters the three axes together.

No Docker. No Elasticsearch. No Nominatim. No GeoTopic or GROBID sidecars.

```bash
bin/meridian index ./papers
bin/meridian serve          # http://127.0.0.1:8090/
```

Formerly [Polar Deep Insights](Polar-Deep-Insights). Polar TREC was the first corpus, not the product. The rewrite landed in 2026 ([PR 89](https://github.com/USCDataScience/meridian/pull/89) and follow-ons).

Start at [Getting started](Getting-Started). What the old Angular visualizer did that this tree does not yet: [What we kept and missed](What-we-kept-and-missed).
