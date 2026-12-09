# Biome groups and tags

Streams Reflowing uses ordinary Minecraft tags to decide most behaviour for each biome. A tag is a named list of
entries. A datapack or a mod can change the behaviour when it adds entries to a tag. In this way a modded biome joins a
bank group or opts out of streams.

All tag files in this guide are normal tag JSON. Write each modded or optional entry as
`{ "id": "...", "required": false }`. Then the file still loads when that mod is not installed:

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

Keep `"replace": false`. Then your entries add to the shipped list and do not replace it.

## Bank groups

The built-in [hydraulic bank styles](hydraulic-banks.md) have one style for each group. A group is the biome tag
`#streamsreflowing:bank_groups/<group>`. The file
`data/streamsreflowing/tags/worldgen/biome/bank_groups/<group>.json` defines it.

This table shows each group and the biomes it starts with:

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

To put a modded biome in a group, add it to the tag of that group. Each shipped group tag already lists:

- the vanilla biomes of the group;
- the convention tags of the loaders (`c:` tags on NeoForge and Fabric, `forge:` tags on 1.20.1). All of these are optional.

So most modded biomes join the group that their own tags name. You do not need to do anything.

This example makes a modded biome count as desert for banks. Put it in `data/streamsreflowing/tags/worldgen/biome/bank_groups/desert.json`:

```json
{
  "replace": false,
  "values": [
    { "id": "yourmod:red_dunes", "required": false }
  ]
}
```

If a biome is in two groups, the higher group in the built-in order wins. The style of each group excludes the groups
above it. To give a biome its own look, ship a style for that biome. See [hydraulic banks](hydraulic-banks.md) and
[bank styles](bank-styles.md).

## Other biome tags

| Tag | Effect |
|---|---|
| `#streamsreflowing:no_streams` | Biomes where no stream starts and no lake forms on its own. A stream that starts elsewhere still runs through them. Ships empty; mods and packs add biomes. The config setting `streamBiomeBlacklist` is the same list for players. |
| `#streamsreflowing:no_underwater_flora` | Biomes that get no seagrass or other water plants from the underwater-flora pass. They also get no `bed` or `waterline` scenery. Ships empty. |
| `#streamsreflowing:no_bank_grass` | Biomes that get no simple bank grass or ferns (snowy and frozen biomes, mushroom fields). Ships with the snowy set. |
| `#streamsreflowing:rocky_banks` | Biomes the classic mountain style treats as rocky. |

Block, entity and feature tags:

| Tag | Effect |
|---|---|
| `#streamsreflowing:underwater_vegetation_floor` (block) | The blocks that the underwater plants can grow on. By default these are the dirt, sand, gravel, clay and mud families. Add the soils of your mod. |
| `#streamsreflowing:ignores_current` (entity type) | Entity types that a current never pushes, in addition to the built-in coverage (water mobs, drowned, guardians). Use it for modded aquatic mobs, or for a ridden broom or carpet. |
| `#streamsreflowing:drifts_in_current` (entity type) | Entity types that a current carries along, although the game never pushes them. Examples are floating flotsam, barrels and bobbing lures. |
| `#streamsreflowing:biome_boost_excluded` (placed feature) | Placed features that the biome-boost plants beside the water must never use. |

The folder names for block and entity tags depend on the Minecraft version:

- 1.21 and later use `tags/block` and `tags/entity_type`.
- 1.20.1 uses `tags/blocks` and `tags/entity_types`.

The mod ships both spellings.

## Dimensions

A setting decides which dimensions get streams. A tag does not decide this. The setting is `streamDimensions` in
`config/reflowing.properties` or in a [config pack](../config-packs.md). It takes one of these values:

- a comma-separated list of dimension ids;
- `modid:*` wildcards;
- `*` for every dimension.

There are no settings for each dimension. To make one dimension look different, give its biomes their own bank styles.
