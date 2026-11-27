# Lighting and Baking

Everything lighting lives under **Tools ▸ Light**.

## Map lighting mode

**Tools ▸ Light ▸ Map Lighting** sets how the map is lit — **Dynamic lights**, **Baked lightmaps (use existing)** or **Baked lightmaps (bake now)** — and the viewport's lighting segment switches between **Dynamic** (live lights), **Baked** (lightmaps only) and **Combined** for comparison.

## The Lighting window

**Tools ▸ Light ▸ Lighting…** controls the scene light in the viewport:

- **Sun** — direction, colour, intensity and sky contribution, matching the map's `MapSunProperties`. **Save sun to map** writes them into the map's own bin (a writer that did not exist before v0.4.0); **Reset to map** reads them back.
- **Fog** — the map's environment fog, a height fog drawn the way the game's shaders draw it: **Fog enabled on this map**, the fog colour and alternate colour, the start and end heights, and how strongly emissive surfaces show through it in normal and low quality. It is part of the sun, so **Save sun to map** writes it too. Most shipped maps switch it off.
- **Screen fog (post effect)** — a **Height fog** and a **Depth fog** laid over the finished frame, the way the game's post effect does, each with its own switch, colour, start, end and strength. **Save screen fog to map** writes it into the map's bin and reads it back before keeping it; **Reset** returns to the map's values. No shipped map uses it, so it starts off.
- The viewport's **View ▸ Fog** shows or hides both fogs. Direct3D 11 draws the screen fog with Riot's own shader; OpenGL draws a port of it.
- **Lights** — add (**+ Add light**, or **+ Add spotlight**, see Spotlights below), move (gizmo in the viewport), recolour, set radius and intensity. The list supports multi-selection, *Delete selected*, *Remove all*, and bulk adjustment of strength and height with *Set all* and *Move all*. **Port lights into the map** turns a legacy map's point lights into real dynamic placements. **Show light position icons** toggles the markers; **Show ▸ Point-light range** in the viewport draws how far each light reaches, with the global radius multiplier folded in.
- **Lightmap** — the baked lightmap's contribution, and **Clean up lightmaps** to return them to their pre-bake state.

Lighting settings are **saved with the project per map**: reload the project or rebake and your sun and point lights come back exactly as configured.

## Per-light Strength

Select a point light in the outliner's Lights folder, or click it in the viewport. The Object inspector shows a **Point light** card. It has its own **Strength**: a slider for the common range and a number box for an exact value. The Lighting window's **Strength** slider is a global multiplier that works on top of each light's own strength.

What is saved depends on where the light came from:

- **A light placed in the map.** It comes from a `MapDynamicPointLight` in the map's `materials.bin`. If you change its strength and choose **Save to Mod**, only that light's `intensityScale` is written. Nothing else in the bin changes. The card says so under the controls. A light that has no matching entry in the bin keeps the old behaviour.
- **Position, radius and colour.** For placed lights these are not written back by Save to Mod. They reach the bin through **Port lights into the map**, which writes the lights in the Lighting window as `MapDynamicPointLight` placements and replaces any placements already there.
- **A Light.dat light or a light you added.** Light.dat has no strength field, so Save folds the strength into the light's colour.

The slider ends at 8, or higher if the light is authored brighter. The box accepts larger values. The Direct3D 11 preview draws strengths up to 64. A larger value is still written to the map.

## Spotlights

A spotlight is League's `MapDynamicSpotlight`. It is a light that shines along one direction in a square cone, like a stage lamp. It can also project a texture, called a cookie. Spotlights are map placements, so they load with the map's other placements and save into its `materials.bin`.

### Adding and finding spotlights

- **+ Add spotlight** is in the Lighting window next to **+ Add light**. It adds a spotlight above the gizmo, aimed down.
- The outliner has a **Spotlights** folder. A row shows NEW for an added spotlight, OFF for a disabled one and DEL for one marked for deletion.
- In the viewport a spotlight shows as its own icon. The **Light markers** tick (in the viewport's show options) turns these icons on and off. With the markers off, the icons stop being clickable.

### Moving and aiming

Select a spotlight and use the viewport gizmo to move and rotate it. A spotlight shines along its local minus Z. Moves and turns can be undone. While a spotlight is selected, the viewport draws its frustum as a wireframe. Use the wireframe to see where the light reaches. **Focus** in the inspector frames the camera on it.

### The Spotlight card in the Object inspector

- **Name** and a label line.
- **Strength**: a slider from 0 to 20 and a box that accepts up to 64. See the note on colour below.
- **Colour (linear, may exceed 1)**: R, G and B boxes.
- **Cone**: **fov** (the full opening angle in degrees, default 60), **aspect** (width over height, default 1), **near** (where the frustum starts, default 10) and **far** (how far it reaches, default 500). The light falls off in a straight line to nothing at far.
- **Cookie**: the projected texture. Enter a path in the map's WAD or project, or a 0x hash. An empty box gives a plain square pool of light. A soft round white disc gives a round pool.
- **Duplicate**, **Reset** (drops your edits) and **Delete**.

### Why brightness lives in the colour

The game's spotlight shader does not read an intensity field. It reads only the colour. So **Strength** here is the largest of R, G and B. Moving the slider scales R, G and B together and keeps the hue. If you want a brighter light, raise the strength, not a separate intensity.

### Where spotlights light the map

- **Direct3D 11:** a spotlight lights the map through Riot's own spot-light code while Dynamic lighting is on. The cone is a square frustum with a linear falloff and an optional cookie.
- **OpenGL:** a spotlight shows only its icon and its wireframe. It does not light the map. Switch to Direct3D 11 to see the light.
- Spotlights cast no shadows.
- Riot ships no spotlights on any map, but the 16.22 client draws them: a test map confirmed the light shines along local minus Z and that a round cookie gives a round pool. The exact brightness match between the editor and the game has not been measured, so check a new spotlight in the game.

## Baking

**Tools ▸ Light ▸ Bake Lighting…** bakes your dynamic lighting into the map:

- **Lightmap layout** — the bake uses the map's existing lightmap layout. **Generate Lightmap Layout** builds one for the meshes that have none, and an experimental option generates lightmap UVs for `SRX_DynamicEffect` meshes.
- **Atlas** and **Quality** — resolution, smooth normals for lighting, auto exposure.
- **Output** — compress as BC3 (Riot's format) and generate the full mip chain, so the result is a texture the client loads as its own.
- **Lightgrid** — bake the probe lightgrid (`lightgrid.dat`) as well. The lightgrid is what lights characters and props; the viewport samples it for placed props where they stand.
- **Experimental shader lightmaps** — enable lightmaps on shader families that do not carry them by default, including the legacy `SRX_Blend_Master` and `SRX_Blend_Chemtech_Decal` families ported Old SR atlases use.

Meshes whose materials cannot receive a lightmap are reported before the bake, so "why did this mesh not change" has an answer up front. Only shaders that support lightmaps get them enabled — enabling them blindly would break other materials.

## Light.dat (legacy maps)

Old maps light their world through `Light.dat` instead. **Load Light.dat…**, **Save Light.dat** and **Save Light.dat As…** read and write that format directly — used together with the [Legacy Maps](Legacy-Maps) workflow.
