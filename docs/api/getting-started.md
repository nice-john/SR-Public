# Getting started with the Reflowing API

The Reflowing API lets another mod read what Reflowing Core has planned for the water in a world. A mod can read where streams run, where lakes and waterfalls are, which way the water flows, and how high the ground is. This is API **revision 12**.

The public API has two packages:

- `dev.reflowing.api.v1`: your mod calls this package.
- `dev.reflowing.api.v1.spi`: your mod implements this package (resolvers, producers, the terrain and wetness interfaces).

Do not name any other class from the Reflowing jars. The release jar renames every other class. Those classes change without notice.

## Add the API to your project

Compile against the API package. The installed Reflowing Core supplies the API at run time. In Gradle, use a compile-only dependency:

```kotlin
dependencies {
    compileOnly("<!-- TODO developer: API artifact coordinates -->")
}
```

<!-- TODO developer: where the API jar is published (Maven repository, release download, or both), and its coordinates. Until this is filled in, no download location is promised here. -->

Do not bundle the API in your own jar. The core brings the API.

## Declare the core as a dependency

Tell the loader the oldest core that your mod works with. Then the loader refuses a core that is too old, and it shows a readable message. Without this, a missing method causes a later failure. The core's mod id is `reflowing`. Use the version of the core that you compiled against.

NeoForge (`neoforge.mods.toml`) and Forge 1.20.1 (`mods.toml`):

```toml
[[dependencies.yourmod]]
modId = "reflowing"
type = "required"          # Forge 1.20.1: mandatory = true
versionRange = "[3.0.0,)"
ordering = "AFTER"
side = "BOTH"
```

Fabric (`fabric.mod.json`):

```json
"depends": { "reflowing": ">=3.0.0" }
```

Your mod can use the API only when the core is installed. In this case, use `"optional"` (Forge: `mandatory = false`) or the Fabric `"suggests"` instead. Then read the next section.

## The one entry point

```java
import dev.reflowing.api.v1.Reflowing;
import dev.reflowing.api.v1.ReflowingApi;

ReflowingApi api = Reflowing.api();
```

`Reflowing.api()` returns the API of the installed core. The core looks it up once and caches it. You can call it from any thread. You reach every other object in the API from this one.

## When the core is not installed

If no core is present, `Reflowing.api()` throws `IllegalStateException("Reflowing Core is not loaded")`. If the API classes are not on the class path at all, your dependency is optional. In this case, the first reference to them throws `NoClassDefFoundError`. Put every API call in a class that your code touches only after a check:

```java
public final class ReflowingLink {
    private ReflowingLink() {}

    /** True when the core is installed and answers. Touches the API only inside this method. */
    public static boolean available() {
        try {
            Reflowing.api();
            return true;
        } catch (IllegalStateException | NoClassDefFoundError e) {
            return false;
        }
    }
}
```

You can also check the loader before you touch a class that names the API:

- On Forge-family loaders, use `ModList.get().isLoaded("reflowing")`.
- On Fabric, use `FabricLoader.getInstance().isModLoaded("reflowing")`.

## Revision checks

The API only grows. A method added in revision N exists when the installed core reports revision N or more.

- `Reflowing.REVISION` is a compile-time constant. The compiler puts it into your jar, so it is the revision that you compiled against.
- `ReflowingApi.revision()` is the revision of the installed core.

```java
int installed = Reflowing.api().revision();
if (installed < 6) {
    // plungePoolsIn needs revision 6: an older core would answer with an empty list anyway
}
```

Each method added after revision 1 is a Java `default` method on the interface. Because of this, a newer jar of yours can run on an older core and still load. The method then returns its documented default (an empty list, `false` or `null`). Each such method names its default. The [revision history](revisions.md) lists what arrived in each revision.

## Declare what your mod needs

The core does nothing on its own. When the core is installed alone, it is idle. It has no planner, no stored plates, no worker threads and no deferred chunk steps. It starts when a mod declares what it needs. Declare your needs one time, at mod start, before any world loads. Do this in your constructor or initializer:

