# Explore as a similarity graph

Explore and Browse currently do the same thing twice: both are grids of anime
cards, and only Explore's filters tell them apart.

The split: **Browse finds by criteria** (search plus the filters moved over
from Explore). **Explore discovers by similarity** — a graph where anime are
nodes and edges are how close their plots are in embedding space.

That also surfaces the most interesting thing in the project. 2,500 titles have
384-dimension embeddings that power semantic search invisibly; nothing in the
UI shows them.

---

## Measured first, 2026-11-24

Numbers taken against the live catalogue, so next session does not re-derive
them.

**Nearest neighbours are cheap.** The HNSW index does the work:

| | |
|---|---|
| k-NN for one anime | 74 ms |
| whole graph, 2,500 × top-8 | **944 ms** — 20,000 edges, one query |

So the edge set is a precompute, not an architectural problem.

**The rating bands are well shaped at the top and badly shaped in the middle:**

| layer | titles | |
|---|---|---|
| 10 – 8.5 | **125** | the opening view |
| 8.5 – 7.5 | 900 | too many to render at once |
| 7.5 – 6.5 | 1099 | too many to render at once |
| 6.5 – 5.0 | 341 | |
| below 5.0 | 35 | |

**Franchises dominate layer 1.** Of those 125 titles, only **73 are distinct
works** — 42% are sequels and side stories:

```
9x Gintama · 8x Attack on Titan · 6x Kizumonogatari · 4x BLEACH · 4x HAIKYU!!
```

**And the franchise data is already fetched and thrown away.** `anime.json`
carries 3,351 relation edges over 1,623 titles — SEQUEL 1164, SIDE_STORY 1042,
PREQUEL 848, SPIN_OFF 297 — and `related_anime` has **0 rows**. Ingest creates
the table and never writes to it. Connected components over those edges give
1,613 franchises, the largest holding 27 titles.

**The top tier is not internally connected.** Of the 1,000 nearest-neighbour
edges leaving the 8.5+ tier, only **171 land back inside it** — 17%. Drawing
only edges between tier members gives scattered dots, not a map. Computing the
edges *within the sample* instead gives 125 nodes, 500 edges, every node
connected, average degree 4.

**Renderer sizes**, same author, same API, drop-in swap:

| | |
|---|---|
| `react-force-graph-2d` | 1.6 MB |
| `react-force-graph-3d` | 13.6 MB (bundles three.js) |

The bundle is already 654 KB raw / 215 KB gzipped, so both must be lazy-loaded
on the route.

---

## How it behaves

The graph always shows **100-150 nodes**. Which 100-150 changes as you move.

```
open Explore   a sample of the full graph, picked by rating: the 8.5+ tier,
               collapsed to ~73 franchise nodes
click a node   detail panel: description and its 3-5 true nearest, which are
               usually NOT in the tier
click one      the graph re-centres on it and redraws ~120 nodes around it,
               with no rating restriction at all
2D ⇄ 3D        same data, same props
```

Rating is **the entry point, not a filter**. It answers "where do I start" and
then stops applying. Navigation is panning a map, not descending tiers.

### Why the opening sample needs its own edges

Taking the top tier and drawing only the edges between its members does not
work. Measured: of the 1,000 nearest-neighbour edges leaving the 8.5+ tier,
**only 171 land back inside it** — 17%. Most of what a great anime is closest
to is not itself great. Render that and you get scattered dots.

The fix is to compute the opening view's edges **within the sample**: each node
links to its nearest few among the nodes on screen. Measured on the 125:

```
125 nodes · 500 edges · every node connected · average degree 4
```

Those edges are "nearest among what you can see", which is the honest thing for
an overview. The *true* nearest neighbours appear in the detail panel when you
click a node — and clicking one of those is what re-centres the graph.

### Ship the whole graph, compute neighbourhoods in the browser

The entire graph is smaller than what Explore downloads today:

| | |
|---|---|
| 2,500 nodes (id, title, cover, rating, year, franchise) | ~337 kB |
| ~20,000 edges | ~300 kB |
| **total, gzipped** | **~200 kB** |
| what Explore ships today | 2 MB raw, ~680 kB gzipped |

