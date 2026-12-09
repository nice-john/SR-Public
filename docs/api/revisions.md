# Revision history

`Reflowing.REVISION` is 11. The revision grows by one whenever methods are added or a call opens to more callers. Methods
are only ever added, never changed or removed, so code compiled against an older revision keeps working on a newer core.
A method added in revision N exists when `ReflowingApi.revision()` is at least N; every such method is a Java `default`
method that names its own default for an older core.

| Revision | Added |
|---|---|
| 1 | The base surface: `Reflowing.api()`, `require` and `Need`, `waters` / `watersFor` / `current`, `Streams`, `StreamPlan`, `Plates`, `PlateRef`, `LakeRef`, `SinkPoint`, `Heights`, `ChannelShape`, `Hooks`, `FlowLayers`, `Platform`, `Planners`, `Companion`, `Diagnostics`, the settings screen (`Settings`, `SettingsTab`, `SettingsRow`) and `densityFunctionTypes()` |
| 2 | `Plates.whenBuilt`; `Companion.rawGroundScope`, `rawGround`, `finishedGroundReady`, `whenFinishedGround` |
| 3 | `Companion.largeDetailScope`, `largeDetailGround`, `largeDetailReady`, `whenLargeDetail`; `rawGround` reads across the core's ground pool |
| 4 | `Streams.resurgencesPlanned` |
| 5 | `Companion.requestFinishedGround`, `Companion.finishedGroundMissing` |
| 6 | `Streams.plungePoolsIn` and `PlungePool` |
| 7 | `PlungePool.hasDryDoorway`, `dryDoorwayX/Y/Z`, `dryPathX/Z` |
| 8 | `PlungePool.hasWetDoor`; an alcove keeps its rock around the dry doorway |
| 9 | `Streams.greatLakeSurfaceAt` and `Streams.GREAT_LAKE_UNKNOWN` |
| 10 | The access model loosened: a signed jar was no longer needed for the calls that were then opened |
| 11 | The access model as it stands: plan reads are open to every mod; distant-view calls and anything that changes what generates need a signed jar (see [Signed-only calls](signed-only.md)) |

Defaults on an older core, for the calls you may meet:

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
