# Reading streams, lakes and plates

Every mod can use all of this. Someone must have declared `Need.NETWORKS` first. Streams Reflowing declares it itself (read [Getting started](getting-started.md)). Without a plan, every call here answers "none".

Get the planner of the level first:

```java
Waters w = Reflowing.api().watersFor(level);   // WorldGenLevel, in world generation
if (w == null) return;                          // nothing declared a need
Streams streams = w.streams();
Plates plates = w.plates();
```

## Plates

The planner works in **plates** (watersheds). It plans the streams of each plate as one piece. Before the core builds a chunk, it builds what the chunk needs from the plate that holds the chunk. The lattice cell names a plate: `PlateRef.cx()` and `cz()`.

| Call | Answers |
|---|---|
| `plates.atBlock(x, z)` | the plate that owns a block column |
| `plates.atPoint(x, z)` | the plate that owns a point (doubles, no half-block shift) |
| `plates.ref(cx, cz)` | a reference for lattice cell (cx, cz) |
| `plates.touchingBox(minX, minZ, maxX, maxZ)` | every plate whose streams can reach the box |
| `plates.near(x, z, radius)` | the plates that a per-column query near a point can consult |
| `plates.ready(array)` | true when every plate in the array is built |
| `plates.whenReady(array)` | requests the plates that are not yet built; the future completes when all are built |
| `plates.whenBuilt(array)` | like `whenReady` but never requests a build (revision 2; `null` on an older core) |
| `plates.seedX(p)`, `plates.seedZ(p)` | world x / z of the seed of the plate (its centre) |
| `plates.borderDistance(x, z)` | blocks to the nearest border of the plate that owns the point |

The arrays that the calls return belong to you. A `PlateRef` has value equality. You can use it as a map key.

A typical pattern is to wait for the plates around a chunk, and then read the plans there:

```java
PlateRef[] around = plates.touchingBox(minX, minZ, maxX, maxZ);
if (!plates.ready(around)) {
    plates.whenReady(around).thenRun(() -> schedule(chunk));   // runs on the thread that finished the build
    return;
}
```

`whenReady` completes on the thread that finishes the build. Hand real work to your own executor. In a heights-only install, `whenReady` returns an already-failed future (`IllegalStateException`). So no wait can start a build.

## Stream plans

A `StreamPlan` says what the carve does at one column.

```java
StreamPlan p = streams.planAt(x, z);
if (!p.none() && p.inChannel()) {
    int surface = p.waterSurfaceY();   // already inset below the grade
    int bed = p.bedY();                // top of the solid channel floor
    double fx = p.flowDirX(), fz = p.flowDirZ();   // downstream, unit vector
}
```

| `StreamPlan` method | Meaning |
|---|---|
| `none()` | no stream reaches this column (every other answer is a neutral placeholder) |
| `inChannel()` | the column holds water |
| `inCorridor()` | the column is in the bank corridor of the stream |
| `waterSurfaceY()` | block Y of the water surface |
| `bedY()` | block Y of the solid channel floor |
| `flowDirX()`, `flowDirZ()` | downstream direction |
| `distance()` | distance from the channel centreline, blocks |
| `width()` | channel half-width at the nearest point, blocks |
| `terminal()` | the nearest segment is the outflow of a stream |
| `source()` | the nearest segment is the source of a stream |

You can ask in two ways:

- `streams.planAt(x, z)` gives the nearest stream across every plate that can reach the column. It **builds a missing plate inline on the calling thread**. Call it only where the plates around the column are ready (chunk generation from the features step on).
- `streams.planWithin(plate, x, z)` gives the plan from the network of one plate only. It never builds anything. If that plate is not built, it returns the none plan. The flow direction is the plain channel tangent.

`streams.inset(width)` tells you how many blocks below its grade a channel of that half-width sets its water surface.

### Large rivers

`streams.largeRiverAt(x, z)` is true when the plan at the column belongs to a large river, not a small stream. This call is signed-only until Rivers Reflowing is released. Read [Signed-only calls](signed-only.md). Draw exactly what the core carved:

- Draw large-river columns when `api.largeRiversPresent()`.
- Draw stream columns when `api.streamsCarved()`.

## Lakes

```java
int surface = streams.lakeSurfaceAt(x, z);        // Streams.NO_LAKE when no lake covers the column
LakeRef lake = streams.lakeAt(plate, x, z);       // or lakeAt(PlateRef[] among, x, z); null if none
if (lake != null) {
    int level = lake.level();                     // block Y of the water surface
}
```

- `lakeAt` returns the lake with the lowest surface among the given plates that covers the column. It skips plates that are not built. It builds nothing.
- `lakeSurfaceAt` consults the owner plate and its near neighbours. It **builds missing plates inline**.
- `greatLakeSurfaceAt(x, z)` (revision 9) is a passive read of great lakes only. It returns the surface Y, `NO_LAKE`, or `Streams.GREAT_LAKE_UNKNOWN`. It returns `GREAT_LAKE_UNKNOWN` while a plate that can hold a great lake is not resident. In that case, ask again later. This call is part of the large-river family of calls. Until Rivers Reflowing is released, it answers "no lake" for unsigned callers.

