# Elasticsearch (retired)

Meridian stores the catalog in `data/meridian.sqlite` (FTS5). There is no Elasticsearch mapping, bulk ingest, or `polar.usc.edu/elasticsearch` export.

The old nested mapping (`dates`, `entities`, `locations.location` geo_point, occurrence counts, …) lived here so the Angular visualizer could aggregate. See [Polar Deep Insights](Polar-Deep-Insights).
