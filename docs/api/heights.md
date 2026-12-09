# Reading heights

`Waters.heights()` returns a `Heights` object. Most mods only need one call: **`ground`**.

```java
Heights h = Reflowing.api().watersFor(level).heights();

int y = h.ground(x, z);                       // one column

int[] xs = ..., zs = ..., out = new int[n];
h.ground(xs, zs, out, n);                     // many columns: out[i] for (xs[i], zs[i])
```

## ground: the shared ground

`ground` answers the game's own ground height (`getBaseHeight(OCEAN_FLOOR_WG)`: the top solid block plus one, the sea
floor under water) within a **safe band**: the answer is at most 6 blocks below and at most 2 blocks above the game's
number. The core picks, once per terrain stack, the cheapest way of reading that passes a check against the game's own
read on a sample of at least 4,096 columns (every column in the band, or at least 99% in it and none more than 3 blocks
above). The stream planner reads through the same mechanism, so the core, the planner and every mod share one answer.

- Never `NaN`, never an ocean stand-in.
- Works at every declared level, heights only included.
- Never waits on a plate build and never starts one.
- Any number of threads may call at once. Give it the whole batch you have; the core splits and gathers the columns itself.
- The band is checked on a sample, not on every column.

**Who gets the fast path.** The shared mechanism and its memo serve signed family jars and verified collaborators. Any
other caller still gets a correct answer: the game's own read, on the calling thread, exact but slower. Nothing else about
the call changes. `Companion.accepted()` tells you which one you are. See [Signed-only calls](signed-only.md).

## The other height reads

These read through the planner. Use them only when you want the planner's view of the ground rather than the game's.

| Call | Answers |
|---|---|
| `prepared(x, z)` | the ground the streams were laid on (the plate's relief with its valleys); `NaN` where nothing is prepared or in open ocean. Not the game's number. |
| `planned(x, z)` | the planning reader's ground, from cache where a plate was built over the column. May be an estimate. At or below `noGroundBelow()` where the ocean shortcut skips the column. Never `NaN`. |
| `exact(x, z)` | the planner's memoised reader; never builds a plate. Close to the game's number but not guaranteed equal: use `ground` for that. |
| `estimate(x, z)` | the reader's plain height; may be an estimate or the ocean stand-in. Never `NaN`. |
| `floorBatch(xs, zs, out, n)` | land and sea floor in one batch through the planner's reader, for filling a lattice. No stand-in once the world is wired. |
| `batch(xs, zs, out, n)` | bulk `estimate`. |
| `groundBatch(xs, zs, out, n)` | bulk grade-critical ground through the planner's reader. Not exact. |
| `batchCapable()` | true when `batch` is faster than per-column reads. Not needed with `ground`. |
| `noGroundBelow()` | the "not ground" threshold: a height at or below it marks a column the ocean shortcut skipped. Test `h <= noGroundBelow()`. |

In a heights-only install `prepared` returns `NaN` everywhere, because nothing is prepared.

## Which one should I call?

- Drawing or placing something on the terrain: `ground`.
- Matching the ground a stream was carved into: `prepared`, falling back to `ground` where it is `NaN`.
- Filling a large lattice the way the planner does: `floorBatch`.
- Everything else: `ground`.
