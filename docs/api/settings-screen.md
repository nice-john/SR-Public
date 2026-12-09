# The shared settings screen

The Reflowing family has one settings screen, titled "Reflowing" (Mod Menu on Fabric, the mod list's Config button on
NeoForge and Forge). Its tabs are organised by what a player looks for, not by which jar holds the code. A mod in its own
jar adds its settings to it with `ReflowingApi.settings()`. This part of the API is open to every mod.

```java
ReflowingApi api = Reflowing.api();
Settings settings = api.settings();
```

## The rules

- **Data only.** `SettingsTab` and `SettingsRow` hold ids, language keys and your getter and setter. Nothing in them touches
  client classes, so register from your common entrypoint, on either side, including a dedicated server.
- **You keep the value.** The screen reads it with your getter when it opens, and calls your setter (on the client thread, a
  moment after each change and when the screen closes). Save to your own file in the setter. Values pass as text:
  `"true"` or `"false"`, a number, a choice's value, or the text.
- **Where it goes.** `tab(...)` takes a shared tab id from `Settings` or a tab you registered. Put a setting that two or
  more mods use on a shared tab and list those mods in `appliesTo(...)`: the screen names them when two or more are
  installed. Register a tab of your own only for settings that do nothing without your mod.
- **Shown while loaded.** A row or tab with an `owner` shows only while that mod is loaded. A tab with no visible row is hidden.
- **Language.** `label`, `description`, `tooltip` and a tab's `titleKey` are keys in YOUR language files. A choice's value
  `v` reads `<labelKey>.v`. A missing key shows the key itself, so ship `en_us`.

## Shared tab ids

| Constant | Id | For |
|---|---|---|
| `Settings.WORLD` | `world` | how the world is read and planned: accuracy, watershed sizes, threads |
| `Settings.CARVING` | `carving` | what gets carved: streams, rivers, lakes |
| `Settings.BANKS` | `banks` | bank styles, rocks, logs, plants |
| `Settings.WATER` | `water` | waterfall sounds, spray, particles, currents, the look of the water |
| `Settings.CAVES` | `caves` | cave-only settings |
| `Settings.HORIZONS` | `horizons` | distant-view (LOD) only settings |
| `Settings.EROSION` | `erosion` | erosion-only settings |
| `Settings.MODS` | `mods` | compatibility with other mods |
| `Settings.OTHER` | `other` | everything else (the default for a row) |

A tab you register yourself takes an order number: the family's own tabs are 100 (World), 200, 300, 400 (Water and
effects), 500 (Caves), 600 (Horizons), 700 (Erosion), 900 (Mods), 1000 (Other).

## Rows

Make a row with `toggle`, `choice`, `slider` or `text`, then chain how it reads:

| Chained call | Meaning |
|---|---|
| `tab(id)` | the tab it goes on (default `Settings.OTHER`) |
| `label(key)` | language key of its name (default: the row's key) |
| `description(key)` | language key of the one line under the name |
| `tooltip(key)` | language key of the longer text on hover (default: the description) |
| `badges(...)` | `NEW_WORLDS` (a world keeps what it was made with), `RESTART` (read at start), `WORLD_LOAD` (read when a world loads). Mark only what is true. |
| `appliesTo(modIds...)` | the family mods that use this setting |
| `side(...)` | `SERVER` (default; shown locked on someone else's server), `CLIENT` (each player's own game, stays editable), `WORLD` (decided once per world; locked on someone else's server and marked new-worlds-only) |
| `owner(modId)` | the mod that registers it: the row shows only while that mod is loaded |
| `order(n)` | position among the rows of its tab, lower first; the family's own rows are 0..999 (default 1000) |

A second tab with the same id replaces the first. A second row with the same key replaces the first.

## Example

```java
settings.tab(SettingsTab.of("lava", "lavareflowing.settings.tab", 650, "lavareflowing"));

settings.row(SettingsRow.toggle("lavaRivers", true, MyConfig::lavaRivers, MyConfig::setLavaRivers)
        .tab("lava").owner("lavareflowing")
        .label("lavareflowing.settings.lavaRivers")
        .description("lavareflowing.settings.lavaRivers.desc")
        .badges(SettingsRow.Badge.WORLD_LOAD));

settings.row(SettingsRow.choice("lavaGlow", "soft", List.of("off", "soft", "bright"),
                MyConfig::lavaGlow, MyConfig::setLavaGlow)
        .tab(Settings.WATER).owner("lavareflowing").side(SettingsRow.Side.CLIENT)
        .appliesTo("lavareflowing", "streamsreflowing")
        .label("lavareflowing.settings.lavaGlow")      // values read lavaGlow.off / .soft / .bright
        .description("lavareflowing.settings.lavaGlow.desc"));

settings.row(SettingsRow.slider("lavaSpeed", 1.0, 0.25, 4.0, 0.25, MyConfig::lavaSpeed, MyConfig::setLavaSpeed)
        .tab("lava").owner("lavareflowing").order(10)
        .label("lavareflowing.settings.lavaSpeed")
        .badges(SettingsRow.Badge.NEW_WORLDS));
```

A `slider` needs `min < max` and a step above 0, and a `choice` needs at least one value, or the factory throws
`IllegalArgumentException`.
