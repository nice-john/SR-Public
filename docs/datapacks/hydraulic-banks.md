# Hydraulic bank styles

Hydraulic banks are the bank model of every new world; there is no setting to choose another. A world keeps the bank model
it was created with, so a world made with the [classic bank styles](bank-styles.md), or one that already had streams
before hydraulic banks existed, keeps them.

A hydraulic style is one style in two layers. The **base layer** is the ground (`surface`, `subsurface`) and, optionally,
rings of blocks by **height** against the water. The **water's layer** goes on top of it: a loose cover (sediment), how much
cover there is, and how easily the water moves it. For every column within the water's reach, the mod works out how hard the
water works there and how much sediment settles there, and dresses the column from that. `"hydraulic": false` turns the
water's layer off and leaves the base alone. The banks change materials only; the channel's shape, its water and every
block the carve placed to hold the water stay as they are.

## Where styles come from

- **Built in:** a datapack inside the mod at `data/streamsreflowing/streamsreflowing/hydraulic_bank/*.json`. Any datapack or
  mod can add files at `data/<namespace>/streamsreflowing/hydraulic_bank/<name>.json`, or replace a built-in one by using the
  same namespace and name.
- **Player overrides:** `config/streamsreflowing/hydraulic_banks/*.json`. Only top-level files are read (a seeded `examples/`
  folder is reference only). A file here beats every built-in and datapack style. Changes apply after a restart, to newly
  generated land.

## The built-in styles

