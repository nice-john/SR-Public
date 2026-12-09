# Bank scenery

Bank scenery is the set of objects that stand along the water. Examples are rocks, logs, reeds, lily pads, flowers,
palms and seagrass. A **bank scenery definition** (a "bank feature" file) is a named list of placed features. A placed
feature is a game object that world generation puts in the world. A bank style is a set of rings. A ring is one layer of
bank blocks. Each ring names definitions and decides where and how often the scenery is placed.

The definition files are in these places:

- `data/<namespace>/streamsreflowing/bank_feature/<name>.json`: for datapacks and mods.
- `config/streamsreflowing/bank_features/*.json`: your own files on one instance. The mod puts a `README.md` and an
  `examples/` folder there. The mod loads only top-level `*.json` files.

To name a definition, use `namespace:name` for a datapack file. Use the bare file name for a config file.

## A definition

```json
{
  "_about": "Reeds at the water's edge.",
  "features": [
    "streamsreflowing:bank_reeds_01",
    "streamsreflowing:bank_reeds_02",
    "streamsreflowing:bank_reeds_03"
  ]
}
```

A definition that a ring uses holds **only the scenery itself**. This is its `features` list of placed-feature ids.
Each placement picks one id from the list at random. The definition does not say where the scenery goes. The ring says
where it goes. If a ring names a placed feature directly, nothing is placed. The ring must name a definition.

The ids in `features` are ordinary placed features. You can list the features of this mod, of the game (for example
`minecraft:patch_sugar_cane`) or of your own mod (`yourmod:palm_tree`). The core runs the feature directly at the chosen
block column, so the feature lands on the bank. The core checks only that sturdy ground is below the feature, so nothing
floats. A tree feature makes a tree at the water. Choose small features unless you want trees at the water.

## Using a definition in a ring

Use this form in a [hydraulic style](hydraulic-banks.md#scenery-in-rings) or a [classic style](bank-styles.md#features-scenery-on-a-ring):

```json
"waterline": {
  "block": "minecraft:mud",
  "features": [
    { "id": "streamsreflowing:lily_pads", "chance": 40, "when": { "flat_run": ">= 0.3", "speed": "< 0.15" } },
    { "id": "yourmod:marsh_marigolds", "chance": 10 }
  ]
}
```

- `id`: the definition.
- `chance`: the percent of the sampled sites in this ring that get one (0 to 100).
- `when` (hydraulic styles): conditions on the stream at the site. Examples are `speed`, `bend`, `side`, `depth` and `below_fall`.

The ring decides where a feature lands:

- `bank` and the rings above it: on dry land beside the water.
- `bed`: on the submerged floor.
- `waterline`: at the surface of the open water.

## Scenery that places itself

A definition can also carry its own targeting. The core then runs it on every matching near-water block column, and no
ring must name it. These entries run in addition to the scenery of the styles. No entry wins over another entry. Every
matching entry runs.

```json
{
  "features": ["minecraft:patch_sugar_cane", "minecraft:patch_berry_bush"],
  "tags": ["minecraft:is_overworld"],
  "exclude_tags": ["minecraft:is_frozen"],
  "chance": 30
}
```

| Field | Type | Default | Function |
|---|---|---|---|
| `features` | list of ids | required | the placed features to put on the bank |
| `biomes` | list of ids | none | run in these exact biomes |
| `tags` | list of biome tags | none | run in a biome that has all of these tags |
| `exclude_biomes` | list of ids | none | never run in these exact biomes |
| `exclude_tags` | list of biome tags | none | never run in a biome that has any of these tags |
| `chance` | 0 to 100 | `100` | percent chance for each column next to water |

For a near-water block column, an entry runs when both of these are true:

1. The biome is not excluded. An exclude always wins.
2. The biome is included. This is true in any of these cases: `biomes` and `tags` are both empty (the entry runs everywhere); `biomes` names the biome; the biome has every tag in `tags`.

Then the core rolls `chance` for each block column. The `bankFeatures` setting controls whether this pass runs and how far it
reaches. The values are 0 = nowhere, 1 = this mod's streams, 2 = also its lakes, 3 = every water edge. See
[config packs](../config-packs.md).

This example places a palm in one modded biome only:

```json
{
  "features": ["yourmod:palm_tree"],
  "biomes": ["yourmod:tropical_beach"],
  "chance": 15
}
```

## Built-in definitions

The mod includes these definitions in the `streamsreflowing` namespace. To use one, name it in your ring as `streamsreflowing:<name>`.

| Definition | What it places |
|---|---|
| `rocks_stone`, `rocks_stone_small`, `rocks_stone_large` | Stone, andesite and tuff rocks: all, the small ones, the large ones |
| `rocks_mossy`, `rocks_sandstone`, `rocks_granite`, `rocks_end_stone` | Rocks of those families |
| `stepping_stones` | Stones standing out of fast, shallow water |
| `slabs_stone`, `slabs_cobblestone`, `slabs_sandstone`, `slabs_granite` | Small rock details: one, two or three bottom slabs, dry on the ground or waterlogged on the bed |
| `palms` | Desert oasis palms with coconuts. A palm goes down whole or not at all, never into the water |
| `oasis_plants` | Oasis fill: grass tufts, dry grass, cactus, small jungle and acacia leaf bushes, ferns |
| `logs`, `driftwood` | Fallen logs (detailed and plain) and driftwood |
| `reeds`, `sugar_cane` | Plants at the water's edge; they move to the dry ground beside the water |
| `lily_pads` | Lily pads on still, open water |
| `seagrass`, `seagrass_tall` | Seagrass on the bed. Tall seagrass needs two blocks of water |
| `small_dripleaf` | Small dripleaf in the shallows |
| `bushes`, `moss`, `flowers`, `ferns`, `sweet_berries`, `dead_bushes`, `bamboo` | Plants on dry ground |

To change one of these for every style, put a file with the same name in a datapack. Put the file in
`data/streamsreflowing/streamsreflowing/bank_feature/`.

## Where scenery can and cannot appear

- A `bed` or `waterline` feature never appears in a biome with the tag `#streamsreflowing:no_underwater_flora`. This tag is
  empty by default. Add frozen or dry biomes to it. See [biome groups and tags](biome-groups-and-tags.md).
- If a feature cannot survive where its ring puts it, the core skips the feature. This never causes a crash.
- Scenery follows the scope that the `bankFeatures` setting sets. It also follows the biome blacklist that the carve uses.
