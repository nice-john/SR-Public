# Customising Streams Reflowing with datapacks

Streams Reflowing reads several kinds of JSON data. None of it needs code, and none of it needs a signed jar. The same
files work in a datapack, inside a mod's `data/` folder, and (for the banks) in the config folder.

| What | Guide | Datapack / mod path | Config folder path |
|---|---|---|---|
| Hydraulic bank styles (every new world) | [hydraulic-banks.md](hydraulic-banks.md) | `data/<namespace>/streamsreflowing/hydraulic_bank/<name>.json` | `config/streamsreflowing/hydraulic_banks/*.json` |
| Classic bank styles (worlds made with classic banks) | [bank-styles.md](bank-styles.md) | `data/<namespace>/streamsreflowing/bank_style/<name>.json` | `config/streamsreflowing/bank_styles/*.json` |
| Bank scenery definitions | [bank-scenery.md](bank-scenery.md) | `data/<namespace>/streamsreflowing/bank_feature/<name>.json` | `config/streamsreflowing/bank_features/*.json` |
| Biome groups and other tags | [biome-groups-and-tags.md](biome-groups-and-tags.md) | `data/<namespace>/tags/...` | none |
| Settings (config packs) | [../config-packs.md](../config-packs.md) | `reflowing/config_pack.properties` in a mod's jar | `config/streamsreflowing/packs/*.properties` |

`<namespace>` is a name you choose: lower-case letters, digits and `_`.

## Two bank models

- **Hydraulic banks** are the bank model of every new world. The base layer is the ground (and optional rings of blocks
  by height against the water); the water's layer goes on top: loose cover (sediment), how much of it there is and how
  easily the water moves it.
- **Classic bank styles** paint rings out from the water by percent of the stream's width. A world keeps the bank model
  it was created with: a world made with classic banks, or one that already had streams before hydraulic banks existed,
  keeps using the classic styles.

If you ship bank data for modded biomes and want it to look right in both kinds of world, ship both files.

## Shipping it

**In a mod.** Put the files under your mod's `data/<namespace>/streamsreflowing/...` folder, exactly as in a datapack. No
code and no dependency on the Reflowing API is needed. If your mod is built against another mod's biomes or blocks, list
those mods as optional dependencies as usual; a style naming a biome that is not installed simply matches nothing.

**As a datapack.** Make a folder with a `pack.mcmeta` and the same `data/` tree:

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

`pack.mcmeta`:

```json
{
  "pack": {
    "pack_format": 48,
    "description": "My stream banks"
  }
}
```

`pack_format` must match your Minecraft version (for example 15 for 1.20.1 and 48 for 1.21.1). Minecraft warns about a
wrong number but normally still loads the pack. Put the folder in a world's `datapacks/` folder and run `/reload`, or
create a new world with it.

**In a modpack.** Use a global-datapack mod, or put the files in a mod of your own. Settings (not blocks) go in
[config packs](../config-packs.md).

## Rules that hold for all of it

- Any field whose name starts with `_` (for example `"_about"`) is a note and is ignored.
- Biome tags may be written with or without a leading `#`.
- Changes apply to **newly generated land only**. Existing terrain is left as it is.
- Config-folder files are read at game start (restart to see a change). Only top-level `*.json` files are read: an
  `examples/` folder the mod seeds there is reference only.
- A style in the player's config folder beats any datapack or mod's style, which beats the mod's own built-in styles.
- To **replace** a built-in file, use the same namespace and file name; to add one, use a name of your own.

## Which style wins in a biome

Exactly one style paints a biome. The order, for both bank models:

1. **Where the style comes from.** Config folder first, then datapacks and mods, then the built-in styles, whatever the
   styles name. So another pack's tag style beats a built-in style that names the biome.
2. **Then, within that source:** a style naming the biome by name beats a style matching it by tag, and both beat a catch-all
   (no `biomes`, no `tags`). Among tag styles, the one whose matching entry is the larger bracketed group wins.
3. **Within each of those:** a style with `"star": true` beats every unstarred one. Remaining ties resolve the same way every time.

`exclude_biomes` and `exclude_tags` remove a style from the running for those biomes.

**Tags are alternatives.** Every entry of `tags` is an OR, like `biomes`. An entry written as a bracketed list is an AND:

```json
"tags": ["c:is_swamp", ["c:is_wet", "c:is_hot", "c:is_forest"], "minecraft:is_jungle"]
```

matches a swamp, or a biome that is wet AND hot AND forest, or a jungle. `exclude_tags` reads the same way. (Before
Reflowing 3.0 a plain list of several tags meant all of them; write such a style with brackets now.)

A built-in style is an entry under the `streamsreflowing` namespace whose content is exactly the file the mod ships under
that name. A pack that adds new names under that namespace, or replaces one by name with different content, counts as
another pack.

Beside a river or ocean the **world** generated (vanilla and modded rivers, lakes, ponds and seas), the land wears its
own style unless that water's classic style says `"claims_banks": true`, in which case the land takes the water's style. This is for
a terrain mod that draws its own river banks. Streams and lakes of this mod never give their banks away.
