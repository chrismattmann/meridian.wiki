# Sidecar extractors (retired)

Meridian extraction is in-process: Tika (Java), spaCy `en_core_web_sm`, quantulum3, a local GeoNames SQLite gazetteer. No Stanford CoreNLP server, no GROBID Jetty, no GeoTopicParser on :8765.

```bash
.venv/bin/python -m spacy download en_core_web_sm
bin/meridian gazetteer
```

Historical sidecar ports and train steps: [Polar Deep Insights](Polar-Deep-Insights).
