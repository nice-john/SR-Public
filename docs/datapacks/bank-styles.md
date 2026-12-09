# Bank styles (classic ring format)

A bank style says what blocks a stream, river or lake shore wears, in **rings** out from the water, and which biomes it
applies to. Classic styles are used in worlds made with classic banks. Every new world uses [hydraulic banks](hydraulic-banks.md)
instead; if you ship bank data, ship both when you want both kinds of world covered.

Files live in:

- `config/streamsreflowing/bank_styles/*.json`: yours, on one instance. Worked examples are seeded into an `examples/`
  folder there; they are reference only and never loaded.
- `data/<namespace>/streamsreflowing/bank_style/<name>.json`: datapacks and mods.

Any field starting with `_` (for example `_about`) is a note. Tags may be written with or without `#`. Older files that
use the earlier field set (`bed_enabled`, `waterline_below`, ... see the end) keep working unchanged.

## One unit everywhere: percent of the stream's width

Every size is a **percentage of the stream's width at that point**, bank to bank. `100` means "as wide as the stream is
right here". Rings grow with the river and shrink with the brook from the same file. Two rules:

- A ring whose size is not zero is never thinner than **one block**, so a brook keeps its waterline.
- A pattern is never finer than **two blocks**, so blobs on a brook are specks, not noise.

A lake or sea shore counts as a stream **12 blocks wide**, so a percent size there is a share of 12 blocks. Above the
water, how far a shore's bank reaches is set by `shore_reach` (below).

## The rings

Side by side from the water outward, in this order. Each is a block, a list of blocks, or an object. A later ring does
not paint over an earlier one.

**One distance decides every ring:** blocks out from the water's edge **plus** blocks up (or down) from the water surface.
A block two out and one up is 3 from the water; a block on the bed two below the surface is 2.

```
                     water's edge
                          |
   up  ^   bank  top_bank |       distance = out + up
       |  waterline       |
  ~~~~~+~~~~~~~~~~~~~~~~~~+~~~~~~~~~~~~~~~~~~~~
       |  waterline       |   (out is 0 under the water, so
 down  v   bed            |    there the distance is the depth)
```

| Ring | Where | `reach` (default) |
|---|---|---|
| `bed` | under the water, beyond the waterline | none: the rest of the water |
| `waterline` | everything within its reach of the water's edge, above or below the surface | 10 |
| `bank` | above the water, the next band out | 100; 50 when a `top_bank` is given |
| `top_bank` | the band after `bank` | the rest of the cut |
| `rings: [ ... ]` | further bands, for authors who want more than two | required |

**The reaches add up.** A `reach` is that band's width, not its distance from the water: waterline 10, `bank` 20 and
`top_bank` 30 means waterline 0-10, bank 10-30, top_bank 30-60.

**The cut is the space.** A stream cuts its bank as wide as the stream itself (never less than 5 blocks). The bank rings
divide that cut: `bank` alone takes all of it; with a `top_bank`, `bank` takes the inner half and `top_bank` the rest;
extra `rings` share what is left. They need not add to 100: stop early and the outer cut keeps what the carve left it, and
past the end of the cut a size paints nothing. On a lake or sea shore only the height counts.

`bed`, `waterline` and `bank` are always there: left out, they take gravel, coarse dirt and the column's own material.
A `top_bank` or extra ring left out is simply not there.

Two blocks have special meanings anywhere a block is named:

- `streamsreflowing:chameleon` is the column's own material (dirt under grass, sandstone under sand, terracotta in
  badlands). On the bank it puts the ground's own surface block (grass and the like) on ground 45 degrees or gentler, and
  the bare subsoil on anything steeper, as natural ground is layered.
- `minecraft:air` means leave that share of the ring as it was.

`bed`'s and `waterline`'s `features` plant IN the water: `bed` on the submerged floor, `waterline` at the open surface.
`bank`, `top_bank` and any extra ring plant on dry land.

### Edges that wander

Every ring edge of a style steps in and out along the bank in whole blocks, set once for the whole style:

| Field | Meaning | Default |
|---|---|---|
| `wander_across` | how far each edge steps in and out across the bank, in blocks either way; 0 = edges stay put | `0` |
| `wander_along` | how many blocks along the bank one step takes: smaller is choppier, larger gives long slow bays | `3` |
| `shore_reach` | how far the bank reaches on this mod's lakes: this share of the square root of the lake's size counted in 16 x 16 cells (0.5 gives about 1 block on a 40-block pond, 3 on a 100-block lake, 9 on a 300-block lake); 0 = no limit | `0` |

Beside water the world generated (vanilla and modded rivers, lakes, ponds and seas), the shore bank reaches 2 blocks,
stepping by the same wander.

## A ring in full

