# Legacy Maps

Before mapgeo, League maps shipped as `room.nvr` (and even earlier, `room.wgeo`) with `Light.dat` lighting and TGA/DDS textures. ReyEngine both **views** these maps and **ports** them into modern mapgeo projects.

## Viewing

**File ▸ Open Legacy Map (NVR)…** loads an old map for inspection: geometry, textures (including TGA-era maps), and `Light.dat` lighting. Old Summoner's Rift, Twisted Treeline-era maps and similar all open this way.

## Porting into a modern map

**Tools ▸ Port Legacy NVR / WGEO into Open Map…** converts a legacy scene *into the currently open mapgeo project*:

- Geometry becomes mapgeo meshes with rebuilt culling grids and render regions.
- Every legacy texture is converted to the game's `.tex` format and bound through a real runtime material — not a generic override the game would ignore.
- Port shaders are authored to match how the legacy surfaces rendered (including terrain blends and grass data), with materials de-duplicated only when their complete texture sets genuinely match.
- An optional **alignment offset** places the imported world correctly relative to the destination map.
- Re-porting is **deterministic**: running the port again cleans up its previous output first (selectably), instead of stacking duplicates.

The result is a normal mapgeo project — everything in [Maps and Viewport](Maps-and-Viewport), [Materials](Materials) and [Lighting and Baking](Lighting-and-Baking) applies to it, and it exports like any other mod.

Experimental baked-light support extends to the legacy `SRX_Blend_Master` / `SRX_Blend_Chemtech_Decal` material families, so ported Old SR atlases can bake.
