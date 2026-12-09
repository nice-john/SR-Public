# Getting started with the Reflowing API

The Reflowing API lets another mod read what Reflowing Core has planned for the water in a world: where streams run,
where lakes and waterfalls are, which way the water flows, and how high the ground is. This is API **revision 11**.

Two packages make up the whole public surface:

- `dev.reflowing.api.v1`: what your mod calls.
- `dev.reflowing.api.v1.spi`: what your mod implements (resolvers, producers, the terrain and wetness interfaces).

Name nothing else from the Reflowing jars. Every other class is renamed in the release jar and changes without notice.

## Add the API to your project

You compile against the API package and let the installed Reflowing Core provide it at run time. In Gradle this is a
compile-only dependency:

```kotlin
dependencies {
    compileOnly("<!-- TODO developer: API artifact coordinates -->")
}
```

<!-- TODO developer: where the API jar is published (Maven repository, release download, or both), and its coordinates. Until this is filled in, no download location is promised here. -->

Do not bundle the API inside your own jar. The core brings it.

## Declare the core as a dependency

Tell the loader the oldest core your mod works with, so a too-old core is refused with a readable message instead of
failing later on a missing method. The core's mod id is `reflowing`. Use the version of the core you compiled against.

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

If your mod only uses the API when the core happens to be installed, use `"optional"` (Forge: `mandatory = false`) or
Fabric's `"suggests"` instead, and read the next section.

## The one entry point

```java
import dev.reflowing.api.v1.Reflowing;
import dev.reflowing.api.v1.ReflowingApi;

ReflowingApi api = Reflowing.api();
```

`Reflowing.api()` returns the API of the installed core. It is looked up once, cached, and safe to call from any thread.
Every other object in the API is reached from it.

## When the core is not installed

`Reflowing.api()` throws `IllegalStateException("Reflowing Core is not loaded")` when no core is present. If the API
classes are not on the class path at all (your dependency is optional), the first reference to them throws
`NoClassDefFoundError` instead. Keep every API call in a class that is only touched after you have checked:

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

On Forge-family loaders you can also check `ModList.get().isLoaded("reflowing")`, on Fabric
`FabricLoader.getInstance().isModLoaded("reflowing")`, before you touch a class that names the API.

## Revision checks

The API only ever grows: a method added in revision N exists whenever the installed core reports a revision of N or more.

- `Reflowing.REVISION` is a compile-time constant. It is inlined into your jar, so it is the revision you compiled against.
- `ReflowingApi.revision()` is the revision of the installed core.

```java
int installed = Reflowing.api().revision();
if (installed < 6) {
    // plungePoolsIn needs revision 6: an older core would answer with an empty list anyway
}
```

Methods added after revision 1 are Java `default` methods on the interface, so a newer jar of yours running on an
older core still loads; it just gets the documented default (an empty list, `false`, `null`). Each such method says
what the default is. The [revision history](revisions.md) lists what arrived when.

## Declare what your mod needs

The core does nothing on its own. Installed alone, it is idle: no planner, no stored plates, no worker threads, no
deferred chunk steps. It wakes up when a mod says what it needs. Do this once, at mod start (your constructor or
initializer), before any world loads:

```java
Reflowing.api().require("yourmod", Need.HEIGHTS);    // ground heights only
Reflowing.api().require("yourmod", Need.NETWORKS);   // streams, lakes, sinks and plates planned and stored
```

| Need | What you get |
|---|---|
| `Need.HEIGHTS` | `watersFor(level).heights()` works. Nothing is planned or stored, so every stream and plate question answers "none". |
| `Need.NETWORKS` | Implies `HEIGHTS`. Watersheds are planned and stored exactly as in a full install. |

Declaring `Need.NETWORKS` is a signed-only call; from an unsigned jar it counts as `Need.HEIGHTS`. See
[Signed-only calls](signed-only.md). Streams Reflowing declares `NETWORKS` itself, so with it installed the full plan
exists whatever you declare.

What "none" means in a heights-only install:

- `planAt` and `planWithin` return the none plan (`none()` is true, `inChannel()` and `inCorridor()` are false)
- `lakeAt` returns `null`, `lakeSurfaceAt` returns `Streams.NO_LAKE`
- `sinksNear` and `sinksOf` return empty lists, `directionNear` returns `false`
- `plates().ready(...)` returns `false`, `plates().whenReady(...)` returns an already-failed future (`IllegalStateException`)
- `heights().prepared(...)` returns `NaN`

### Who carves what

Two read-only questions tell you what a world actually has:

- `api.streamsCarved()` is true when Streams Reflowing is installed, so surface streams and lakes really are carved. If
  your mod alone declared `NETWORKS`, the network exists only as data and nothing is carved: do not draw streams then.
- `api.largeRiversPresent()` is true when the large-rivers module is installed. It is a signed-only call until Rivers
  Reflowing is released (unsigned callers get `false`).

## Getting a level's planner

Everything about one level is behind a `Waters` object:

```java
Waters w = api.watersFor(worldGenLevel);   // created on first use; call from world generation
Waters existing = api.waters(serverLevel); // only if it already exists, otherwise null: cheap, fine in events
Waters overworld = api.current();          // the overworld's planner, or null before it exists
```

- `watersFor(WorldGenLevel)` creates the planner on first use. Creating it reads and calibrates the terrain, so call it
  from world generation, not from an event handler.
- `waters(ServerLevel)` never creates one. In a heights-only install nothing else creates it either, so it stays `null`
  until some caller has used `watersFor`.
- All three return `null` while nothing has declared a need.

`Waters` has four parts: `heights()`, `streams()`, `plates()` and `shape()`. The next guides cover them.

## Things the API hands you are views

Everything the API returns (`Waters`, `StreamPlan`, `PlateRef`, `LakeRef`, `SinkPoint`, lists) is a read-only view of the
engine's own object, not a copy.

- Never cast a view to anything.
- Never implement a view interface yourself.
- Never modify a returned array or list.
- Make your own `PlateRef` with `Plates.ref`, a `FlowLayer` with `FlowLayers.layer`, a `PlannerConfig` with
  `Planners.config(...).build()`.
- `PlateRef` and `SinkPoint` have value equality and can be map keys.
- Compare plans with `StreamPlan.none()`, not against any constant.

You implement only the interfaces in `spi`. See [Interfaces you implement](spi.md).

## Other things the API does not do

The stream fluid, the stream blocks, particles, sounds, waterfall detection and the currents all belong to the core.
There is nothing to register or start for them, and no "effects" interface. Currents of your own can be added with
`FlowLayers.register`, which is signed-only.

`api.densityFunctionTypes()` returns the ids of the density function types this install registers for a terrain
datapack to use (for example `streamsreflowing:river_surface`). It is a fixed answer for the install and is safe to ask
at mod construction.

`api.diagnostics()` offers a few readings for logs and debug commands: `carveTraceWindow()`, `roofPossible(x0, z0, size)`
and `workerThreadPrefix()`.

## Next

- [Reading streams, lakes and plates](reading-the-world.md)
- [Reading heights](heights.md)
- [Signed-only calls](signed-only.md)
