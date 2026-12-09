# Customising Streams Reflowing with datapacks

Streams Reflowing reads several kinds of JSON data. None of this data needs code. None of it needs a signed jar. The same
files work in a datapack, in a mod's `data/` folder and, for the banks, in the config folder.

| What | Guide | Datapack / mod path | Config folder path |
|---|---|---|---|
| Hydraulic bank styles (every new world) | [hydraulic-banks.md](hydraulic-banks.md) | `data/<namespace>/streamsreflowing/hydraulic_bank/<name>.json` | `config/streamsreflowing/hydraulic_banks/*.json` |
| Classic bank styles (worlds made with classic banks) | [bank-styles.md](bank-styles.md) | `data/<namespace>/streamsreflowing/bank_style/<name>.json` | `config/streamsreflowing/bank_styles/*.json` |
| Bank scenery definitions | [bank-scenery.md](bank-scenery.md) | `data/<namespace>/streamsreflowing/bank_feature/<name>.json` | `config/streamsreflowing/bank_features/*.json` |
| Biome groups and other tags | [biome-groups-and-tags.md](biome-groups-and-tags.md) | `data/<namespace>/tags/...` | none |
| Settings (config packs) | [../config-packs.md](../config-packs.md) | `reflowing/config_pack.properties` in a mod's jar | `config/streamsreflowing/packs/*.properties` |

`<namespace>` is a name that you choose. Use lower-case letters, digits and `_`.

## Two bank models

A bank is the ground beside the water. Streams Reflowing has two models for banks:

- **Hydraulic banks** are the bank model of every new world.
  - The base layer is the ground. It can also have rings of blocks by height against the water.
  - The water's layer goes on top. This layer has loose cover (sediment), the amount of that cover, and how easily the water moves it.
- **Classic bank styles** paint rings out from the water. Each ring covers a percent of the stream's width.
  - A world keeps the bank model that it was created with.
  - A world made with classic banks keeps the classic styles.
  - A world that already had streams before hydraulic banks existed also keeps the classic styles.

If you ship bank data for modded biomes, and you want it to look right in both kinds of world, ship both files.

## Shipping it

### In a mod

1. Put the files in your mod's `data/<namespace>/streamsreflowing/...` folder. Use the same layout as in a datapack.
2. If your mod uses another mod's biomes or blocks, list those mods as optional dependencies, as usual.

You need no code. You need no dependency on the Reflowing API. A style that names a biome that is not installed matches nothing.

### As a datapack

1. Make a folder with a `pack.mcmeta` file and the same `data/` tree:

```
my_banks/
  pack.mcmeta
  data/
    mypack/
      streamsreflowing/
        hydraulic_bank/
          my_marsh.json
        bank_feature/
          my_flowers.json
```

2. Write the `pack.mcmeta` file:

```json
{
  "pack": {
    "pack_format": 48,
    "description": "My stream banks"
  }
}
```

3. Set `pack_format` to the number for your Minecraft version. For example, use 15 for 1.20.1 and 48 for 1.21.1. If the number is wrong, Minecraft shows a warning. Minecraft normally still loads the pack.
4. Put the folder in the `datapacks/` folder of a world. Then run `/reload`. You can also create a new world with the datapack.

### In a modpack

Use a global-datapack mod, or put the files in a mod of your own. Put settings (not blocks) in
[config packs](../config-packs.md).

## Rules that hold for all of it

- A field whose name starts with `_` (for example `"_about"`) is a note. The core ignores it.
- You can write a biome tag with or without a leading `#`.
- Changes apply to **newly generated land only**. Existing terrain stays as it is.
- The game reads config-folder files at start. Restart the game to see a change.
- The game reads only top-level `*.json` files in the config folder. An `examples/` folder that the mod puts there is for reference only.
- A style in the player's config folder wins over the style of any datapack or mod. The style of a datapack or mod wins over the mod's own built-in styles.
- To **replace** a built-in file, use the same namespace and file name. To add a file, use a name of your own.

## Which style wins in a biome

Exactly one style paints a biome. The order is the same for both bank models:

1. **Where the style comes from.** The config folder is first. Datapacks and mods are second. The built-in styles are last.
   This order does not depend on the biomes that the styles name. So the tag style of another pack wins over a built-in style that names the biome.
2. **Within one source:**
   - A style that names the biome by name wins over a style that matches it by tag.
   - Both of these win over a catch-all style (a style with no `biomes` and no `tags`).
   - Among tag styles, the style with the larger bracketed group in its matching entry wins.
3. **Within each of those groups:** a style with `"star": true` wins over every style without it. The core resolves the remaining ties in the same way every time.

`exclude_biomes` and `exclude_tags` remove a style from the contest for those biomes.

**Tags are alternatives.** Every entry of `tags` is an OR, like `biomes`. An entry written as a bracketed list is an AND:

```json
"tags": ["c:is_swamp", ["c:is_wet", "c:is_hot", "c:is_forest"], "minecraft:is_jungle"]
```

This example matches a swamp. It also matches a biome that is wet AND hot AND forest. It also matches a jungle. `exclude_tags` reads in the same way.
Before Reflowing 3.0, a plain list of several tags meant all of them. Now, write such a style with brackets.

A built-in style is an entry in the `streamsreflowing` namespace. Its content is exactly the file that the mod ships under that name.
A pack that adds new names in that namespace counts as another pack. A pack that replaces a name with different content also counts as another pack.

Some water is not from this mod. This water is the vanilla and modded rivers, lakes, ponds and seas that the world generated.
Beside this water, the land uses its own style. The exception is a water whose classic style says `"claims_banks": true`. Then the land takes the style of the water.
This setting is for a terrain mod that draws its own river banks. The streams and lakes of this mod never give their banks away.
