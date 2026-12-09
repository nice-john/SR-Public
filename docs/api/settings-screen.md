# The shared settings screen

The Reflowing family has one settings screen, titled "Reflowing". On Fabric, open it with Mod Menu. On NeoForge and Forge, use the Config button in the mod list. The tabs are organised by what a player looks for, not by which jar holds the code. A mod in its own jar adds its settings to the screen with `ReflowingApi.settings()`. This part of the API is open to every mod.

```java
ReflowingApi api = Reflowing.api();
Settings settings = api.settings();
```

## The rules

- **Data only.** `SettingsTab` and `SettingsRow` hold ids, language keys, and your getter and setter. They do not touch client classes. Register from your common entrypoint, on either side, including a dedicated server.
- **You keep the value.** The screen reads the value with your getter when it opens. The screen calls your setter on the client thread, a moment after each change and when the screen closes. Save the value to your own file in the setter. Values pass as text: `"true"` or `"false"`, a number, the value of a choice, or the text.
- **Where it goes.** `tab(...)` takes a shared tab id from `Settings`, or a tab that you registered.
  - Put a setting that two or more mods use on a shared tab. List those mods in `appliesTo(...)`. When two or more of those mods are installed, the screen names them.
  - Register a tab of your own only for settings that do nothing without your mod.
- **Shown while loaded.** A row or tab with an `owner` shows only while that mod is loaded. A tab with no visible row is hidden.
- **Language.** `label`, `description`, `tooltip` and the `titleKey` of a tab are keys in YOUR language files. The value `v` of a choice reads `<labelKey>.v`. If a key is missing, the screen shows the key itself. Ship `en_us`.

## Shared tab ids

| Constant | Id | For |
|---|---|---|
| `Settings.WORLD` | `world` | how the core reads and plans the world: accuracy, watershed sizes, threads |
| `Settings.CARVING` | `carving` | what the core carves: streams, rivers, lakes |
| `Settings.BANKS` | `banks` | bank styles, rocks, logs, plants |
| `Settings.WATER` | `water` | waterfall sounds, spray, particles, currents, the look of the water |
| `Settings.CAVES` | `caves` | cave-only settings |
| `Settings.HORIZONS` | `horizons` | distant-view (LOD) only settings |
| `Settings.EROSION` | `erosion` | erosion-only settings |
| `Settings.MODS` | `mods` | compatibility with other mods |
| `Settings.OTHER` | `other` | everything else (the default for a row) |

A tab that you register yourself takes an order number. The tabs of the family have these order numbers:

- 100 (World), 200, 300
- 400 (Water and effects)
- 500 (Caves), 600 (Horizons), 700 (Erosion)
- 900 (Mods), 1000 (Other)

## Rows

Make a row with `toggle`, `choice`, `slider` or `text`. Then chain calls that say how it reads:

| Chained call | Meaning |
|---|---|
| `tab(id)` | the tab that the row goes on (default `Settings.OTHER`) |
| `label(key)` | language key of its name (default: the key of the row) |
| `description(key)` | language key of the one line under the name |
| `tooltip(key)` | language key of the longer text on hover (default: the description) |
| `badges(...)` | `NEW_WORLDS` (a world keeps what it was made with), `RESTART` (read at start), `WORLD_LOAD` (read when a world loads). Mark only what is true. |
| `appliesTo(modIds...)` | the family mods that use this setting |
| `side(...)` | `SERVER` (default; shown locked on the server of someone else), `CLIENT` (the game of each player; stays editable), `WORLD` (decided one time for each world; locked on the server of someone else and marked new-worlds-only) |
| `owner(modId)` | the mod that registers it: the row shows only while that mod is loaded |
| `order(n)` | position among the rows of its tab, lower first; the rows of the family are 0..999 (default 1000) |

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

A `slider` needs `min < max` and a step above 0. A `choice` needs at least one value. If these conditions are not true, the factory throws `IllegalArgumentException`.
