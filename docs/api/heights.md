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

Finished ground is correct for everything away from water. To get the ground with those cuts, without a generated chunk, use the carved-ground calls below (revision 13). You can also read the generated chunk, or the game's heightmap after generation.

## Carved ground (revision 13)

Carved ground is the ground after the core's carve: the stream channels, their banks and berms, the lake beds and the shore tapers. It is what real generation makes of a column, and you can read it without a generated chunk. The answer gives you three things for each column: the final top solid height, the surface of the core's water on it, and the blocks at the top.

These calls are signed only (read [Signed-only calls](signed-only.md)). They were added in revision 13, so check `ReflowingApi.revision() >= 13` first. Each call is a `default` method. On an older core, or for an unsigned caller, it gives the default in the table below.

| Call | What it does | Older core or unsigned caller |
|---|---|---|
| `carvedGroundReady(level, minX, minZ, maxX, maxZ)` | PASSIVE. `true` when every chunk that the block box touches has an answer. A lookup only. | `false` |
| `whenCarvedGround(level, minX, minZ, maxX, maxZ)` | PASSIVE. A future that completes with `{minX, minZ, maxX, maxZ}` once every chunk of the box has an answer, made by anyone's request. It never starts any work. | `null` |
| `requestCarvedGround(level, minX, minZ, maxX, maxZ)` | ACTIVE. Makes the answers for every chunk of the box. Completes `true` when `carvedGroundReady` would answer `true`. | `null` |
| `carvedGroundMissing(level, minX, minZ, maxX, maxZ)` | PASSIVE. A short line that says which chunks have no answer and why. `""` when all have one. For a log line, not for parsing. | `null` |
| `carvedGround(level, xs, zs, top, water, flags)` | Fills the arrays from the answers. `water` and `flags` may be `null`. | `false` |
| `carvedSurface(level, xs, zs, top, under)` | Fills `BlockState` arrays with the top block and the block under it. `under` may be `null`. | `false` |

### Readiness is per chunk

An answer always covers a whole chunk. A box is ready when every chunk that it touches has an answer. `carvedGround` and `carvedSurface` take any columns. Where a column's chunk has no answer yet, `top` and `water` are `CARVED_NOT_READY`, `flags` is `0`, and the blocks are `null`.

The usual pattern:

```java
Companion c = Reflowing.api().companion();
CompletableFuture<Boolean> req = c.requestCarvedGround(level, minX, minZ, maxX, maxZ);
if (req != null) {   // null: an older core, or an unsigned jar
    req.thenAcceptAsync(ok -> {
        if (ok) {
            c.carvedGround(level, xs, zs, top, water, flags);
        } else {
            LOG.info(c.carvedGroundMissing(level, minX, minZ, maxX, maxZ));
        }
    }, myExecutor);
}
```

### The request

A request first asks for what the answer needs and does not have yet. That means the finished ground around the box (on a level with rivers in its ground), the stream plates of the chunks, and their valley fields. These are asked at an add-on's demand weight, so real chunk generation keeps priority. Then the core works out the carve of each chunk. That costs about as much as generating nine chunks to their surface. The world is not touched: no chunk is generated, loaded or saved.

- The work runs on the core's own threads. It never runs on your thread, on the server thread, or inside chunk generation. The future completes on the core's thread, so hand real work to your own executor.
- One live request per box. Asking again for the same box queues nothing new.
- Refused at once (completed `false`, nothing queued):
  - a box of more than 1,024 chunks
  - a box further than `requestFinishedGround` reaches from every player and the world spawn
  - while the server is starting or stopping
  - on a level where the core does not carve
- Completes `false` later when it gives up: after 15 minutes, on a plate whose build keeps failing, when no player is within reach any more, or on a generator that the answer cannot run on. `carvedGroundMissing` says why.
- It never completes exceptionally.

The core keeps the last 2,048 chunks answered for each level. An answer never goes out of date, but a box that was answered long ago may need asking again.

### Values

| Constant | Value | Meaning |
|---|---|---|
| `CARVED_NOT_READY` | `Integer.MIN_VALUE` | In `top` and `water`: the column's chunk has no answer yet |
| `CARVED_NO_WATER` | `Integer.MIN_VALUE + 1` | In `water`: no water of the core stands on the column. The sea, vanilla lakes and springs are not reported. |

