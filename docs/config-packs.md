# Config packs

A config pack is a set of Reflowing settings that a mod or a modpack ships for its players. The game applies packs in the same way as resource packs. They are switched on by default. They are listed in the settings screen (**Config packs**, bottom right). The player can switch any pack off, or move it up or down. A pack is data only. It picks among the settings that Reflowing already has. It needs no signed jar and no code.

## Shipping one

**In a mod:** put a file at `reflowing/config_pack.properties` inside your jar. Use one file for each mod. The game finds the file and switches it on automatically.

**In a modpack:** put any number of `.properties` files in `config/streamsreflowing/packs/`.

The file holds the same keys as `config/reflowing.properties`. It also holds a name and a description:

```properties
pack.name=Sky Realm streams
pack.description=Streams and lakes in the Sky Realm, narrower and fewer than the overworld's.

# give the mod's dimension streams too
streamDimensions=minecraft:overworld,skyrealm:sky_realm
widthScale=0.8
growDensity=0.7
```

If a file has no `pack.name`, the screen shows the file name. Reflowing ignores a key that it does not know. The client settings are the player's own settings. They are particles and sounds, in `reflowing-client.properties`. A pack never sets them. A pack sets world settings and gameplay settings only.

Two places document every key and its values:

- `config/reflowing.properties` itself. The comment above each key explains it. The game writes the comments the first time it starts.
- The tooltips of the settings screen.

