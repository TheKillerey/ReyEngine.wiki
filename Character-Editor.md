# Character Editor

**Tools ▸ Character Editor…** opens champions straight from the installed game: pick a champion, one of its characters and a skin, and get a window that previews the model on Riot's own shaders and edits its materials, with its skeleton, animations, spells and effects attached. Use it to check a skin edit, recolor, or chroma looks right before it ships, or to see exactly what effects and clips a champion's skin carries.

## Picking a character

**Tools ▸ Character Editor…** opens one window. The picker is on its left and looks like the League client:

- **Character** lists the champions as portrait tiles. Type in **Search champions** to filter them. A tile marked PRJ is a character that lives in your project.
- **Form or companion** appears when the champion's WAD also holds pets, summons or second forms. Each one is a full character with its own skins.
- **Skins** shows a card for every skin. Click a card to load that skin.
- **Chromas** shows a colour swatch for each chroma of the selected skin. Hover a swatch to see its name and picture. Click it to load that chroma.
- **Submeshes** lists every submesh with the material it draws with. Tick a row to show it. Click a row to outline it and open its material. **Auto**, **All** and **None** set the ticks in bulk.

The portraits, splash cards and ability icons come from the game client's own files. Until an image is read, a letter or number stands in for it.

## The preview window

The window has a toolbar over the viewport and five tabs on the right: **Material**, **Animate**, **Play**, **Scene** and **Chroma**.

### The stage

The champion stands on Summoner's Rift (Map11) next to a target dummy. The map loads by itself when a champion is shown. There is no map picker and no manual play.

The toolbar has these toggles: **Dummy**, **Grid**, **SFX**, a shading dropdown, **Wire**, **Bones** and **Cull**.

The Map11 stage takes about 4 GB of memory. Changing the champion swaps only the champion, not the stage.

### Play tab

The Play tab runs the champion's abilities on the stage. The abilities are generated from the champion's own game data.

- **Simulation** lists the passive, Q, W, E and R, plus helper and summoned-unit casts. Each row shows the client's ability icon and a status: OK, PARTIAL or BLOCKED. Hover the status to see the reasons. Each row has its own **Play** button.
- **Play selected** runs the selected row.
- **Showcase** plays P, Q, W, E, R and the extras one after the other. The scene is reset between them.
- **Replay** runs the last ability again from a clean scene.
- **Pause** freezes the pose, the movement and the effects together. The button then reads Resume.
- **Stop / Reset** stops everything, clears the effects and puts the champion and the dummy back.
- **Speed** offers 0.25x, 0.5x, 1x, 1.5x and 2x.
- **Video** shows when an ability is selected and a video is available. The poster loads when you select the ability. **Video** downloads Riot's clip once, then opens it in your default player. It needs an internet connection the first time. The clip is kept on disk afterwards.

A status line and a short log under the list say what the simulation did.

Two more cards sit under the simulation:

- **Environment** has **Follow**, which keeps the camera on the champion and the dummy, and **Reset scene**, which puts both back, stops playback and effects, and reframes the camera. The **Range** buttons Q, W, E and R pin that ability's cast-range ring on the ground. A cast also shows its own ring for a moment.
- **Target Dummy** has X, Y and Z boxes and a **Reset** button. Its stage position is 500 units in front of the champion. Tick **Move dummy (show the gizmo)** to drag it in the viewport. Tick **Play selected VFX at dummy** to send a hand-picked effect to it. Effects named `*_tar*` go to the dummy by themselves. This card shows only while the **Dummy** toggle is on.

A few champions have mechanics that game data alone cannot express, so ReyEngine scripts them. Examples are Kalista (Sentinel, spear stacks, the R pull and fling), Talon (Q leap and E wall vault) and Brand (passive stacks on the dummy).

### Animate tab

- **Actions** lists what the character does: Q, W, E and R, move, recall and the basic attack. Each row shows its clip. **Replay** and **Stop** act on the selected row.
- **Animations** lists every clip the skin's animation graph names. This is plain clip playback with no effects or sounds. It has step buttons, **Play / Pause**, a loop toggle and a speed control.
- **Events** plays an animation event or a spell composite with its effects. Spell composites are assembled from Riot's naming, so the timing between caster, missile and target is approximate. **Caster bone** picks the bone for composites that have no authored bone.
- **Voice lines** plays the skin's voice lines.
- **Champion VFX** plays one of the skin's effects. See the next section.

The champion returns to its idle when a clip ends. Idle variants alternate by Riot's weights. `Idle_In` plays once after the skin loads.

### Champion effects and conditional effects

The **Champion VFX** card on the Animate tab holds:

- A picker for a single effect and **Stop VFX**.
- **Idle effects**, a tick for the skin's always-on effects that ride named bones. They play under everything else, so untick it to look at one effect alone.
- Conditional effects, shown as toggle buttons under "conditional effect(s) active". These effects run only while a buff, state or piece of gear holds, for example Ahri's orb or Kai'Sa's engine glow. The toggles are the conditions the skin's own data asks about.
- A **Rig** (Still, Burst, Missile, Trail) for a hand-picked effect. A spell composite and a clip effect move on their own, so the rig does not apply to them.

