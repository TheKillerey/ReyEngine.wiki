# ReyEngine

ReyEngine is a desktop editor for League of Legends map and asset mods. It opens the game's own file formats directly — WAD archives, `.bin` property files, mapgeo geometry, textures, particles, audio banks, HUD definitions, champion skins — and saves changes as surgical edits, so everything the game shipped and you did not touch stays byte-identical.

Download the latest release from the [Releases page](https://github.com/TheKillerey/ReyEngine/releases). Since v0.4.4 there are two downloads: an `.msi` that installs for the current user with no administrator rights and keeps itself up to date, and a portable `.zip` that runs from any folder. Both are self-contained; no .NET runtime is needed.

## Where to start

| Page | What it covers |
|---|---|
| [Getting Started](Getting-Started) | Installing, updates, the setup wizard, game folder, hash names |
| [Projects](Projects) | Creating projects, importing `.fantome` mods, folder layout, exporting, LTK Manager |
| [Maps and Viewport](Maps-and-Viewport) | The 3D viewport, the two renderers, overlays, the gizmo, face editing, cinematic capture |
| [Materials](Materials) | The material editor, the Materials window, bulk edits, the second UV set |
| [Workshop and Add Mesh](Workshop-and-Add-Mesh) | Reusing Riot's materials, particles and meshes, your own shelf, importing geometry |
| [Particles](Particles) | The Particle Editor for VFX systems |
| [Character Editor](Character-Editor) | Champions on Riot's own shaders: materials, animations, spells, the arena |
| [Audio](Audio) | Editing `.bnk` / `.wpk` audio banks |
| [HUD Editor](HUD-Editor) | Viewing and inspecting the in-game HUD layout |
| [Lighting and Baking](Lighting-and-Baking) | Sun, point lights, lightmap and lightgrid baking, Light.dat |
| [Legacy Maps](Legacy-Maps) | Viewing and porting old NVR / WGEO maps, with their particles, sounds and lights |
| [Blender Link](Blender-Link) | Editing map geometry in Blender and pushing it back |
| [Tools and Mod Health](Tools-and-Mod-Health) | Validation, cleanup, patch updates, ritobin editing, the map skin switcher |
| [Preferences](Preferences) | Themes, a background picture, updates, camera, keybinds, the Blender add-on |
| [Troubleshooting and FAQ](Troubleshooting-and-FAQ) | Common problems and what they actually mean |

## The one rule ReyEngine follows

Your installed game is treated as **read-only reference material**. ReyEngine never writes into the Riot game directory. Everything you change lives in your project folder, and the game only sees it when a mod loader injects your exported package.

## New in this release

After an update, the menu entries whose capability changed carry a subtle glow. **Help ▸ What's New…** lists every feature by release, marks the ones this install has not acknowledged, and its *Got it* puts the glow out. The full notes of every release are on the [Releases page](https://github.com/TheKillerey/ReyEngine/releases); the app shows the same notes when it offers an update.
