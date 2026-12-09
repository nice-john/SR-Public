# Bank scenery

Bank scenery is what stands along the water: rocks, logs, reeds, lily pads, flowers, palms, seagrass. A **bank scenery
definition** (a "bank feature" file) is a named list of placed features. Bank styles name definitions on their rings, and
each ring decides where and how often the scenery is placed.

Files live in:

- `data/<namespace>/streamsreflowing/bank_feature/<name>.json`: datapacks and mods.
- `config/streamsreflowing/bank_features/*.json`: your own, on one instance. The mod seeds a `README.md` and an
  `examples/` folder there; only top-level `*.json` files are loaded.

A definition is referred to by `namespace:name` (for a datapack file) or by its bare file name (for a config file).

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

A definition used from a ring holds **only the scenery itself**: its `features` list of placed-feature ids. Each placement
picks one of them at random. It does not say where it goes; the ring does. Naming a placed feature directly in a ring
places nothing: it has to go through a definition.

The ids in `features` are ordinary placed features, so you can list the mod's own, the game's (for example
`minecraft:patch_sugar_cane`), or your own mod's (`yourmod:palm_tree`). A feature is run directly at the chosen column, so
it lands on the bank. The core checks only that there is sturdy ground beneath, so nothing floats; a tree feature makes
a tree at the water, so choose small features unless you want that.

## Using a definition in a ring

In a [hydraulic style](hydraulic-banks.md#scenery-in-rings) or a [classic style](bank-styles.md#features-scenery-on-a-ring):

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
- `chance`: percent of the sampled sites in this ring that get one (0 to 100).
- `when` (hydraulic styles): conditions on the stream at the site, such as `speed`, `bend`, `side`, `depth`, `below_fall`.

Where a feature lands depends on its ring: `bank` and the rings above it on dry land beside the water, `bed` on the
submerged floor, `waterline` at the open water's surface.

## Scenery that places itself

A definition can also carry its own targeting, to be run on every matching near-water column without a ring naming it.
These entries run on top of the styles' scenery. There is no selection contest: every matching entry runs.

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

For a near-water column an entry runs when the biome is not excluded (an exclude always wins) and it is included: `biomes`
and `tags` are both empty (it runs everywhere), or the biome is named in `biomes`, or the biome has every tag in `tags`.
Then `chance` rolls per column. Whether this pass runs at all, and how far it reaches, is the `bankFeatures` setting (0 =
nowhere, 1 = this mod's streams, 2 = also its lakes, 3 = every water edge; see [config packs](../config-packs.md)).

A palm in one modded biome only:

```json
{
  "features": ["yourmod:palm_tree"],
  "biomes": ["yourmod:tropical_beach"],
  "chance": 15
}
```

## Built-in definitions

The mod ships these definitions under the `streamsreflowing` namespace. Name one in your ring as `streamsreflowing:<name>`.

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

To change one of these for every style, put a file with the same name in a datapack at
`data/streamsreflowing/streamsreflowing/bank_feature/`.

## Where scenery can and cannot appear

- A `bed` or `waterline` feature never appears in a biome tagged `#streamsreflowing:no_underwater_flora` (empty by default;
  add frozen or dry biomes to it). See [biome groups and tags](biome-groups-and-tags.md).
- A feature that cannot survive where its ring puts it is skipped quietly, never a crash.
- Scenery respects the scope set by the `bankFeatures` setting and the biome blacklist the carve itself honours.
