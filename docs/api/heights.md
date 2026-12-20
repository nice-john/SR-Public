# Reading heights

`Waters.heights()` returns a `Heights` object. Most mods need only one call: **`ground`**.

```java
Heights h = Reflowing.api().watersFor(level).heights();

int y = h.ground(x, z);                       // one column

int[] xs = ..., zs = ..., out = new int[n];
h.ground(xs, zs, out, n);                     // many columns: out[i] for (xs[i], zs[i])
```

## ground: the shared ground

`ground` answers the ground height of the game itself. That height is `getBaseHeight(OCEAN_FLOOR_WG)`: the top solid block plus one, or the sea floor under water. The answer is inside a **safe band**. It is at most 6 blocks below the game's number and at most 2 blocks above it.

The core chooses the cheapest way of reading that passes a check. It makes this choice one time for each terrain stack. The check compares the read with the game's own read on a sample of at least 4,096 columns. The read passes in one of two cases:

- every column is in the band
- at least 99% of the columns are in the band, and none is more than 3 blocks above

The stream planner reads through the same mechanism. So the core, the planner and every mod share one answer.

- `ground` is never `NaN`. It is never an ocean stand-in.
- It works at every declared level, heights-only installs included.
- It never waits for a plate build. It never starts a plate build.
- Any number of threads can call it at the same time.
- Give it the whole batch that you have. The core splits and gathers the columns itself.
- The core checks the band on a sample, not on every column.

**A partner's height source.** A signed partner mod can supply the ground heights of the overworld (`Hooks.heightSource`, revision 12). When a new world takes the source, `ground` answers from it, and the stream planner reads it too. The source must pass the same check as every mechanism of the core. Read [HeightSource](spi.md#heightsource).

**Who gets the fast path.** The shared mechanism and its memo serve signed family and partner jars. Any other caller still gets a correct answer. That answer is the game's own read, on the calling thread. It is exact but slower. Nothing else about the call changes. `Companion.accepted()` tells you which case applies to you. Read [Signed-only calls](signed-only.md).

## The other height reads

These calls read through the planner. Use them only when you want the planner's view of the ground, not the game's view.

| Call | Answers |
|---|---|
| `prepared(x, z)` | the ground that the streams were laid on (the plate's relief with its valleys). `NaN` where nothing is prepared or in open ocean. It is not the game's number. |
| `planned(x, z)` | the ground of the planning reader, from cache where a plate was built over the column. It can be an estimate. It is at or below `noGroundBelow()` where the ocean shortcut skips the column. It is never `NaN`. |
| `exact(x, z)` | the memoised reader of the planner. It never builds a plate. It is close to the game's number but not always equal. Use `ground` for an equal number. |
| `estimate(x, z)` | the plain height of the reader. It can be an estimate or the ocean stand-in. It is never `NaN`. |
| `floorBatch(xs, zs, out, n)` | land and sea floor in one batch through the planner's reader, to fill a lattice. There is no stand-in once the world is wired. |
| `batch(xs, zs, out, n)` | bulk `estimate`. |
| `groundBatch(xs, zs, out, n)` | bulk grade-critical ground through the planner's reader. It is not exact. |
| `batchCapable()` | true when `batch` is faster than reads of single columns. You do not need it with `ground`. |
| `noGroundBelow()` | the "not ground" threshold. A height at or below it marks a column that the ocean shortcut skipped. Test `h <= noGroundBelow()`. |

In a heights-only install, `prepared` returns `NaN` everywhere, because nothing is prepared.

## Which one should I call?

- To draw or place something on the terrain: use `ground`.
- To match the ground that a stream was carved into: use `prepared`. Where it is `NaN`, fall back to `ground`.
- To fill a large lattice in the way that the planner does: use `floorBatch`.
- For everything else: use `ground`.

## What finished ground covers

The Companion has finished-ground calls: `requestFinishedGround`, `whenFinishedGround`, `finishedGroundReady` and `finishedGroundMissing`. Finished ground is the ground as the terrain density gives it. The core's terrain shaping is applied at density time.

It is not the final ground of the world. The core makes more cuts later, while it writes the chunks:

- stream channels and their banks
- the shore taper around lakes. Near a lake, this taper can lower the ground up to about 25 blocks below the density ground.

Finished ground is correct for everything away from water. To get the ground exactly as it ends up in the world, read the generated chunk. You can also read the game's heightmap after generation.
