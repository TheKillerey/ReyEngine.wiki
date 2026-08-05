# Lighting and Baking

Everything lighting lives under **Tools ▸ Light**.

## The Lighting window

**Tools ▸ Light ▸ Lighting…** controls the scene light in the viewport:

- **Sun** — direction, colour, intensity, sky contribution and fog, matching the map's `MapSunProperties`.
- **Point lights** — add, move (gizmo in the viewport), recolour, set radius and intensity. The list supports multi-selection, *Delete selected* and *Remove all*.

Lighting settings are **saved with the project per map**: reload the project or rebake and your sun and point lights come back exactly as configured.

The viewport's lighting mode toggle switches between **Dynamic** (live lights), **Baked** (lightmaps only) and **Combined**.

## Baking lightmaps

**Tools ▸ Light ▸ Bake Lighting…** bakes your dynamic lighting into the map's lightmap textures, using the map's existing lightmap layout. Meshes whose materials cannot receive a lightmap are reported honestly before the bake, so "why did this mesh not change" has an answer up front.

Notes:

- Only shaders that support lightmaps get them enabled — enabling them blindly would break other materials.
- Maps that ship without lightmap coordinates are the hard case; the bake works with what the map's layout provides.

## Light.dat (legacy maps)

Old maps light their world through `Light.dat` instead. **Load Light.dat…**, **Save Light.dat** and **Save Light.dat As…** read and write that format directly — used together with the [Legacy Maps](Legacy-Maps) workflow.
