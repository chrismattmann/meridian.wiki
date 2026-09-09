# Getting started

Needs **Java 11+** (Tika), **Python 3.10+**, and **Node 18+** to build the UI.

```bash
git clone https://github.com/chrismattmann/meridian.git
cd meridian
python3.12 -m venv .venv
.venv/bin/pip install -e .
.venv/bin/python -m spacy download en_core_web_sm
cd web && npm install && npm run build && cd ..

bin/meridian gazetteer               # once; GeoNames dumps, ~3 MB
bin/meridian index ./demo
bin/meridian serve
```

Open http://127.0.0.1:8090/

`bin/meridian` uses `.venv` when it exists.

## Index a corpus

```bash
bin/meridian index ./papers ./notes
bin/meridian index ./demo --no-geo   # NER only, skip the gazetteer
bin/meridian geocode                 # re-NER + resolve stored text
bin/meridian reset --yes             # empty the catalog; files stay
```

The catalog is `data/meridian.sqlite` (gitignored). The gazetteer is `data/geonames.sqlite`.

## What you should see

One filter bar (AND across axes, OR within an axis) and six views:

1. **Documents** — MIME, language, extraction yield, type–token, text-to-tag ratio, Tika metadata, extracted text.
2. **Map** — D3 bubble map of gazetteer-resolved places. Click a place to OR it into the filter. Draw a region for a bounding box.
3. **Timeline** — full-span year ribbon, decades-with-dates grid, year × month heatmap, mentions-by-decade area. Click a year or decade to add a year range.
4. **Concepts** — hit counts, co-occurrence graph, add a concept and rematch.
5. **Entities** — people and organizations. Not geocoded. Variants collapse (`C. Mattmann` ~ `Chris Mattmann`).
6. **Measurements** — unit pies/bars, histogram, search over unit/surface/value.

**Distinctive** (default) weights charts by how rare a mention is in the cut; **Raw counts** is mention volume. **Export JSON** / **Export CSV** download the current cut. The URL holds view, filters, and weighting — copy it to share.

The 2016 Polar TREC / NSIDC walkthroughs used Elasticsearch. That path is [Polar Deep Insights](Polar-Deep-Insights), not this product.
