# Interfaces you implement (the spi package)

`dev.reflowing.api.v1.spi` holds the interfaces that your mod implements. Implement only these interfaces. The exception is `Terrain` from the main package, which you implement for your own planner. Never implement a view interface such as `StreamPlan` or `PlateRef`. `ApiProvider` belongs to the core alone.

Registering a resolver, a veto, continents or a flow producer is **signed-only**. From an unsigned jar, the core ignores the registration and writes one warning line to the log. The line names your class. Read [Signed-only calls](signed-only.md).

All hook registrations are "one of each per game". A new call replaces the previous one. `null` clears it. Register at mod construction, before any world loads.

## Terrain (main package)

```java
@FunctionalInterface
public interface Terrain {
    double height(int x, int z);                                  // surface height, standing fluid excluded
    default double surfaceHeight(int x, int z) { return height(x, z); }   // including standing fluid
    default boolean openAt(int x, int y, int z) { return y > height(x, z); }
}
```

`Terrain` is the ground that a planner works on. It must be a pure function of its arguments. It must be safe from several threads at the same time. Resolvers receive a `Terrain` so that they can probe the ground. An add-on that runs its own planner implements one.

## Wetness

```java
@FunctionalInterface
public interface Wetness {
    double wetness(int x, int y, int z);   // 0 arid (few or no streams) .. 1 humid (the full network)
}
```

`Wetness` says how readily streams form at a position, for a planner that you run yourself. It must be pure and thread-safe. To get "wet everywhere", pass `null` to `Planners.create`.

## DeadEndResolver

```java
@FunctionalInterface
public interface DeadEndResolver {
    boolean keep(SinkPoint candidate, Terrain terrain, long worldSeed);
}
```

The core asks this resolver about every stream that reaches no outlet, before it drops the stream. To keep the stream, return `true`. The stream keeps `candidate` as its sink. The core then carves it like any other stream, and it ends at a sink that the network records.

The resolver must be a pure function of its arguments, because networks rebuild identically. The core calls it from plate-build worker threads, and several calls can run at the same time. It applies to plates that are built after you register.

```java
Reflowing.api().hooks().deadEnds((sink, terrain, seed) ->
        sink.width() >= 1.5 && terrain.height((int) sink.x(), (int) sink.z()) > 70);
```

## ResurgenceResolver

```java
@FunctionalInterface
public interface ResurgenceResolver {
    double reach(SinkPoint dive, Terrain terrain, int seaLevel, long worldSeed);
}
```

The core asks how far, in blocks, the water of an underground stream can run before it comes back out. To keep the water underground, return 0 or less. The purity and threading rules are the same as for the dead-end resolver. It applies to plates that are built after you register.

## FootprintVeto

```java
@FunctionalInterface
public interface FootprintVeto {
    boolean blocks(ServerLevel level, Waters waters, int minX, int minY, int minZ, int maxX, int maxY, int maxZ);
}
```

With this interface, you decide if a structure can stand where it wants to stand. Use it for water that you put elsewhere (cave streams, cavern lakes). The core asks once for each candidate whose footprint it found clear. The plates around the candidate are already built. The box is in world coordinates. It is inclusive and already padded. Return `true` when your water meets the box. The veto must be pure and cheap. It must not build a plate. It must not load a chunk.

## HeightSource

```java
public interface HeightSource {
    String id();                                         // "modid:name", recorded in the world
    String version();                                    // recorded beside the id
    void ground(int[] xs, int[] zs, int[] out, int n);   // OCEAN_FLOOR_WG heights, a batch
}
```

With this interface, your mod supplies the ground heights of the overworld. For example, a distant-view mod can have a faster or more accurate ground reader. The core then plans streams and watersheds on your heights. It also answers `Heights.ground` from them, so all mods read the same ground.

Register the source at mod construction, before any world loads:

```java
Reflowing.api().hooks().heightSource(new MyGround());
```

This call is signed-only and was added in revision 12. Check `Reflowing.api().revision() >= 12` first. From an unsigned jar, the core ignores the registration and writes one warning line to the log.

**What `ground` must answer.** `out[i]` is the ground at `(xs[i], zs[i])`, for `i < n`. The ground has the meaning of the game's `getBaseHeight(OCEAN_FLOOR_WG)`: the top solid block plus one, or the sea floor under water.

- The same column must always get the same answer.
- The core calls `ground` from any thread, often from several threads at the same time. Batches have up to a few hundred columns.
- Answer from your own data or calculation. Do not load or generate a chunk. Do not wait for the server thread. Do not call the height reads of the Reflowing API.
- If a call throws, the core answers that batch with the game's own read and writes one warning line.

**The check.** The core uses your source only in a new world, and only when the source passes the check that every read mechanism of the core must pass. The core compares your heights with the game's own read on a sample of at least 4,096 columns and at least 4,096 land columns. The source passes when every column is in the safe band (at most 6 blocks below the game's number and at most 2 above it), or when at least 99% of the columns are in the band and no column is more than 3 blocks above. Columns where a cave breaks through the surface are set aside, as in the core's own check. The source must pass on all columns and on the land columns. When it fails, the core writes one log line with the numbers and reads as it does without your source.

