# Revision history

`Reflowing.REVISION` is 13. The revision grows by one in two cases: when the API adds methods, and when a call opens to more callers. The API only adds methods. It never changes or removes them. So code that you compiled against an older revision keeps working on a newer core.
A method added in revision N exists when `ReflowingApi.revision()` is at least N. Each such method is a Java `default` method. It names its own default for an older core.

| Revision | Added |
|---|---|
| 1 | The base surface: `Reflowing.api()`, `require` and `Need`, `waters` / `watersFor` / `current`, `Streams`, `StreamPlan`, `Plates`, `PlateRef`, `LakeRef`, `SinkPoint`, `Heights`, `ChannelShape`, `Hooks`, `FlowLayers`, `Platform`, `Planners`, `Companion`, `Diagnostics`, the settings screen (`Settings`, `SettingsTab`, `SettingsRow`) and `densityFunctionTypes()` |
| 2 | `Plates.whenBuilt`; `Companion.rawGroundScope`, `rawGround`, `finishedGroundReady`, `whenFinishedGround` |
| 3 | `Companion.largeDetailScope`, `largeDetailGround`, `largeDetailReady`, `whenLargeDetail`; `rawGround` reads across the ground pool of the core |
| 4 | `Streams.resurgencesPlanned` |
| 5 | `Companion.requestFinishedGround`, `Companion.finishedGroundMissing` |
| 6 | `Streams.plungePoolsIn` and `PlungePool` |
| 7 | `PlungePool.hasDryDoorway`, `dryDoorwayX/Y/Z`, `dryPathX/Z` |
| 8 | `PlungePool.hasWetDoor`; an alcove keeps its rock around the dry doorway |
| 9 | `Streams.greatLakeSurfaceAt` and `Streams.GREAT_LAKE_UNKNOWN` |
| 10 | The access model became looser: the calls that were then opened no longer needed a signed jar |
| 11 | The access model as it is now: plan reads are open to every mod; distant-view calls and any call that changes what generates need a signed jar (read [Signed-only calls](signed-only.md)) |
| 12 | `Hooks.heightSource` and `HeightSource`: a partner's ground heights for the overworld (signed only; read [HeightSource](spi.md#heightsource)) |
| 13 | `Companion.carvedGroundReady`, `whenCarvedGround`, `requestCarvedGround`, `carvedGroundMissing`, `carvedGround`, `carvedSurface` and the `CARVED_` constants: the ground after the carve, without a generated chunk (signed only; read [Carved ground](heights.md#carved-ground-revision-13)) |

These are the defaults on an older core for the calls that you can meet:

| Call | Default on an older core |
|---|---|
| `Plates.whenBuilt` | `null` |
| `Companion.rawGroundScope`, `largeDetailScope` | run the `fill` as usual and answer `false` |
| `Companion.rawGround`, `largeDetailGround`, `finishedGroundReady`, `largeDetailReady` | `false` |
| `Companion.whenFinishedGround`, `whenLargeDetail`, `requestFinishedGround`, `finishedGroundMissing` | `null` |
| `Streams.resurgencesPlanned` | `false` |
| `Streams.plungePoolsIn` | empty list |
| `PlungePool.hasDryDoorway` | `false` |
| `PlungePool.hasWetDoor` | `true` |
| `Streams.greatLakeSurfaceAt` | `GREAT_LAKE_UNKNOWN` |
| `Hooks.heightSource` | does nothing |
| `Companion.carvedGroundReady`, `carvedGround`, `carvedSurface` | `false` |
| `Companion.whenCarvedGround`, `requestCarvedGround`, `carvedGroundMissing` | `null` |
