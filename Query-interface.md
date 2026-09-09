# Filters

The top bar is one conjunctive filter:

| Control | Meaning |
| --- | --- |
| Search text | SQLite FTS5 over filename + extracted text |
| Concept | One concept id |
| Place | One place name (case-insensitive) |
| From / To year | Inclusive range over extracted years |
| Unit | One quantulum3 unit name |

Apply / Clear. The chip shows the active cut. Every view reads the same filtered document ids.

## What the old query UI did

Polar Deep Insights chained **multiple** filters with AND, and each filter was itself an OR:

- Geo: draw rectangles on a map, `(R1 or R2 or R3)`
- Date: several ranges, `(1980–1999) or (1919–1960)`
- Concept: several concept names OR'd

You cannot yet draw a bounding box, OR two concepts, or OR two year windows. One of each axis is the v1 cut. See [What we kept and missed](What-we-kept-and-missed).
