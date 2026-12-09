# Hydraulic bank styles

A **bank** is the ground beside a stream or lake. Every new world uses hydraulic banks. No setting selects another bank model.

A world keeps the bank model it had when the player created it. A world made with the [classic bank styles](bank-styles.md) keeps them. A world that already had streams before hydraulic banks existed also keeps them.

A hydraulic style is one style with two layers:

- The **base layer** is the ground (`surface`, `subsurface`). It can also have rings of blocks by **height** against the water. A **ring** is a band of blocks at set heights.
- The **water's layer** goes on top of the base layer. It has a loose cover (sediment), the amount of cover, and how easily the water moves the cover.

For every block column within the reach of the water, the mod calculates two values. The first value is how hard the water works there. The second value is how much sediment settles there. The mod then dresses the column from these values.

`"hydraulic": false` turns the water's layer off and leaves the base layer as it is. The banks change materials only. The shape of the channel does not change. Its water does not change. Every block that the carve placed to hold the water stays as it is. The **carve** is the step that cuts the stream channel into the ground.

## Where styles come from

- **Built in:** a datapack inside the mod at `data/streamsreflowing/streamsreflowing/hydraulic_bank/*.json`. Any datapack or mod can add files at `data/<namespace>/streamsreflowing/hydraulic_bank/<name>.json`. To replace a built-in style, use the same namespace and name.
- **Player overrides:** `config/streamsreflowing/hydraulic_banks/*.json`. The mod reads only top-level files. A seeded `examples/` folder is for reference only. A file here has priority over every built-in style and every datapack style. Changes apply after a restart, to newly generated land.

## The built-in styles

The built-in styles come in thirteen groups. Each group is a biome tag `#streamsreflowing:bank_groups/<group>` with one style. The groups are:

- `lush_lowland`
- `wet_lowland`
- `jungle`
- `conifer`
- `snowy`
- `rocky`
- `dry_grassland`
- `desert`
- `badlands`
- `coast`
- `warm_water`
- `temperate_water`
- `cold_water`

Each tag lists the vanilla biomes of the group. It also lists the convention tags of the loaders. These are `c:` on NeoForge and Fabric, and also `forge:` on 1.20.1. All these tags are optional. Modded biomes join the group that their tags name.

**A datapack can add biomes to a group by adding them to its tag.** See [biome groups and tags](biome-groups-and-tags.md).

A biome can be in two groups. The group that is higher in the list above wins. The style of each group excludes the groups above it.

These biomes have their own styles:

- Mangrove swamp.
- Mushroom fields.
- The Still Life biomes.
- The Terralith biomes.

`default` is the catch-all style. The coast group has two styles:

- `coast_warm` for warm and temperate beaches.
- `coast_cold` for snowy and cold beaches.

