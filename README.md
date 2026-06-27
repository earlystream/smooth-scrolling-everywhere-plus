# Smooth Scrolling Everywhere Plus

Smooth Scrolling Everywhere Plus is a maintained Fabric continuation that adds smooth scrolling, configurable scrolling speed, and polished scrolling animations throughout Minecraft's user interfaces.

## Target

- Minecraft 1.21.11
- Fabric Loader 0.19.3+
- Java 21+
- Optional Mod Menu integration

## Features

- Smooth animated scrolling for vanilla entry lists and scrollable widgets.
- Configurable speed multiplier, animation duration, easing mode, overscroll, reverse scrolling, horizontal wheel handling, and per-screen exclusions.
- Client-only Fabric metadata so the mod is not required on servers.
- JSON configuration stored at `config/smoothscrollingeverywhereplus.json`.

## Build

```bash
./gradlew clean build
```

The release JAR is written to `build/libs/` and uses the `smooth-scrolling-everywhere-plus` artifact name.

## Credits

Smooth Scrolling Everywhere Plus is based on Smooth Scrolling Everywhere by shedaniel.

Original project:
https://github.com/shedaniel/SmoothScrollingEverywhere

The original code was distributed under the Apache License, Version 2.0.

## License

This project uses a mixed-licensing structure. Copied or derived Smooth Scrolling Everywhere code remains under Apache-2.0. Plus-specific code, branding, documentation, textures, configuration systems, and other material owned by earlystream are covered by `LICENSE.txt`.

See `NOTICE.txt` and `THIRD_PARTY_LICENSES/Apache-2.0.txt` for attribution and third-party license details.
