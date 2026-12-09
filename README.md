# Streams Reflowing: guides for modders and modpack makers

Streams Reflowing carves natural streams, lakes, waterfalls and banks into Minecraft worlds, with currents that push
players, boats, mobs and items downstream. Reflowing Core is the shared base underneath it and its sister mods (Rivers Reflowing,
Caves Reflowing, Earth Reflowing, Horizons Reshowing, Lava Reflowing, World Reflowing): it plans the water, and other mods can read that plan through a small public API.
Everything about how the water looks and where it goes can be tuned with datapacks and config files, with no code.

This repository holds the public guides for building on top of it. It is also where bugs and requests are filed:
open an issue here.

## The guides

**For mod authors (Java): the Reflowing API, revision 11**

| Guide | What it covers |
|---|---|
| [Getting started](docs/api/getting-started.md) | Adding the API to your project, the single entry point, a core that is not installed, revision checks, declaring what your mod needs |
| [Reading streams, lakes and plates](docs/api/reading-the-world.md) | Stream plans, lakes, sinks, plunge pools, plates, the channel shape, with examples |
| [Reading heights](docs/api/heights.md) | The ground-height calls and which one to use |
| [Interfaces you implement (spi)](docs/api/spi.md) | Terrain, Wetness and the hook and producer interfaces |
| [The shared settings screen](docs/api/settings-screen.md) | Adding your mod's tab and rows to the Reflowing settings screen |
| [Threading rules](docs/api/threading.md) | What may be called from where, and what blocks |
| [Signed-only calls](docs/api/signed-only.md) | What every mod can read, and what needs a jar signed by the family or a verified collaborator |
| [Revision history](docs/api/revisions.md) | What each API revision added |

**For datapack authors, mod authors and modpack makers (no code)**

| Guide | What it covers |
|---|---|
| [Datapacks overview](docs/datapacks/README.md) | What can be customised, and how to ship it in a mod or a datapack |
| [Bank styles](docs/datapacks/bank-styles.md) | The ring format: what blocks banks, waterlines and beds are made of, per biome |
| [Hydraulic banks](docs/datapacks/hydraulic-banks.md) | The water-shaped bank model used by every new world, including the `fluid` field (lava streams and other fluids) |
| [Bank scenery](docs/datapacks/bank-scenery.md) | Rocks, logs, reeds, lily pads and more, placed along the water |
| [Biome groups and tags](docs/datapacks/biome-groups-and-tags.md) | Adding modded biomes to a bank group, keeping streams out of a biome, current tags |
| [Config packs](docs/config-packs.md) | Shipping a set of settings with a mod or a modpack, and the most useful keys |

## Which guide do I need?

- "I make a mod that should react to streams or lakes": [Getting started](docs/api/getting-started.md).
- "I add a biome or a dimension and want it to look right": [Biome groups and tags](docs/datapacks/biome-groups-and-tags.md),
  then [Config packs](docs/config-packs.md) for `streamDimensions`.
- "I make a modpack and want fewer, wider or deeper streams": [Config packs](docs/config-packs.md).
- "I want my own bank blocks, or lava streams": [Bank styles](docs/datapacks/bank-styles.md) and
  [Hydraulic banks](docs/datapacks/hydraulic-banks.md).

## Becoming a verified collaborator

Reading from the API is open to every mod. A few calls (distant-view helpers, the registration hooks, running your own
planner) need a jar signed by the Reflowing family or by a verified collaborator. If you build a mod that needs them,
open an issue in this repository to get in touch with the developer. See [Signed-only calls](docs/api/signed-only.md).

## Filing issues

Issues are still filed in this repository. Please include the Streams Reflowing version, the Minecraft version and
loader, the other terrain and water mods installed, and for datapack problems the JSON file and the log line that names it.