```json
"bank": {
  "reach": 50,
  "block": ["minecraft:cobblestone", "streamsreflowing:chameleon"],
  "pattern": "blobs",
  "scale": 30,
  "edge_noise": 0.3,
  "overrides": [ ... ],
  "features": [ ... ]
}
```

| Field | Meaning | Default |
|---|---|---|
| `block` | one block, or a list mixed by `pattern` | required |
| `reach` | the ring's size, % of stream width, along the out + up distance | per ring |
| `pattern` | how a list is mixed: `clumps` (rough little clumps about two blocks across; `blob_size` sets their size), `blobs` (smooth patches), `bands` (stripes along the stream), `speckle` (per column) | `blobs` |
| `scale` | patch size or stripe width, % of stream width | `30` |
| `edge_noise` | speckles the ring's outer edge into the next ring: 0 = a clean edge, 1 = a wide speckled blend | `0` |
| `overrides` | swap the ring's blocks where the stream is a certain way | none |
| `features` | scenery placed in this ring ([bank scenery](bank-scenery.md)) | none |

A bare block or list is the same as an object with only `block`, so `"bank": "minecraft:mud"` is complete. A list repeats a
block to give it a bigger share: `["minecraft:gravel", "minecraft:gravel", "minecraft:clay"]` is two parts gravel to one clay.

## Overrides: where the stream is a certain way

An override is a sticker on the ring. `when` names stream properties with a comparison; `fade` says how softly the sticker
comes in. Overrides are tried top to bottom; the first whose roll succeeds paints the column, otherwise the ring's own block.

```json
"overrides": [
  { "when": { "slope": "> 0.5" }, "fade": 0.1, "block": "minecraft:stone" },
  { "when": { "bend": "> 0.3", "side": "inner" }, "block": "minecraft:gravel" },
  { "when": { "to_mouth": "< 0.2", "width": "> 0.4" }, "block": ["minecraft:sand", "minecraft:gravel"], "scale": 60 }
]
```

| Field | Meaning | Default |
|---|---|---|
| `when` | properties and comparisons; all must hold. Comparisons: `"> 0.3"`, `">= 0.3"`, `"< 0.3"`, `"<= 0.3"` | required |
| `fade` | half-width of the switch: at the threshold the override claims half the columns, and all of them `fade` past it | `0.1` |
| `block` | the sticker's block or list | required |
| `pattern`, `scale` | as for a ring; inherit the ring's when absent | ring's |

Every property runs **0 to 1**:

| Property | 0 | 1 | Anchors |
|---|---|---|---|
| `slope` | flat | a sheer drop | 0.05 gentle, 0.2 brisk, 0.5 steep |
| `width` | a 1-block brook | a 32-block river | 0.25 = 8 blocks |
| `speed` | still | the fastest the mod models | |
| `bend` | straight | a hairpin | 0.2 = a clear curve |
| `side` | | | `"inner"` (inside of the bend, where deposits form) or `"outer"` (the cut bank) |
| `to_mouth` | at the outlet | 16 stream widths upstream or further | 0.2 = the last few widths before the sea or lake |
| `to_junction` | at a confluence | 16 widths from any | |
| `flat_run` | just steepened | a long flat, settled reach | what braids and bars follow |

`steepness` is the one property in **degrees** (0 to 90): how steep the ground itself is at the column. Ground steps a
block at a time, so it reads 0, 45, 63 and so on: `"> 45"` means ground that drops two blocks or more on every side, exactly
where a chameleon bank shows a bare face instead of turf. `slope` is the stream's own fall along its course, not the ground's.

## Features: scenery on a ring

```json
"features": [
  { "id": "riverside_logs", "chance": 2 },
  { "id": "mypack:mossy_boulder", "chance": 1 }
]
```

`id` names a bank scenery **definition**: a file in `config/streamsreflowing/bank_features/` by its name without `.json`, or
a datapack `bank_feature` entry as `namespace:name`. `chance` is the percent of sampled sites in this ring that get one.
See [bank scenery](bank-scenery.md). A placed-feature id is not a definition: naming one directly in a ring places nothing.

Where a feature lands depends on its ring: `bank`, `top_bank` and extra rings on dry land beside the water; `bed` ON the
submerged floor (sea grass, kelp, coral); `waterline` AT the open water's surface (a lily pad). A `bed` or `waterline`
feature never appears in a biome tagged `#streamsreflowing:no_underwater_flora`. A feature that cannot survive where its
ring puts it is skipped quietly.

## Style-level fields

