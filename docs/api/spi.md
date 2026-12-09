# Interfaces you implement (the spi package)

`dev.reflowing.api.v1.spi` holds the interfaces your mod implements. Implement only these (and `Terrain`, from the main
package, for your own planner). Never implement a view interface such as `StreamPlan` or `PlateRef`. `ApiProvider` belongs
to the core alone.

Registering a resolver, veto, continents or flow producer is **signed-only**: from an unsigned jar the registration is
ignored and one warning line naming your class is written to the log. See [Signed-only calls](signed-only.md).

All hook registrations are "one of each per game": a new call replaces the previous one, and `null` clears it. Register
at mod construction, before any world loads.

## Terrain (main package)

```java
@FunctionalInterface
public interface Terrain {
    double height(int x, int z);                                  // surface height, standing fluid excluded
    default double surfaceHeight(int x, int z) { return height(x, z); }   // including standing fluid
    default boolean openAt(int x, int y, int z) { return y > height(x, z); }
}
```

The ground a planner works on. Must be a pure function of its arguments and safe from several threads at once. Resolvers
receive one so they can probe the ground; an add-on that runs its own planner implements one.

## Wetness

```java
@FunctionalInterface
public interface Wetness {
    double wetness(int x, int y, int z);   // 0 arid (few or no streams) .. 1 humid (the full network)
}
```

How readily streams form at a position, for a planner you run yourself. Pure and thread-safe. Pass `null` to
`Planners.create` for "wet everywhere".

## DeadEndResolver

```java
@FunctionalInterface
public interface DeadEndResolver {
    boolean keep(SinkPoint candidate, Terrain terrain, long worldSeed);
}
```

Asked about every stream that reaches no outlet, before it is dropped. Return `true` to keep the stream with
`candidate` as its sink (it is then carved like any other stream and ends at a sink the network records). Must be a pure
function of its arguments, because networks rebuild identically; it is called from plate-build worker threads, several at
once. Applies to plates built after you register.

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

Asked how far, in blocks, the water of a stream that goes underground may run before it comes back out. Return 0 or less
to keep it underground. Same purity and threading rules as the dead-end resolver. Applies to plates built after you
register.

## FootprintVeto

```java
@FunctionalInterface
public interface FootprintVeto {
    boolean blocks(ServerLevel level, Waters waters, int minX, int minY, int minZ, int maxX, int maxY, int maxZ);
}
```

Your say on whether a structure may stand where it wants to, for water you put elsewhere (cave streams, cavern lakes).
It is asked once per candidate whose footprint the core found clear, with the plates around it already built, and the box
is in world coordinates, inclusive, already padded. Return `true` when your water meets the box. Must be pure and cheap:
nothing here may build a plate or load a chunk.

## FlowLayerProducer

```java
@FunctionalInterface
public interface FlowLayerProducer {
    List<FlowLayer> layers(ServerLevel level, Waters waters, int chunkX, int chunkZ);
}
```

Supplies extra current for a chunk (cave streams under the surface, say). It is called on the grid-build worker once all
the plates the chunk depends on are ready. It must be deterministic for a chunk and cheap, and may return an empty list or
`null`. Every layer must come from `FlowLayers.layer`; others are dropped.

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

Producers accumulate; there is no removal. `FlowLayers.encode(dirX, dirZ)` packs a downstream vector into an angle byte and
never answers `none()`. `size()` is 256, the columns in a chunk layer.

## ContinentCells

A terrain mod can declare its continents as the cells of a lattice, so the large rivers and the erosion are planned one
continent at a time with nothing draining across a plate border:

```java
Reflowing.api().hooks().continents(cells);
```

Read the Javadoc of `ContinentCells` for the full contract. In short: a seed per integer lattice cell of size `scale()`
blocks (`seedX(cx, cz)`, `seedZ(cx, cz)`), the seed staying within its cell by at least a hundredth of the scale. The
terrain generates land as a warped falloff from each seed and sea between seeds, so a cell's border runs through ocean.
Optional methods (all with defaults): `jitter()`, `warp()`, `warpScale()`, `warpCorner(i, j)`, `offsetX()`, `offsetZ()`,
`weight(cx, cz)`, `weightSpread()`, `hasLand(cx, cz)`, `unit(cx, cz)` and `source()` (a name for the log). It is read when
a world's plates are set up, so install it before the first world loads. Calling again only replaces the stored
reference. Used when the player's settings allow it, the scale is within the configured maximum, and the world was not
already planned on the plain lattice.

Registering continents is signed-only now and is planned to open to every mod once Rivers Reflowing is released.

## Running a planner of your own

`Planners.create` makes a planner over your own terrain (a Nether floor, say). It is signed-only and throws
`IllegalStateException` for an unsigned caller.

```java
Planners planners = Reflowing.api().planners();

PlannerConfig cfg = planners.config(16, 1.5, 256, 32, 8)   // gridSpacing, widthScale, plateScale,
        .seaLevel(32)                                       //   terrainSampleSpacing, valleySnapRadius
        .growFromWater(true)
        .appearance(1.0, 0.5, 12.0, 0.24)                   // meander, baseWidth, maxWidth, depth
        .build();

Waters mine = planners.create(worldSeed, cfg, myTerrain, null);   // null wetness = wet everywhere
```

A planner you create is yours: nothing is stored on disk, no plate is built ahead (plates are built on the thread that
first asks), and it always plans in full whatever anyone declared. Keep one per level and reuse it. The `Builder`
methods are `seaLevel`, `growFromWater`, `growDensity`, `minRiverAccumulation`, `minSeaChainNodes`, `wetnessMultiplier`,
`containmentBerm`, `confineToBanks`, `bankNoise` and `appearance`; each has a one-line description in its Javadoc. A
`Builder` is not thread-safe.