## Sinks and underground water

A stream can find no outlet. A dead-end resolver (a signed-only hook) can keep such a stream. The stream then ends at a **sink**.

```java
for (SinkPoint s : streams.sinksNear(x, z, 128)) {      // built plates only, never builds
    double sx = s.x(), sz = s.z(), grade = s.y();
    double halfWidth = s.width();
    ResurgencePoint back = s.resurgence();               // null: the water stays underground
}
List<SinkPoint> all = streams.sinksOf(plate);            // builds the plate (blocking)
boolean asked = streams.resurgencesPlanned(plate);       // revision 4
```

| `SinkPoint` | Meaning |
|---|---|
| `x()`, `z()`, `y()` | the last point of the channel; `y` is the grade (water sits `inset` below it) |
| `width()` | channel half-width there |
| `acc()` | drainage accumulation there, in grid cells |
| `chainLength()` | length of the surface course in blocks (0 inside a resurgence resolver) |
| `resurgence()` | where the water comes back to the surface, or `null` |

A `ResurgencePoint` has `x()`, `z()`, `y()` and `route()`. `route()` is the way underground. It is a list of consecutive triples: world x, world z, and the highest level that the water can reach there. It is empty when the core recorded no route. Do not modify it.

`streams.directionNear(plate, x, z, radius, out)` writes the unit downstream vector of the nearest segment of a plate into `out[0]` (x) and `out[1]` (z). When no segment is in reach, it returns `false` and leaves `out` untouched. It builds the plate inline if needed.

## Plunge pools (revision 6 and later)

```java
for (PlungePool pool : streams.plungePoolsIn(chunkX, chunkZ)) { ... }
```

`plungePoolsIn` returns the large plunge pools that are centred in a chunk. A large plunge pool is the pool under a fall of 10 blocks or more. It is also the pool under a large-river fall of 6 blocks or more. In both cases, the plan must give a real basin. The core decides the answer from the plan alone. So you can ask before or during the carve, from any chunk, and every caller gets the same pools. The answer is empty when waterfall pools are switched off, or on an older core.

A `PlungePool` describes the pool and the alcove that the core plans behind the fall:

| Method | Meaning |
|---|---|
| `x()`, `z()` | pool centre |
| `waterY()`, `floorY()` | water surface; deepest floor that the pool can have |
| `drop()` | the height of the fall in blocks |
| `backX()`, `backZ()` | unit direction from the pool back behind the fall (upstream) |
| `river()` | the fall belongs to a large river |
| `plan()` | the `StreamPlan` at the centre |
| `seed()` | a stable seed, the same in every chunk and session |
| `hasAlcove()`, `alcoveMinX()` .. `alcoveMaxZ()` | the planned alcove box, inclusive |
| `doorX()`, `doorY()`, `doorZ()` | the rock at the foot of the fall where a wet passage can join the pool |
| `protects(x, y, z)` | true for a block that the core owns and that you must leave as it is |
| `hasDryDoorway()` (7) | a 1-wide, 2-high place behind the falling water where a dry passage can start |
| `dryDoorwayX()`, `dryDoorwayY()`, `dryDoorwayZ()`, `dryPathX()`, `dryPathZ()` (7) | where that doorway and its path cell are |
| `hasWetDoor()` (8) | false where the fall faces the corner of the grid and the pool touches the door only at an edge: no wet passage there |

A mod that adds passages here must follow these rules:

- Cut only blocks of your own chunk.
- Never cut a block for which `protects` is true.
- Never cut a block that would open the pool, the alcove or the channel to air or to a cave.
- Leave the falling water, the lip, the rock over the opening and the block under the floor of the doorway.

## Channel shape

`w.shape()` is the configured stream shape of the planner. Use it in a mod that continues a stream somewhere else (for example a cave mouth). It has these members:

- `maxWidth()`, `bankWidth()`, `bankSlope()`, `streamDepth()`
- the geometry dials `widthSlope()`, `widthClimate()`, `widthVariation()`, `channelBars()`
- the functions `braidFloor(depth)` and `expectedBarShare(emerge)`
- the constants `sectionParabola()`, `sectionFlat()`, `barBandShare()`

Each member has a one-line description in its Javadoc.

## Platform answers

`api.platform()` has two answers that differ for each loader:

```java
double humidity = api.platform().biomeWetness(biomeHolder);          // 0 arid .. 1 humid (1 if the loader cannot read it)
BlockState water = api.platform().streamWater(dir8);                 // the block state streams are filled with
```

`dir8` is one of 8 compass directions: 0 = +X, counter-clockwise in steps of 45 degrees. The answer is vanilla water where the custom stream fluid is off.