| Field | Meaning |
|---|---|
| `biomes`, `tags`, `exclude_biomes`, `exclude_tags` | where the style applies (see [which style wins](README.md#which-style-wins-in-a-biome)) |
| `star` | `true` beats every unstarred style at the same level |
| `enabled` | `false` leaves the carved land raw here |
| `cohesion` | -1 to 1. How firmly the banks hold: 0 is loose sand or gravel that spreads and shoals, 1 is clay or root-bound soil that holds a narrow deep channel. Left out, it is inferred from the biome's tags. |
| `claims_banks` | `true` makes the land beside a river or ocean the world generated wear this style |
| `wander_across`, `wander_along`, `shore_reach` | see above |

## The complete example

A style using everything:

```json
{
  "tags": ["minecraft:is_mountain"],
  "exclude_biomes": ["minecraft:stony_peaks"],
  "star": true,
  "cohesion": 0.8,

  "bed": ["minecraft:gravel", "minecraft:stone"],

  "waterline": {
    "reach": 15,
    "block": "minecraft:mossy_cobblestone",
    "edge_noise": 0.35
  },

  "bank": {
    "reach": 50,
    "block": ["minecraft:cobblestone", "streamsreflowing:chameleon"],
    "pattern": "blobs",
    "scale": 30,
    "edge_noise": 0.3,
    "overrides": [
      { "when": { "slope": "> 0.5" }, "fade": 0.1, "block": "minecraft:stone" },
      { "when": { "bend": "> 0.3", "side": "inner" }, "block": "minecraft:gravel" },
      { "when": { "to_mouth": "< 0.2", "width": "> 0.4" }, "block": ["minecraft:sand", "minecraft:gravel"], "scale": 60 }
    ],
    "features": [
      { "id": "riverside_logs", "chance": 2 }
    ]
  },

  "top_bank": {
    "reach": 30,
    "block": ["streamsreflowing:chameleon", "minecraft:air"],
    "edge_noise": 0.5
  },

  "rings": [
    { "reach": 20, "block": ["minecraft:coarse_dirt", "minecraft:air", "minecraft:air"], "pattern": "speckle", "edge_noise": 0.4 }
  ]
}
```

The smallest useful style, which is also a complete one:

```json
{ "biomes": ["minecraft:plains"], "bed": "minecraft:mud", "waterline": "minecraft:mud", "bank": "streamsreflowing:chameleon" }
```

A swamp style, abridged from the one the mod ships:

```json
{
  "biomes": ["minecraft:swamp"],
  "cohesion": 1.0,
  "wander_across": 1.5,
  "wander_along": 3,
  "shore_reach": 0.5,
  "bed": { "block": "minecraft:mud", "pattern": "blobs" },
  "waterline": { "reach": 15, "block": "minecraft:mud", "pattern": "blobs" },
  "bank": {
    "reach": 43.75,
    "block": [
      "streamsreflowing:chameleon", "streamsreflowing:chameleon", "streamsreflowing:chameleon",
      "minecraft:mud", "minecraft:rooted_dirt"
    ],
    "pattern": "blobs",
    "overrides": [
      { "when": { "steepness": "> 45" }, "fade": 0.1,
        "block": ["minecraft:mossy_cobblestone", "minecraft:stone"], "pattern": "blobs" }
    ]
  },
  "top_bank": { "reach": 35, "block": "streamsreflowing:chameleon", "pattern": "clumps", "blob_size": 2 }
}
```

To leave a biome's streams raw (no skin at all), write `{ "biomes": ["terralith:caldera"], "enabled": false }`.

## Old files

A file in the earlier field set parses and paints as it always did; nothing in it needs editing. Its fields are the shorthand:

| Old field | Now means |
|---|---|
| `bed` / `waterline` / `bank` as a block or list | the same ring, `speckle` pattern (the old per-column mix), with every old default: waterline 1 block below and 1 above, noise 0.18 |
| `waterline_below` / `waterline_above` (blocks) | the waterline's `reach`, in blocks: the larger of the two |
| `underwater_noise` / `above_water_noise` | `edge_noise` of the bed ring and the waterline ring |
| `bed_enabled` / `waterline_enabled` / `bank_enabled: false` | that ring painted as `minecraft:air` |
| `point_bar` | a bank override for the inner side of bends |
| (no bank size stated) | `reach` 100, the corridor it always had |

A file that gives a ring both ways (object and old fields) takes the object. The old per-column mix is seeded by the
world, so old styles keep their blocks and ratios but their speckle lands differently per world, in new chunks only.

## The master switches

In `config/reflowing.properties` (see [config packs](../config-packs.md)): `customBanks` (default `true`; `false` leaves the
carved ground raw), `allWaterBanks` (0 = this mod's water only, 1 = also rivers, lakes and ponds, 2 = also ocean shores) and
`bankFeatures` (0 = scenery nowhere, 1 = this mod's streams, 2 = also its lakes, 3 = every water edge).
