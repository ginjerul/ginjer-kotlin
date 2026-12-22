# Spigot Minecraft server plugin for kotlin runtime

- kotlin version: 2.3.21
- jvm target: java 21 (building needs a java 25 jdk)
- available minecraft versions: 1.21 and 26.2 (one jar for both)

Build
```
./gradlew build
```

## Adding `kotlin-reflect`
Use `-P reflect` to also shadow in `kotlin-reflect` library.
This is a big library and will roughly double the kotlin runtime size.
