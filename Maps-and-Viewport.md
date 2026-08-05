# Maps and Viewport

Opening a project that contains a `.mapgeo` loads the whole map into the 3D viewport, with materials, lightmaps and placed content.

## Two renderers

| | OpenGL viewport (main window) | DX11 Shader Preview window |
|---|---|---|
| Purpose | Everyday editing | Faithful look, using Riot's own compiled shaders |
| Shading | ReyEngine's approximation ("Riot Approx" mode gets close) | The game's actual DX11 shader bytecode |
| Editing | Full (selection, gizmos, painting) | Mirror of the scene with object moving |

The DX11 window needs the shader cache scanned once: **Tools ▸ Shaders ▸ Scan Riot Shaders**. Both renderers show the same scene state — edits apply live to both.

## Getting around

- Orbit / pan / zoom with the mouse; the camera keeps a sensible near plane at any distance, so close-ups do not clip and far views do not flicker.
- The **outliner** (left) groups the scene Unity-style: Meshes, Particles, Props, Probes, Sounds. Multi-selection, batch delete, temporary hide and persistent disable all work from there.
- Selecting an object shows its properties in the right-hand inspector; placements (particles, sounds, props) get a **transform gizmo** in the viewport.
- The toolbar toggles per-layer rendering: regions, the bucket grid, the skybox, debug shading modes, and the lighting mode (Dynamic / Baked / Combined).

## Visibility layers

Map meshes carry visibility flags — which team side, which dragon-soul variant of terrain, which game state shows them. The viewport filters follow the same rules the game uses, so what you see for a given dragon layer is what players get. Meshes can be reassigned to layers from the inspector.

## Changing the map

- **Materials**: every mesh's material is editable — see [Materials](Materials).
- **Add meshes**: import your own model and append it to the mapgeo.
- **Workshop** (**Tools ▸ Workshop…**): browse every material and particle the installed game ships, with thumbnails, and insert them into the open map.
- **Map Skin Switcher** (**Tools ▸ Map Skin Switcher…**): reroute the map to a different map skin safely, keeping gameplay identities and audio intact.
- **Recolor Textures** (**Tools ▸ Recolor Textures…**): batch hue / saturation / levels over many textures at once, with per-texture records the project remembers.

Every change stays in the project until you export — the installed game is never touched.
