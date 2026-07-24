---
name: db-visualize
description: Generate an interactive single-file HTML database-schema blueprint (pan/zoom canvas, draggable table cards, auto-routed crow's-foot FK edges, per-table DDL drawer, hand-written margin annotations). Use when asked to visualize a database schema, build a db diagram / ER diagram, or keep a schema visualizer in sync with code.
---

# db-visualize — blueprint-style schema visualizer

Produces one self-contained HTML file (no build step, no runtime deps —
only Google Fonts at load; degrades fine offline) that renders the
schema as an engineering blueprint: dark navy grid paper, table cards
you can drag, FK edges with crow's-foot (N)→(1) notation that re-route
live, hover-highlighting of a table's neighborhood, a slide-in drawer
with full column constraints + DDL, and Architects-Daughter margin
notes for the schema's sharp edges.

## Process

1. **Derive the schema from the source of truth — never from docs.**
   Read the actual DDL: migrations, `CREATE TABLE` statements, ORM
   models, or an idempotent init function (incl. any late `ALTER`/
   ensure-column calls that add columns after a table shipped). Collect
   per table: columns (name, type, PK/FK/UNIQUE/NOT NULL/AUTO_INCREMENT/
   DEFAULT/ON UPDATE), composite keys, and real FK targets.
2. **Copy `template.html` (next to this file) into the project** —
   conventional path: `html-dev/db-schema.html` or `docs/db-schema.html`.
3. **Replace the `SCHEMA DATA` section** (everything between `<script>`
   and the `RENDER` banner is data; everything after is the engine —
   don't touch the engine). Fill `TABLES`, `GROUPS`, `ANNOS` per the
   reference below.
4. **Brand the shell** (all in the HTML above `<script>`): `<title>`,
   sidebar `<h1>` + subtitle, the three stats counters (tables / FK
   columns / enum columns — count them from your data, keep honest),
   title block (PROJECT / DRAWING / DATE / REV / ENGINE), and the
   localStorage key `LKEY` (unique per project so layouts don't
   collide).
5. **Size the world**: canvas width/height appear in TWO places that
   must match — the `#world` CSS rule and the `<svg id="edges">`
   attributes. Make it ≈ (max card x + 380) × (max card y + 380).
6. **Lay out the cards**: cards are 320px wide; heights vary with column
   count (~30px header + ~22px/row). Cluster by group; put the hub table
   (most-referenced, usually `users`) central so edges radiate. Leave
   ≥60px gaps — the edge router needs ≥40px between facing card sides
   for a straight approach, and same-side C-curves otherwise. Positions
   are only defaults; viewers can drag (persisted per browser), and
   `↺ LAYOUT` resets to your defaults.
7. **Write the annotations** — 3–6 `ANNOS`, hand-written voice, pointed
   at invariants and footguns ("one row per call, failures included",
   "NULL owner = builtin"), not at things the cards already say.
8. **Validate** (do not skip):
   ```bash
   python3 - <<'EOF'
   import subprocess, tempfile, os
   s = open('PATH/db-schema.html').read()
   js = s.split('<script>',1)[1].rsplit('</script>',1)[0]
   f = tempfile.NamedTemporaryFile('w', suffix='.js', delete=False); f.write(js); f.close()
   print(subprocess.run(['node','--check',f.name], capture_output=True, text=True).stderr or 'parse OK')
   os.unlink(f.name)
   EOF
   ```
   Then eval the data section headlessly (node) and assert: every
   `fk`/`soft` target id exists in `TABLES` (no dangling edges), `no:`
   numbering is unique, every `group` exists in `GROUPS`, and the
   sidebar stats equal the real counts. Finally open it in a browser if
   possible.

## TABLES entry reference

```js
{
  id:'users',            // table name — also the card title and edge target
  no:'01',               // drawing number, unique, in dependency-ish order
  group:'core',          // key into GROUPS (sidebar sections)
  x:120, y:120,          // default position on the canvas
  desc:'one-liner shown on the card',
  note:'2–5 sentences of REAL semantics for the drawer: where rows come from, invariants, gotchas.',
  foot:'PK (a, b) · UQ (x, y)',   // optional — composite keys/indexes strip
  cols:[
    {n:'id', t:'CHAR(36)', pk:1},
    {n:'owner_id', t:'CHAR(36)', nn:1, fk:'users.id'},  // fk → real FK edge
    {n:'kind', t:"ENUM('a','b')", nn:1, d:"'a'"},       // d = DEFAULT
    {n:'updated_at', t:'TIMESTAMP', d:'CURRENT_TIMESTAMP', od:1}, // od = ON UPDATE
    {n:'type_name', t:'VARCHAR(100)', soft:'resource_types'},    // soft ref → dashed
    // flags: pk, ai (auto-inc), uq, nn (not null → gold *), nul (explicit NULL),
  ],
  ddl:`users ( ... verbatim CREATE TABLE body ... );`,
}
```

Edges are DERIVED from `fk:`/`soft:` — never hand-author `EDGES`. Use
`soft:` for conventions the DB doesn't enforce (name references,
polymorphic targets); they render dashed orange.

## Design language (why it looks right — keep unless asked)

- Palette in `:root` only — blueprint navy paper, `--gold` for PK/
  emphasis, `--mint` for FK, `--blue` for structure, `--soft` orange for
  soft refs. Re-skinning = edit `:root`, nothing else.
- Type: Big Shoulders (display caps), IBM Plex Mono (everything else),
  Architects Daughter (annotations, rotated −1.6°).
- Atmosphere is load-bearing: the vignette + scanlines pseudo-element,
  staggered card fade-in, and the title block make it read as a drawing,
  not a webpage. Don't strip them to "simplify".

## Keeping it in sync (the point of the file)

The data section mirrors the DDL. Whenever the schema changes: update
the affected `TABLES` entries AND the three sidebar stats AND (if the
canvas grew) the two world-size spots; re-run validation. State the
mirror relationship in a comment at the top of the data section
("mirrors <path-to-DDL>") so future sessions know the source of truth.
If the project has a CLAUDE.md, add one line noting the visualizer must
be updated when the schema changes.
