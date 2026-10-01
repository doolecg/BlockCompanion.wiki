# Installation

Download from the [releases page](https://github.com/doolecg/BlockCompanion/releases/latest). Every release has one jar per loader and Minecraft version.

| File | For |
|---|---|
| `blockcompanion-fabric-1.21.1-<version>.jar` | Fabric, Minecraft 1.21.1 (needs [Fabric API](https://modrinth.com/mod/fabric-api)) |
| `blockcompanion-neoforge-1.21.1-<version>.jar` | NeoForge, Minecraft 1.21.1 |
| `blockcompanion-fabric-26.2-<version>.jar` | Fabric, Minecraft 26.2 (needs Fabric API) |
| `blockcompanion-neoforge-26.2-<version>.jar` | NeoForge, Minecraft 26.2 |
| `blockcompanion-fabric-26.3-<version>.jar` | Fabric, Minecraft 26.3 (needs Fabric API) |
| `blockcompanion-neoforge-26.3-<version>.jar` | NeoForge, Minecraft 26.3 |
| `blockcompanion-paper-<version>.jar` | Paper and Spigot servers, 1.21.1, 26.2 and 26.3 (goes in `plugins`) |

## The mod (client)

1. Download the jar for your loader and Minecraft version.
   Or let BlockDesigner do it: BlockCompanion Plugin's **Install mod...** puts the right jar into a game's `mods` folder.
2. Put it in your `mods` folder.
3. Put your BlockDesigner projects (`.bdproj`) and schematics in `<game folder>/blockcompanion/schematics`. The folder is made the first time you start the game, and the load screen has an **Open folder** button.

## The server plugin

Put `blockcompanion-paper-<version>.jar` in the server's `plugins` folder and restart. The same jar works on Paper and Spigot. See [Server Plugin](Server-Plugin).

## Updates

Updates are manual. BlockCompanion never contacts the internet or downloads anything. Get new versions from CurseForge or the GitHub releases page and replace the jar.
