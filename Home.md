# ReyEngine

ReyEngine is a desktop editor for League of Legends map and asset mods. It opens the game's own file formats directly — WAD archives, `.bin` property files, mapgeo geometry, textures, particles, audio banks and HUD definitions — and saves changes as surgical edits, so everything the game shipped and you did not touch stays byte-identical.

Download the latest release from the [Releases page](https://github.com/TheKillerey/ReyEngine/releases). The zip is self-contained; unzip and run `ReyEngine.App.exe`. No install, no .NET runtime needed.

## Where to start

| Page | What it covers |
|---|---|
| [Getting Started](Getting-Started) | First run: game folder, hash sync, opening your first map |
| [Projects](Projects) | Creating projects, importing `.fantome` mods, folder layout, exporting |
| [Maps and Viewport](Maps-and-Viewport) | The 3D viewport, renderers, visibility layers, moving objects |
| [Materials](Materials) | The Material Inspector: shaders, textures, UV, render state |
| [Particles](Particles) | The Particle Editor for VFX systems |
| [Audio](Audio) | Editing `.bnk` / `.wpk` audio banks |
| [HUD Editor](HUD-Editor) | Viewing and inspecting the in-game HUD layout |
| [Lighting and Baking](Lighting-and-Baking) | Sun, point lights, lightmap baking, Light.dat |
| [Legacy Maps](Legacy-Maps) | Viewing and porting old NVR / WGEO maps |
| [Tools and Mod Health](Tools-and-Mod-Health) | Workshop, validation, cleanup, patch updates |
| [Troubleshooting and FAQ](Troubleshooting-and-FAQ) | Common problems and what they actually mean |

## The one rule ReyEngine follows

Your installed game is treated as **read-only reference material**. ReyEngine never writes into the Riot game directory. Everything you change lives in your project folder, and the game only sees it when a mod loader injects your exported package.