```java
Reflowing.api().require("yourmod", Need.HEIGHTS);    // ground heights only
Reflowing.api().require("yourmod", Need.NETWORKS);   // streams, lakes, sinks and plates planned and stored
```

| Need | What you get |
|---|---|
| `Need.HEIGHTS` | `watersFor(level).heights()` works. Nothing is planned or stored, so every stream and plate question answers "none". |
| `Need.NETWORKS` | Implies `HEIGHTS`. The core plans and stores watersheds exactly as in a full install. |

Declaring `Need.NETWORKS` is a signed-only call. From an unsigned jar, it counts as `Need.HEIGHTS`. Read [Signed-only calls](signed-only.md). Streams Reflowing declares `NETWORKS` itself. When Streams Reflowing is installed, the full plan exists, whatever you declare.

In a heights-only install, "none" has these meanings:

- `planAt` and `planWithin` return the none plan (`none()` is true, `inChannel()` and `inCorridor()` are false).
- `lakeAt` returns `null`. `lakeSurfaceAt` returns `Streams.NO_LAKE`.
- `sinksNear` and `sinksOf` return empty lists. `directionNear` returns `false`.
- `plates().ready(...)` returns `false`. `plates().whenReady(...)` returns an already-failed future (`IllegalStateException`).
- `heights().prepared(...)` returns `NaN`.

### Who carves what

Two read-only calls tell you what a world has:

- `api.streamsCarved()` is true when Streams Reflowing is installed. Then the core really carves surface streams and lakes. If only your mod declared `NETWORKS`, the network exists only as data and the core carves nothing. In this case, do not draw streams.
- `api.largeRiversPresent()` is true when the large-rivers module is installed. It is a signed-only call until Rivers Reflowing is released. Unsigned callers get `false`.

## Getting a level's planner

A `Waters` object holds everything about one level:

```java
Waters w = api.watersFor(worldGenLevel);   // created on first use; call from world generation
Waters existing = api.waters(serverLevel); // only if it already exists, otherwise null: cheap, fine in events
Waters overworld = api.current();          // the overworld's planner, or null before it exists
```

- `watersFor(WorldGenLevel)` creates the planner on first use. To create it, the core reads and calibrates the terrain. Call it from world generation, not from an event handler.
- `waters(ServerLevel)` never creates a planner. In a heights-only install, nothing else creates it. So it stays `null` until a caller uses `watersFor`.
- All three calls return `null` while no mod has declared a need.

`Waters` has four parts: `heights()`, `streams()`, `plates()` and `shape()`. The next guides describe them.

## The objects that the API gives you are views

Everything that the API returns is a read-only view of an object in the engine. It is not a copy. This applies to `Waters`, `StreamPlan`, `PlateRef`, `LakeRef`, `SinkPoint` and lists.

- Do not cast a view to any other type.
- Do not implement a view interface yourself.
- Do not modify a returned array or list.
- To make your own `PlateRef`, use `Plates.ref`. To make a `FlowLayer`, use `FlowLayers.layer`. To make a `PlannerConfig`, use `Planners.config(...).build()`.
- `PlateRef` and `SinkPoint` have value equality. You can use them as map keys.
- To compare plans, use `StreamPlan.none()`. Do not compare against any constant.

You implement only the interfaces in `spi`. Read [Interfaces you implement](spi.md).

## Other things the API does not do

The stream fluid, the stream blocks, particles, sounds, waterfall detection and the currents all belong to the core. You do not register or start any of them. There is no "effects" interface. To add currents of your own, use `FlowLayers.register`. This call is signed-only.

`api.densityFunctionTypes()` returns the ids of the density function types that this install registers. A terrain datapack can use these types (for example `streamsreflowing:river_surface`). The answer is fixed for the install. You can ask for it safely at mod construction.

`api.diagnostics()` gives a few readings for logs and debug commands: `carveTraceWindow()`, `roofPossible(x0, z0, size)` and `workerThreadPrefix()`.

## Next

- [Reading streams, lakes and plates](reading-the-world.md)
- [Reading heights](heights.md)
- [Signed-only calls](signed-only.md)
