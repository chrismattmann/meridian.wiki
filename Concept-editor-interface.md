# Concepts

Meridian concepts are a YAML list of `{id, label, aliases}`. Aliases match case-insensitively in document text. The Vue Concepts view appends a row and rematches; it does not edit or delete existing rows by hand in the UI (edit `concepts.yaml` for that).

```yaml
- id: sea-ice
  label: Sea ice
  aliases: [sea ice, pack ice, ice extent, ice shelf, sea-ice]
```

Shipped starters: sea ice, glacier, temperature, sea level, oil spill, pollution, climate, mesoscale.

## What the old editor did

Polar Deep Insights used [CB-Ograph](https://github.com/Codebrahma/cb-ograph): a graph of concepts with relations, aliases on nodes, persist to browser localStorage, upload/download via Elasticsearch, export a flat `entities.txt` that the generator regex-extracted against.

Meridian does not have:

- Parent/child or typed relations
- A graph canvas
- SWEET / EPA ontology import
- Sharing an ontology through a server
- Export-to-extractor as a separate file (matching is in-process against `concepts.yaml`)

Co-occurrence of concepts in the same documents is also not a view yet. That was the visualizer **Concept Correlation** tab (bar + force graph). See [What we kept and missed](What-we-kept-and-missed).