So one request loads everything, and re-centring is a breadth-first walk in
memory — instant, no network, no endpoint per click. With k=8, a walk reaches
~8 nodes at depth 1, ~64 at depth 2 and ~500 at depth 3, so a budget of 120
lands naturally between depths 2 and 3.

This removes most of the API surface this feature looked like it needed.

## The work, in order

**Status on 2026-11-30: steps 1-4 and 6 shipped; step 5 has not been
started.** What follows is the plan as written on 2026-11-24, with what
actually happened against each step. Several things the plan assumed turned
out to be wrong, and they are marked where they were found.

### 1. Load the relations that already exist — done

`ingest_anime.py` parses `relations` from `anime.json` and drops them. Write
them to `related_anime`, then compute connected components and store a
`franchise_id` on `anime`.

Also fixes `/api/anime/{id}/related`, which returns nothing today — and which
is shadowed by a duplicate route in `anime.py` (see ROADMAP.md).

### 2. Precompute the neighbour table — done

One query builds all 20,000 edges in under a second, so this belongs in
`ingest_anime.py` beside the vector index:

```sql
CREATE TABLE anime_neighbours (
  anime_id int, neighbour_id int, similarity real, rank smallint,
  PRIMARY KEY (anime_id, neighbour_id)
);
```

Top 8 per title. Rebuilt whenever embeddings change, which the idempotent
ingest already tracks.

### 3. One endpoint — done

```
GET /api/graph        all nodes and edges, franchise ids included
```

Cacheable, rebuilt only when ingest changes embeddings. Everything else —
the opening sample, re-centring, expansion — happens in the browser against
the data it already has. The detail panel reuses `GET /api/anime/{id}`.

### 4. Frontend, 2D first — done

`react-force-graph-2d`, lazy-loaded. Prove the interaction is actually fun
before paying for three.js.

Two assumptions here were wrong. Colouring by franchise said nothing — 371
franchises cannot have 12 distinct colours, so two unrelated shows shared a
red that meant nothing. Colour is genre now, and the franchise of the selected
title turns white, which is the one grouping worth seeing. And the plan had
every node carrying a marker to its nearest outside its franchise; drawn for
all of them at once it was wallpaper, so it is drawn only for the title you
pick.

### 5. Then 3D and the switch — **not started**

Same data and props. Bands become z-planes. Lazy-load each renderer separately
so only the selected one downloads. `react-force-graph-3d` is 13.6 MB against
2D's 1.6 MB, which is why each renderer has to be a separate lazy chunk.

This is the only part of the plan still outstanding.

### 6. Move the filters to Browse — done

Rating, genre, year and studio move out of Explore. Browse already has the
search box, so it becomes the find-by-criteria surface and Explore becomes pure
discovery.

It went further than planned: search and filters became one request to
`/api/search`, which already took genre, year and studio. `q` is optional now
and rating was added, so Browse stopped downloading 2,500 titles to sift them
in the browser. `Explore.jsx` was deleted with its page.

---

## Still open

**Only 8 neighbours are stored per title.** For a large franchise nearly all
of them are the franchise itself, so after excluding it the "closest by plot"
list runs short — Naruto: Shippuden has none at all, and the panel says so.
Raising `NEIGHBOURS_PER_ANIME` fixes it and grows the graph payload for every
visitor by roughly half.

**3D and the switch**, step 5 above.

Answered by building it:

- *What does a re-centre keep?* A constant budget of 120 nodes around the new
  centre. It reads as travelling rather than as a slideshow.
- *Render performance.* 120 nodes and ~400 edges are comfortable in 2D on a
  laptop and on an iPhone 13. Still untested in 3D, which does not exist.
- *Mobile.* It fits 390px and the panel stacks under the canvas rather than
  becoming a bottom sheet, which was enough.
- *Does collapsing hide too much?* No — the search box picks any of the 2,500
  directly, and a franchise shows up in white once you are near it.

---

## Done when

- Explore opens on a readable graph and no longer looks like Browse
- A node reaches its 3-5 nearest, and a franchise expands in place
- Re-centring stays under ~150 nodes however far you travel
- Nothing below 8.5 is unreachable: any node is a few clicks from the opening tier
- `scripts/mobile-check.mjs` still passes on Explore
- The Explore route's bundle is lazy, so Chat and Browse do not pay for it
