# Multi-version build notes

Status: **unfinished**. The research is done; the pipeline is not.

## Why the normal route is blocked

`maven.neoforged.net` resolves but TCP 443 times out on this machine.
`bmclapi2.bangbang93.com` refuses connections. Steam++ only proxies GitHub hosts.

Working substitute: **`https://neoforged.forgecdn.net/releases`** — a full mirror
of the NeoForge maven. Verified reachable, serves poms, jars, neoform zips.

## What is known to work

| Step | Command | Result |
|---|---|---|
| List versions | `curl https://neoforged.forgecdn.net/releases/net/neoforged/neoforge/maven-metadata.xml` | 1917 versions |
| Download userdev | `.../neoforge/<ver>/neoforge-<ver>-userdev.jar` | ok |
| Download installer | `.../neoforge/<ver>/neoforge-<ver>-installer.jar` | ok |
| Download neoform | `.../net/neoforged/neoform/<mc>-<stamp>/neoform-<mc>-<stamp>.zip` | ok |
| Minecraft jars | `piston-meta.mojang.com` / `piston-data.mojang.com` | ok |

Target versions and their latest NeoForge builds:

| MC | NeoForge |
|---|---|
| 1.21.1 | 21.1.268 |
| 1.21.4 | 21.4.161 |
| 1.21.8 | 21.8.57 |
| 1.21.11 | 21.11.48 |
| 26.2 | 26.2.0.95 |

## API compatibility

Checked against the NeoForge source tree for each branch — everything this mod
touches is unchanged from 1.21.1 through 26.2:

| API | 1.21.1 | 1.21.4 | 1.21.8 | 1.21.11 | 26.2 |
|---|---|---|---|---|---|
| `LivingEntityUseItemEvent.Start` | yes | yes | yes | yes | yes |
| `getDuration()` / `setDuration(int)` | same | same | same | same | same |
| `ModConfigSpec` | yes | yes | yes | yes | yes |
| `IConfigScreenFactory.createScreen` | same | same | same | same | same |
| `PayloadRegistrar.playToClient` | yes | yes | yes | yes | yes |

`IConfigScreenFactory` moved from `src/main/java` to `src/client/java` in 1.21.8,
but that is a source layout change, not an API change.

So the source needs almost no edits per version — only the `versionRange`
values in `neoforge.mods.toml` and the NeoForge build version.

## Where it got stuck

The plan was to reconstruct what ModDevGradle does, without Gradle:

```
strip(client) + strip(server)  ->  merge  ->  binarypatch  ->  rename  ->  compile
```

Steps 1 and 2 succeeded (see `1.21.4-joined-clean.jar`, 15.5 MB).

**Step 3 fails.** `binarypatcher` accepts the patch bundle
(`21.4.161-joined.jar`, 1639 `.binpatch` entries) but writes a 22-byte output.
The likely cause: the patches target *named* classes, while the clean jar still
has obfuscated names. Rename has to happen **before** patching, not after —
which contradicts the order in NeoForm's `config.json` (where `patch` runs last
because NeoForm's own `rename` already produced srg names).

## Next attempt

Two options, in order of preference:

1. **ModDevGradle.** `net.neoforged.moddev` 2.0.150 is on the plugin portal and
   reachable. A project was scaffolded at `working-tmp/gradle-build`. It resolved
   the plugin and printed the project list, but `build` hung for 50 minutes
   downloading and had to be killed. Retry with a longer timeout, or pre-seed the
   Gradle cache. This is the route most likely to succeed because Gradle runs the
   whole NeoForm pipeline correctly.

2. **Hand-rolled, corrected order.** strip → merge → **rename** → binarypatch.
   Requires the patch bundle to be in the same namespace as the renamed jar,
   which needs checking.

## Scratch files that were deleted

`working-tmp/neoforge-build` held ~30 MB of downloaded jars plus the mapping
converter. That directory is outside the repo and was not committed. It can be
rebuilt from the commands above; nothing there was irreplaceable.
