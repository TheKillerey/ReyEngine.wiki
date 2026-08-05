# Materials

The Material Inspector (redesigned in v0.3.0) lives in the right-hand panel when a materials bin is loaded. It has three tabs: **Overview**, **Materials** and **Shaders**.

## The header

Every asset shows four fields at the top: **Asset** (name, full path on hover, copy button), **Type**, **Source** (Project Override / Project Folder / Project WAD / Riot Reference) and **Size**. A `MODIFIED` badge appears once you have unsaved-to-override edits.

## Materials tab

Pick a material from the **dropdown** at the top — searchable, with an *Only unresolved* filter (materials whose textures do not resolve) and *Show modified only*. The material ball next to the header is a live preview: the diffuse texture on a lit sphere, through the material's UV transform. It shows texture, tiling and shape — for the true in-game look use the DX11 Shader Preview or the viewport's Riot Approx mode.

One material is shown at a time, in sections:

- **General** — the shader (autocomplete from every shader the document uses or the game knows), and the **UV transform**: scale and offset, editable. Values are written into the material's own UV parameters, so undo and live preview treat it like any parameter edit. The status line reminds you: the shader must actually read those parameters for tiling to apply in game (most tiling shaders do). Use `.` as the decimal separator.
- **Samplers** — every bound texture with an always-on thumbnail, the path (editable, Enter applies), and Open / Copy / Replace Texture / remove. `⚠` means the path resolves nowhere in the project or references; `?` means the current shader declares no sampler by that name and will ignore it. *+ Add Sampler* adds a slot; chips list samplers the selected shader supports but the material does not bind yet.
- **Render State** — the real `.bin` fields: back-face culling, alpha blending, source and destination blend factors.
- **Derived** — read-only values the game computes (depth write, alpha cutout, two-sided lighting) with hints naming the field that drives each one.
- **Switches & Macros** — feature switches, and `shaderMacros` defines. Macros select precompiled DX11 shader permutations: an unsupported combination can crash the game, and *removing* a macro is not the same as unticking it (absent means the shader's own default applies).
- **Parameters** — every numeric parameter, editable, with colour swatches for tint-like values and the ability to add or remove parameters.
- **Advanced** — copy name, revert this material, and **Use most-used Riot material setup**: loads real materials from the installed patch and applies the most frequent parameter / switch / macro / render-state combination for this shader, keeping your texture paths.

The **Live** checkbox pushes every edit to the viewport automatically (debounced); **Apply (preview)** does it once; **Save To Override** persists to the project; **Revert All** discards.

## Shaders tab

Document-wide machinery:

- **Shader binding** — which game install the shader catalogue is read from (Live and PBE differ).
- **Bulk material setup** — apply each shader's most-used Riot setup to *every* material in the file at once.
- **Bulk shader replace** — swap one shader for another on every material using it, keeping compatible authored values. One undoable operation.

## Overview tab

Mesh statistics, submesh material assignments, animation playback for skinned meshes, champion VFX triggers, and map geometry statistics — as labelled rows.
