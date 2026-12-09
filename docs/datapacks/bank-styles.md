# Bank styles (classic ring format)

A bank style defines the blocks on the shore of a stream, river or lake. It uses **rings**: bands that start at the water and go outward. It also defines the biomes where the style applies.

Worlds that were made with classic banks use classic styles. Every new world uses [hydraulic banks](hydraulic-banks.md) instead. To cover both kinds of world, ship both kinds of bank data.

Put the files in these places:

- `config/streamsreflowing/bank_styles/*.json`: your files, for one instance. The core puts worked examples in an `examples/`
  folder there. The core never loads the examples. They are for reference only.
- `data/<namespace>/streamsreflowing/bank_style/<name>.json`: files for datapacks and mods.

Rules for all files:

- Any field that starts with `_` (for example `_about`) is a note.
- You can write tags with or without `#`.
- Older files that use the earlier field set (`bed_enabled`, `waterline_below`, ... see the end) keep working unchanged.

## One unit everywhere: percent of the stream's width

Every size is a **percentage of the stream's width at that point**, from bank to bank. The value `100` means that the size equals the width of the stream at that point. Rings become larger on a river and smaller on a brook from the same file. Two rules apply:

- A ring with a size that is not zero is never thinner than **one block**. A brook therefore keeps its waterline.
- A pattern is never finer than **two blocks**. Blobs on a brook are therefore specks, not noise.

A lake shore or sea shore counts as a stream that is **12 blocks wide**. A percent size there is a share of 12 blocks. Above the water, the field `shore_reach` (below) sets how far the bank of a shore reaches.

## The rings

The rings go side by side from the water outward, in this order. Each ring is a block, a list of blocks, or an object. A later ring does not paint over an earlier ring.

**One distance decides every ring.** The distance is the number of blocks out from the water's edge **plus** the number of blocks up (or down) from the water surface. A block that is two out and one up is 3 from the water. A block on the bed, two below the surface, is 2 from the water.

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

**The reaches add up.** A `reach` is the width of that band. It is not the distance from the water. Example: waterline 10, `bank` 20 and `top_bank` 30 give these bands:

- waterline: 0 to 10
- bank: 10 to 30
- top_bank: 30 to 60

**The cut is the space.** A stream cuts its bank as wide as the stream itself. The cut is never less than 5 blocks. The bank rings divide the cut in this way:

- `bank` alone takes all of the cut.
- With a `top_bank`, `bank` takes the inner half and `top_bank` takes the rest.
- Extra `rings` share what is left.

The sizes do not have to add up to 100. If you stop early, the outer cut keeps what the carve left in it. Beyond the end of the cut, a size paints nothing. On a lake shore or sea shore, only the height counts.

The rings `bed`, `waterline` and `bank` are always there. If you leave one out, it takes a default block:

- `bed`: gravel
- `waterline`: coarse dirt
- `bank`: the column's own material

If you leave out a `top_bank` or an extra ring, that ring does not exist.

Two blocks have a special meaning in every place where you name a block:

- `streamsreflowing:chameleon` is the column's own material. Examples: dirt under grass, sandstone under sand, terracotta in
  badlands. On the bank, it puts the surface block of the ground (grass and similar blocks) on ground with a slope of 45 degrees or less. It puts the bare subsoil on steeper ground. This copies the layers of natural ground.
- `minecraft:air` means: leave that share of the ring as it was.

The `features` of `bed` and `waterline` plant IN the water. `bed` plants on the submerged floor. `waterline` plants at the open surface.
`bank`, `top_bank` and any extra ring plant on dry land.

### Edges that wander

Every ring edge of a style steps in and out along the bank in whole blocks. You set this once for the whole style:

| Field | Meaning | Default |
|---|---|---|
| `wander_across` | how far each edge steps in and out across the bank, in blocks either way; 0 = edges stay put | `0` |
| `wander_along` | how many blocks along the bank one step takes: smaller is choppier, larger gives long slow bays | `3` |
| `shore_reach` | how far the bank reaches on this mod's lakes: this share of the square root of the lake's size counted in 16 x 16 cells (0.5 gives about 1 block on a 40-block pond, 3 on a 100-block lake, 9 on a 300-block lake); 0 = no limit | `0` |

Some water is not from this mod. This water is the vanilla and modded rivers, lakes, ponds and seas that the world generated. Beside this water, the shore bank reaches 2 blocks. It steps by the same wander.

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

