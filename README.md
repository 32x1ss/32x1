# RealSky

A client-side Fabric mod (**Minecraft 1.20.1 – 1.21.11**) that overhauls Minecraft's sky with dynamic sky domes, layered clouds, custom celestial bodies, atmospheric effects, and an in-game studio GUI.

## Features
- **Dynamic Sky & Horizon Fog**: Smoothly blends sky gradients and horizon fog with your active preset while keeping vanilla underwater, lava, and blindness fog intact.
- **Layered Clouds & Celestial Rendering**: Customizable cloud layers, sun, moon, and starry night skies that react to time of day and weather.
- **Atmospheric Effects**: Built-in support for auroras, shooting stars, and twilight/sunset glow.
- **Built-in Presets & Custom Sky Packs**: Choose from curated presets or import your own custom sky packs directly in-game (including drag-and-drop support).
- **In-Game Sky Studio**: Press **`K`** (configurable) or open via **Mod Menu** to preview and customize presets, fog intensity, clouds, and effects in real time.

## Supported Versions
Built as a multi-version **Stonecutter** project targeting:
- `1.20.1`, `1.20.4`, `1.20.6`
- `1.21.1`, `1.21.4`, `1.21.5`, `1.21.8`, `1.21.10`, `1.21.11`

## Requirements
- [Fabric Loader](https://fabricmc.net/)
- [Fabric API](https://modrinth.com/mod/fabric-api)
- *(Optional)* [Mod Menu](https://modrinth.com/mod/modmenu) for accessing the Sky Studio from the Mods screen.

## Building from Source
This project uses **Stonecutter** to manage all Minecraft versions from a single codebase:

```bash
# Switch active version and build a specific target (e.g., 1.21.11)
./gradlew "Set active project to 1.21.11"
./gradlew :1.21.11:build
```

Built JARs are output to `versions/<mc_version>/build/libs/`.