The built-in styles come in thirteen groups, each a biome tag `#streamsreflowing:bank_groups/<group>` with one style:
`lush_lowland`, `wet_lowland`, `jungle`, `conifer`, `snowy`, `rocky`, `dry_grassland`, `desert`, `badlands`, `coast`,
`warm_water`, `temperate_water`, `cold_water`. Each tag lists the vanilla biomes of the group plus the loaders' convention
tags (`c:` on NeoForge and Fabric, `forge:` too on 1.20.1; all optional), so modded biomes join the group their tags say.
**A datapack can add biomes to a group by adding them to its tag**; see [biome groups and tags](biome-groups-and-tags.md).
Where a biome sits in two groups, the higher one in that order wins (each group's style excludes the groups above it).
Mangrove swamp and mushroom fields have their own styles, `default` is the catch-all, and the Still Life and Terralith
biomes keep their own styles. The coast group has two styles: `coast_warm` for warm and temperate beaches and `coast_cold`
for snowy and cold ones.

The styles for vanilla biomes lay no dirt of any kind; the format allows any block, and a pack can still write dirt.

## Fields

```json
{
  "biomes": ["minecraft:plains"],
  "tags": ["#c:is_plains"],
  "sediment": [ {"block": "minecraft:gravel", "weight": 4}, {"block": "minecraft:sand", "weight": 1},
                {"block": "minecraft:clay", "weight": 1, "heaviness": "light"} ],
  "subsurface": "streamsreflowing:surface",
  "sediment_cover": 0.5,
  "mobility": 0.5
}
```

| field | kind | default | meaning |
|---|---|---|---|
| `biomes` | list of biome ids | `[]` | biomes this style is for |
| `tags` | list of biome tags or [bracketed groups], `#` optional | `[]` | biomes with ANY of these tags; a bracketed group needs ALL of its tags |
| `exclude_biomes` | list of biome ids | `[]` | never these biomes |
| `exclude_tags` | list of biome tags or [bracketed groups] | `[]` | never biomes carrying any of these tags (all of a bracketed group's) |
| `star` | true/false | `false` | wins over unstarred styles at the same level |
| `enabled` | true/false | `true` | false = leave these banks as the land made them |
| `sediment` | block, list, or weighted mix | `streamsreflowing:surface` | the loose material the water sorts by heaviness |
| `subsurface` | block, list, or weighted mix | `streamsreflowing:chameleon` | what shows where the cover is gone |
| `sediment_cover` | 0..1 | `0.45` | how much fresh sediment lies here: 0 none, 0.5 the tuned look, 1 sediment-rich |
| `mobility` | 0..1 | `0.55` | how hard the water works it: 0 calm and mixed, 0.5 the tuned look, 1 stripped and sorted |
| `deposit_fade` | 0..1 | `0.1` | stray grains past a deposit: 0 = a clean edge, higher = a few more strays, further out |
| `follows_climate` | true/false | `true` | the biome's rain and temperature nudge the style a little |
| `surface` | block, list, or weighted mix | `streamsreflowing:surface` | the bank's top where no ring is and the water laid nothing (base layer) |
| `hydraulic` | true/false | `true` | the water at work: false = no cover laid and nothing washed; the rings and the ground make the banks |
| `fluid` | a fluid id | water | what fills this style's streams and lakes instead of water (see [Other fluids](#other-fluids-the-fluid-field)) |
| `bed`, `waterline`, `bank`, `top_bank` | a ring (see below) | none | the rings by height, from the bottom up |
| `rings` | list of rings | `[]` | further rings above `top_bank` |
| `ring_reach` | blocks, 0..1000 | `0` | how far from the water's edge the rings paint (0 = as far as the bank is dressed) |
| `wander_across` | blocks, 0..1000 | `1` | how far the lines between the rings move up and down along the bank, either way (0 = level lines) |
| `wander_along` | blocks, 1..1000 | `6` | over how many blocks of ground a line drifts (larger = long, slow swells) |

No `biomes` and no `tags`: a catch-all for biomes no other style covers. Fields starting with `_` are notes.

A **material** is one id (`"minecraft:sand"`), a list of ids (equal shares), or a list of `{"block": id, "weight": n}` (ids
and weighted entries may be mixed in one list). A weighted entry may also state `"heaviness": "heavy"`, `"medium"` or
`"light"` (see [Heaviness](#heaviness)); without it the block's class comes from the built-in table. Two ids are not blocks:

- `streamsreflowing:surface` is the column's own top block from before the carve (grass, sand, snow, podzol).
- `streamsreflowing:chameleon` is its own block under that top (dirt, sandstone, terracotta). Sand under sand is not what
  a current cuts down to, so `chameleon` reads sand as sandstone and red sand as red sandstone.

Under the water a turf top (grass, podzol, mycelium) becomes the block under it.

Which style a biome gets is covered in [Which style wins](README.md#which-style-wins-in-a-biome).

## Rings by height

A ring is a band of blocks at certain heights against the water surface, `dy` = the block's y minus the surface's (below 0 =
under the water, 0 = level with it). A file names the rings it wants; a ring left out is not there (unlike a classic style,
whose absent bed is still gravel). The bands, from the bottom up:

| ring | covers | height fields |
|---|---|---|
| `bed` | every height under the waterline band, or only `depth` blocks of it | `depth` 1..256 (default: all the way down) |
| `waterline` | `-below .. +above` | `below` (default 1), `above` (default 0) |
| `bank`, `top_bank`, then each of `rings` | stacked upward from the waterline band | `height` 1..64 (default 1); the last ring up takes every height above it |

Without a `waterline` the bed runs up to `dy -1` and the first ring up starts at `dy 0`.

A ring is written like a classic ring: a block id, a list (a repeated id is a bigger share), or an object with `block` and
any of `pattern` (`clumps`, `blobs` (default), `bands`, `speckle`), `scale` or `blob_size` (patch size), `edge_noise` (0..1,
default 0.1: mixes the blocks on either side of the divide above this ring, half its value either way; 0 = a clean edge) and
`overrides`, plus the height fields above, plus `features` (scenery, below). `streamsreflowing:chameleon` is the column's own
ground below its top; `minecraft:air` leaves that height to the ground and the water (as if no ring covered it). A ring's
blocks must be full blocks. `streamsreflowing:surface` cannot be named in a ring; use the style's `surface` for the land's
own top. `reach` means nothing here: rings go by height.

The lines between the rings wander: with the style's `wander_across` (default 1) and `wander_along` (default 6), each divide
moves up and down by up to `wander_across` whole blocks, drifting over about `wander_along` blocks of ground, each divide
with noise of its own (the same at every chunk border). A ring keeps at least one block of height at every column.
`edge_noise` then speckles the wandered line. `wander_across` 0 gives level lines; `edge_noise` 0 on every ring gives clean ones.

### Rules (overrides)

`overrides` use the classic form: `{"when": {"steepness": "> 45"}, "block": "minecraft:stone"}`.

- the detailed rules go under the water's work: a rule picks its ring's block the same way with the water on as with it
  off, and the water's cover then lies over the result (so a rule shows wherever the ring itself shows);
- rules on `speed`, `bend`, `to_mouth`, `to_junction`, `flat_run`, `steepness` and `side` apply (their meanings are in the
  [classic format's table](bank-styles.md#overrides-where-the-stream-is-a-certain-way));
- `slope`, `width` and `point_bar` are not known to this kind of bank and are left out;
- on a lake or pond shore only `steepness` is known, so the other rules do not fire there.

The log names the rules a style's rings leave out, once per style.

### What a column's top shows

First that applies:

1. water on, where it laid cover (a deposit, the bed's sediment): the sediment;
2. water on, where it washed or scoured the cover away: the ring at that height, else the `subsurface`;
3. otherwise: the ring at that height, else the `surface`.

So the cover lies over the rings and a ring beats a wash or scour at every height. Rings paint where the carve cut, under
the water, and (water on) on uncut ground the water reaches; beyond that, and past `ring_reach`, the land stays as the
terrain made it. In worlds made with this version, where the water washes a bank above the water bare and no ring covers
that height, the land's own ground below never shows as bare dirt, coarse dirt or rooted dirt: the style's `surface` (by
default the land's own top) stays. A style that names a dirt block keeps it.

A style without rings, with the default `surface` and the water on, dresses its banks exactly as before rings existed.

## A full example

```json
{
  "biomes": ["minecraft:plains"],
  "sediment": [ {"block": "minecraft:gravel", "weight": 3}, {"block": "minecraft:clay", "weight": 1} ],
  "subsurface": "streamsreflowing:chameleon",
  "bed": {"block": ["minecraft:gravel", "minecraft:gravel", "minecraft:clay"], "pattern": "speckle"},
  "waterline": {"block": "minecraft:mud", "below": 1, "above": 0},
  "bank": {"block": "minecraft:packed_mud", "height": 2,
           "overrides": [ {"when": {"steepness": "> 45"}, "block": "minecraft:stone"} ]},
  "top_bank": "streamsreflowing:chameleon"
}
```

A style using the water's layer and scenery (a trimmed copy of a shipped one for temperate grassland and woods):

```json
{
  "_about": "cobbles in the riffles, gravel bars, clay in the pools; grass to the water",
  "tags": ["#streamsreflowing:bank_groups/lush_lowland"],
  "exclude_tags": [
    "#streamsreflowing:bank_groups/cold_water",
    "#streamsreflowing:bank_groups/warm_water",
    "#streamsreflowing:bank_groups/temperate_water",
    "#streamsreflowing:bank_groups/wet_lowland",
    "#streamsreflowing:bank_groups/coast",
    "#streamsreflowing:bank_groups/badlands",
    "#streamsreflowing:bank_groups/desert",
    "#streamsreflowing:bank_groups/snowy",
    "#streamsreflowing:bank_groups/jungle",
    "#streamsreflowing:bank_groups/dry_grassland",
    "#streamsreflowing:bank_groups/rocky",
    "#streamsreflowing:bank_groups/conifer"
  ],
  "sediment": [
    { "block": "minecraft:mossy_cobblestone", "heaviness": "medium" },
    { "block": "minecraft:mud", "weight": 11 },
    { "block": "minecraft:stone", "weight": 2, "heaviness": "heavy" }
  ],
  "subsurface": "streamsreflowing:surface",
  "sediment_cover": 0.7,
  "mobility": 0.2,
  "deposit_fade": 0.5,
  "wander_across": 1.5,
  "wander_along": 5.0,
  "bed": {
    "block": "minecraft:mud",
    "overrides": [
      { "when": { "bend": "> 0.2", "side": "inner" },
        "block": ["minecraft:gravel", "minecraft:gravel", "minecraft:sand"] }
    ],
    "edge_noise": 0.1,
    "features": [
      { "id": "streamsreflowing:seagrass_tall", "chance": 15, "when": { "speed": "< 0.2", "depth": ">= 2" } },
      { "id": "streamsreflowing:seagrass", "chance": 25, "when": { "speed": "< 0.2" } },
      { "id": "streamsreflowing:rocks_stone_large", "chance": 60, "when": { "below_fall": ">= 0.5" } }
    ]
  },
  "waterline": {
    "block": "minecraft:mud",
    "below": 0,
    "features": [
      { "id": "streamsreflowing:lily_pads", "chance": 40, "when": { "flat_run": ">= 0.3", "speed": "< 0.15" } },
      { "id": "streamsreflowing:reeds", "chance": 20, "when": { "speed": "< 0.25" } }
    ]
  },
  "bank": {
    "block": "minecraft:air",
    "edge_noise": 1.0,
    "scale": 50.0,
    "features": [
      { "id": "streamsreflowing:bushes", "chance": 3 },
      { "id": "streamsreflowing:logs", "chance": 2 },
      { "id": "streamsreflowing:driftwood", "chance": 2, "when": { "bend": "> 0.3", "side": "inner" } }
    ]
  },
  "top_bank": {
    "block": "minecraft:air",
    "features": [
      { "id": "streamsreflowing:flowers", "chance": 6 }
    ]
  }
}
```

A desert style that turns the water's layer off and lets the ground and rings do the work:

```json
{
  "tags": ["#streamsreflowing:bank_groups/desert"],
  "sediment": "streamsreflowing:surface",
  "subsurface": "streamsreflowing:chameleon",
  "hydraulic": false,
  "bed": { "block": "minecraft:sand", "edge_noise": 0.25 },
  "waterline": {
    "block": "minecraft:air",
    "below": 0,
    "features": [ { "id": "streamsreflowing:palms", "chance": 10 } ]
  },
  "bank": { "block": "minecraft:air", "height": 2,
            "features": [ { "id": "streamsreflowing:oasis_plants", "chance": 8 } ] }
}
```

## Other fluids: the `fluid` field

`fluid` is an optional fluid id. When a style has it, the streams and lakes in that style's biomes are filled with that
fluid instead of water: `"fluid": "minecraft:lava"`, or a modded fluid such as `"yourmod:brine"`. The fluid's surface still
flows downstream, and its streams carry currents and push things like a water stream does. A waterlogged block keeps its
water.

```json
{
  "_about": "lava streams through a modded ash biome",
  "biomes": ["yourmod:ash_wastes"],
  "fluid": "minecraft:lava",
  "hydraulic": false,
  "bed": "minecraft:blackstone",
  "waterline": "minecraft:basalt",
  "bank": { "block": "minecraft:air", "height": 2 }
}
```

Notes:

- The fluid must exist and have a block of its own. An unknown id, the empty fluid, a water fluid, or a fluid with no block
  falls back to water.
- Streams are only carved in dimensions listed in `streamDimensions` (see [config packs](../config-packs.md)), so a style for
  a modded dimension also needs that dimension in the list.

## Heaviness

Heavy pieces stay where the water is fast, light ones settle where it is slow. Each column asks for one class and takes a
block of that class from the sediment (by weight, in coherent patches about five blocks across); a mix without that class
gives its nearest one. A one-block style places that block wherever sediment stays.

| class | built-in blocks (any other block = medium) |
|---|---|
| heavy | gravel, suspicious gravel, cobblestone, mossy cobblestone, cobbled deepslate, stone, andesite, diorite, granite, tuff, calcite, deepslate, blackstone, basalt, smooth basalt, dripstone block, moss block, ice, packed ice, blue ice |
| medium | sand, red sand |
| light | clay, mud, muddy mangrove roots |

State `"heaviness"` on a weighted entry to override the table.

## What the water does

For a stream column the mod knows its distance from the water's edge, its height over the water surface, the stream's
width, the flow speed, the reach's steepness, the steepest fall in the sixteen blocks upstream, the bend and which side of
it the column is on, and how far it is to a junction and to the mouth. Standing water (lake shores and beds) is calm. From
these:

- **Reach.** The water works out to `1.2 + 0.45 x half width` blocks from its edge (at most 14) and up to `1 + 2.5 x size`
  blocks over its surface, where size runs from 0 for a trickle to 1 for a 64-wide river. Beyond it nothing changes.
- **Bends.** The outer bank of a bend is the cut bank: the current is thrown against it, so its work rises and reaches
  further inland, and it gets no fresh sediment. Deposits on the inner bank hug the waterline; only a clear bend builds a
  point bar beyond it, so a bar several blocks wide needs a tight bend on a sizeable stream.
- **Pools and riffles** come from the bed's own shaping: deep at a bend, shallow on a crossing.
- **Junctions** get a scour hole where the flows meet and a bar just downstream. **Falls** scour the plunge pool right
  under them. **Steep headwaters** keep no bars. **Slow lowland reaches** leave at most a thin strip of the finest class.
- **Work** rises with flow speed, size, steepness, a fall just upstream, a nearby junction and the outer side of a bend, and
  falls on the inner side. **Settling** rises in slack water, on long flat reaches, toward the mouth and on the inner side of
  a bend.

### The two numbers

Both run 0..1 with the tuned look at 0.5 / 0.5.

- `sediment_cover` sets how much fresh deposit lies: none at 0 (and the bed scoured to the subsurface except the deepest
  pools), the tuned bars from 0.35, three times their width at 1.
- `mobility` sets how hard the water works it: below 0.5 the sediment stays partly mixed and the fringe spreads along every
  bank; above 0.5 the heavy class takes more of the worked ground and the fringe keeps to the slackest spots; above 0.6 the
  bars shrink and the bed outside the pools turns coarse in patches.

| look | sediment_cover | mobility |
|---|---|---|
| grassy or sandy edges to the water, small deposits on bends (the tuned look) | 0.5 | 0.5 |
| sediment-rich: wide bars, a fringe along slack banks | 0.8 - 1.0 | 0.3 - 0.5 |
| calm and mixed: an even fringe everywhere, little sorting | 0.5 - 0.7 | 0.1 - 0.25 |
| washed to the subsurface, sediment only in slack water | 0.0 - 0.2 | 0.7 - 0.9 |

### Climate

With `follows_climate` on (the default) the biome's rainfall and temperature nudge the style a little: wet biomes get a
little more cover, narrower bare strips and more fines; dry biomes a little less cover, wider bars and coarser heads; cold
ones a little less cover. The style's own numbers stay in charge. `false` = the style's own numbers everywhere.

## Scenery in rings

A ring's `features` place scenery: rocks, logs, reeds, lily pads, flowers. The bank pass samples a few sites per chunk along
each stream: on the dry bank, on the bed under the water, and on the open water. At each site it finds the ring at the site's
height and tries that ring's entries top to bottom. Each entry rolls its own `chance` and places at most one piece; the first
that places takes the site. A site on the open water takes the `waterline` ring's entries.

```json
"bed": {
  "block": "minecraft:gravel",
  "features": [
    { "id": "streamsreflowing:rocks_stone_large", "chance": 60, "when": { "below_fall": ">= 0.5" } },
    { "id": "streamsreflowing:rocks_stone", "chance": 40, "when": { "speed": ">= 0.4" } },
    { "id": "streamsreflowing:rocks_stone_small", "chance": 25 }
  ]
}
```

- `id` names a [bank scenery definition](bank-scenery.md): a built-in one, a datapack's (`namespace:name`), or a file in
  `config/streamsreflowing/bank_features/` (its name without `.json`).
- `chance`: percent of the sampled sites in this ring that try it, 0..100 (default 100).
- `when` (optional): the rule syntax, read sharp (no fade). It knows `speed`, `bend`, `side`, `to_mouth`, `to_junction`,
  `flat_run` and `steepness`, and two of its own:
  - `below_fall`: 1 in a waterfall's plunge pool, 0.5 in the run just below it, 0 elsewhere;
  - `depth`: the water over the site in blocks, 0..16 (0 on dry ground).

  These two are for scenery only; a block rule naming them is left out.

A **scenery-only ring** is a ring whose block, and every rule's block, is `minecraft:air`. It paints nothing, and the style
reads as if the ring were not in the file: the other rings keep their bands, divides and edge blends. Use one to put scenery
at heights the painted rings do not cover. A scenery-only `waterline` with `"below": 0` is the ground level with the water;
a scenery-only `bank` with `"height": 2` is the first two blocks up the bank.

The pieces know where they can stand. Under the water a piece is set on the bed: a block that can hold water comes out
waterlogged, a full block replaces the water, a water plant (seagrass) goes in as it is, and anything else is left out of
that cell; cells above the surface are placed dry. Lily pads float on still water, reeds and sugar cane move to the nearest
dry ground beside the water, and a piece that cannot stay where it would go is not placed.

Scenery is placed the same way with the water on or off. A style whose rings name no scenery leaves its banks to the classic
styles' ring scenery.
