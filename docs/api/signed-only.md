# Signed-only calls

**Every mod can read.** Any mod can read these items:

- stream plans, lakes, sinks, plunge pools and plates
- `Heights` (with `ground` answering through the game's own read)
- `ChannelShape` and `Platform`
- the settings tabs and rows

The API is in beta. During the beta, a small set of calls is limited to jars that the Reflowing family or a partner signed. These calls serve distant views, or they change what generates. Everything else in the API works in the same way for everyone.

**Why.** If these calls are used incorrectly, they can break worlds, or make the same world generate differently on two machines. During the beta, the developer checks each partner mod with the core before it can use these calls.

**When the API exits beta, all functionality will be available to every mod**, and no signature is necessary.

## What needs a signed jar

| Call | What an unsigned caller gets instead |
|---|---|
| **`Companion`**: every method (fast heights, held-copy heights, raw and finished ground scopes, carved ground, structure questions) | the refusal value of each method, below |
| **`Heights.ground`**: the accelerated mechanism and shared memo | a correct answer from the game's own read, on the calling thread (exact, slower) |
| **`Hooks.deadEnds`**, **`Hooks.resurgence`**, **`Hooks.footprintVeto`**, **`Hooks.continents`**, **`Hooks.heightSource`** | the core ignores the registration and logs one warning line that names your class |
| **`FlowLayers.register`** | the core ignores the registration and logs one warning line that names your class |
| **`Planners.create`** | throws `IllegalStateException` |
| **Declaring `Need.NETWORKS`** | counts as `Need.HEIGHTS`: you read the network that the modules of the family plan and carve, never a network planned only as data for you |
| **The large-river calls**, until Rivers Reflowing is released: `largeRiversPresent()`, `Streams.largeRiverAt`, `Streams.greatLakeSurfaceAt`, and the great-lake half of `Streams.lakeSurfaceAt` | `largeRiversPresent()` and `largeRiverAt` answer `false`; `greatLakeSurfaceAt` and the great-lake half of `lakeSurfaceAt` answer "no lake" |

`Hooks.continents` is signed-only today. The plan is to open it to every mod once Rivers Reflowing is released.

### Companion refusal values

| Method | Unsigned caller gets |
|---|---|
| `accepted()` | `false` |
| `heightsForStreams`, `heightsExact`, `terrainModColumns`, `helperHeights` | `false`, output arrays untouched or partly written |
| `helperWorld(player)`, `helperWorld()` | `0` |
| `planned(level, chunkX, chunkZ)` | `false` |
| `lodScope(layout)` | the layout simply runs as usual |
| `rawGroundScope(fill)`, `largeDetailScope(fill)` | `fill` runs as usual and the call answers `false` |
| `rawGround`, `largeDetailGround`, `finishedGroundReady`, `largeDetailReady` | `false` |
| `whenFinishedGround`, `whenLargeDetail`, `requestFinishedGround`, `finishedGroundMissing` | `null` |
| `carvedGroundReady`, `carvedGround`, `carvedSurface` (revision 13) | `false`, output arrays untouched |
| `whenCarvedGround`, `requestCarvedGround`, `carvedGroundMissing` (revision 13) | `null` |
| `planningSpacing(level)` | `-1` |

## Telling a refusal from an empty answer

A refusal can look the same as "nothing to report". Ask first:

```java
if (Reflowing.api().companion().accepted()) {
    // this class's jar is signed: companion calls and the fast ground read are live
} else {
    // fall back: Heights.ground still works, through the game's own read
}
```

`Companion.accepted()` reports if the family or a partner signed the **jar of the calling class**. It also answers for `Heights.ground`. When it is `false`, `ground` uses the game's own read.

When the core ignores a hook or a flow-layer registration, it writes one warning line to the log. The line names the calling class. So a refusal is never silent.

## Signed-only is a property of the jar, not of the call site

Your code does not change between a signed build and an unsigned build. Write the calls as this guide documents them. The core answers according to the jar that the calling class came from. Write your mod so that it keeps working on the refusal values:

- For a hook or a producer, the refusal means "no effect".
- For heights, the refusal means the slower correct path.

## Becoming a partner

1. **Open an issue** in this repository. Say what you are building and which signed-only calls you need.
2. **The developer contacts you.** The developer checks your mod with the core.
3. **The developer signs your first jar.** You send your release jar. The developer signs it with the Reflowing family key and sends it back to you. You publish the signed jar without changes. The signed-only calls work for this jar immediately. No new release of the core is necessary.
4. **You make your own signing key.** Make a key on your own computer (see [How to sign your jar](#how-to-sign-your-jar)). Send the developer only its SHA-256 fingerprint. Do not send the key or its password. A core release then trusts your fingerprint. From that release, you sign your jars yourself.

Until a core release trusts your fingerprint, send each new release jar to the developer for signature.

## How to sign your jar

You need the `keytool` and `jarsigner` commands. They come with every JDK.

### 1. Make a key (one time)

```
keytool -genkeypair -alias mymod -keyalg RSA -keysize 4096 -validity 9125 -storetype PKCS12 -keystore mymod-release.p12
```

`keytool` asks for a password and for your name. Keep the file `mymod-release.p12` and its password private. Do not put them in a repository. Keep a backup. If you lose the key, you need a new fingerprint and a new core release that trusts it.

### 2. Get the fingerprint

```
keytool -list -v -keystore mymod-release.p12 -alias mymod
```

Find the line `SHA256:`. Send this value to the developer. The fingerprint is public information. It does not let anyone sign as you.

### 3. Sign the final jar

Sign the jar that you publish, as the **last** step of your build. Do the obfuscation and the loader remap first. A tool that changes the jar after you sign it breaks the signature, and the core then treats the jar as unsigned.

```
jarsigner -keystore mymod-release.p12 -storetype PKCS12 -digestalg SHA-256 mymod-1.0.0.jar mymod
```

In a build script, read the password from an environment variable. For example: `jarsigner ... -storepass:env MYMOD_SIGN_PASS ...`. Do not write the password in the script.

### 4. Check the jar

```
jarsigner -verify mymod-1.0.0.jar
keytool -printcert -jarfile mymod-1.0.0.jar
```

The first command must print `jar verified`. The second command must show your SHA-256 fingerprint. In the game, `Companion.accepted()` is `true` when the core trusts the jar.

### What the signature protects

The signature covers the contents of every file in the jar. If a person copies your signature files into a different jar, or changes one class in your signed jar, the check fails. Only a person with your key file and its password can sign as you.
