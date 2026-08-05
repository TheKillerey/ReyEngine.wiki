# Troubleshooting and FAQ

## Files show as hex names like `0x3c8a1d2b…`

The hash database is missing or stale. **Tools ▸ Hashes & Names ▸ Sync Hashes (CommunityDragon)**, then reopen the project. Files that stay hash-named after that are custom files no public database knows — ReyEngine already recovers what it can from the mod's own bins.

## Textures are missing / materials show ⚠ unresolved slots

Usually the game folder is not set (**Project ▸ Set Game Folder…**). A project ships only its changed files; everything else resolves from the installed game. If a specific slot stays unresolved with the game folder set, the path is genuinely wrong — fix it in the Materials tab.

## The DX11 Shader Preview is empty or flat

Run **Tools ▸ Shaders ▸ Scan Riot Shaders** once. The DX11 window renders with Riot's compiled shaders and needs the cache scanned first.

## The game crashes with my map mod

Check, in order:

1. **Tools ▸ Mod Health ▸ Check Cubemap Probes** — a 2D texture bound where the engine expects a cubemap is the classic map-mod crash.
2. **Tools ▸ Mod Health ▸ Validate Project Bins** — broken object links and missing assets.
3. Shader **macros** you added by hand — macros select precompiled shader permutations, and combinations the game never shipped can crash it. The Materials tab warns about this.

## My mod stopped working after a game patch

**Tools ▸ Mod Health ▸ Patch Update Wizard…** rebases your edits onto the current patch automatically, with backups and a report.

## The mod package is huge / touches too many WADs

**Tools ▸ Mod Health ▸ Overlay Footprint** shows what causes the fan-out; **Asset Usage Report** and **Cleanup Project…** find dead files and files identical to the Riot originals. Cleanup never deletes — it moves files to a project-local backup with one-click undo.

## UV / number fields reject my input

Numbers use the invariant format: `.` as the decimal separator (`0.5`, not `0,5`), even on a German-locale system.

## A sound bank opens read-only

A few of Riot's own banks are internally corrupt in a way that survives playing but not rewriting. ReyEngine refuses to write those rather than produce a broken file.

## Does ReyEngine modify my game install?

No. The installed game is read-only reference material. All changes live in the project folder and only reach the game through a mod loader (cslol-manager or similar) loading your exported `.fantome`.

## Where do my backups live?

Inside the project: `.reyengine/cleanup/` (cleanup runs, with manifests), `.reyengine/reports/` (diagnostics), plus the Patch Update Wizard's own backups. Deleting `.reyengine/` loses those but never your actual mod files.

## Reporting a bug

Open an issue on the [GitHub repository](https://github.com/TheKillerey/ReyEngine/issues) with the app version (title bar), what you did, and — for crashes — the map or file it happened on.
