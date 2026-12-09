# Signed-only calls

**Reading is open to every mod.** Anyone may read stream plans, lakes, sinks, plunge pools, plates, `Heights` (with
`ground` answering through the game's own read), `ChannelShape`, `Platform`, and the settings tabs and rows.

A small set of calls, the ones that serve distant views and the ones that change what generates, are limited to jars
signed by the Reflowing family or by a verified collaborator. Everything else in the API works the same for everyone.

## What needs a signed jar

| Call | What an unsigned caller gets instead |
|---|---|
| **`Companion`**: every method (fast heights, held-copy heights, raw and finished ground scopes, structure questions) | each method's refusal value, below |
| **`Heights.ground`**: the accelerated mechanism and shared memo | a correct answer from the game's own read, on the calling thread (exact, slower) |
| **`Hooks.deadEnds`**, **`Hooks.resurgence`**, **`Hooks.footprintVeto`**, **`Hooks.continents`** | the registration is ignored; one warning line naming your class is logged |
| **`FlowLayers.register`** | the registration is ignored; one warning line naming your class is logged |
| **`Planners.create`** | throws `IllegalStateException` |
| **Declaring `Need.NETWORKS`** | counts as `Need.HEIGHTS`: you read the network the family's modules plan and carve, never one planned only as data for you |
| **The large-river calls**, until Rivers Reflowing is released: `largeRiversPresent()`, `Streams.largeRiverAt`, `Streams.greatLakeSurfaceAt`, and the great-lake half of `Streams.lakeSurfaceAt` | `largeRiversPresent()` and `largeRiverAt` answer `false`; `greatLakeSurfaceAt` and the great-lake half of `lakeSurfaceAt` answer "no lake" |

`Hooks.continents` is signed-only today and is planned to open to every mod once Rivers Reflowing is released.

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

`Companion.accepted()` reports whether the **calling class's jar** is signed by the family or a verified collaborator. It
answers for `Heights.ground` too: when it is `false`, `ground` is on the game's own read.

An ignored hook or flow-layer registration writes one warning line to the log naming the calling class, so a refusal is
never silent.

## Signed-only is a property of the jar, not of the call site

Nothing in your code changes between a signed and an unsigned build. You write the calls as documented, and the core
answers according to the jar the calling class came from. Write your mod so it keeps working on the refusal values: for a
hook or a producer that is simply "no effect", for heights it is the slower correct path.

## Becoming a verified collaborator

If your mod needs one of these calls, open an issue in this repository and say what you are building. The developer
will get back to you about verifying your jar.
