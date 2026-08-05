# Tools and Mod Health

## Workshop

**Tools ▸ Workshop…** indexes the installed game into searchable, de-duplicated galleries of materials and particles — with real thumbnails — and inserts your pick straight into the open map. It is the fastest way to reuse anything Riot has already shipped.

## Mod Health

Everything under **Tools ▸ Mod Health** answers one question: *will this mod behave in game?*

- **Validate Project Bins** — emulates mod injection (your files over Riot's) and checks every project bin for broken object links and missing assets: what would actually break in game.
- **Overlay Footprint** — how many game WADs a loader must patch for this mod, and which project folders cause the fan-out. A wide overlay means slow installs and messy merges with other mods.
- **Asset Usage Report** — which project files nothing can ever load (deletable dead weight) and which recolor content outside your map.
- **Check Cubemap Probes** — every `MapCubemapProbe` must point at a real DDS *cubemap*. A plain 2D texture bound there crashes the game; this is one of the most common map-mod crashes and this check finds it in seconds.
- **Map Material Diagnostics** — a written report of the loaded map's material classes, lighting, lightmaps and visibility, saved under `.reyengine/reports/`.
- **Cleanup Project…** — scans for files nothing references (checked by path, name, extension variant *and* hash) and files byte-identical to the Riot originals (safe to drop — the game falls back). You review a full preview grouped by reason, select, and clean. Nothing is deleted: selected files move to `.reyengine/cleanup/<run>/` with a manifest, and **Undo Last Cleanup** puts them back. Uncertain files are never pre-selected.
- **Patch Update Wizard…** — after a game patch: fetches the old originals your mod was built against (CommunityDragon), three-way-merges your edits onto the current patch's files, with backups, a per-bin report and validation.

## Hashes & Names

- **Sync Hashes (CommunityDragon)** / **Reload Local Hashes** — the path-name database. See [Getting Started](Getting-Started).
- **Hash Lookup** — one-off "what is this hash" queries.
- **Rebuild Wwise Name Index** — real audio event names. See [Audio](Audio).

## Shaders

- **Scan Riot Shaders** — reads the game's compiled DX11 shader cache; required once for the DX11 Shader Preview and the shader catalogue.
- **Export Shader Dump…** — writes the decoded shader inventory for inspection.
