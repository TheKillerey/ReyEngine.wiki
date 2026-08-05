# Getting Started

## Install

1. Download `ReyEngine-vX.Y.Z-win-x64.zip` from the [Releases page](https://github.com/TheKillerey/ReyEngine/releases).
2. Unzip anywhere and run `ReyEngine.App.exe`. The build is self-contained — no runtime to install.
3. The app checks for newer releases on startup and tells you when one exists.

## Two things to set up first

### 1. The game folder

**Project ▸ Set Game Folder…** and point it at your League of Legends installation. ReyEngine accepts the install root, the `Game` folder, or `Game/DATA/FINAL` — it finds the WADs from any of them.

This matters more than it looks: a mod project usually ships only the files it changes. Everything else — base textures, meshes, skin bins — resolves from the installed game as a read-only fallback. Without a game folder, assets your project does not carry simply appear missing.

### 2. Hash names

League stores file paths as 64-bit hashes. Without a hash database, files show up as hex strings like `0x3c8a1d2b9e4f7a01` instead of `assets/maps/.../ground.dds`.

**Tools ▸ Hashes & Names ▸ Sync Hashes (CommunityDragon)** downloads the community hash lists. Do this once after installing and again after big game patches. **Reload Local Hashes** re-reads them without downloading; **Hash Lookup** answers "what path is this hash" one-off questions.

## Open something

- **File ▸ Import .fantome…** — turn an existing mod package into an editable project. See [Projects](Projects).
- **File ▸ New Project…** — start from a template.
- **File ▸ Open WAD (inspect)…** — look inside any `.wad.client` without creating a project.
- **File ▸ Open Legacy Map (NVR)…** — view a pre-mapgeo era map. See [Legacy Maps](Legacy-Maps).

Once a project with a map is open, the mapgeo loads into the viewport automatically. From there, the [Maps and Viewport](Maps-and-Viewport) page is the tour.

## A note on audio names

Wwise audio events also live as hashes. **Tools ▸ Hashes & Names ▸ Rebuild Wwise Name Index** recovers real event names by scanning the game's own bins, which makes the [Audio](Audio) editor show `Play_sfx_...` names instead of numeric ids.
