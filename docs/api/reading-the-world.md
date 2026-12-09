# Reading streams, lakes and plates

All of this is open to every mod. It needs `Need.NETWORKS` to have been declared by someone (Streams Reflowing declares
it itself; see [Getting started](getting-started.md)). Without a plan every call here answers "none".

Get the level's planner first:

```java
Waters w = Reflowing.api().watersFor(level);   // WorldGenLevel, in world generation
if (w == null) return;                          // nothing declared a need
Streams streams = w.streams();
Plates plates = w.plates();
```

## Plates

The planner works in **plates** (watersheds): each plate's streams are planned as one piece, and whatever a chunk needs
from the plate it lies in is built before that chunk. A plate is named by its lattice cell, `PlateRef.cx()` and `cz()`.

| Call | Answers |
|---|---|
| `plates.atBlock(x, z)` | the plate owning a block column |
| `plates.atPoint(x, z)` | the plate owning a point (doubles, no half-block shift) |
| `plates.ref(cx, cz)` | a reference for lattice cell (cx, cz) |
| `plates.touchingBox(minX, minZ, maxX, maxZ)` | every plate whose streams can reach the box |
| `plates.near(x, z, radius)` | the plates a per-column query near a point may consult |
| `plates.ready(array)` | true when every plate in the array is built |
| `plates.whenReady(array)` | requests the plates not yet built; future completes when all are |
| `plates.whenBuilt(array)` | like `whenReady` but never requests a build (revision 2; `null` on an older core) |
| `plates.seedX(p)`, `plates.seedZ(p)` | world x / z of the plate's seed (its centre) |
| `plates.borderDistance(x, z)` | blocks to the nearest border of the plate owning the point |

Returned arrays belong to you. A `PlateRef` has value equality and works as a map key.

A typical pattern is to wait for the plates around a chunk before reading plans there:

```java
PlateRef[] around = plates.touchingBox(minX, minZ, maxX, maxZ);
if (!plates.ready(around)) {
    plates.whenReady(around).thenRun(() -> schedule(chunk));   // runs on the thread that finished the build
    return;
}
```

`whenReady` completes on the thread that finishes the build, so hand real work to your own executor. In a heights-only
install `whenReady` returns an already-failed future (`IllegalStateException`) so no wait can ever start a build.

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
| `inCorridor()` | the column lies in the stream's bank corridor |
| `waterSurfaceY()` | block Y of the water surface |
| `bedY()` | block Y of the solid channel floor |
| `flowDirX()`, `flowDirZ()` | downstream direction |
| `distance()` | distance from the channel centreline, blocks |
| `width()` | channel half-width at the nearest point, blocks |
| `terminal()` | the nearest segment is a stream's outflow |
| `source()` | the nearest segment is a stream's source |

Two ways to ask:

- `streams.planAt(x, z)`: the nearest stream across every plate that may reach the column. It **builds a missing plate
  inline on the calling thread**, so call it only where the plates around the column are ready (chunk generation from
  the features step on).
- `streams.planWithin(plate, x, z)`: the plan from one plate's network only. It never builds anything: it returns the
  none plan if that plate is not built. The flow direction is the plain channel tangent.

`streams.inset(width)` tells you how many blocks below its grade a channel of that half-width sets its water surface.

### Large rivers

`streams.largeRiverAt(x, z)` is true when the plan at the column belongs to a large river rather than a small stream.
This call is signed-only until Rivers Reflowing is released; see [Signed-only calls](signed-only.md). Draw exactly what
was carved: large-river columns when `api.largeRiversPresent()`, stream columns when `api.streamsCarved()`.

## Lakes

```java
int surface = streams.lakeSurfaceAt(x, z);        // Streams.NO_LAKE when no lake covers the column
LakeRef lake = streams.lakeAt(plate, x, z);       // or lakeAt(PlateRef[] among, x, z); null if none
if (lake != null) {
    int level = lake.level();                     // block Y of the water surface
}
```

- `lakeAt` returns the lowest-surface lake among the given plates that covers the column. Plates that are not built are
  skipped, and nothing is built.
