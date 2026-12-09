# Threading rules

Everything in the API is safe from world-generation threads, and `Reflowing.api()` is safe from any thread. What differs
is whether a call can **block** or **build**.

## Calls that may build a plate inline (block the calling thread)

These build a missing plate on the thread that asks, and wait for the build. Use them only where the chunk step you are in
already waited for its plates (chunk generation from the features step on), or after `plates().ready(...)` said so.

- `Streams.planAt`
- `Streams.lakeSurfaceAt`
- `Streams.sinksOf`
- `Streams.resurgencesPlanned`
- `Streams.directionNear`
- `Streams.plungePoolsIn`
- `Streams.largeRiverAt`

## Calls that never build

- `Streams.planWithin` (returns the none plan if the plate is not built)
- `Streams.lakeAt` (skips plates not built)
- `Streams.sinksNear` (built plates only)
- `Streams.greatLakeSurfaceAt` (passive; may say `GREAT_LAKE_UNKNOWN`)
- every `Heights` call (`ground` never waits on a plate build)
- `Plates.ready`, `Plates.whenBuilt`, all the geometry calls

`Plates.whenReady` requests the plates it is asked about and returns a future. `Plates.whenBuilt` does the same wait
without making the request.

## Futures complete on the core's thread

`whenReady` and `whenBuilt` complete on the thread that finishes the build. Do not do real work inside the completion
callback; hand it to your own executor. A plate nobody ever builds leaves a `whenBuilt` future pending: simply drop the
future when you stop caring.

## Resolvers and producers run on the core's threads

`DeadEndResolver` and `ResurgenceResolver` are called from plate-build worker threads, several at once. They must be pure
functions of their arguments (networks rebuild identically), and `Terrain` must be thread-safe. `FlowLayerProducer` runs on
the grid-build worker and must be deterministic and cheap. `FootprintVeto` must be pure and cheap, and must not build a
plate or load a chunk.

## Where to call from

| Call | Where |
|---|---|
| `Reflowing.api()`, `revision()`, `require(...)`, hook registration, `settings()` | mod construction or initializer, before any world loads |
| `waters(ServerLevel)` | anywhere, even an event callback (it never creates) |
| `watersFor(WorldGenLevel)`, `current()` | world generation (the first `watersFor` creates the planner and reads the terrain) |
| `Streams.*` that can build | chunk generation, features step or later |

## Views are shared

A `Waters`, `StreamPlan`, `PlateRef` and the like are views of the engine's own objects, shared across threads. They are
read-only; never modify a returned array or list.
