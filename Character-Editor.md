# Character Editor

**Tools ▸ Character Editor…** opens champions straight from the installed game: pick a champion, one of its characters and a skin, and get a window that previews the model on Riot's own shaders and edits its materials, with its skeleton, animations, spells and effects attached.

## Picking a character

The Characters window lists **Champions**, the **Characters** each champion WAD holds (a champion's WAD carries more than the champion — pets, minions, props) and the **Skins** of the selected one. **Open in Preview** opens the character in the preview window.

## The preview window

The preview window is organised in sections:

- **Renderer** — OpenGL or **Direct3D 11**. On D3D11 the character draws through the game's compiled shaders with the skin's own render state, which is the faithful look; the shading dropdown offers Basic, Riot Approx and the debug views like the map viewport.
- **Model / Character / Submeshes** — load or unload a skin, show bones and the grid, and see every submesh with the material it draws with. Edits to a material show on both renderers as you make them.
- **State** — a champion's materials often do not draw what their values say: they are driven at runtime by whether the champion is dead, buffed or playing a particular animation. The state switch offers exactly the conditions the skin's own data defines, with a slider that walks the transition. **Alive** returns to the resting look.
- **Animations** — every clip the skin's animation graph names, with play / pause and replay.
- **Actions** — what the character does, built from the champion's own record: Q / W / E / R in the order the game lists them, move, recall and the basic attack, each with the clip, missile, windup frame and hit the record actually names. **Drive the character** aims casts at the cursor by their targeting kind, gates them by cooldown, walks into range first, and draws the cast-range ring on the ground.
- **Events / Champion VFX** — the skin's effects, grouped by animation events and full spell composites, playable at the model or at the **target dummy**.
- **Voice lines** — the skin's VO, played in place.
- **Arena / Map backdrop / NVR map / Skybox** — play the character on a map the game ships, on that map's own navigation grid, or in front of a legacy map or a skybox. The arena floor carries the map's own materials and lightmap.

## Materials

The material editor is the same one the map side uses — see [Materials](Materials) — with the runtime states above. A submesh with no material of its own inherits the skin's default material block, as the game does.

## Mobs and props on a map

A mob or animated prop placed on a map draws through the same pipeline in the map viewport, and **Open in Character Editor** in the inspector brings it here. See [Maps and Viewport](Maps-and-Viewport).

## Honest limits

- Composite caster effects have no authored bone in any game file, so they are placed at the character's root.
- Champion names shown in the game client come from the client plugin, not the game files; the editor shows the names the game files carry.