- `lakeSurfaceAt` consults the owner plate and its near neighbours, which are **built inline when missing**.
- `greatLakeSurfaceAt(x, z)` (revision 9) is a passive read of great lakes only. It returns the surface Y, `NO_LAKE`, or
  `Streams.GREAT_LAKE_UNKNOWN` while a plate that could hold one is not resident, so ask again later. It is part of the
  large-river family of calls and answers "no lake" for unsigned callers until Rivers Reflowing is released.

## Sinks and underground water

A stream that finds no outlet can be kept by a dead-end resolver (a signed-only hook) and ends at a **sink**.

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
| `x()`, `z()`, `y()` | the channel's last point; `y` is the grade (water sits `inset` below it) |
| `width()` | channel half-width there |
| `acc()` | drainage accumulation there, in grid cells |
| `chainLength()` | length of the surface course in blocks (0 inside a resurgence resolver) |
| `resurgence()` | where the water comes back to the surface, or `null` |

A `ResurgencePoint` has `x()`, `z()`, `y()` and `route()`, the way underground as consecutive triples of world x, world z
and the highest the water may stand there (empty when none was recorded; do not modify it).

`streams.directionNear(plate, x, z, radius, out)` writes the unit downstream vector of the nearest segment of a plate into
`out[0]` (x) and `out[1]` (z), and returns `false`, leaving `out` untouched, when no segment is in reach. It builds the
plate inline if needed.

## Plunge pools (revision 6 and later)

```java
for (PlungePool pool : streams.plungePoolsIn(chunkX, chunkZ)) { ... }
```

`plungePoolsIn` returns the large plunge pools centred in a chunk: a fall of 10 blocks or more, or a large river's fall of
6 or more, where the plan gives a real basin. The answer is decided from the plan alone, so it can be asked before or
during the carve from any chunk, and every caller gets the same pools. It is empty when waterfall pools are switched off,
or on an older core.

A `PlungePool` describes the pool and the alcove planned behind the fall:

| Method | Meaning |
|---|---|
| `x()`, `z()` | pool centre |
| `waterY()`, `floorY()` | water surface; deepest floor the pool may have |
| `drop()` | the fall's height in blocks |
| `backX()`, `backZ()` | unit direction from the pool back behind the fall (upstream) |
| `river()` | the fall belongs to a large river |
| `plan()` | the `StreamPlan` at the centre |
| `seed()` | a stable seed, the same in every chunk and session |
| `hasAlcove()`, `alcoveMinX()` .. `alcoveMaxZ()` | the planned alcove box, inclusive |
| `doorX()`, `doorY()`, `doorZ()` | the rock at the foot of the fall where a wet passage may join the pool |
| `protects(x, y, z)` | true for a block the core owns and you must leave as it is |
| `hasDryDoorway()` (7) | a 1-wide, 2-high place behind the falling water where a dry passage may start |
| `dryDoorwayX()`, `dryDoorwayY()`, `dryDoorwayZ()`, `dryPathX()`, `dryPathZ()` (7) | where that doorway and its path cell are |
| `hasWetDoor()` (8) | false where the fall faces the grid's corner and the pool touches the door only at an edge: no wet passage there |

What a mod that adds passages here may do: cut only blocks of its own chunk, never a block for which `protects` is true,
and never a block that would open the pool, the alcove or the channel to air or to a cave. Leave the falling water, the
lip, the rock over the opening and the block under the doorway's floor.

## Channel shape

`w.shape()` is the configured stream shape of the planner, for a mod that continues a stream somewhere else (a cave
mouth, say): `maxWidth()`, `bankWidth()`, `bankSlope()`, `streamDepth()`, the geometry dials `widthSlope()`,
`widthClimate()`, `widthVariation()`, `channelBars()`, the functions `braidFloor(depth)` and `expectedBarShare(emerge)`,
and the constants `sectionParabola()`, `sectionFlat()`, `barBandShare()`. Each has a one-line description in its Javadoc.

## Platform answers

`api.platform()` has two answers that differ per loader:

```java
double humidity = api.platform().biomeWetness(biomeHolder);          // 0 arid .. 1 humid (1 if the loader cannot read it)
BlockState water = api.platform().streamWater(dir8);                 // the block state streams are filled with
```

`dir8` is one of 8 compass directions, 0 = +X, counter-clockwise by 45 degrees. It is vanilla water where the custom
stream fluid is off.
