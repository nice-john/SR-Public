# Signed-only calls

**Every mod can read.** Any mod can read these items:

- stream plans, lakes, sinks, plunge pools and plates
- `Heights` (with `ground` answering through the game's own read)
- `ChannelShape` and `Platform`
- the settings tabs and rows

A small set of calls is limited to jars that the Reflowing family or a verified collaborator signed. These calls serve distant views, or they change what generates. Everything else in the API works in the same way for everyone.

## What needs a signed jar

| Call | What an unsigned caller gets instead |
|---|---|
| **`Companion`**: every method (fast heights, held-copy heights, raw and finished ground scopes, structure questions) | the refusal value of each method, below |
| **`Heights.ground`**: the accelerated mechanism and shared memo | a correct answer from the game's own read, on the calling thread (exact, slower) |
| **`Hooks.deadEnds`**, **`Hooks.resurgence`**, **`Hooks.footprintVeto`**, **`Hooks.continents`** | the core ignores the registration and logs one warning line that names your class |
| **`FlowLayers.register`** | the core ignores the registration and logs one warning line that names your class |
| **`Planners.create`** | throws `IllegalStateException` |
| **Declaring `Need.NETWORKS`** | counts as `Need.HEIGHTS`: you read the network that the modules of the family plan and carve, never a network planned only as data for you |
| **The large-river calls**, until Rivers Reflowing is released: `largeRiversPresent()`, `Streams.largeRiverAt`, `Streams.greatLakeSurfaceAt`, and the great-lake half of `Streams.lakeSurfaceAt` | `largeRiversPresent()` and `largeRiverAt` answer `false`; `greatLakeSurfaceAt` and the great-lake half of `lakeSurfaceAt` answer "no lake" |

`Hooks.continents` is signed-only today. The plan is to open it to every mod once Rivers Reflowing is released.

### Companion refusal values

| Method | Unsigned caller gets |
|---|---|
| `accepted()` | `false` |
| `heightsForStreams`, `heightsExact`, `terrainModColumns`, `helperHeights` | `false`, output arrays untouched or partly written |
| `helperWorld(player)`, `helperWorld()` | `0` |
| `planned(level, chunkX, chunkZ)` | `false` |
| `lodScope(layout)` | the layout simply runs as usual |
| `rawGroundScope(fill)`, `largeDetailScope(fill)` | `fill` runs as usual and the call answers `false` |
| `rawGround`, `largeDetailGround`, `finishedGroundReady`, `largeDetailReady` | `false` |
| `whenFinishedGround`, `whenLargeDetail`, `requestFinishedGround`, `finishedGroundMissing` | `null` |
| `planningSpacing(level)` | `-1` |

## Telling a refusal from an empty answer

A refusal can look the same as "nothing to report". Ask first:

```java
if (Reflowing.api().companion().accepted()) {
    // this class's jar is signed: companion calls and the fast ground read are live
} else {
    // fall back: Heights.ground still works, through the game's own read
}
```

`Companion.accepted()` reports if the family or a verified collaborator signed the **jar of the calling class**. It also answers for `Heights.ground`. When it is `false`, `ground` uses the game's own read.

When the core ignores a hook or a flow-layer registration, it writes one warning line to the log. The line names the calling class. So a refusal is never silent.

## Signed-only is a property of the jar, not of the call site

Your code does not change between a signed build and an unsigned build. Write the calls as this guide documents them. The core answers according to the jar that the calling class came from. Write your mod so that it keeps working on the refusal values:

- For a hook or a producer, the refusal means "no effect".
- For heights, the refusal means the slower correct path.

## Becoming a verified collaborator

If your mod needs one of these calls, open an issue in this repository. Say what you are building. The developer will contact you about the verification of your jar.
