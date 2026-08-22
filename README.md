# duplicatus
To be found in duplico is only the beginning

---

## What this is

The consolidated home for duplicate content found across the unexusi
ecosystem's repos. When a cleanup pass finds multiple copies of the same
content scattered across locations (different repos, different folders,
different revision names), **exactly one physical copy** comes here —
never more, that's the point. But nothing about where the other copies
lived, what they were called, or what was attached to them gets lost:
every instance's unique details travel with the surviving copy in a
carrier file.

## Structure

```
incoming/<slug>/<filename>          ← the one surviving copy
incoming/<slug>/<slug>.carrier.json ← every instance's unique data
```

## Carrier format

Adapted from custos's MOAV carrier convention (`custos/moav/README.md`).
Each carrier documents the consolidation as a formal transition, and
carries an `instances` array — one entry per removed copy — so file id,
original repo/path, a link back to where it lived, any icon/symbol, and
any award/reward tied to that specific instance are all preserved even
though only one file crosses over. See any `*.carrier.json` here for the
concrete shape.

## Existing consolidations

(none yet — first entries land as source repos route their duplicates here)