**One source for each world.** When a new world is made with your source, the core records the `id` and the `version` in the world. When the world loads again:

- If the same source is installed at the same version, the core uses it again. It does not check it again.
- If the source is missing, or has a different version, the core writes a warning. In single player, the player also sees the warning in chat. The core then reads with the read that it recorded as the fallback when the world was made. Plates that are already built do not change.

A world that was made without your source never switches to it. Change `version()` whenever your heights can change. Keep it the same otherwise.

**What does not use your source.** Other dimensions. The large rivers and the raw-ground and large-detail scopes of `Companion` (they keep the game's read). The stream planner when the large rivers are part of the terrain (it then reads the terrain without them). A player's machine that helps the server build plates does not help in a world that reads a source.

`/streams api` shows the ground source of the session: the id and version of the source, or `core`.

## FlowLayerProducer

```java
@FunctionalInterface
public interface FlowLayerProducer {
    List<FlowLayer> layers(ServerLevel level, Waters waters, int chunkX, int chunkZ);
}
```

A producer supplies extra current for a chunk (for example cave streams under the surface). The core calls it on the grid-build worker, when all the plates that the chunk depends on are ready. It must be deterministic for a chunk and cheap. It can return an empty list or `null`. Every layer must come from `FlowLayers.layer`. The core drops other layers.

```java
FlowLayers flow = Reflowing.api().flow();

flow.register((level, waters, cx, cz) -> {
    byte[] angle = new byte[flow.size()];
    byte[] speed = new byte[flow.size()];
    short[] lo = new short[flow.size()];
    short[] hi = new short[flow.size()];
    java.util.Arrays.fill(angle, flow.none());
    for (int i = 0; i < flow.size(); i++) {
        int lx = i & 15, lz = i >> 4;                 // index is (x & 15) + (z & 15) * 16
        if (myWaterAt(level, cx * 16 + lx, cz * 16 + lz)) {
            angle[i] = flow.encode(1.0, 0.0);         // flowing toward +X
            speed[i] = flow.packSpeed(1.0);           // 1.0 = normal river speed
            lo[i] = (short) 20;                       // inclusive block-Y band the current applies to
            hi[i] = (short) 24;
        }
    }
    return java.util.List.of(flow.layer(angle, speed, lo, hi));   // the arrays are kept, not copied
});
```

Producers accumulate. You cannot remove a producer. `FlowLayers.encode(dirX, dirZ)` packs a downstream vector into an angle byte. It never answers `none()`. `size()` is 256, the number of columns in a chunk layer.

## ContinentCells

A terrain mod can declare its continents as the cells of a lattice. Then the core plans the large rivers and the erosion for one continent at a time, and nothing drains across a plate border:

```java
Reflowing.api().hooks().continents(cells);
```

Read the Javadoc of `ContinentCells` for the full contract. This is a short version:

- There is one seed for each integer lattice cell of size `scale()` blocks (`seedX(cx, cz)`, `seedZ(cx, cz)`).
- The seed stays inside its cell by at least a hundredth of the scale.
- The terrain generates land as a warped falloff from each seed, and sea between the seeds. So the border of a cell runs through ocean.

The optional methods all have defaults: `jitter()`, `warp()`, `warpScale()`, `warpCorner(i, j)`, `offsetX()`, `offsetZ()`, `weight(cx, cz)`, `weightSpread()`, `hasLand(cx, cz)`, `unit(cx, cz)` and `source()` (a name for the log).

The core reads the continents when it sets up the plates of a world. Install them before the first world loads. A second call only replaces the stored reference. The core uses the continents when all these conditions are true:

- The settings of the player allow it.
- The scale is within the configured maximum.
- The world was not already planned on the plain lattice.

Registering continents is signed-only now. The plan is to open it to every mod once Rivers Reflowing is released.

## Running a planner of your own

`Planners.create` makes a planner over your own terrain (for example a Nether floor). It is signed-only. For an unsigned caller, it throws `IllegalStateException`.

```java
Planners planners = Reflowing.api().planners();

PlannerConfig cfg = planners.config(16, 1.5, 256, 32, 8)   // gridSpacing, widthScale, plateScale,
        .seaLevel(32)                                       //   terrainSampleSpacing, valleySnapRadius
        .growFromWater(true)
        .appearance(1.0, 0.5, 12.0, 0.24)                   // meander, baseWidth, maxWidth, depth
        .build();

Waters mine = planners.create(worldSeed, cfg, myTerrain, null);   // null wetness = wet everywhere
```

A planner that you create is yours. Nothing is stored on disk. The core builds no plate ahead. It builds plates on the thread that asks first. The planner always plans in full, whatever anyone declared. Keep one planner for each level and reuse it.

The `Builder` methods are `seaLevel`, `growFromWater`, `growDensity`, `minRiverAccumulation`, `minSeaChainNodes`, `wetnessMultiplier`, `containmentBerm`, `confineToBanks`, `bankNoise` and `appearance`. Each has a one-line description in its Javadoc. A `Builder` is not thread-safe.
