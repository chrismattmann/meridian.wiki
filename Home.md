Meridian
========

Point it at a corpus. Cut it on **concept, place, and time**.

Tika extracts text. spaCy finds places, dates, people, and organizations. quantulum3 finds quantities. Places resolve against a **local GeoNames gazetteer**. Concepts live in `concepts.yaml`. Everything lands in SQLite. A Vue 3 UI filters the three axes together.

No Docker. No Elasticsearch. No Nominatim. No GeoTopic or GROBID sidecars.

```bash
git clone https://github.com/chrismattmann/meridian.git
cd meridian
bin/meridian index ./papers
bin/meridian serve          # http://127.0.0.1:8090/
```

**This is [Chris Mattmann](https://github.com/chrismattmann)’s project** ([Mattmann.AI](https://mattmann.ai)). It is inspired by [Polar Deep Insights](Polar-Deep-Insights), which began at USC IRDS; Meridian is not a continuing USC IRDS effort.

Polar TREC was the first corpus, not the product.

Start at [Getting started](Getting-Started). How this relates to the old Angular/Elasticsearch stack: [Heritage](What-we-kept-and-missed).
