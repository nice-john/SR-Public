# Threading rules

Every call in the API is safe from world-generation threads. `Reflowing.api()` is safe from any thread. Calls differ in one way: a call can **block** or **build**.

## Calls that can build a plate inline (block the calling thread)

These calls build a missing plate on the thread that asks. They wait for the build. Use them only in these two cases:

- The chunk step that you are in already waited for its plates (chunk generation from the features step on).
- `plates().ready(...)` said that the plates are ready.

The calls are:

- `Streams.planAt`
- `Streams.lakeSurfaceAt`
- `Streams.sinksOf`
- `Streams.resurgencesPlanned`
- `Streams.directionNear`
- `Streams.plungePoolsIn`
- `Streams.largeRiverAt`

## Calls that never build

- `Streams.planWithin` (returns the none plan if the plate is not built)
- `Streams.lakeAt` (skips plates that are not built)
- `Streams.sinksNear` (built plates only)
- `Streams.greatLakeSurfaceAt` (passive; can say `GREAT_LAKE_UNKNOWN`)
- every `Heights` call (`ground` never waits for a plate build)
- `Plates.ready`, `Plates.whenBuilt`, all the geometry calls

`Plates.whenReady` requests the plates that you ask about, and it returns a future. `Plates.whenBuilt` does the same wait but does not make the request.

## Futures complete on the thread of the core

`whenReady` and `whenBuilt` complete on the thread that finishes the build. Do not do real work in the completion callback. Hand the work to your own executor. If nobody ever builds a plate, a `whenBuilt` future stays pending. When you no longer need the future, drop it.

## Resolvers and producers run on the threads of the core

The core calls `DeadEndResolver` and `ResurgenceResolver` from plate-build worker threads. Several calls can run at the same time. These rules apply:

- A resolver must be a pure function of its arguments, because networks rebuild identically.
- `Terrain` must be thread-safe.
- `FlowLayerProducer` runs on the grid-build worker. It must be deterministic and cheap.
- `FootprintVeto` must be pure and cheap. It must not build a plate. It must not load a chunk.

## Where to call from

| Call | Where |
|---|---|
| `Reflowing.api()`, `revision()`, `require(...)`, hook registration, `settings()` | mod construction or initializer, before any world loads |
| `waters(ServerLevel)` | anywhere, even an event callback (it never creates) |
| `watersFor(WorldGenLevel)`, `current()` | world generation (the first `watersFor` creates the planner and reads the terrain) |
| `Streams.*` that can build | chunk generation, features step or later |

## Views are shared

A `Waters`, a `StreamPlan`, a `PlateRef` and similar objects are views of objects in the engine. The threads share them. They are read-only. Do not modify a returned array or list.