Effects that Riot authored inside the idle clip also play. Annie's hand flame is one.

### Material tab

The Material tab shows when the skin has a material to edit. It holds the material editor described under [Materials](Materials), with the **State** card above it.

**State** offers the conditions the skin's own material drivers define, such as dead or buffed. A champion's materials often do not draw what their values say, because the game drives them at runtime. Switch a condition on, then use **Since** to walk the transition. **Alive** returns to the resting look. State shows only on Direct3D 11. The OpenGL preview approximates the materials and ignores the state.

### Scene tab

- **Model** scales the champion on screen from 0.1x to 5x. **1x** resets it. The skin's own `skinScale` is applied on top of this, so the champion is drawn at the size the game draws it. Effects that hang on bones follow that scale.
- **Renderer** has the **Direct3D 11** tick. On D3D11 the character draws through the game's compiled shaders with the skin's own render state, bloom included. That is the faithful look. **Bake tangents** writes MikkTSpace tangents into the skin's `.skn`, so a normal-mapped skin has the tangents its shader reads. Right-clicking a `.skn` in the asset tree and choosing **Bake Tangents (PBR)** does the same. A Riot mesh is written into the project. A project file is rewritten in place.
- **Skybox** and **NVR map** are optional backdrops with their own settings.

### Chroma tab

The Chroma tab shows when the skin has a chroma card. It has two parts.

- **Body recolour** applies one colour change to the body textures and colour parameters. The controls are hue, saturation, brightness, strength, colourise, a hue range and a grey guard. The change shows live on the character. **Apply & Save** writes it into the project. **Reset sliders** and **Revert saved** undo it.
- **Chroma** with **Scan colours** lists every colour the skin draws, for the body and for its effects. This list is read-only.

## Materials

The material editor is the same one the map side uses — see [Materials](Materials) — with the runtime states above. A submesh with no material of its own inherits the skin's default material block — its diffuse, self-illumination, fresnel, reflection, gloss, emissive, brush alpha, cast-shadows and skin-scale settings are all listed and editable, and any of the 43 fields the schema declares can be added at the value the game already assumes. A submesh can also be given a material of its own, starting from the texture it already draws with so nothing changes appearance; from there its shader, samplers and parameters are ordinary edits.

A skin's submesh lists get editors of their own: `initialSubmeshToHide` and the other "to hide" fields a checklist of the mesh's submeshes, and `submeshRenderOrder` an ordered list. Hiding a submesh updates the preview at once. A material that lives in a linked bin (the Nexus glass, for one) loads and draws, and is shown read-only as an external material.

## Turning an old character into a placeable prop

**Tools ▸ Import character folder…** (the Character Creator) reads an old character folder of any age — mesh, skeleton, animations, texture — brings outdated files to the format the game writes today (skins to 4.1, the pre-2015 rig to the current one, animations to version 5), writes the three `.bin` files a placed character needs in the shape Riot's own scenery props use, and places the result on the open map at the gizmo. A mesh whose bones the skeleton lacks is refused rather than placed broken; an animation that moves none of the skeleton's joints is left out and reported.

**Tools ▸ Add prop to map…** does the placing step alone: it lists every character the open map's package already carries — camps, turrets, anything imported — and places one as scenery with the idle it should play.

Both windows offer **Client-side prop** (ticked by default), which places the prop the way Riot places its own decorations (a `MapAnimatedProp`, drawn by the game client) rather than as a gameplay character placement. Character placements are spawned by the game's server, which a mod cannot reach, so a prop placed the old way never actually appeared in game; a client-side prop does. Both windows also offer **Appear after N s**, which keeps the prop hidden until the match clock reaches that time — useful for anything that should show up mid-game rather than at spawn. See [Maps and Viewport](Maps-and-Viewport) for editing a prop once it is placed.

## Mobs and props on a map

A mob or animated prop placed on a map draws through the same pipeline in the map viewport, and **Open in Character Editor** in the inspector brings it here. See [Maps and Viewport](Maps-and-Viewport).

## Honest limits

- Not every ability is fully simulated. Detonations, transforms and some displacements are still missing. A few abilities, such as Ezreal's passive and Zilean's W, are known to be incomplete. The status next to each ability says OK, PARTIAL or BLOCKED.
- The target dummy has no skeleton. Effect shells meant for an enemy's body are not drawn on it.
- Composite caster effects have no authored bone in any game file, so they are placed at the character's root unless you pick a caster bone.
- The bloom on Direct3D 11 was calibrated against one in-game screenshot. It is close to the game, not Riot's exact formula.
- The State card needs Direct3D 11.
- Champion names shown in the game client come from the client plugin, not the game files. Where the editor cannot read the client's names, it shows the names the game files carry.
