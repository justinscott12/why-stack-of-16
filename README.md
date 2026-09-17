# Why Stack of 16?

A Minecraft Fabric mod that bumps every item that normally stacks to 16 up to a full stack of 64.

## Features

- Raises the max stack size of all vanilla items that stack to 16 so they stack to 64 instead.
- Less inventory clutter for the items you carry in bulk, including:
  - Snowballs
  - Ender Pearls
  - Eggs
  - Honey Bottles
  - Potions, Splash Potions, and Lingering Potions
  - Signs
  - …and more
- Automatic — no configuration or commands.
- Works in singleplayer and on servers.

![example.png](src/main/resources/assets/why-stack-of-16/example.png)

## Usage

Install the mod and play as normal — affected items stack to 64 automatically. For stacks to sync correctly in multiplayer, install it on both the client and the server.

## Installation

1. Install [Fabric Loader](https://fabricmc.net/use/installer/)
2. Install [Fabric API](https://modrinth.com/mod/fabric-api)
3. Download the mod from [Modrinth](https://modrinth.com/mod/why-stack-16) or the Releases page
4. Place the jar in your `mods` folder

## Building

```bash
./gradlew clean build
```

The built jar lands in `build/libs/`. To run a dev client, use `./gradlew runClient`.

## Compatibility

- Minecraft: 26.2
- Fabric Loader: 0.19.3+
- Fabric API: 0.158.0+26.2

## License

This mod is licensed under the MIT License. See [LICENSE](LICENSE) for details.
