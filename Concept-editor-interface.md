# Concepts

Meridian concepts are a YAML list of `{id, label, aliases}`. Aliases match case-insensitively in document text. The Vue Concepts view appends a row and rematches; it does not edit or delete existing rows in the UI (edit `concepts.yaml` for that).

```yaml
- id: sea-ice
  label: Sea ice
  aliases: [sea ice, pack ice, ice extent, ice shelf, sea-ice]
```

Shipped starters: sea ice, glacier, temperature, sea level, oil spill, pollution, climate, mesoscale.

## Co-occurrence

The graph is concepts that appear together in the same documents in the current cut. Gold nodes are already in the filter. Click a node to OR that concept. Once a concept is selected, **Also in these documents** lists the others.

Bars and node size follow **Distinctive** (default) or **Raw counts**.

## What the old editor did

Polar Deep Insights used [CB-Ograph](https://github.com/Codebrahma/cb-ograph): a graph of concepts with relations, persist to browser localStorage, upload/download via Elasticsearch, export a flat `entities.txt` for regex extraction.

Meridian does not have parent/child relations, a graph *editor*, SWEET/EPA import, or a server-shared ontology. Matching is in-process against `concepts.yaml`. That is enough for the cut; the old editor was the sidecar stack’s center of gravity.
