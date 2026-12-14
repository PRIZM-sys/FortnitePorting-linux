# Note:
I am a hobbyist programmer. I'm not very experienced in .NET applications, and I WILL NOT use AI chatbots to code for me. As such, this project WILL have bugs- Install and use at your own risk!

Below is a modified version of the original README, with changes relevant to this version.

<div align="center">

# Fortnite Porting


[![Discord](https://img.shields.io/discord/866821077769781249?logo=discord&logoColor=white&label=Discord&color=7289da)](https://discord.gg/fortniteporting)
[![Blender](https://img.shields.io/badge/Blender-4.2+-blue?logo=blender&logoColor=white&color=orange)](https://www.blender.org/download/)
[![Unreal](https://img.shields.io/badge/Unreal-5.8-blue?logo=unreal-engine&logoColor=white&color=white)](https://www.unrealengine.com/en-US/download)
[![Release](https://img.shields.io/github/release/h4lfheart/FortnitePorting)](../../releases/latest)
[![Downloads](https://img.shields.io/github/downloads/h4lfheart/FortnitePorting/total?color=green)](../../releases)

<img alt="Fortnite Porting" src=".github/cover.png" />

</div>

## Requirements

- Linux x64 - Other architectures are untested.
- A local Fortnite installation or wifi strong enough for On-Demand mode
- [Blender 4.2+](https://www.blender.org/download/) and/or [Unreal Engine 5.8+](https://www.unrealengine.com/en-US/download) for live import

Blender and Unreal Engine are only required when exporting directly to those applications. Assets can also be exported to a folder.

## Installation

There are currently no prebuilt executables for my fork of FortnitePorting-linux. Please refer to [Building from Source.](https://github.com/PRIZM-sys/FortnitePorting-linux/tree/main#building-from-source)

## Export Targets

| Target | Details |
| --- | --- |
| **Blender** | Live import through the Fortnite Porting Blender extension |
| **Unreal Engine** | Live import through the Fortnite Porting and UEFormat plugins |
| **Assets Folder** | Offline export to the default Fortnite Porting assets directory while maintaining folder structure |
| **Custom Folder** | Offline export to a directory of your choice without maintaining folder structure |

---

## Building from Source

Fortnite Porting requires the [.NET SDK](https://dotnet.microsoft.com/download) to build. This fork is made specifically to target Linux x64.

Clone the repository with its submodules:

```sh
git clone https://github.com/PRIZM-sys/FortnitePorting-linux --recursive
```

From FortnitePorting-linux/src/, publish a self-contained build:

```sh
dotnet publish FortnitePorting -c Release --self-contained -r linux-x64 -o "./Release" -p:PublishSingleFile=true -p:DebugType=None -p:DebugSymbols=false -p:IncludeNativeLibrariesForSelfExtract=true
```
This will create a single executable file.

## Links (NOT mine - Do not report issues through these links!)

- [Original project's Website](https://fortniteporting.app)
- [Original project's Discord](https://discord.gg/fortniteporting)
- [Original project's GitHub](https://github.com/h4lfheart/FortnitePorting)
- [Support h4lfheart on Ko-fi](https://ko-fi.com/h4lfheart)

## License

Fortnite Porting is distributed under the [GNU General Public License v3.0](LICENSE).

Fortnite Porting is an independent project and is not affiliated with, endorsed by, or sponsored by Epic Games. Fortnite and related marks are trademarks of Epic Games. You are responsible for ensuring that your use of exported assets complies with applicable licenses and terms.

---

## Contributors

- [Chippy](https://github.com/Bmarquez1997) - Material system and export feature development.
- [Ghost](https://github.com/GhostScissors) - RADA and BINKA audio decoders and asset deserialization fixes.
- [Asval](https://github.com/4sval) - Inspiration for Fortnite Porting and a primary contributor to [CUE4Parse](https://github.com/FabianFG/CUE4Parse).
- [GMatrix](https://github.com/GMatrixGames) - AES key and mapping infrastructure through UEDB.
- [Marcel](https://github.com/Ka1serM) - Unreal Engine and UEFormat plugins, world export features, and project inspiration.
- [MountainFlash](https://github.com/MinshuG) - Inspiration for the project's early automation.
- [RedHaze](https://github.com/RedHaze) - Pose Asset processing and UEFormat pose export groundwork.

Thank you to everyone who has contributed to Fortnite Porting throughout its development!!
