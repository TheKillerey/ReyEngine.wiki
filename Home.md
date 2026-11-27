<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/reyengine-logo-wide-on-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="images/reyengine-logo-wide-on-light.png" />
    <img src="images/reyengine-logo-wide-on-light.png" width="420" alt="ReyEngine" />
  </picture>
</p>

# Welcome to the ReyEngine wiki

ReyEngine is a desktop editor for League of Legends mods. It opens the game's own files — maps, champions, particle effects, sounds, the HUD — shows them the way the game draws them, and lets you change them. Your changes live in a project folder and are packed into a mod that a mod loader injects into the game. The installed game itself is never modified.

## New here? Start with these

1. **[Start Here](Start-Here)** — what you need, how a mod reaches the game, and the words you will keep seeing.
2. **[Your first project](Tutorial-First-Project)** — install, create a project, make one change, and see it in game.
3. Pick a first real mod:
   - [Recolor a map](Tutorial-Recolor-a-Map) — turn Summoner's Rift into a night or winter map.
   - [Play on a different map skin](Tutorial-Map-Skin-Switch) — force a shipped map skin onto a normal game.
   - [Place a prop](Tutorial-Place-a-Prop) — put a decoration on a map that really appears in game.

Stuck on a word like *WAD*, *bin* or *override*? The [Glossary](Glossary) explains them in one or two sentences each. Something went wrong? See [Troubleshooting and FAQ](Troubleshooting-and-FAQ).

## Reference: every part of the editor

**Basics**

| Page | What it covers |
|---|---|
| [Getting Started](Getting-Started) | Installing, updates, the setup wizard, game folder, file names (hashes) |
| [Projects](Projects) | Creating projects, importing `.fantome` mods, folder layout, exporting, content layers, LTK Manager |
| [Maps and Viewport](Maps-and-Viewport) | Opening maps, the 3D viewport and its toolbar, TFT board stages and map events, the gizmo, face editing, Cinematic Capture |
| [Preferences](Preferences) | Themes, a background picture, updates, camera, keybinds, the Blender add-on |

**Editors**

| Page | What it covers |
|---|---|
| [Materials](Materials) | The material editor, the Materials window, bulk edits, the second UV set |
| [Workshop and Add Mesh](Workshop-and-Add-Mesh) | Reusing Riot's materials, particles and meshes, your own shelf, importing geometry, props |
| [Particles](Particles) | The Particle Editor for VFX systems |
| [Character Editor](Character-Editor) | Champions on Riot's own shaders: skin picker, Map11 stage, ability simulation, materials, animations, effects |
| [Audio](Audio) | Editing `.bnk` / `.wpk` audio banks |
| [HUD Editor](HUD-Editor) | Viewing and inspecting the in-game HUD layout |
| [Lighting and Baking](Lighting-and-Baking) | Sun, point lights and strength, spotlights, lightmap and lightgrid baking, Light.dat |

**Advanced**

| Page | What it covers |
|---|---|
| [Legacy Maps](Legacy-Maps) | Viewing and porting old NVR / WGEO maps, with their particles, sounds and lights |
| [Blender Link](Blender-Link) | Editing map geometry in Blender and pushing it back |
| [Tools and Mod Health](Tools-and-Mod-Health) | Validation, cleanup, patch updates, ritobin editing, the Map Skin Switcher |

**Showcase**

| Page | What it covers |
|---|---|
| [Map Gallery](Map-Gallery) | 28 short recordings of maps and map skins, made in ReyEngine's viewport |

## The one rule ReyEngine follows

Your installed game is treated as **read-only reference material**. ReyEngine never writes into the Riot game directory. Everything you change lives in your project folder, and the game only sees it when a mod loader injects your exported package.

## New in this release

v0.5.0 made Direct3D 11 the default renderer and added map previews in the Content Browser, TFT board stages, map events, the game's fog, the critters and decorations every map places by itself, and forces, a Move handle and emission surfaces in the Particle Editor.

After an update, the menu entries whose capability changed carry a subtle glow. **Help ▸ What's New…** lists every feature by release, marks the ones this install has not acknowledged, and its *Got it* puts the glow out. The full notes of every release are on the [Releases page](https://github.com/TheKillerey/ReyEngine/releases); the app shows the same notes when it offers an update.
