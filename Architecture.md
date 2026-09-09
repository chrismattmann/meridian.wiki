# Architecture

One process, one SQLite file, no sidecars besides Tika (Java).

```
files  →  Tika  →  spaCy + quantulum3 + concepts.yaml
                →  GeoNames gazetteer
                →  data/meridian.sqlite
                →  FastAPI :8090  +  Vue 3 / D3
```

| Piece | What it does |
| --- | --- |
| Apache Tika | Text, MIME, metadata, XHTML for text-to-tag ratio |
| spaCy `en_core_web_sm` | GPE/LOC places, DATE surfaces. **Not** PERSON, ORG, FAC, MONEY |
| GeoNames `cities15000` + countries + admin1 | Local lat/lon. Score is log-population, biased by countries and admin1 already named in the same paper |
| quantulum3 | Quantities (`11.5 h`, `2 km`) |
| `concepts.yaml` | Alias lists, rematched in-process |
| SQLite FTS5 | Catalog + full-text search |
| Vue 3 + D3 | Documents, map, timeline, concepts, measurements |

## CLI

```
bin/meridian index PATHS [--no-geo]
bin/meridian geocode [--no-geo]
bin/meridian gazetteer
bin/meridian serve [--host --port]
bin/meridian reset [--yes]
```

Default UI port is **8090**. Do not steal 9000 (DRAT) or 9200 (BigTranslate filemgr) on a shared workstation.

## What this replaced

Polar Deep Insights was Insight Generator (Python + Tika + Stanford CoreNLP + GeoTopicParser + GROBID Quantities) writing nested Elasticsearch documents, plus an AngularJS visualizer and a later React facet browser. See [Polar Deep Insights](Polar-Deep-Insights) and [What we kept and missed](What-we-kept-and-missed).
