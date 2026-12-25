# Kotlin runtime plugin for Minecraft servers

A plugin that contains only the Kotlin standard library, so other plugins written in Kotlin
(such as Nodes and GinjerMap) can share one copy instead of each bundling their own.

A fork of [d-z4/minecraft-kotlin](https://github.com/d-z4/minecraft-kotlin).

| | |
|---|---|
| Kotlin | 2.3.21 |
| Minecraft (Paper or Folia) | 1.21 and 26.2, same jar for both |
| Java on the server | 21 or newer (Minecraft 26.x itself needs 25) |

Tested on Paper 1.21.10 with Java 21 and on Paper and Folia 26.2 with Java 25.

## Installing

1. Put `kotlin-runtime-2.3.21-1.jar` in the server's `plugins/` folder.
2. Delete any older Kotlin runtime jar. They are all named `kotlin`, so two of them conflict.
3. Restart the server.

There are two jars:

- `kotlin-runtime-<version>.jar`: the standard library. This is the one most servers need.
- `kotlin-runtime-reflect-<version>.jar`: also includes `kotlin-reflect`, and is about three times the size.
  Use it instead of the first one only if a plugin asks for `kotlin-reflect`.

## Using it in a plugin

Add the runtime to your `plugin.yml` so it loads first:

```yaml
depend: [kotlin]
```

Then use `compileOnly` for the Kotlin standard library, so it isn't bundled into your jar.

## Building

Needs a Java 25 JDK, because Paper 26.2's API is built for it. The jar itself targets Java 21.

```
./gradlew build
```

Add `-P reflect` to build the jar with `kotlin-reflect`:

```
./gradlew build -P reflect
```

The jars are written to `build/libs/`.

## Releasing

For a change to this plugin only, raise the number after the dash (`2.3.21-1`) in `VERSION` and `plugin.yml`.
To change the Kotlin version, update it in `build.gradle.kts` (the `VERSION` value and the Kotlin plugin version),
`src/main/resources/plugin.yml` and this file. A push to `master`, or a manual run of the workflow, then publishes
a `v<version>` release with both jars if that version has no release yet. GitHub Actions must be enabled on the repository.