`top` is the top solid block after the carve. Where a cut opens onto a void, it is the first solid block under the void.

### Flags

| Flag | Bit | Meaning |
|---|---|---|
| `CARVED_TOUCHED` | 1 | The carve changes this column |
| `CARVED_CUT` | 2 | It takes ground away: a channel, a bank cut, a lake bowl or shore taper, a lay-back |
| `CARVED_BUILT` | 4 | It builds ground up: a berm, a shore bank, a skirt, a seal |
| `CARVED_OUR_WATER` | 8 | The core's water stands over the top. `water` holds its surface. |
| `CARVED_ESTIMATE` | 16 | The answer is an estimate (read below) |
| `CARVED_KIND_APPROX` | 32 | The top block is approximate: a later pass may repaint it. The height is not affected. |
| `CARVED_CHUNK_ONLY` | 64 | The answer read blocks that the real chunk can hold differently: caves, water, or roofs that another feature or mod puts there |
| `CARVED_UNCERTAIN_ORDER` | 128 | The answer read a neighbour chunk's ground as that chunk's carve leaves it (a bank tied to the next chunk's bank, a drop into standing water, a waterfall). A neighbour chunk that is carved first can change it by a block or two. |
| `CARVED_APPROX_GROUND` | 256 | The ground under the carve can differ here: a large river reshapes this chunk as it is carved |
| `CARVED_BESIDE` | 512 | An exact column next to an estimated one. A pass that smooths across columns may still move it. |
| `CARVED_WATER_STEP` | 1024 | The core's water stands higher within seven blocks. Once the chunk's water runs, a thin sheet of flowing water from the higher surface can lie one block over this one, so the water here can end up at `water + 1`. |

### The step bits

Bits 16 to 23 of `flags` say which step of the carve decided the column. Read them with `(flags >> CARVED_STEP_SHIFT) & 0xFF`.

| Constant | Value | Step |
|---|---|---|
| `CARVED_STEP_NONE` | 0 | Not touched by the carve |
| `CARVED_STEP_SHORE_TAPER` | 1 | A lake's shore taper: the dry bowl down to the lake |
| `CARVED_STEP_SHORE_BANK` | 2 | A lake's shore bank |
| `CARVED_STEP_LAKE` | 3 | A lake's own column: its bed, its shelf, its water |
| `CARVED_STEP_OTHER` | 4 | A step that the answer does not hold yet (always with `CARVED_ESTIMATE`) |
| `CARVED_STEP_CHANNEL` | 5 | A stream's channel |
| `CARVED_STEP_BERM` | 6 | A stream's berm |
| `CARVED_STEP_BANK` | 7 | A stream's bank cut |
| `CARVED_STEP_APRON` | 8 | Outside every stream corridor: a stream's lay-back, its berm's skirt, or a berm stacked beside another reach |

### Exact columns and estimates

A column without `CARVED_ESTIMATE` is exact: it is the height and water that the carve itself makes, on the ground as the world's generator leaves it for the carve (the noise, the surface rules and the vanilla carvers, so a cave mouth or ravine that opens through the ground is in the answer). These are left out:

- the passes after the carve: the bed smoothing, the plunge pools and gullies, the bank and water skins
- everything that generation puts on the ground after the carve: plants and trees, boulders, pumpkin patches, and the core's bank scenery (rocks, logs, slabs). `top` is the ground that these stand on.
- structures
- blocks that only the real chunk holds (`CARVED_CHUNK_ONLY`)
- under heavy parallel generation, a stream's bed or bank can differ by a block where the carve reads a neighbour chunk's ground from before that neighbour's own carve and the core has already dropped its record of it. The core keeps that record for the most recent 192 carved chunks, so this is rare and depends on generation speed, not on the answer.

A column with `CARVED_ESTIMATE` is in a part of the carve that the answer does not cover yet. Its `top` is the ground as the carve finds it, and its `water` is the stream's planned surface. Expect few of these. Each later core covers more of them.

These columns are estimates today:

- a lake column that a stream crosses
- a column that a lake's shore pass shaped first and a stream then reshapes
- a berm stacked onto a column that the same pass has already cut or built

`carvedSurface` gives `null` where a later pass picks the block, for example a seal that the bank skin dresses. Where `CARVED_KIND_APPROX` is set, the skins may repaint the block.
