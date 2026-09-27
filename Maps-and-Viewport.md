# Maps and Viewport

This is where most map work happens: the 3D view of the map you are modding, and the tools around it for selecting, editing and placing things in it. A `.mapgeo` is the file League stores a map's geometry in; its materials and placed content live in the `materials.bin` beside it. Opening a project that contains one loads the whole map into the 3D viewport, with materials, lightmaps, placed content and — since v0.4.4 — the mobs and props the map places, animated and lit where they stand.

## Two renderers, one viewport

The main viewport draws with OpenGL by default. **Display ▸ Direct3D 11 renderer** switches the same viewport to Riot's own compiled shaders, which is the faithful look: every material draws exactly as the game draws it. Four options need the D3D11 renderer — **Play shader + particle animation**, **Bloom**, **Sun shadows** and **Game depth rules**.

The D3D11 renderer needs the game's shader cache scanned once: **Tools ▸ Shaders ▸ Scan Riot Shaders**. Both renderers show the same scene state, and edits apply live to both.

The shading dropdown at the left of the toolbar picks **Basic**, **Riot Approx**, or one of thirteen **Debug** views (base colour, alpha, normals, mask, emissive, matcap, UV checker, specular, vertex colour, lightmap, face orientation, two-sided, mirrored). Riot Approx is Basic plus rim, matcap, emissive and specular, each gated per material — only a small fraction of shipped map materials enable any of them, so the two look identical on most maps, and that is correct. In D3D11 both draw Riot's own shader and are identical always.

**Game Mode** on the toolbar is one switch for "show me what the game shows": Riot's depth and culling rules, no editor decoration.

## The toolbar

| Menu | What it holds |
|---|---|
| **Display ▾** | Wireframe overlay, Respect material culling, the D3D11 renderer and its four options, Render-region meshes, and the **skybox** — League ships hundreds; pick one or use your own image. |
| **Overlays ▾** | Editor decoration drawn over the map: audio placements, mobs and animated props, particle systems, point-light markers, probes and placeables, **point-light range** (a wire ball at each light showing how far it actually reaches, with the global radius multiplier folded in), icons through geometry, bounding boxes, skeleton bones, the culling bucket grid and the bake volume. The badge on the button counts what is on. |
| **NavGrid** | The map's navigation grid on its 50-unit lattice. Click to switch it on; the arrow chooses which flags to draw. The flags are not named by the file — the editor reports each mask and how many cells carry it, and you decide what it is by looking at where it lands. The gameplay bush is one of them. |
| **Tools ▾** | **Add Mesh…**, **Workshop…**, Reload Map, and **Rebuild Bucket Grids** with a height filter for what gets baked into the culling grid. |
| **Frame** | Frame the camera on the loaded content. |

The lighting mode segment (**Dynamic / Baked / Combined**) and the gizmo bar (**Move / Rotate / Scale**, Local or World axes, **Snap**, **Faces**) sit in the viewport as well.

## Getting around

- Orbit with the left mouse button, pan with Shift + left button, zoom with the wheel. Sensitivity, inversion and movement speed are under **Preferences ▸ Camera**; the keys under **Preferences ▸ Controls**.
- The **outliner** (left) is one hierarchy: Meshes (grouped by visibility layer), Particles, Mobs / Props, Reflection Probes, Sounds, Lights, Added Meshes and the Bucket Grid. Multi-selection, batch delete, temporary hide and persistent disable all work from there; a row marked *OFF* is disabled, *DEL* is marked for deletion.
- Selecting anything shows it in the right-hand inspector, which has three tabs: **Object** (the selected thing), **Map** (visibility layers, map graphics features, the gameplay texture) and **Asset** (the file behind it).
- Placements — particles, sounds, props, lights, probes — get the **transform gizmo**: solid arrows, rings and boxes drawn at a fixed size on screen, always on top. Several placed particles or materials can be selected together and edited in one shared inspector; mixed values read as "—", and the whole edit is one undo step.
- Viewport icons are depth-tested by default, so a marker says *where* something is. **Overlays ▸ Icons through geometry** shows every icon regardless of what covers it.

## Face editing

