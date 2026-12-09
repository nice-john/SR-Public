# Biome groups and tags

Streams Reflowing decides most per-biome behaviour through ordinary Minecraft tags, so a datapack or a mod can change it
by adding entries to a tag. This is how a modded biome joins a bank group, or opts out of streams.

All tag files below are normal tag JSON. Always write modded and optional entries as `{ "id": "...", "required": false }`
so your file still loads when that mod is not installed:

```json
{
  "replace": false,
  "values": [
    "yourmod:ash_wastes",
    { "id": "#c:is_ashy", "required": false },
    { "id": "othermod:glowing_marsh", "required": false }
  ]
}
```

Keep `"replace": false` so you add to the shipped list instead of replacing it.

## Bank groups

The built-in [hydraulic bank styles](hydraulic-banks.md) are one style per group. A group is the biome tag
`#streamsreflowing:bank_groups/<group>`, defined in the file
`data/streamsreflowing/tags/worldgen/biome/bank_groups/<group>.json`.

The groups, with what each one starts with:

| Group tag | Starts with |
|---|---|
| `bank_groups/lush_lowland` | plains, meadow, cherry grove, forests and similar temperate land |
| `bank_groups/wet_lowland` | swamps and mangrove swamps |
| `bank_groups/jungle` | jungles |
| `bank_groups/conifer` | taigas and coniferous forests |
| `bank_groups/snowy` | snowy plains, ice spikes, snowy taiga and slopes, frozen and jagged peaks |
| `bank_groups/rocky` | stony peaks, windswept hills, stony shores, dripstone caves |
| `bank_groups/dry_grassland` | savannas |
| `bank_groups/desert` | deserts and sandy biomes |
| `bank_groups/badlands` | badlands and mesas |
| `bank_groups/coast` | beaches |
| `bank_groups/coast_cold` | snowy beaches (the cold beach style) |
| `bank_groups/warm_water` | warm and lukewarm oceans |
| `bank_groups/temperate_water` | oceans and rivers |
| `bank_groups/cold_water` | frozen rivers and cold and frozen oceans |

To put a modded biome in a group, add it to that group's tag. Each shipped group tag already lists the vanilla biomes of the
group plus the loaders' convention tags (`c:` tags on NeoForge and Fabric, `forge:` tags on 1.20.1, all optional), so most
modded biomes join the group their own tags say without you doing anything.

Example, making a modded biome count as desert for banks, in `data/streamsreflowing/tags/worldgen/biome/bank_groups/desert.json`:

```json
{
  "replace": false,
  "values": [
    { "id": "yourmod:red_dunes", "required": false }
  ]
}
```

Where a biome sits in two groups, the higher one in the built-in order wins (each group's style excludes the groups above
it). If you would rather give a biome its own look, ship a style for it instead; see
[hydraulic banks](hydraulic-banks.md) and [bank styles](bank-styles.md).

## Other biome tags

| Tag | Effect |
|---|---|
| `#streamsreflowing:no_streams` | Biomes where no stream starts and no lake forms on its own. A stream that starts elsewhere still runs through them. Ships empty; mods and packs add biomes. (The config setting `streamBiomeBlacklist` is the same list for players.) |
| `#streamsreflowing:no_underwater_flora` | Biomes that get no seagrass or other water plants from the underwater-flora pass, and no `bed` or `waterline` scenery. Ships empty. |
| `#streamsreflowing:no_bank_grass` | Biomes that get no simple bank grass or ferns (snowy and frozen biomes, mushroom fields). Ships with the snowy set. |
| `#streamsreflowing:rocky_banks` | Biomes the classic mountain style treats as rocky. |

Block, entity and feature tags:

| Tag | Effect |
|---|---|
| `#streamsreflowing:underwater_vegetation_floor` (block) | The blocks the underwater plants may grow on: dirt, sand, gravel, clay and mud families by default. Add your mod's soils. |
| `#streamsreflowing:ignores_current` (entity type) | Entity types a current never pushes, on top of the built-in coverage (water mobs, drowned, guardians). Useful for modded aquatic mobs, or for a ridden broom or carpet. |
| `#streamsreflowing:drifts_in_current` (entity type) | Entity types a current carries along although the game never pushes them: floating flotsam, barrels, bobbing lures. |
| `#streamsreflowing:biome_boost_excluded` (placed feature) | Placed features the biome-boost plants beside the water must never use. |

Folder names for block and entity tags depend on the Minecraft version: 1.21 and later use `tags/block` and
`tags/entity_type`; 1.20.1 uses `tags/blocks` and `tags/entity_types`. The mod ships both spellings.

## Dimensions

Which dimensions get streams is a setting, not a tag: `streamDimensions` in `config/reflowing.properties` (or in a
[config pack](../config-packs.md)). It takes comma-separated dimension ids, `modid:*` wildcards, or `*` for every dimension.
There are no per-dimension settings: to make one dimension look different, give its biomes their own bank styles.
