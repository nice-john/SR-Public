# Streams Reflowing: start here

These guides use Simplified Technical English (ASD-STE100 style): short sentences, one instruction per sentence, one meaning per word.

## What this project is

Streams Reflowing is a Minecraft mod. It carves natural streams, lakes, waterfalls and banks into Minecraft worlds, and its currents push players, boats, mobs and items downstream.

Reflowing Core is the shared base under Streams Reflowing and its sister mods. The sister mods are Rivers Reflowing, Caves Reflowing, Earth Reflowing, Horizons Reshowing, Lava Reflowing and World Reflowing. The core plans the water. Other mods can read that plan through a small public API (application programming interface).

You can tune how the water looks and where it goes with datapacks and config files. This work needs no code.

## Who this repository is for

This repository holds the public guides for people who build on top of Streams Reflowing:

- players who want to change settings
- modpack makers
- datapack authors and biome-mod authors
- Java mod authors who use the API

This repository is also the place to file bugs and requests. Open an issue here.

## Start here

Find your kind of reader in this list. Open the link in the same entry.

- **I am a player and I want to change settings.** You do not need code. Open the settings screen in the game and change the settings there. The screen is titled "Reflowing". On Fabric, open it through Mod Menu. On NeoForge and Forge, use the Config button in the mod list. To see the most useful settings and their defaults, read [Config packs](docs/config-packs.md#useful-keys). To switch a set of settings on or off, use the config packs list on the settings screen. Your own changes always win over a config pack.
- **I make a modpack.** Use a config pack to give your players a set of settings. Read [Config packs](docs/config-packs.md). To change blocks, banks or scenery for biomes, read the [Datapacks overview](docs/datapacks/README.md).
- **I write a datapack or a biome mod.** Start with the [Datapacks overview](docs/datapacks/README.md). It shows what you can customise and how to ship it. Then read the guide for your task in the datapack table below.
- **I write a Java mod that uses the API.** Start with [Getting started](docs/api/getting-started.md). It shows how to add the API to your project and how to call it.
- **I want to report a bug.** Read [Filing issues](#filing-issues). Then open an issue in this repository.

## The guides

**For mod authors (Java): the Reflowing API, revision 11**

Start with [Getting started](docs/api/getting-started.md). It is the entry page for the API guides.

| Guide | What it covers |
|---|---|
| [Getting started](docs/api/getting-started.md) | Adding the API to your project, the single entry point, a core that is not installed, revision checks, declaring what your mod needs |
| [Reading streams, lakes and plates](docs/api/reading-the-world.md) | Stream plans, lakes, sinks, plunge pools, plates, the channel shape, with examples |
| [Reading heights](docs/api/heights.md) | The ground-height calls and which one to use |
| [Interfaces you implement (spi)](docs/api/spi.md) | Terrain, Wetness and the hook and producer interfaces |
| [The shared settings screen](docs/api/settings-screen.md) | Adding your mod's tab and rows to the Reflowing settings screen |
| [Threading rules](docs/api/threading.md) | What you can call from where, and what blocks |
| [Signed-only calls](docs/api/signed-only.md) | What every mod can read during the beta, what needs a partner's signed jar, and how to become a partner |
| [Revision history](docs/api/revisions.md) | What each API revision added |

**For datapack authors, mod authors and modpack makers (no code)**

Start with the [Datapacks overview](docs/datapacks/README.md). It is the entry page for the datapack guides.

| Guide | What it covers |
|---|---|
| [Datapacks overview](docs/datapacks/README.md) | What you can customise, and how to ship it in a mod or a datapack |
| [Bank styles](docs/datapacks/bank-styles.md) | The ring format: what blocks banks, waterlines and beds are made of, per biome |
| [Hydraulic banks](docs/datapacks/hydraulic-banks.md) | The water-shaped bank model that every new world uses, including the `fluid` field (lava streams and other fluids) |
| [Bank scenery](docs/datapacks/bank-scenery.md) | Rocks, logs, reeds, lily pads and more, placed along the water |
| [Biome groups and tags](docs/datapacks/biome-groups-and-tags.md) | Adding modded biomes to a bank group, keeping streams out of a biome, current tags |
| [Config packs](docs/config-packs.md) | Shipping a set of settings with a mod or a modpack, and the most useful keys |

## Which guide do I need?

- "I make a mod that must react to streams or lakes": [Getting started](docs/api/getting-started.md).
- "I add a biome or a dimension and I want it to look right": [Biome groups and tags](docs/datapacks/biome-groups-and-tags.md).
  Then read [Config packs](docs/config-packs.md) for `streamDimensions`.
- "I make a modpack and I want fewer, wider or deeper streams": [Config packs](docs/config-packs.md).
- "I want my own bank blocks, or lava streams": [Bank styles](docs/datapacks/bank-styles.md) and
  [Hydraulic banks](docs/datapacks/hydraulic-banks.md).

## The API is in beta: partners and signed jars

The Reflowing API is in beta. During the beta, every mod can read from the API, but some calls are for partners only. These calls are:

- the distant-view helpers
- the registration hooks
- running your own planner

**Why.** These calls change what generates, or they feed distant views. If they are used incorrectly, they can break worlds, or make the same world generate differently on two machines. During the beta, the developer checks each partner mod with the core before it can use these calls. A partner mod is identified by its signed jar.

**When the API exits beta, all functionality will be available to every mod.** Then, no signature is necessary.

To become a partner, read [Becoming a partner](docs/api/signed-only.md#becoming-a-partner).

## Filing issues

File issues in this repository. Include this information in each issue:

- the Streams Reflowing version
- the Minecraft version and the loader
- the other terrain and water mods that are installed
- for a datapack problem, the JSON file and the log line that names it