**Faces** on the gizmo bar switches the viewport to face mode: click a face of the map to select it, Ctrl+click to add or remove, Esc to clear. Delete removes the selected faces, F flips them, and the gizmo moves, extrudes and insets them. Nothing reaches the file until you save; a deleted face is collapsed to zero area rather than cut out, so the mapgeo keeps its layout.

## Visibility layers

Map meshes carry visibility flags — which team side, which dragon-soul variant of terrain, which game state shows them. The viewport filters follow the same rules the game uses, so what you see for a given dragon layer is what players get. Meshes can be reassigned to layers from the **Map** tab.

## Mobs and props

A placed mob or animated prop draws through the character pipeline: Riot's skinned shaders in D3D11, the character materials in OpenGL, at the scale its skin `.bin` sets, and lit by the map's lightgrid where it stands. It plays its idle by default; the **Object** tab offers every clip its skin's animation graph names, and **Open in Character Editor** takes the prop to the [Character Editor](Character-Editor). Riot's own animated props — the Summoner's Rift ducks, the TFT board pieces — load and animate in the viewport too, up to 144 per map. A prop can be moved, turned and scaled with the gizmo like any other placement, in one undo step; a prop you never touch keeps the transform it shipped with.

A prop placed by [Add prop to map or the Character Creator](Character-Editor) is, by default, a **client-side prop**: the game client spawns it itself, the same way it spawns particles, instead of relying on the server to create a gameplay character. The **Object** tab for a selected client-side prop shows its **Appear after** time in seconds — edit it and press *Save Map Content Edits*; `0` removes the delay. A prop placed before this existed is an ordinary character placement; its inspector offers **Convert to client-side prop**, which rewrites it in place (same position, rotation, skin, idle). Conversion is refused, with a reason, for gameplay units (turrets, inhibitors, the nexus, camps), placements on a special character record, and Riot's own placements — since the server spawns those anyway, a converted copy would just appear on top of the original.

## Changing the map

- **Materials**: every mesh's material is editable — see [Materials](Materials).
- **Add Mesh** and the **Workshop**: bring in your own geometry, or anything Riot ships — see [Workshop and Add Mesh](Workshop-and-Add-Mesh).
- **Map Skin Switcher** (**Tools ▸ Map Skin Switcher…**): reroute the map to a different map skin safely, and optionally carry the turret, minion and nexus skins that skin forces — see [Tools and Mod Health](Tools-and-Mod-Health).
- **Recolor Textures** (**Tools ▸ Recolor Textures…**): batch hue / saturation / levels over many textures at once, with per-texture records the project remembers.
- **Map graphics features** (inspector, **Map** tab): the per-map feature flags, filled from a map Riot ships with them, with a guard for the five features Riot never ships.
- **Fix Jade Champion Projections** (inspector, **Map** tab): on maps where every champion plays its jade variant (the Harrowing among them), those old effects lay flat, hard-edged glows across the ground. This button switches off the ground-projection sprites for every champion in your installed game and stages the result into the project as its own switchable layer (see [Projects](Projects) for content layers). Riot rewrites these files every patch, so run it again after each one.
- **Lift Decals** (inspector, **Map** tab): raises a ported decal overlay a set distance off the ground it was welded to, as one undoable edit — useful when a decal z-fights with the terrain under it.

Every change stays in the project until you export — the installed game is never touched.

Point lights: both renderers now read up to 1,024 lights per map (Direct3D 11 used to stop at 256, which left some torches on light-heavy maps unlit).

## Cinematic Capture

**Tools ▸ Cinematic Capture…** flies a camera through the map on keyframes and exports the move as a numbered PNG sequence. Add keyframes from the current camera, go to and re-record them, space them evenly, set per-move timing and blending, preview the move in the viewport, then **Capture Sequence**. Every frame renders at a fixed time step, so the result is smooth whatever the viewport is doing and identical on every run. The editor stays usable while it exports: frames render between the editor's own work, PNGs are encoded on other cores, and the live viewport keeps flying the shot as it is captured. Cancelling finishes the frames already rendered rather than leaving a truncated sequence.

## Frame performance

The viewport's status line breaks the frame time down by cost — particles (camera gate, simulation, mesh/ribbon build, upload), animated props, and how many particle systems or prop meshes are still warming in under their time budget — instead of one combined number. A camera swing that brings a lot of new content into view no longer stalls the frame: particle systems and prop meshes stream in a few at a time over several frames rather than loading all at once.