A bare block or list is the same as an object that has only `block`. Example: `"bank": "minecraft:mud"` is complete. To give a block a bigger share, repeat it in the list. Example: `["minecraft:gravel", "minecraft:gravel", "minecraft:clay"]` is two parts gravel to one clay.

## Overrides: where the stream is a certain way

An override is a sticker on the ring. The field `when` names stream properties with a comparison. The field `fade` sets how softly the sticker comes in. The core tries the overrides from top to bottom. The first override whose roll succeeds paints the column. If no roll succeeds, the column gets the block of the ring.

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

Every property has a value from **0 to 1**:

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

`steepness` is the one property in **degrees** (0 to 90). It shows how steep the ground itself is at the block column. Ground steps one block at a time. The values are therefore 0, 45, 63 and so on. The comparison `"> 45"` selects ground that drops two blocks or more on every side. A chameleon bank shows a bare face on exactly this ground, and not turf. `slope` is the fall of the stream along its own course. It is not the slope of the ground.

## Features: scenery on a ring

```json
"features": [
  { "id": "riverside_logs", "chance": 2 },
  { "id": "mypack:mossy_boulder", "chance": 1 }
]
```

The field `id` names a bank scenery **definition**. A definition is one of these:

- a file in `config/streamsreflowing/bank_features/`, named by its file name without `.json`
- a datapack `bank_feature` entry, written as `namespace:name`

The field `chance` is the percent of sampled sites in this ring that get one feature. See [bank scenery](bank-scenery.md). A placed-feature id is not a definition. If you name a placed-feature id directly in a ring, the core places nothing.

The ring decides where a feature lands:

- `bank`, `top_bank` and extra rings: on dry land beside the water.
- `bed`: ON the submerged floor (sea grass, kelp, coral).
- `waterline`: AT the surface of the open water (a lily pad).

A `bed` feature or a `waterline` feature never appears in a biome that has the tag `#streamsreflowing:no_underwater_flora`. If a feature cannot survive where its ring puts it, the core skips it without a message.

## Style-level fields

| Field | Meaning |
|---|---|
| `biomes`, `tags`, `exclude_biomes`, `exclude_tags` | where the style applies (see [which style wins](README.md#which-style-wins-in-a-biome)) |
| `star` | `true` beats every unstarred style at the same level |
| `enabled` | `false` leaves the carved land raw here |
| `cohesion` | -1 to 1. How firmly the banks hold: 0 is loose sand or gravel that spreads and shoals, 1 is clay or root-bound soil that holds a narrow deep channel. If you leave it out, the core infers it from the tags of the biome. |
| `claims_banks` | `true` makes the land beside a river or ocean the world generated wear this style |
| `wander_across`, `wander_along`, `shore_reach` | see above |

## The complete example

This style uses every field:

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

This is the smallest useful style. It is also a complete style:

```json
{ "biomes": ["minecraft:plains"], "bed": "minecraft:mud", "waterline": "minecraft:mud", "bank": "streamsreflowing:chameleon" }
```

This is a swamp style. It is a shortened copy of the style that the mod ships:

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

To leave the streams of a biome raw (no skin at all), write `{ "biomes": ["terralith:caldera"], "enabled": false }`.

## Old files

A file that uses the earlier field set is read and painted as before. You do not need to edit it. Its fields are the shorthand:

| Old field | Now means |
|---|---|
| `bed` / `waterline` / `bank` as a block or list | the same ring, `speckle` pattern (the old per-column mix), with every old default: waterline 1 block below and 1 above, noise 0.18 |
| `waterline_below` / `waterline_above` (blocks) | the waterline's `reach`, in blocks: the larger of the two |
| `underwater_noise` / `above_water_noise` | `edge_noise` of the bed ring and the waterline ring |
| `bed_enabled` / `waterline_enabled` / `bank_enabled: false` | that ring painted as `minecraft:air` |
| `point_bar` | a bank override for the inner side of bends |
| (no bank size stated) | `reach` 100, the corridor it always had |

If a file gives a ring in both ways (object and old fields), the core takes the object. The world seeds the old per-column mix. Old styles therefore keep their blocks and ratios, but the speckle lands differently in each world. This applies in new chunks only.

## The master switches

These keys are in `config/reflowing.properties` (see [config packs](../config-packs.md)):

- `customBanks` (default `true`): `false` leaves the carved ground raw.
- `allWaterBanks`: 0 = this mod's water only, 1 = also rivers, lakes and ponds, 2 = also ocean shores.
- `bankFeatures`: 0 = scenery nowhere, 1 = this mod's streams, 2 = also its lakes, 3 = every water edge.