The most useful keys are listed [below](#useful-keys).

Datapacks, not settings, control the looks for each biome (bank styles, bank scenery, biome groups). Ship them in the `data/` folder of your mod. Read [datapacks](datapacks/README.md).

## Which value wins

The game resolves each setting in this order:

1. The built-in default.
2. The switched-on packs, from the bottom of the list to the top. If two packs set the same setting, the top pack wins.
3. **The player's own settings, always.** A pack never overrides a setting that the player changed. The player can change a setting in the file, or on the settings screen over the value of a pack.

The settings screen shows which pack set each value. The game keeps the list, and the packs that are off, in `config/streamsreflowing-packs.properties`.

## Worlds keep their packs

When a world is first started, the packs give values. The game saves these values with that world (`streamsreflowing/config_packs.pin` in the world folder). The world keeps them. These actions never change the streams of a world that is already started:

- switching packs on or off
- reordering the packs
- updating the mod that shipped a pack
- removing the mod that shipped a pack

Changes in the list apply to new worlds. A world that already had streams before packs existed keeps running without any pack.

## No per-dimension settings

Settings are the same for every dimension. You cannot give one dimension its own `widthScale`. Two tools cover the purposes that you could have:

- **Which dimensions get streams at all:** use `streamDimensions`. It is a comma-separated list of dimension ids, `modid:*` wildcards, or `*` for every dimension. The default is `minecraft:overworld`. It applies to land that generates from now on.
- **How a dimension looks:** give its biomes their own [bank styles](datapacks/hydraulic-banks.md). To keep streams out of biomes that you do not want them in, use `streamBiomeBlacklist` or the `#streamsreflowing:no_streams` tag.

## Useful keys

These are keys of `config/reflowing.properties`, with their defaults. Most keys describe the land of a world at the time of its first generation. A world keeps the values that it was started with ("takes effect in new worlds"). Some keys apply only to newly generated land. For the exact rule of each key, read the comment above the key in the file.

### Where streams go

| Key | Default | What it does |
|---|---|---|
| `generateStreams` | `true` | Carve this mod's streams into new land. `false` = no streams anywhere (lakes and currents still work). |
| `generateLakes` | `true` | Fill the basins that the mod finds with lakes. |
| `streamDimensions` | `minecraft:overworld` | Dimensions that get streams and lakes: comma-separated ids, `modid:*`, or `*`. |
| `streamBiomeBlacklist` | `terrestria:caldera,terrestria:canyon` | Biomes where no stream starts and no lake forms on its own (comma-separated ids, `#tags`, `modid:*`). A stream that starts elsewhere still runs through them. |
| `outletBiomes` | `#minecraft:is_river,#minecraft:is_ocean,#c:is_swamp` | Biomes where a stream can end (its mouth). |
| `reterraforgedCompat` | `true` | Follow the terrain and rivers of ReTerraForged when that mod is installed. |

### Accuracy and cost

| Key | Default | What it does |
|---|---|---|
| `terrainAccuracyLevel` | `MEDIUM` | How finely the core reads the land to plan streams: `POTATO`, `LOW`, `MEDIUM`, `HIGH`, `EXTREME` or `MAX`. Higher = closer to the terrain, more work for each area. `EXTREME` and `MAX` cost far more: pre-generate. |
| `watershedSize` | `768` | Blocks across one stream system. Bigger = longer, wider streams and fewer seams, but longer pauses. New worlds only: a world keeps the size that it started with. |
| `terrainFit` | `-1` | How closely a stream follows the land after the core plans its course: 4 = closest, 2 = lighter, 0 = none, -1 = follow the accuracy level. |
| `fastChunkLoading` | `true` | Load chunks faster on packs that generate chunks in parallel. Turn it off only if chunk loading fails. |
| `playersHelpServer` | `true` | On a server, ask the games of players to help prepare the world. In the game of a player, help a server that asks. |

### How many streams, and their size

| Key | Default | What it does |
|---|---|---|
| `wetnessMultiplier` | `1.0` | How much water the land carries. Above 1 = more streams and wider ones. Below 1 = fewer headwaters and narrower streams. |
| `wetnessDryFloor` | `0.1` | How much of the usual water the driest climates keep (0 = none, 1 = as much as anywhere). |
| `growDensity` | `0.75` | How finely streams branch. Lower = more small tributaries (and more planning work). 2.0 is the sparsest. |
| `minStreamLength` | `75` | The shortest stream, in blocks, from its source to the water that it reaches. 0 keeps every stream. Dry biomes are exempt. |
| `minLengthScope` | `2` | Which water that rule applies to: 1 = the ocean, 2 = ocean and rivers, 3 = ocean, rivers and lakes. |
| `lakeMinSize`, `lakeMaxSize` | see file | The smallest and largest lake, as a share of the area of the stream system. |
| `widthScale` | `1.0` | How wide streams get for the land that drains into them. |
| `baseWidth` | `0.4` | How thin a stream starts at its source (half-width, blocks). |
| `maxWidth` | `16.0` | The widest that a stream can get (half-width, blocks). |
| `meanderStrength` | `1.2` | How much streams wind. |
| `streamDepth` | `0.24` | How deep the bed sits below the water, as a fraction of the width of the stream. |
| `widthFollowsSlope`, `widthFollowsClimate`, `widthVariation` | `0.5` | Steep reaches are narrower and flat reaches are wider; wet biomes are wider and dry biomes are narrower; the width pinches and broadens along the course. 0 = off, 1 = full effect. |
| `depthFollowsTerrain`, `bendAsymmetry`, `channelBars`, `deltaMouths` | `0.5` | Depth follows the ground; deep outer banks with a gravel shelf inside; braided bars on flat loose reaches; fan-shaped mouths. 0 = off, 1 = full effect. |
| `lowerStreams` | `0` | Sets the whole stream (water, bed and banks) 1 or 2 blocks lower. |
| `naturalBanks` | `true` | The natural stream shaping for new worlds (banks that differ from side to side, cut banks and point bars on bends, pools and riffles). A world keeps the shaping that it was made with. |
| `containmentBerm` | `true` | Keep stream water in its channel where it crosses a slope. |

### Waterfalls

| Key | Default | What it does |
|---|---|---|
| `waterfallPools` | `true` | Waterfalls land in a rounded pool, deeper under higher falls. |
| `waterfallAlcoves` | `true` | High waterfalls over stone get a small alcove behind the falling water. Needs `waterfallPools`. |

### Banks, plants and scenery

| Key | Default | What it does |
|---|---|---|
| `customBanks` | `true` | Skin the channel with bank styles. `false` = raw carved ground. |
| `allWaterBanks` | `1` | Bank materials on other water too: 0 = this mod's water only, 1 = also rivers, lakes and ponds, 2 = also ocean shores. |
| `bankFeatures` | `3` | Where bank scenery can appear: 0 = nowhere, 1 = this mod's streams, 2 = also its lakes, 3 = every water edge. |
| `dryBanks` | `0` | In dry places, stream banks stand 1, 2 or 3 blocks higher above the water, so the water looks lower. The water itself never changes. |
| `vegetation` | `1` | Extra plants beside this mod's streams: 0 = none, 1 = grass and ferns, 2 = also the plants of the biome. |
| `allWaterFlora` | `1` | The same beside other water (rivers, lakes, oceans). |
| `floraRadius` | `5` | How far (blocks) from the water the extra plants reach. |
| `bankGrassPercent`, `biomeBoostPercent` | `20`, `4` | How dense the bank grass and the biome-boost plants are at the edge of the water. |
| `biomeBoostBlacklist` | empty | Placed features that the biome-boost must never use. |
| `underwaterFlora` | `3` | Seagrass and other water plants on submerged floors: 0 = off, 1 = this mod's lakes, 2 = also its streams, 3 = all water. |
| `underwaterFloraPercent` | `15` | How dense the underwater plants are. |
| `underwaterFloraBiomeBlacklist` | empty | Biomes that get no underwater plants. |
| `rebiomeStreams`, `rebiomeLakes` | `1` | Mark carved streams and lakes as a river biome, for fish, spawns and water colour: 0 = off, 1 = the best matching river biome, 2 = a river biome tinted like the land around it. |

### Currents, boats, mobs and items

| Key | Default | What it does |
|---|---|---|
| `vanillaWaterFlow` | `true` | Give streams a downstream current while they stay ordinary water. |
| `flowVanillaRivers` | `true` | Give vanilla rivers and terrain-mod rivers one coherent current toward the sea. |
| `spillOverWater` | `true` | Water spreads across pool surfaces, so streams flow continuously over them. |
| `boatsFloatOnFlowingWater` | `true` | Boats float on flowing stream water and do not sink. |
| `waterMobsIgnoreFlow` | `true` | Fish, squid, dolphins and other water mobs hold against the current. |
| `mobsHoldInCurrent`, `mobsDriftInCurrent` | empty | Entity ids that always hold position in a current, or always drift with it. |
| `itemDriftSpeed` | `1.5` | How fast a current carries dropped items (blocks per second). |
| `playerPush`, `boatPush`, `mobPush` | `1.2`, `2.0`, `1.2` | How hard flowing water pushes players, boats and rafts, and mobs. 1.0 = the push of the game itself, 0 = none, up to 4.0. |
| `fishInStreams` | `true` | Fish and other water animals spawn in this mod's streams and lakes at any height. |

### Other

| Key | Default | What it does |
|---|---|---|
| `forceBakedFluid` | `false` | Always fill streams with the stream water of the mod, not plain water. Use it for setups where other mods drain or displace plain-water streams. |
| `bakedFluidWhenFlowingFluids` | `true` | With Flowing Fluids installed, fill streams with the stream water of the mod, so they cannot drain away. |
| `welcomeMessage` | `true` | Show the one-time notice in chat when a world is first opened. |
| `wands` | `true` | The Flow Wand and Carve Wand. `false` removes their recipes and creative entries. |

Keys for the sister mods are in the same file, and the same packs work for them. For example, the large-river keys (`largeRivers`, `largeRiverWidth`, ...) apply with Rivers Reflowing. The `erosion...` keys apply with Earth Reflowing.