The styles for vanilla biomes lay no dirt of any kind. The format allows any block. A pack can still write dirt.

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
| `exclude_biomes` | list of biome ids | `[]` | biomes that never get this style |
| `exclude_tags` | list of biome tags or [bracketed groups] | `[]` | biomes with any of these tags never get this style; a bracketed group needs ALL of its tags |
| `star` | true/false | `false` | wins over unstarred styles at the same level |
| `enabled` | true/false | `true` | false = leave these banks as the land made them |
| `sediment` | block, list, or weighted mix | `streamsreflowing:surface` | the loose material that the water sorts by heaviness |
| `subsurface` | block, list, or weighted mix | `streamsreflowing:chameleon` | what shows where the cover is gone |
| `sediment_cover` | 0..1 | `0.45` | how much fresh sediment lies here: 0 none, 0.5 the tuned look, 1 sediment-rich |
| `mobility` | 0..1 | `0.55` | how hard the water works the sediment: 0 calm and mixed, 0.5 the tuned look, 1 stripped and sorted |
| `deposit_fade` | 0..1 | `0.1` | stray grains past a deposit: 0 = a clean edge, higher = a few more strays, further out |
| `follows_climate` | true/false | `true` | the rain and temperature of the biome change the style a little |
| `surface` | block, list, or weighted mix | `streamsreflowing:surface` | the top of the bank where no ring is and the water laid nothing (base layer) |
| `hydraulic` | true/false | `true` | the water at work: false = no cover laid and nothing washed; the rings and the ground make the banks |
| `fluid` | a fluid id | water | the fluid that fills the streams and lakes of this style instead of water (see [Other fluids](#other-fluids-the-fluid-field)) |
| `bed`, `waterline`, `bank`, `top_bank` | a ring (see below) | none | the rings by height, from the bottom up |
| `rings` | list of rings | `[]` | more rings above `top_bank` |
| `ring_reach` | blocks, 0..1000 | `0` | how far from the edge of the water the rings paint (0 = as far as the bank is dressed) |
| `wander_across` | blocks, 0..1000 | `1` | how far the lines between the rings move up and down along the bank, in each direction (0 = level lines) |
| `wander_along` | blocks, 1..1000 | `6` | the number of blocks of ground over which a line drifts (larger = long, slow swells) |

A style with no `biomes` and no `tags` is a catch-all. It covers biomes that no other style covers. A field that starts with `_` is a note.

A **material** is one of these:

- One id (`"minecraft:sand"`).
- A list of ids. Each id gets an equal share.
- A list of `{"block": id, "weight": n}`. One list can mix ids and weighted entries.

A weighted entry can also state `"heaviness": "heavy"`, `"medium"` or `"light"`. See [Heaviness](#heaviness). Without it, the class of the block comes from the built-in table.

Two ids are not blocks:

- `streamsreflowing:surface` is the own top block of the column from before the carve (grass, sand, snow, podzol).
- `streamsreflowing:chameleon` is the own block under that top (dirt, sandstone, terracotta). A current does not cut sand down to sand. For this reason `chameleon` reads sand as sandstone and red sand as red sandstone.

Under the water, a turf top (grass, podzol, mycelium) becomes the block under it.

For the way the mod chooses a style for a biome, see [Which style wins](README.md#which-style-wins-in-a-biome).

## Rings by height

A ring is a band of blocks at set heights against the water surface. In this guide, `dy` is the y of the block minus the y of the surface. Below 0 is under the water. 0 is level with the water.

A file names the rings it needs. A ring that the file leaves out is not there. A classic style is different: its absent bed is still gravel.

The bands, from the bottom up:

| ring | covers | height fields |
|---|---|---|
| `bed` | every height under the waterline band, or only `depth` blocks of it | `depth` 1..256 (default: all the way down) |
| `waterline` | `-below .. +above` | `below` (default 1), `above` (default 0) |
| `bank`, `top_bank`, then each of `rings` | stacked upward from the waterline band | `height` 1..64 (default 1); the last ring up takes every height above it |

Without a `waterline`, the bed runs up to `dy -1`. The first ring up starts at `dy 0`.

A ring uses the same format as a classic ring. It is one of these:

- A block id.
- A list of block ids. A repeated id gives a bigger share.
- An object with `block` and these optional fields:
  - `pattern`: `clumps`, `blobs` (default), `bands` or `speckle`.
  - `scale` or `blob_size`: the size of a patch.
  - `edge_noise`: 0..1, default 0.1. It mixes the blocks on each side of the divide above this ring. It moves each block by half its value in each direction. 0 = a clean edge.
  - `overrides`.
  - The height fields above.
  - `features`: scenery (see below).

Rules for the block in a ring:

- `streamsreflowing:chameleon` is the own ground of the column below its top.
- `minecraft:air` leaves that height to the ground and the water, as if no ring covers it.
- The blocks of a ring must be full blocks.
- You cannot name `streamsreflowing:surface` in a ring. To set the own top of the land, use the `surface` field of the style.
- `reach` has no meaning in a ring. Rings go by height.

The lines between the rings wander. Each divide moves up and down by up to `wander_across` whole blocks. Each divide drifts over about `wander_along` blocks of ground. The style sets both values. The default of `wander_across` is 1. The default of `wander_along` is 6. Each divide has its own noise. The noise is the same at every chunk border.

A ring keeps at least one block of height at every column. Then `edge_noise` speckles the wandered line. `wander_across` 0 gives level lines. `edge_noise` 0 on every ring gives clean lines.

### Rules (overrides)

`overrides` use the classic form: `{"when": {"steepness": "> 45"}, "block": "minecraft:stone"}`.

- The detailed rules go under the work of the water. A rule picks the block of its ring in the same way with the water on and with the water off. The cover of the water then lies over the result. Thus a rule shows wherever the ring itself shows.
- Rules on `speed`, `bend`, `to_mouth`, `to_junction`, `flat_run`, `steepness` and `side` apply. Their meanings are in the [classic format's table](bank-styles.md#overrides-where-the-stream-is-a-certain-way).
- This kind of bank does not know `slope`, `width` and `point_bar`. The mod leaves them out.
- On the shore of a lake or pond, only `steepness` is known. The other rules do not fire there.

The log names the rules that the rings of a style leave out. It names them once for each style.

### What a column's top shows

Use the first case that applies:

1. Water on, and the water laid cover (a deposit, the sediment of the bed): the sediment shows.
2. Water on, and the water washed or scoured the cover away: the ring at that height shows. If there is no ring, the `subsurface` shows.
3. In all other cases: the ring at that height shows. If there is no ring, the `surface` shows.

Thus the cover lies over the rings. A ring has priority over a wash or scour at every height.

Rings paint in these places:

- Where the carve cut.
- Under the water.
- With the water on, on uncut ground that the water reaches.

Beyond these places, and past `ring_reach`, the land stays as the terrain made it.

In worlds made with this version, the water can wash a bank above the water bare, and no ring covers that height. Then the own ground of the land below never shows as bare dirt, coarse dirt or rooted dirt. The `surface` of the style stays instead. By default, this is the own top of the land. A style that names a dirt block keeps it.

A style without rings, with the default `surface` and with the water on, dresses its banks exactly as it did before rings existed.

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

The next example is a style that uses the water's layer and scenery. It is a trimmed copy of a shipped style for temperate grassland and woods:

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

The next example is a desert style. It turns the water's layer off. The ground and the rings do the work:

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

`fluid` is an optional fluid id. When a style has it, the streams and lakes in the biomes of that style fill with that fluid instead of water. Examples are `"fluid": "minecraft:lava"` and a modded fluid such as `"yourmod:brine"`.

The surface of the fluid still flows downstream. Its streams carry currents and push things in the same way as a water stream. A waterlogged block keeps its water.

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

- The fluid must exist and must have a block of its own. In these cases the style uses water instead:
  - The id is unknown.
  - The fluid is the empty fluid.
  - The fluid is a water fluid.
  - The fluid has no block.
- The mod carves streams only in dimensions that are listed in `streamDimensions` (see [config packs](../config-packs.md)). A style for a modded dimension must also have that dimension in the list.

## Heaviness

Heavy pieces stay where the water is fast. Light pieces settle where the water is slow.

Each column asks for one class. It takes a block of that class from the sediment. The choice goes by weight, in coherent patches about five blocks across. If a mix has no block of that class, the column takes the nearest class. A style with one block places that block wherever sediment stays.

| class | built-in blocks (any other block = medium) |
|---|---|
| heavy | gravel, suspicious gravel, cobblestone, mossy cobblestone, cobbled deepslate, stone, andesite, diorite, granite, tuff, calcite, deepslate, blackstone, basalt, smooth basalt, dripstone block, moss block, ice, packed ice, blue ice |
| medium | sand, red sand |
| light | clay, mud, muddy mangrove roots |

To override the table, state `"heaviness"` on a weighted entry.

## What the water does

For a stream column, the mod knows these values:

- The distance from the edge of the water.
- The height over the water surface.
- The width of the stream.
- The flow speed.
- The steepness of the reach.
- The steepest fall in the sixteen blocks upstream.
- The bend, and the side of the bend where the column is.
- The distance to a junction.
- The distance to the mouth.

Standing water (lake shores and beds) is calm. The mod uses these values as follows:

- **Reach.** The water works out to `1.2 + 0.45 x half width` blocks from its edge (at most 14). It works up to `1 + 2.5 x size` blocks over its surface. Size runs from 0 for a trickle to 1 for a river 64 blocks wide. Beyond this reach, nothing changes.
- **Bends.** The outer bank of a bend is the cut bank. The current hits it. Thus its work rises and reaches further inland. It gets no fresh sediment. Deposits on the inner bank stay close to the waterline. Only a clear bend builds a point bar beyond it. A bar several blocks wide needs a tight bend on a sizeable stream.
- **Pools and riffles** come from the own shaping of the bed. The bed is deep at a bend and shallow at a crossing.
- **Junctions** get a scour hole where the flows meet. They get a bar just downstream.
- **Falls** scour the plunge pool right under them.
- **Steep headwaters** keep no bars.
- **Slow lowland reaches** leave at most a thin strip of the finest class.
- **Work** rises with these factors:
  - flow speed
  - size
  - steepness
  - a fall just upstream
  - a nearby junction
  - the outer side of a bend

  Work falls on the inner side of a bend.
- **Settling** rises in these places:
  - slack water
  - long flat reaches
  - toward the mouth
  - the inner side of a bend

### The two numbers

Both numbers run from 0 to 1. The tuned look is 0.5 for `sediment_cover` and 0.5 for `mobility`.

- `sediment_cover` sets how much fresh deposit lies on the bank:
  - At 0 there is none. The bed is scoured to the subsurface, except in the deepest pools.
  - From 0.35 the bars have the tuned size.
  - At 1 the bars are three times as wide.
- `mobility` sets how hard the water works the sediment:
  - Below 0.5, the sediment stays partly mixed. The fringe spreads along every bank.
  - Above 0.5, the heavy class takes more of the worked ground. The fringe keeps to the slackest spots.
  - Above 0.6, the bars shrink. The bed outside the pools turns coarse in patches.

| look | sediment_cover | mobility |
|---|---|---|
| grassy or sandy edges to the water, small deposits on bends (the tuned look) | 0.5 | 0.5 |
| sediment-rich: wide bars, a fringe along slack banks | 0.8 - 1.0 | 0.3 - 0.5 |
| calm and mixed: an even fringe everywhere, little sorting | 0.5 - 0.7 | 0.1 - 0.25 |
| washed to the subsurface, sediment only in slack water | 0.0 - 0.2 | 0.7 - 0.9 |

### Climate

`follows_climate` is on by default. Then the rainfall and temperature of the biome change the style a little:

- Wet biomes get a little more cover, narrower bare strips and more fines.
- Dry biomes get a little less cover, wider bars and coarser heads.
- Cold biomes get a little less cover.

The own numbers of the style stay in control. `false` = the own numbers of the style everywhere.

## Scenery in rings

The `features` of a ring place scenery. Scenery is rocks, logs, reeds, lily pads and flowers.

The bank pass samples a few sites per chunk along each stream. A site is on the dry bank, on the bed under the water, or on the open water. At each site the pass does these steps:

1. Find the ring at the height of the site.
2. Try the entries of that ring, from the top to the bottom.

Each entry rolls its own `chance`. Each entry places at most one piece. The first entry that places a piece takes the site. A site on the open water uses the entries of the `waterline` ring.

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

- `id` names a [bank scenery definition](bank-scenery.md). It is a built-in definition, a definition in a datapack (`namespace:name`), or a file in `config/streamsreflowing/bank_features/` (its name without `.json`).
- `chance`: the percent of the sampled sites in this ring that try the entry, 0..100 (default 100).
- `when` (optional): the rule syntax, read sharp (no fade). It knows `speed`, `bend`, `side`, `to_mouth`, `to_junction`, `flat_run` and `steepness`. It also has two values of its own:
  - `below_fall`: 1 in the plunge pool of a waterfall, 0.5 in the run just below it, 0 elsewhere.
  - `depth`: the depth of the water over the site in blocks, 0..16 (0 on dry ground).

  These two values are for scenery only. The mod leaves out a block rule that names them.

A **scenery-only ring** is a ring where the block and the block of every rule are `minecraft:air`. It paints nothing. The style reads as if the ring is not in the file. The other rings keep their bands, divides and edge blends. Use a scenery-only ring to put scenery at heights that the painted rings do not cover.

- A scenery-only `waterline` with `"below": 0` is the ground level with the water.
- A scenery-only `bank` with `"height": 2` is the first two blocks up the bank.

The pieces know where they can stand. Under the water, the mod sets a piece on the bed:

- A block that can hold water becomes waterlogged.
- A full block replaces the water.
- A water plant (seagrass) goes in as it is.
- The mod leaves out anything else from that cell.

The mod places cells above the surface dry. Lily pads float on still water. Reeds and sugar cane move to the nearest dry ground beside the water. The mod does not place a piece that cannot stay where it would go.

The mod places scenery in the same way with the water on and with the water off. If the rings of a style name no scenery, the banks use the ring scenery of the classic styles.
