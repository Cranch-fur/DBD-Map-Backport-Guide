# How to Backport a Dead by Daylight Map

### From DBD 7.0.0 to DBD 6.7.2 — an illustrated field guide

**Language:** **English** · [Русский](HowToBackportAMap_RU.md) · [中文](HowToBackportAMap_CN.md) · [AI fact sheet](HowToBackportAMap_ForAIAgents.md)

![Backporting a Dead by Daylight map](guide_assets/en/01_hero.png)

> **About this guide.** This guide shows how to move a procedural Dead by Daylight map from the new 7.0.0 game to the old 6.7.2 game. It uses the real **Umbra (`Uba_Level_01`)** backport as an example. It explains each step and shows the result in the game.
>
> **Important:** A map backport is not a one-click task. You must inspect, patch, pack and test cooked assets, Blueprints, materials, DataTables and game caches.

**Reference backport**

| Item | Value |
|---|---|
| New game | DBD 7.0.0, build `784_1244155` |
| Old game | DBD 6.7.2, build `779_1221106` |
| Map | Umbra |
| Map template | `Uba_Level_01` |
| Tile folder | `21-Umbra` |
| Final mod pak | A single `.pak` with a high chunk number |
| Final pak size | 1,723 files, 223,589,205 bytes |
| Final test result | 56/56 tiles loaded. 43/43 actors spawned. `BuildingDone` reached. 19 themes and 40 map rows. 0 material or SuperStruct errors. |

---

## Contents

1. [A map is not one file](#1-a-map-is-not-one-file)
2. [The workflow](#2-the-workflow)
3. [Export files from 7.0.0](#3-export-files-from-700)
4. [Select the map files](#4-select-the-map-files)
5. [Fix Blueprint errors in 6.7.2](#5-fix-blueprint-errors-in-672)
6. [Adapt materials to old shaders](#6-adapt-materials-to-old-shaders)
7. [Make the game find the map](#7-make-the-game-find-the-map)
8. [Pack, start and verify](#8-pack-start-and-verify)
9. [Checklists and troubleshooting](#9-checklists-and-troubleshooting)
10. [Appendix: files, backups and terms](#10-appendix-files-backups-and-terms)

---

## 1. A map is not one file

A Dead by Daylight map is not one `.umap` file. A map is a set of assets. All assets must work together.

![Anatomy of a Dead by Daylight map](guide_assets/en/02_anatomy.png)

### The map template

The map template is a `PaperTileMap` asset:

```text
DeadByDaylight/Content/ProceduralLevelGeneration/TiledMaps/Completed/21-Umbra/Uba_Level_01.uasset
```

The template has 4 or 5 layers:

| Layer | Values |
|---|---|
| `Type` | `0 None, 1 Blocker, 2 Any, 3 Forest, 4 Building, 5 Maze, 6 Landmark, 7 Signature` |
| `Path` | `0 None, 1 Straight, 2 DeadEnd, 3 Corner, 4 Crossroads, 5 TJunction, 6 OrientationOnly, 7 Unspecified` (+8 OrientedCrossroads) |
| `Density` | `0 Unspecified, 1 Light, 2 Moderate, 3 Heavy, 4 Empty` |
| `Number` | Group or realm number. For `Number > 0`, `realm = ceil(Number / 10)`. |
| `Variation` | Optional. |

A cell value is **tile index + 1**. A value of 0 is an empty cell. The high bits of `PackedTileIndex` on the `Path` layer store rotation: `0xA` = 90°, `0xC` = 180°, `0x6` = 270°.

**Important:** The template has numbers only. It has no tile names. The game loads the theme tile pool and the shared tiles. Then the game selects tiles by type, path, density, number, size, spacing, maximum count and weight.

Therefore, you must include the **full theme tile pool**. Do not include only the cells that you think the template uses. The game handles escape tiles (`AEscapeTile`) separately from the normal tile pool.

### The tile pool

```text
DeadByDaylight/Content/Blueprints/Tiles/21-Umbra/      # 32 assets: 31 tiles + BP_UBA_AssestList
DeadByDaylight/Content/Blueprints/Tiles/00-Common/     # shared tiles (already in 6.7.2)
DeadByDaylight/Content/Blueprints/Tiles/TileBase01     # base class (already in 6.7.2)
```

### The theme row

`Data/Dlc/Umbra/LevelGen_ThemePropertiesDB` is a DataTable. The Umbra row has these fields:

```text
Name = Umbra
Weather = Clear
AudioStateThemes = AudioStateThemes_21_Umbra
AudioStateWeather = AudioStateWeather_Clear
AudioThemeEvent = AudioEvent_AM_Theme_21_Umbra
AudioLimitPointEvent = AudioEvent_AM_LimitPoint_21_Umbra
AudioThemeSoundBank = /Game/Audio/SoundBanks/AMB_21.AMB_21
TilePath = 21-Umbra
MapPath = 21-Umbra
ThemeNumber = 21
DisplayName = LOCATION_Umbra_NAME
ThemeColorId = Blue
ThemeSelectionOfferingEffectType = UmbraThemeSelectionModifier
SubstitutionElements = [ ... ]      # example: BP_SmallMeatLocker_Umbra
DlcIDString = Quantum
```

`TilePath` and `MapPath` are folder names. They are not full paths. `SubstitutionElements` and `AudioThemeSoundBank` are soft references. The DataTable is also a source of dependencies.

> **CAUTION:** In 6.7.2, the folder `Data/Dlc/Umbra` belongs to a different DLC (End Transmission). Do not overwrite `DlcDB`, `CharacterDescriptionDB`, `CustomizationItemDB` or other DB files. Put only the map tables that you need into the mod.

### The selection row and the icon

The Custom Game map list also needs two items:

- A `ProceduralMaps` row for the map. In the final fix, this row is in a **DLC-scoped** table: `/Game/Data/Dlc/Umbra/ProceduralMaps`. The table contains only `Uba_Level_01`. Do not overwrite the global `/Game/Data/ProceduralMaps`.
- The map icon: `UI/UMGAssets/Icons/Maps/Umbra/iconMap_Uba_Level01.uasset` and `.uexp`. The icon is a `Texture2D` with no imports.

The row has `SortingIndex = 20` and the thumbnail path `UI/Icons/Maps/Umbra/iconMap_Uba_Level01.png`. Do not remove the icon during file cleanup.

### Dependencies and sound

Include all assets that the template, tiles, props, DataTables and icon reference: meshes, materials, textures, Niagara, animation Blueprints and audio events. Also include the Wwise files:

```text
DeadByDaylight/Content/WwiseAudio/Windows/<Bank>.bnk
DeadByDaylight/Content/WwiseAudio/Windows/<Bank>.xml
```

For Umbra, add `AMB_21`, `AlienBird_T21`, `AlienCentipede_T21`, `AlienFlower_T21` and `AlienSpider_T21` (5 `.bnk` files and 5 `.xml` files).

### Gameplay items that are easy to miss

- **Lighting:** The game selects lighting by theme name through `Blueprints/GameplayElements/Lighting/LightData`.
- **Exit gates:** The class must be in `ProceduralGenerationData.EscapeTypeActors` (`EscapeDoor` list). If the class is missing, the game rejects the spawner.
- **Generators:** The game finds generators by an `ObjectSpawnModifier` on `TileSpawnPoint#23`. A component tag alone is not sufficient.
- **Basement:** The attachment spawner uses `EGameplayElementType::Basement_Attachments` (15). `MeatLocker_Big` is the real basement spawner.
- **Map list:** The map needs the icon and the `ProceduralMaps` row. Without these items, the map does not show in the Custom Game list.

---

## 2. The workflow

![The backport workflow](guide_assets/en/03_pipeline.png)

The backport has seven steps:

1. Export the DLC from 7.0.0.
2. Build the dependency graph of the map.
3. Compare the files with 6.7.2.
4. Build strict staging.
5. Patch and adapt the assets.
6. Pack and deploy the mod.
7. Register the assets and refresh the game caches.

> **MAIN RULE:** Do not overwrite an existing 6.7.2 package. Make a minimal old-base patch only when it is necessary. In the Umbra backport, only three old packages received a patch: `LightData`, `ProceduralGenerationData` and `BP_UBA_Escape01`.

### Before you start

- Write down the source version, the target version and all paths.
- Back up `AssetRegistryAddons.txt`, the ASI files, the previous mod paks and all assets that you change or remove.
- Make sure the 6.7.2 executable accepts unsigned paks. Make sure ASI plugins load.
- Keep the staging folder outside the game `Content` folder. For Umbra, use `...\Steam Depot Downloader\Game\Umbra\Umbra`.

---

## 3. Export files from 7.0.0

### Use DBDDlcExtractor

1. Select the **7.0.0** `DeadByDaylight\Content\Paks` folder.
2. Select engine UE 4.27. Add the AES key or `.usmap` if the build needs them.
3. Select the DLC (`Umbra`).
4. Select the reference depth:
   - `0` exports only DLC files.
   - `1` exports DLC files and direct references. This option is fast but incomplete.
   - `full` exports the transitive closure. Use this option for a map when possible.
5. Check `manifest.txt`. It must show `[Failed: 0]`.

The Umbra depth-1 export had:

```text
1187 assets (735 DLC files + 452 referenced)
2670 files on disk (.uasset/.uexp/.ubulk) + manifest.txt
```

Depth 1 missed these assets, for example: `AB_Escape_Umbra`, `BP_AlienBird01/02`, `BP_Alienspider01`, `BP_AlienCentipede01_TL_Fr_HD_201_B1`, `MI_Audio_Concrete`, `T_Decal_Crack4_01_BC/N`, `SK_UBA_ExitDoor_01_REF`, `SK_UBA_Hook_01_REF` and `AB_SmallMeatLocker_Umbra`. The export also does not contain Wwise `.bnk` or `.xml` files.

The export contains many files that you do not need: UI, characters, perks, addons, cosmetics, dialogues, lobby content, K32 killer content and non-map `Data/Dlc/Umbra/*DB` files.

### Find missing files

- **The file is in the 7.0.0 Paks but not in 6.7.2:** extract the file. The custom extraction tool (`UmbraExtract`) reads a package list. It extracts `.uasset`, `.uexp`, `.ubulk`, `.bnk` and `.xml` files from the Paks. It keeps the `DeadByDaylight/Content/...` structure. Package matching is case-insensitive.
- **The file is in neither game:** the reference is probably an editor-only or stale soft reference. Ignore the reference unless the game log shows that the file is necessary.
- **You must inspect or change the template:** open the template in **DBDProceduralPlanner**. Load the archives from the Paks. Open the template in 2D or 3D view. Edit the template. Export the `Game package` (`.uasset` and `.uexp`).
- **You must inspect a DataTable or a package:** use `PakDump` to list or dump files in the Paks. Use `DumpAsset` to dump imports and properties of a local package with UAssetAPI.

### Other tools

- **UAssetAPI 1.1.0:** a .NET library. It reads and writes UE 4.27 packages. All custom patchers use this library.
- **CUE4Parse 1.2.2:** mounts the Paks for file lists, hashes and raw extraction.
- **FModel:** browses the Paks and `/Game/...` paths. The runtime registry mod accepts the FModel path format (`DeadByDaylight/Content/...`) and converts it.
- **UnrealPak (UE 4.27.2):** creates and verifies `.pak` files. The Eefernal wrapper can send Oodle arguments from `PackagingArguments.txt`.
- **Dumper-7:** the generated SDK. It gives class layouts and offsets.
- **MinHook:** the hook library for the runtime ASI.
- **Analysis tools:** Capstone, pefile, Python, ctypes, dbghelp and PowerShell. These tools find offsets and analyze functions.

### Custom helper tools

The helper tools were small programs in `C:\Users\Cranch\AppData\Local\Temp\opencode`.

| Helper | Function |
|---|---|
| `PakDump` | Lists and dumps files in the Paks. |
| `UmbraImports` | Reads dependency references from local `.uasset` files. It reads imports, recursive properties and soft paths. |
| `UmbraExtract` | Extracts selected packages and Wwise files from the new Paks. |
| `UmbraDeps` | Compares local packages with the old game by SHA-256 (`.uasset`, `.uexp`, `.ubulk`). |
| `AuditRefs` | Finds missing references and `/Script/...` imports. It also handles FName numbers and UTF-16 strings. |
| `PatchK32` | Reparents `K32KillerPodRestrictedZoneBox` away from the missing `/Script/TheK32`. |
| `PatchUmbra`, `PatchUmbraGen` | Patch Blueprints, generator spawn modifiers, basement type and escape tiles. |
| `PatchLighting` | Copies the `Umbra` lighting description into old `LightData`. |
| `ProcMapsTool` | Creates the single-row DLC `ProceduralMaps` table. |
| `UmbraAdapt` | The main material adapter. Modes: `adapt`, `verify`, `scanmats`. It also has helpers for cloning, renaming and aliasing parameters. |
| `DBDAssetRegistry` (ASI) | Scans the runtime AssetRegistry. Injects the tile cache. Refreshes `ContentScheduleManager`. |
| `MapSelProbe`, `ProcMapsProbe`, `DBDTestTeleport` | Temporary test tools. Remove all three after the tests. |

---

## 4. Select the map files

The DLC export contains more files than the map needs. Use the steps below to select the map files.

### Step 1: Set the map roots

For Umbra, use these roots:

```text
DeadByDaylight/Content/ProceduralLevelGeneration/TiledMaps/Completed/21-Umbra/Uba_Level_01
DeadByDaylight/Content/Blueprints/Tiles/21-Umbra/*
DeadByDaylight/Content/Blueprints/Props/21-Umbra/*
DeadByDaylight/Content/Data/Dlc/Umbra/LevelGen_ThemePropertiesDB
```

Do **not** include `Data/Dlc/Umbra/LevelGen_KillerItemDependenciesDB` in a map-only backport. This table describes K32 killer power items: `VE_K32Power`, `BP_K32ItemBox`, `BP_K32ItemBoxSpawnerWeightStrategy` and `K32_TunableValue`. K32 does not exist in 6.7.2.

### Step 2: Follow all reference types

UE 4.27 packages contain different reference types:

- **Hard imports:** `UAsset.Imports` with class `Package`. The name starts with `/Game/`, `/Engine/`, `/Niagara/` or `/Wwise/`.
- **Soft references:** `SoftObjectPropertyData` and `SoftObjectPathPropertyData`. In UE 4.27, the path is in `AssetPath.AssetName` as `/Game/.../Asset.Asset`. Recurse through structs, arrays, maps and sets.
- **DataTables:** `DataTableExport` is not a normal export with `Data`. Traverse the rows separately. You can also scan the package name map for `/Game/...`. This scan gives more references, including editor-only references.
- **`.uexp` strings:** scan reachable `.uexp` files for `/Game/`, `/Engine/`, `/Niagara/` and `/Wwise/`. This step finds strings that are not in the `.uasset` name map.
- **FName numbers:** a reference can use a base name and a number. For example, `MI_Umbra_LogoScreen` with number 3 means `MI_Umbra_LogoScreen_2`. Number 4 means `_3`. Some references are **UTF-16 strings in `.uexp`**, for example `NS_Umbra_DustDebris_Small_2`. A pure ASCII scan missed `MI_Umbra_LogoScreen_2`, `MI_Umbra_LogoScreen_3` and `NS_Umbra_DustDebris_Small_2`. Restore these packages from the removal backup. Always use UAssetAPI imports and properties, `FName.ToString()` and a UTF-16 scan.

Normalize each reference before you compare it:

| Logical path | Package path |
|---|---|
| `/Game/...` | `DeadByDaylight/Content/...` |
| `/Engine/...` | `Engine/Content/...` |
| `/Niagara/...` | `Engine/Plugins/FX/Niagara/Content/...` |
| `/Wwise/...` | `DeadByDaylight/Plugins/Wwise/Content/...` |
| `/Script/...` | Native module. Ignore it for package matching. |

Remove `:subpath` and `.Object` suffixes. Compare in lowercase.

### Step 3: Build the closure and classify references

Use breadth-first search (BFS) from the roots over the local export. For Umbra, BFS found **908 assets** out of 1,187.

References outside the export have three groups:

1. **The package exists in 6.7.2:** the base game satisfies the reference.
2. **The package exists in the 7.0.0 Paks but not in 6.7.2:** this is a new dependency. Extract it and add it.
3. **The package exists in neither game:** the reference is stale or editor-only. Ignore it. For Umbra, there were 9 such references:

```text
Audio/SoundBanks/AMB                         (FName parsing artifact; the real package is AMB_21)
Blueprints/Props/21-Umbra/BP_Umbra_MazeWall1
Blueprints/Props/21-Umbra/BP_Umbra_MazeWall2
Blueprints/Tiles/21-Umbra/BP_TL_Fr_LD
Blueprints/Tiles/21-Umbra/BP_TL_Fr_MD
Blueprints/Tiles/21-Umbra/BP_TL_Wl_Maze
Effects/Materials/MI_Spark_Level
Effects/VectorField/Environment/Asylum/VF_ChapelDust
Meshes/InteractableObjects/SpecialEvents/7thAnniversary/BP_7th_Basement_Deco_7thAnniversary1
```

### Step 4: Compare with 6.7.2

1. List the old game packages.
2. Compare each package in the export closure with the old game. Use SHA-256 for each extension: `.uasset`, `.uexp` and `.ubulk`.
3. Put each package into one group:
   - **identical:** all extensions match. Remove the package.
   - **changed:** the old package exists but it is different. By default, do **not** overwrite it. The 6.7.2 game uses its own version.
   - **new:** the package is not in 6.7.2. This package is a candidate.

For Umbra, 229 of the 908 packages already existed in 6.7.2: 180 identical and 49 changed. A full update of all changed old packages would add 147 packages. This update would also add character materials, survivor AI, perks and other unrelated files. Do not do a full update.

### Step 5: Build strict staging and remove unused files

Start with the new packages from the export (679 for Umbra). Follow each reference:

- The package is missing in the old game and not in staging: extract the package from the 7.0.0 Paks. Add the package. Continue the search.
- The package exists in the old game, including `changed`: stop. The base game supplies the package.
- The package is missing in both games: ignore it.

Then calculate reachability again **without** overrides. Remove each new package that is reachable only through an overridden old package. For Umbra, this step removed 6 packages:

```text
Blueprints/GameplayElements/Interactable/Window/BlockFeedback/BP_WindowBlocker_Audio
.../BP_WindowBlocker_Smoke_Other
.../BP_WindowBlocker_Smoke_Self
.../BP_WindowBlocker_Spikes
Materials/Masters/Environment/MF_overlay_backside
ProceduralLevelGeneration/TiledMaps/Textures/NumberedTile02
```

### Umbra key numbers

![Umbra key numbers](guide_assets/en/04_numbers.png)

| Stage | Count |
|---|---|
| DLC export (depth 1) | 1,187 assets, 2,670 files + manifest |
| Reachable from map roots (no killer DB) | 908 assets |
| Already in 6.7.2 | 229 (180 identical + 49 changed) |
| New assets from the export | 679 |
| Added from 7.0.0 Paks | 70 |
| Removed (reachable only through overrides) | 6 |
| Recovered after the FName/UTF-16 audit | 3 (`MI_Umbra_LogoScreen_2`, `MI_Umbra_LogoScreen_3`, `NS_Umbra_DustDebris_Small_2`) |
| Strict staging total | **746 new `.uasset`** + **10 Wwise files** = **1,709 files, about 600 MB** |
| Old 6.7.2 packages overwritten at this stage | **0** |

The 94 old packages from the pruning step (49 changed from the export + 45 direct changed packages, including three `TileSets`) and the 6 new removed packages are in `umbra_replaced_backup` with `manifest.tsv`.

### Exclude these files by default

- UI: `UI/UMGAssets/*`, portraits, icons, store backgrounds and favors. **Exception:** the map icon.
- Characters: `Characters/Slashers/*`, `Characters/Campers/*`, cosmetics and charms. **Exception:** real map dependencies.
- Perks, addons and items: `Blueprints/Perks/*`, `ItemAddons/*`, `GameplayElements/Item/*` and `Data/ScoreCurves/*`. **Exception:** assets that the map references, for example `K32KillerPodRestrictedZoneBox`.
- Audio dialogues and audio events that the map does not reference.
- Lobby: `*_Lobby`, `LobbyTrees` and `LobbyUmbra.umap/.uexp`. The lobby is a separate map in the 7.0.0 base Paks. The playable map does not need the lobby.
- Non-map DBs: `DlcDB`, `CharacterDescriptionDB`, `CustomizationItemDB`, `ItemDB`, `ItemAddonDB`, `PerkDB`, `OfferingDB`, `ScoreDB`, `StatusEffectDB`, `SubtitlesDB` and `Charms/*`.
- `Data/Dlc/Umbra/LevelGen_KillerItemDependenciesDB` and K32 ItemBox dependencies, unless you also backport K32.
- `manifest.txt`.
- Each package that already exists in 6.7.2 (`identical` or `changed`), unless you select a targeted override.

### Special cases

- **`TileSets`:** 6.7.2 has `DbD_BaseTiles`, `DbD_TypeTyles` and `NumberedTile`. 7.0.0 changed these files. `NumberedTile` grew from 10×20 (200 tiles, `NumberedTile`) to 10×30 (300 tiles, `NumberedTile02`). Strict mode excludes these files. The game does not need them for `Uba_Level_01`, because the template stores numbers, not tile links. If the planner must show numbers above 200, restore `NumberedTile` and `NumberedTile02` only for the planner. Do not put them in the game pak.
- **Old `Data/Dlc/Umbra`:** in 6.7.2, this folder is another DLC. Put only the map `LevelGen_ThemePropertiesDB` (merge rows when necessary) and map-specific files into the mod.
- **K32:** `K32KillerPodRestrictedZoneBox` is referenced by Umbra tiles and `BP_UBA_Escape01`. Keep the package and adapt it (see Section 5).
- **Map icon:** restore `UI/UMGAssets/Icons/Maps/Umbra/iconMap_Uba_Level01.uasset` and `.uexp` when the cleanup removed them.
- **DLC `ProceduralMaps`:** create `/Game/Data/Dlc/Umbra/ProceduralMaps` from the 7.0.0 `ProceduralMaps` table. Keep only the `Uba_Level_01` row. Use `ProcMapsTool make`. Do not overwrite the global `/Game/Data/ProceduralMaps`. Check that the merged transient table has 42 rows and includes `Uba_Level_01`.

---

## 5. Fix Blueprint errors in 6.7.2

![Blueprint fixes](guide_assets/en/06_blueprint_fixes.png)

New 7.0.0 assets use native classes and gameplay rules that do not exist in 6.7.2. Use this method:

1. Start the map. Read `DeadByDaylight.log`.
2. Search the log for `Could not find SuperStruct`, `Couldn't find file for package /Script/...`, `EscapeDoor actor not found`, `Spawn waiting on interactable` and `Missing key element type`.
3. Dump the failing asset with UAssetAPI. Compare the imports, exports and properties with the 6.7.2 SDK.
4. Patch the imports, class parents, CDO parents, Blueprint functions, dependencies and field paths. Keep the original files in backups. Read the package again and verify the patch.
5. Audit each `/Script/<Module>.<Class>` import in the final set against the 6.7.2 SDK before you start the game.

### K32 killer pod crash

**Symptom:** The game crashes with `Could not find SuperStruct GetStaticMesh to create GetStaticMesh`. The log also shows `Couldn't find file for package /Script/TheK32`.

**Cause:** `Blueprints/GameplayElements/Item/K32Power/K32KillerPodRestrictedZoneBox` inherits `/Script/TheK32.K32KillerPodRestrictedZone`. This class does not exist in 6.7.2. Umbra tiles and `BP_UBA_Escape01` reference the package. Do not remove the package.

**Fix (`PatchK32`):**

- Replace the class import `/Script/TheK32.K32KillerPodRestrictedZone` with `/Script/Engine.Actor`.
- Replace the CDO import `Default__K32KillerPodRestrictedZone` with `Default__Actor`. Change `ClassPackage` from `/Script/TheK32` to `/Script/Engine`.
- Make `GetStaticMesh` a standalone Blueprint function (`SuperIndex = 0`).
- Replace the imported parent function with existing `Actor.K2_GetActorLocation`.

### Animation Blueprint crash

**Symptom:** The game crashes with `Could not find SuperStruct AnyPlayerInRangeAnimInstance to create AB_Alienspider01_C`.

**Cause:** `AB_Alienspider01` and `AB_UBA_LandmarkPlant_01` inherit `/Script/DBDAnimation.AnyPlayerInRangeAnimInstance`. This class does not exist in 6.7.2.

**Fix:**

- Reparent both Blueprints to `/Script/Engine.AnimInstance`. Replace the class import and the CDO `Default__AnyPlayerInRangeAnimInstance` with `Default__AnimInstance` (`/Script/Engine`).
- Add two Blueprint properties to the generated class: `_nearbyRangeCm` (float) and `_isAnyPlayerInNearbyRange` (bool).
- In each `FFieldPath` (`ScriptBytecode` and `PropertyAccessLibrary.PathSegments`), change `ResolvedOwner` from import `-8` to the class export index (`4` or `3`).

The backport does not implement the proximity check. `_isAnyPlayerInNearbyRange` stays `false`. The spider plays its idle animation. The LandmarkPlant stays closed. This behavior is sufficient for the map.

### Window feedback component

**Symptom:** The log shows errors about `BlockFeedbackComponent` or `WindowLowerSideOffset`.

**Cause:** New `WindowLowerSideOffset` imports `BlockFeedback_GEN_VARIABLE` from the new `WindowStandard_C`. The class `/Script/DBDGameplay.BlockFeedbackComponent` does not exist in 6.7.2.

**Fix:**

- Redirect the import `BlockFeedback_GEN_VARIABLE` to existing `Default__WindowStandard_C`. Set outer package `WindowStandard`, `ClassPackage` `/Game/.../WindowStandard` and `ClassName` `WindowStandard_C`.
- Remove dependency `-3` from the CDO `SerializationBeforeSerializationDependencies`.

### Loading hang at 95% (generators)

**Symptom:** The loading screen stays at 95%. The log shows `Spawn waiting on interactable [GeneratorStandard_C] 0/4`.

**Cause:** New tiles mark the generator `TileSpawnPoint` (`TileSpawnPoint#23`) with `ComponentTags=["Generator01"]` only. 6.7.2 finds generator points by an `ObjectSpawnModifier` with a class that derives from `GeneratorStandard_C`. Without this modifier, the game finds 0 of 4 generators.

**Fix (`PatchUmbraGen`):**

- In all **24** `21-Umbra` tiles with `TileSpawnPoint#23` (including `BP_TL_St_MainBuilding` and `BP_TL_St_Shack`), add an `ObjectSpawnModifier` with import `GeneratorStandard_C`.
- Exceptions: `BP_TL_Fr_MD_203` and `BP_TL_Lm_SpaceRover` use `GeneratorNoPole_C`. In `BP_TL_Fr_MD_203`, replace the existing `BP_Editor_Generator_NoPole_C` value.
- Append the package import `/Game/Blueprints/GameplayElements/Interactable/Generator/GeneratorStandard` (or `GeneratorNoPole`) and the class import `GeneratorStandard_C` (or `GeneratorNoPole_C`) to the end of the import table.
- Add the class to `CreateBeforeSerializationDependencies`.

Result: 4/4 generators spawn. The game reaches `BuildingDone`.

### Shack basement spawner

**Symptom:** The log shows `There are more than 1 basement spawner ...` and `Missing key element type=(15) on tile BP_TL_St_Shack`.

**Cause:** In new `BP_TL_St_Shack`, `ActorSpawner_141` (`BP_Fl_UBA_16x16_Basement_shack`) has type `MeatLocker_Big`. 6.7.2 expects `Basement_Attachments` (15). The tile then has two `MeatLocker_Big` spawners and no type-15 spawner.

**Fix:** Change the `Type` of `ActorSpawner_141` to `Basement_Attachments`. Then `basementSpawner02` is the only `MeatLocker_Big` spawner (the real basement).

### Exit gates

**Symptom:** The log shows `EscapeDoor actor not found in tile 'BP_TL_Bd_Escape201_C_...'`.

**Cause:** The tile spawner references new class `BP_UBA_Escape01.BP_UBA_Escape01_C`. Old `ProceduralGenerationData.EscapeTypeActors` does not contain this class.

There are two methods:

- **Fallback:** Change the spawner `Visualization` in the tile to old `BP_IND_Escape_01.BP_IND_Escape_01_C`. This method works, but it shows the wrong gate model.
- **Final method (map gate):**
  1. Restore the original `BP_TL_Bd_Escape201` from `umbra_gen_original_backup`. The original file references `BP_UBA_Escape01.BP_UBA_Escape01_C`.
  2. Patch the **old 6.7.2** `ProceduralGenerationData` in the mod pak. Append `BP_UBA_Escape01.BP_UBA_Escape01_C` to the `EscapeDoor` list (13 → 14 entries).
  3. In `BP_UBA_Escape01`, remove the explicit `Mobility=Static` overrides from `DoorPanelB..J_GEN_VARIABLE`. The panels then inherit the mobility of `DoorPanelA`. Without this change, the log shows `AttachTo ... is not static`.

Test result: 0 `DoorPanel` warnings. 0 `EscapeDoor actor not found` errors. The generator repair works. The exit gate opens. The escape works.

### Stale soft references

`BP_TL_Wl_Maze_202` and `BP_TL_Wl_Maze_204` have soft references to `BP_Umbra_MazeWall1` and `BP_Umbra_MazeWall2`. These packages exist in neither game. The warnings are not fatal. Ignore the warnings or clear the `SoftObjectPathPropertyData`.

### Lighting

**Symptom:** Umbra uses `BP_Lighting_01` instead of its own lighting.

**Cause:** `LightData` maps `ThemeName` to a lighting Blueprint. Old `LightData` has no `Umbra` row.

**Fix (`PatchLighting`):**

- Copy the `Umbra` description from new `LightData` into the **old** `LightData`. Set `LowMedium` and `HighUltra` to `BP_Umbra_Lighting_C`.
- Add `BP_Umbra_Lighting`. This Blueprint inherits old `BP_Sky_Post_C`.
- Add the textures `T_UBA_LUT`, `T_Umbra_SKY`, `T_Umbra_SKY_Flowmap`, `T_Umbra_SKY_HDR` and `T_Umbra_SKY_Mask`.
- Do not override old `BP_Sky_Post`. New `BP_Sky_Post` adds flowmap variables (`Custom vector flowmap`, `Pole to Pole Movement`, `Horizon Tint Falloff`, `Use Additive Flowmap`, `Flowmap Strenght`) and changes `UpdateMaterials`. The map works without these changes (purple sky and blue fog). The flowmap improvement is optional.

Log confirmation: `Lighting : BP_Umbra_Lighting_C_... generated for theme: Umbra, world: ProceduralLevel`.

---

## 6. Adapt materials to old shaders

![Material adaptation](guide_assets/en/07_materials.png)

### The problem

New 7.0.0 materials contain **cooked inline shader maps** in `NormalExport.Extras`. The new game compiled these shader maps for 7.0.0 shaders. 6.7.2 does not have these shaders. The log shows `Tried to access an uncooked shader map ID in a cooked application`, `Invalid shader map ID` or `Can't compile ... with cooked content`. The game then uses the default material.

**Do not port the shaders.** Adapt each material to an old cooked shader map from 6.7.2.

### How the adaptation works

A cooked `MaterialInstanceConstant` stores its static shader resource in `NormalExport.Extras`. This block contains its own FName table. You can copy the `Extras` block from an old donor into the new package after you retarget the FNames. You must also copy the correct `StaticParameters` and `BasePropertyOverrides`. If these fields do not match, the base-property hash or static combo can be incorrect.

Follow these rules:

- Each MI with copied `Extras` or `StaticParameters` **must** have `bHasStaticPermutationResource = True`.
- For a deliberate **non-static** MI, remove `bHasStaticPermutationResource` and `StaticParameters`. Clear `Extras` to `byte[0]`.
- Do not set `HasOverridenBaseProperties()` to true (for example, `bOverride_OpacityMaskClipValue=True`) without a real static resource. `InitStaticPermutation` then sets `bHasStaticPermutationResource=true` and tries to build a shader map for the parent master. This operation fails in a cooked game.
- UAssetAPI stores names with numeric suffixes as a base name and a number. Compare `FName.ToString()`, not only `.Value.Value`.
- Parameter names must match exactly. This rule includes the `|     ` prefix on blend and emissive parameters.

### First pass: make the map load

Use `UmbraAdapt` (UAssetAPI). The matching plan is `umbra_match_plan.json` (119 records). The old donors are in `old_sources_raw\DeadByDaylight\Content` (85 packages).

1. **119 static MIs with an old root master:** restore the original packages. Copy the old donor `Extras` and `StaticParameters` into each package. Set `bHasStaticPermutationResource=True`. Select the donor by root master, effective static switches, component masks and base properties. 32 donors are exact matches. Make two base-property fixes:
   - `Effects/Materials/SlasherK32/MI_Umbra_Spores_03`: remove `bOverride_TwoSided` and `TwoSided`. Old donor `Mi_ConcreteChunksNiagara` has `TwoSided=false`.
   - `Materials/Instances/Umbra/Vegetation/MI_UBA_BigLeafPurple_01_RGB`: add `bOverride_CastMaskedMaterialShadow=True` and `CastMaskedMaterialShadow=True` (same as `MI_ASY_Bed_Wire01`).
2. **`Materials/Lighting/MI_LF_UBA_SmallScreen01`:** make this MI non-static. It inherits the shader map of old master `M_LF_TubeLight`. Remove the static flag and `StaticParameters`. Clear `Extras`. Set base properties `ShadingModel=MSM_Unlit` and `OpacityMaskClipValue=0.3333`.
3. **Screen MIs** (`MI_Umbra_LogoScreen`, `LogoScreen_2`, `LogoScreen_3`, `Screen2` and `Screen3`): reparent to old `M_Ind_Camp_ComputerScreen_Master`.
   - `LogoScreen*`: copy `Extras`, `StaticParameters` and `BasePropertyOverrides` from `MI_Ind_Camp_Screen_Logo`.
   - `Screen2` and `Screen3`: copy these fields from `MI_Ind_Camp_Screen_ScrollCode`.
   - Rename parameters: `Texture` → `BaseTexture`; `Animation Speed` → `SubUV_Playrate`; `Brightness` → `ScreenEmissiveIntensity`; `Emissive` → `ScreenGlowIntensity`; `Glitch Panner X/Y` → `GlitchDistortion_PanSpeed_X/Y`.
4. **Holograms:**
   - `MI_Umbra_Hologram_PlanetShip` → old `M_Base_UnlitTranslucent`. Use donor `MI_LensFlare_4`. Rename `Boost` → `Emissive Power` and `Color1` → `EmissiveColor`.
   - `MI_Umbra_Hologram_BG` → old `MI_LensFlare_4` directly. This MI has no own Extras or StaticParameters. Use the same renames. Copy BaseProps.
5. **Remove the 4 new masters** from staging: `M_Umbra_Screen`, `M_Umbra_Hologram`, `M_Umbra_Hologram_PRay` and `M_Umbra_Hologram_ProjectionRay`.
6. **Repoint mesh and Niagara imports:**
   - `SM_UBA_MainBase_Computers_Blocker_B`, `SM_UBA_MainBase_Int_Left_BigComputer` and `SM_UBA_MainBase_Wall_Computer`: change `M_Umbra_Screen` to old `MI_Ind_Camp_Screen_ScrollCode`.
   - `NS_Umbra_Hologram`: change `M_Umbra_Hologram_PRay` and `M_Umbra_Hologram_ProjectionRay` to old `MI_LightRaysBasement`.
7. **Umbra animal MIs outside `Materials/`:** `MI_alienbird01`, `MI_AlienSpider01` and `MI_AlienCentipede01`. Keep them as non-static children of old `MI_Camper_Cust` and `MI_Camper_Cust_DS`. Remove `bHasStaticPermutationResource` and `StaticParameters`. Clear `Extras`. Remove `bOverride_OpacityMaskClipValue`. Set `BasePropertyOverrides` to `OpacityMaskClipValue=0.3333` without override flags.

After this pass, the map loaded without material compilation errors. The test loaded 56/56 tiles, spawned 43/43 actors and reached `BuildingDone`.

### Visual checks: make the map look correct

![Visual checks: before and after](guide_assets/en/08_before_after.png)

The right image is the `shot_v5_fix` screenshot.

Loading without errors is only one part of the work. Old masters use different parameter names, different blend scales and bright debug defaults. The steps below are idempotent steps 9–14 of `UmbraAdapt`.

| Area | Problem | Fix |
|---|---|---|
| **Trees** | Another visual mod overrides these materials with a fake `MIM_Simple_01_DISABLED` parent. | Reparent to old `MIM_Simple_TreeTrunk`: `MI_UBA_BubbleGround_A_02`, `Fruit_A_01`, `Tree_A_Bark/Vines`, `Tree_B_Bark/Fruit_01/Vines_01`. |
| **Buildings and props** | The old shader sampled debug default textures. | Move to old `MI_Asy_BallGame_01`. Replace `T_Diffuse_Default` and `T_DiffuseWithAlpha_Default` with `T_Com_PaintedWoodWhite_BC`; replace `T_NormalMap_Default` with `T_Com_IronMetal_A_N`; replace `T_MRH_Default` with `T_Com_MetalPainted_B_HRM` (for `MainBase_Exterior`, use `T_COM_MetalPaintedClean_ORM`). Alias `HRM\ORM Map` to `HRM\ORM Map .`. For `MI_UBA_HumanTechMain1`, use old `MIM_Simple_01` and `MI_BRL_TPL_Column_02`. |
| **Carnivore plants** | Bright default vectors (`MIM_Simple_01 BaseColor` magenta; `MIM_BlendMapRgb` orange, green and blue) and debug textures. | Copy missing vectors from old donors (`MI_BRL_MD_WoodLogsChopped`, `MI_Asylum_Chapel_CarpetDmg_...`). Set layer colours to neutral. Replace debug textures with real `T_UBA_Carnivore*` textures. |
| **Red toothy plant: leaves** | `MI_UBA_BigLeafPurple_01_RGB` used `MI_ASY_Bed_Wire01` (R mask instead of A). The game masked out the leaves. | Reparent to old `MI_Foliage_v2_Masked` with Extras from `MI_BRL_Larch_Leaves_01`. Alias maps to `Main_BaseColor`, `Main_Normal` and `Main_ORM`. Set `Main_BaseColorTint` to white. |
| **Red toothy plant: body** | `MI_UBA_VegetationBlocker_01` used `MI_MTR_OldStove_01`. A missing layer used a debug texture. | Move to old `MI_ECL_WoodDesk_Office_01` (same layer layout: `.` + `   .` + `..`). Use `T_UBA_PurpleBark__01_*` maps. Set neutral `\|     Tint Opacity Map` to `T_Com_PaintedWoodWhite_BC`. |
| **Parasite and hook** | `\|     Intensity ....` was 2.86592 from the new master. The tendrils glowed bright white-blue. | Set 0.05 for `MI_UBA_Parasite_01_Interactable` and 0.1 for `MI_UBA_Parasite_01`. These values match the old donors. |
| **Shack moss** | The new blend scale (`Min=-0.1`, `Max=465`, `Contrast=0.8`, `Intensity=7`) set the second layer to 1 on the full wall. | Use old `MI_Mtr_Concrete_01` values: `Blending Intensity ..=12.2`, `Blend Min ..=0.024242`, `Blend Max ..=0.287746` and `Blend Contrast ..=4.055842`. Apply these values to `MI_UBA_AlienTechBase_moss`, `AlienTechPattern_moss` and `AlienTech_Cubes_Moss`. The names include the `\|     ` prefix. |
| **Giant LandmarkPlant** | The mesh is skeletal. Old `M_Simple` and `MIM_Simple_01` do not have `bUsedWithSkeletalMesh=True`. The game showed WorldGrid. | Reparent `MI_UBA_LandmarkPlant_Body_01` and `Flesh_01` to old `MIM_Simple_InteractableObject`. Copy Extras, StaticParameters and BaseProps from old `MI_Pallet_02`. Alias `\|     Tint Map Intensity`. |

Checks:

- `UmbraAdapt verify`: 0 imports to removed masters.
- `scanmats`: 142 rows, 0 bad static flags.
- Game log: 0 `LogMaterial: Error`, 0 uncooked shader maps, 0 missing skeletal usage flags.
- Visual check: the hook, shack moss, red plant and giant flower look correct.

> **NOTE:** You can run `UmbraAdapt` again. `adapt` calls `RestoreAll` and applies steps 1–14 again. `RepointImports` writes `already repointed` when no work remains. `RestoreAll` restores only `umbra_materials_original_backup`. To roll back the animal MIs, meshes and Niagara, use the original staging folder or `umbra_removed_backup`.

---

## 7. Make the game find the map

![Runtime discovery: two caches](guide_assets/en/05_runtime.png)

The map was packed and loaded, but `Uba_Level_01` did not show in the Custom Game list.

### The AssetRegistry is static in a cooked game

`AssetRegistry` in a cooked game is static. The game does not see new packages in your pak until you register them. There are two methods:

- **Static method:** add the new entries to `AssetRegistry.bin`. This file is a large shared base-game asset. You must replace or regenerate the file. This method has conflict and version risks.
- **Runtime method (used here):** an ASI plugin reads `AssetRegistryAddons.txt`. After game startup, the plugin scans files and folders into the live `AssetRegistry`. Then the plugin refreshes the caches that the game built before the scan. This method does not replace a shared base asset.

### Cache 1: `ContentScheduleManager` theme map

`UContentScheduleManager` is at `UDBDGameInstance+0x328`. It has two fields:

- `_availableMapLibrary` at `+0x138` (`UObjectLibrary*`). The game fills this library with `AssetRegistry` assets under `/Game/ProceduralLevelGeneration/TiledMaps/Completed`.
- A cached theme-to-maps map at `+0x48`.

At startup, the manager builds the theme map. For each `LevelGen_ThemePropertiesDB` row, the manager takes `MapPath` (`21-Umbra`) and finds assets with this text in the path. If the game scans your map later, the theme map does not contain the map.

`GetAvailableMaps` (`RVA 0x46BFEE0`) calls the refresh routine (`RVA 0x46CF4F0`) only when the theme cache is empty. After startup, the cache is not empty. `GetAvailableMaps` then returns the cached 39 rows. **Do not only clear `_availableMapLibrary` at `+0x138`.** The stale `+0x48` map stays.

The fix is to call the game refresh routine (`0x46CF4F0`) after the scan of `TiledMaps/Completed`. The routine clears and reloads `_availableMapLibrary` through `UObjectLibrary` vtable calls (`+0x2A0` clear, `+0x2D0` load, `+0x298` get list). Then it rebuilds `+0x48`.

### Cache 2: tile `FAssetData`

The game loads tile Blueprints through `UObjectLibrary` tile libraries. It calls `UObjectLibrary::GetAssetDataList` (virtual at vtable `+0x298`).

A cooked `AssetRegistry` scan creates Blueprint `FAssetData` records **without the `ParentClass` tag**. The game then filters out these records. Only tiles that were already in `AssetRegistry.bin` (`00-Common`) loaded. The game ignored `21-Umbra`.

The fix has three parts:

1. Read the real `FAssetData` records with `AssetRegistry.GetAssetsByPath` for the configured tile folders. Store the records in a cache.
2. Hook `UObjectLibrary::GetAssetDataList` with MinHook.
3. When the library is a tile library (`bHasBlueprintClasses == true`, `ObjectBaseClass` is a subclass of `ATile`), append each cached record that is not already present. Use the engine `FMemory::Realloc` (RVA `0x528FA20`) and the `FAssetData` copy constructor (RVA `0x4AB7390`).

### What `DBDAssetRegistry.asi` does

- The ASI finds the game root from the module location. The config file is `<gameRoot>\DeadByDaylight\Content\AssetRegistryAddons.txt`.
- If the config file is missing, the ASI creates the file with an English header.
- The parser reads one entry per line. It ignores empty lines and lines that start with `#`, `;` or `//`. It accepts `/Game/...` paths and FModel paths (`DeadByDaylight/Content/...`). The ASI converts FModel paths and writes a log line.
- The parser ignores paths outside `/Game/`. It rejects unsafe `..` segments, bad file extensions and duplicate entries.
- For a file entry, the ASI calls `ScanFilesSynchronous` with the physical path. For a folder entry, the ASI calls `ScanPathsSynchronous` with the virtual path. Both calls use `bForceRescan=true`.
- The ASI writes the scan time and the number of assets for each entry to the log.
- For each folder under `/Game/Blueprints/Tiles/`, the ASI caches `FAssetData` records from `GetAssetsByPath` and installs the tile hook.
- If an entry contains `TiledMaps/Completed`, the ASI calls the `ContentScheduleManager` refresh routine after the scan. The log line is `Refreshed ContentScheduleManager theme record map from AssetRegistry (manager ..., result true)`.
- If the manager does not exist yet, the ASI writes a log line. The manager then loads the updated registry when the game creates it.
- The final ASI has no diagnostic debug output.

Example config for Umbra (6.7.2):

```text
# Umbra map/theme
/Game/Data/Dlc/Umbra/LevelGen_ThemePropertiesDB.uasset
/Game/Data/Dlc/Umbra/ProceduralMaps.uasset
/Game/ProceduralLevelGeneration/TiledMaps/Completed/21-Umbra
/Game/Blueprints/Tiles/21-Umbra
/Game/Blueprints/Props/21-Umbra
```

Folder entries are more expensive than file entries. Use file entries where possible. The `TiledMaps/Completed` entry starts the theme-cache refresh. The `Blueprints/Tiles/...` folder fills the tile cache.

### How to find the offsets

- The **Dumper-7 SDK** gives the class layouts and fields: `ContentScheduleManager` at `UDBDGameInstance+0x328`, `_availableMapLibrary` at `+0x138`, `UObjectLibrary`, `ATile` and `FAssetData`.
- **Static analysis** with Capstone and pefile (cross-references, string references and `.pdata` function boundaries) finds `GetAvailableMaps` (`0x46BFEE0`), the schedule apply function (`0x46AE080`), `UMatchManagementScreen::SetMapsData` (`0x4BD4D70`) and the refresh routine (`0x46CF4F0`).
- **Temporary runtime probes** call the functions, dump the theme map and the `GetAvailableMaps` output, and confirm the cause before you change production code.

### Check the result

Before the fix: `GetAvailableMaps` returned 39 rows and no `Uba_Level_01`. The theme cache had 18 themes. The merged tables had 22 theme rows and 42 procedural map rows.

After the refresh: the theme cache had **19 themes**. `Umbra -> Uba_Level_01` had weight 1.0. `GetAvailableMaps` returned **40 rows**. `Uba_Level_01` was row 0 with `SortingIndex=20` and thumbnail `UI/Icons/Maps/Umbra/iconMap_Uba_Level01.png`.

Clean launch log:

```text
[DBDAssetRegistry] Scanning folder "/Game/ProceduralLevelGeneration/TiledMaps/Completed" ... 52 asset(s)
[DBDAssetRegistry] Scanning folder "/Game/Blueprints/Tiles/21-Umbra" ... 32 asset(s)
[DBDAssetRegistry] Scanning folder "/Game/Blueprints/Props/21-Umbra" ... 3 asset(s)
[DBDAssetRegistry] Cached 32 tile asset(s) from "/Game/Blueprints/Tiles/21-Umbra" ...
[DBDAssetRegistry] Tile asset cache: 32 package(s) in 1 folder(s)
[DBDAssetRegistry] Hooked UObjectLibrary::GetAssetDataList ...
[DBDAssetRegistry] Refreshed ContentScheduleManager theme record map from AssetRegistry (..., result true)
```

---

## 8. Pack, start and verify

### Staging layout

The staging folder must have the same structure as the game root:

```text
<staging>\
  DeadByDaylight\
    Content\
      Blueprints\...
      Data\Dlc\Umbra\LevelGen_ThemePropertiesDB.uasset/.uexp
      Data\Dlc\Umbra\ProceduralMaps.uasset/.uexp
      ProceduralLevelGeneration\...
      WwiseAudio\Windows\*.bnk/.xml
      UI\UMGAssets\Icons\Maps\Umbra\iconMap_Uba_Level01.uasset/.uexp
      ...
```

Do not put `manifest.txt` or other files in the staging root. The Umbra staging root was `C:\Users\Cranch\Documents\Steam Depot Downloader\Game\Umbra\Umbra`.

### Build the pak

For a full staging folder:

```powershell
$unrealPak = "E:\UE_4.27.2_CAS\Engine\Binaries\Win64\UnrealPak.exe"
$stage     = "C:\Users\Cranch\Documents\Steam Depot Downloader\Game\Umbra\Umbra"
$list      = "C:\Temp\umbra_files.txt"

"`"$stage\*.*`" `"../../../*.*`"" | Set-Content -Encoding ASCII $list

& $unrealPak "E:\DBD 6.7.2 PS\DeadByDaylight\Content\Paks\pakchunkXXXX(Umbra Map)-WindowsNoEditor.pak" `
    -create="$list" -compress
```

The final build used an explicit file list (1,723 lines). Each line has a source path and a mount path: `"../../../DeadByDaylight/Content/..."`. The final build used these Oodle arguments:

```text
-compress -asynccompression -compressionformat=Oodle -compressmethod=Leviathan -compresslevel=6 -compressionblocksize=256KB -multiprocess
```

Verify the pak:

```powershell
& $unrealPak $outPak -List
& $unrealPak $outPak -Verify
```

The output must show the mount point `../../../DeadByDaylight/Content/...`, all expected files and a healthy `-Verify` result.

### Pak name and load order

- Use this name format: `pakchunkXXXX(ModName)-WindowsNoEditor.pak`.
- Chunk ranges: `3XXX` Horologium core, `4XXX` gameplay, `5XXX–6XXX` cosmetics, `7XXX` visual mods, maps and lobbies, `8XXX` audio and localization, `9XXX` other.
- The chunk number must be above the base paks (6.7.2 base paks go up to about 348). It must also be above other mods that override the same base assets. The Umbra backport patches `LightData`, `ProceduralGenerationData` and `BP_UBA_Escape01`. Therefore, use a chunk number above other mods that override the same assets.
- You do not need a `.sig` file when the executable is patched against signature checks. Do not copy a `.sig` file from another pak.

### Start the game for a test

```powershell
$exe = "E:\DBD 6.7.2 PS\DeadByDaylight\Binaries\Win64\DeadByDaylight-Win64-Shipping.exe"
$wd  = Split-Path $exe
$args = @('-eac-nop-loaded','-SaveToUserDir','-UserDir="User Data"','-stdout','-FullStdOutLogOutput','-versionText="Eefernal Fog 6.7.2"','-StreamingLobby=LobbyCustom','-useMonitorRefreshRate')
$p = Start-Process -FilePath $exe -ArgumentList $args -WorkingDirectory $wd -PassThru
```

Wait about 25 seconds. Close the game. Read `DeadByDaylight.log`. Make sure no game process runs before you change a pak or the config.

### Check the log

Good results in the log:

- `LogPakFile` mounts the pak. The log has no `Pak was not signed!` or `Invalid format!`.
- `[DBDAssetRegistry]` shows the scans, the tile cache, the injection and the refresh.
- `Tiles to load before sort` contains `/Game/Blueprints/Tiles/21-Umbra/...`.
- The log shows `LoadingStatus -> WaitingForLevelToBeBuilt Uba_Level_01`.
- The log shows `Completed loading 56/56 tiles`, `Spawned : 43/43` and `BuildingDone`.
- The log shows `Lighting : BP_Umbra_Lighting_C_... generated for theme: Umbra, world: ProceduralLevel`.
- These counts must be 0: uncooked shader map ID, `Can't compile ... with cooked content`, `Failed to compile Material Instance`, `LogMaterial: Error`, missing `bUsedWithSkeletalMesh=True`, `Could not find SuperStruct`, `Couldn't find file for package /Script/...`, `EscapeDoor actor not found`, `DoorPanel ... is not static`, more than one basement spawner, missing type 15 and generator spawn waiting.

Known non-fatal log lines: 9 `Missing shader resource for hash ...` lines (unrelated old shader library entries) and stale `BP_Umbra_MazeWall1/2` soft references.

### Final result

![Final result in game](guide_assets/en/09_gallery.png)

![Verified result](guide_assets/en/10_final_result.png)

### Clean up

Remove the temporary probes (`MapSelProbe.asi`, `ProcMapsProbe.asi`, `DBDTestTeleport.asi`) from `ASI Mods`. Restore each temporary config change. Close the game. Keep the backups and the previous paks.

---

## 9. Checklists and troubleshooting

### Before you start the game

- [ ] Staging has `Uba_Level_01`, all `21-Umbra` tiles, `LevelGen_ThemePropertiesDB`, the DLC `ProceduralMaps` table and the map icon.
- [ ] No package in staging exists in 6.7.2, except the documented minimal old-base patches: `LightData`, `ProceduralGenerationData` and `BP_UBA_Escape01`.
- [ ] Each reference points to staging, to old 6.7.2 Paks or to an existing `/Script` or engine module.
- [ ] No reference points to a removed new master: `M_Umbra_Screen`, `M_Umbra_Hologram`, `M_Umbra_Hologram_PRay` or `M_Umbra_Hologram_ProjectionRay`.
- [ ] `scanmats` shows 0 bad static flags. `verify` shows 0 imports to removed masters.
- [ ] The Wwise `.bnk` and `.xml` files are in `DeadByDaylight/Content/WwiseAudio/Windows/`.
- [ ] `UnrealPak -List` shows the correct mount point. `-Verify` is healthy.
- [ ] The pak is in the 6.7.2 `Paks` folder with a high chunk number.
- [ ] `DBDAssetRegistry.asi` is in `ASI Mods`. `AssetRegistryAddons.txt` has the theme, `ProceduralMaps`, template, tiles and props entries.
- [ ] The game starts. The map loads. Generators and exits work. The map shows in the Custom Game list with its icon.
- [ ] You removed the temporary probes. The game is closed. The config is restored.

### Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| The map is not in the Custom Game list. | The theme cache `+0x48` was built before the late scan. `GetAvailableMaps` uses this cache. | Call refresh `0x46CF4F0` after the scan of `TiledMaps/Completed`. Do not only clear `+0x138`. |
| Tiles are not in `Tiles to load before sort`. Only `00-Common` loads. | Cooked `FAssetData` has no `ParentClass` tag. `UObjectLibrary` filters these records. | Cache the tile `FAssetData` records. Inject them in `UObjectLibrary::GetAssetDataList`. Check the `Cached` and `Injected` log lines. |
| The map tile has no icon. | The cleanup removed the icon as UI junk. | Restore `iconMap_Uba_Level01.uasset` and `.uexp` from the backup. |
| `Pak was not signed!` or `Invalid format!` | The file is a renamed zip, or the signature check is on. | Build the pak with UnrealPak. Use the patched exe. Do not use a foreign `.sig`. |
| The map is empty or cells stay empty. | Matching tiles are missing, or the theme pool did not load. | Check `TilePath`, all `Blueprints/Tiles/<theme>/*`, `00-Common` and `LevelGen_ThemePropertiesDB`. Check the map in the planner. |
| Warnings for `BP_TL_Fr_LD` or `BP_Umbra_MazeWall1/2` | Stale editor-only soft references exist in neither game. | Ignore the warnings or clear the soft references. |
| `AB_Escape_Umbra`, `BP_AlienBird01` or similar files are missing. | The depth-1 export missed transitive dependencies. | Extract the files from the 7.0.0 Paks. |
| `MI_Umbra_LogoScreen_2/3` or `NS_Umbra_DustDebris_Small_2` is missing. | An ASCII scan missed FName numbers or UTF-16 references. | Audit with UAssetAPI, `FName.ToString()` and UTF-16. Restore the packages. |
| Umbra has no sound. | The `.bnk` and `.xml` files are not in the pak. | Extract `WwiseAudio/Windows/{AMB_21,Alien*_T21}.{bnk,xml}`. |
| Crash: `Could not find SuperStruct GetStaticMesh`, `/Script/TheK32`. | `K32KillerPodRestrictedZoneBox` inherits a missing class. | Reparent to `Actor`. Use CDO `Default__Actor`. Make `GetStaticMesh` standalone. Change the parent import to `Actor.K2_GetActorLocation`. |
| Crash: `Could not find SuperStruct AnyPlayerInRangeAnimInstance`. | The AnimBPs inherit a missing `/Script/DBDAnimation` class. | Reparent to `AnimInstance`. Add the properties. Fix `FFieldPath.ResolvedOwner`. |
| `BlockFeedbackComponent` or `WindowLowerSideOffset` errors. | New `WindowStandard_C` imports a missing component. | Redirect the import to `Default__WindowStandard_C`. Remove CDO dependency `-3`. |
| Hang at 95%: `Spawn waiting on interactable [GeneratorStandard_C] 0/4`. | New tiles have no `ObjectSpawnModifier` on the generator point. | Add `GeneratorStandard_C` (or `GeneratorNoPole_C`) to `TileSpawnPoint#23` in 24 tiles. Update the imports and dependencies. |
| `EscapeDoor actor not found`. | `BP_UBA_Escape01_C` is not in old `EscapeTypeActors`. | Append the class to old `ProceduralGenerationData` `EscapeDoor` (13 → 14). Restore `BP_TL_Bd_Escape201`. Remove Static mobility on DoorPanelB..J. |
| More than 1 basement spawner, or missing type 15. | `BP_TL_St_Shack` `ActorSpawner_141` has type `MeatLocker_Big`. | Change the type to `Basement_Attachments` (15). |
| Materials use the default material. The log shows `uncooked shader map ID` or `Can't compile`. | New cooked `Extras` data does not match 6.7.2 shaders. | Adapt each MI to old donor `Extras`, `StaticParameters` and base properties. Remove the new masters. Repoint imports. Set `bHasStaticPermutationResource=True`. |
| Visual problems: neon colours, missing layers, glow or flower WorldGrid. | Old master defaults, parameter names or scales do not match. A skeletal usage flag is missing. | Copy missing vectors. Replace debug textures. Alias or rename parameters. Use old donor values. Reparent the LandmarkPlant to a skeletal-enabled master. |
| `AttachTo ... is not static` on a DoorPanel. | A movable panel has a Static mobility override. | Remove the Static overrides in `BP_UBA_Escape01`. |
| Wrong lighting. | Old `LightData` has no Umbra row. | Add the copied Umbra description (→ `BP_Umbra_Lighting_C`). Add the lighting Blueprint and sky textures. Keep old `BP_Sky_Post`. |
| `TileSets` or `NumberedTile` is different. | New `NumberedTile` is 10×30 and uses `NumberedTile02`. | Do not overwrite these files in the game pak. Restore them only for the planner when necessary. |
| Conflict with another mod. | Both mods use the same paths, or the other mod has a higher chunk. | Use a higher chunk number. |
| Old `Data/Dlc/Umbra` conflict. | In 6.7.2, Umbra is End Transmission. | Add only map-specific tables. Do not overwrite `DlcDB` or other DB files. |
| `Missing shader resource for hash ...` | Unrelated old shader library entries. | Ignore these lines. |

---

## 10. Appendix: files, backups and terms

### Reference values for 6.7.2 build 779_1221106

| Item | Value |
|---|---|
| `FMemory::Realloc` | `0x528FA20` |
| `FAssetData` copy constructor | `0x4AB7390` |
| `UObjectLibrary::GetAssetDataList` vtable offset | `0x298` |
| `ContentScheduleManager` refresh | `0x46CF4F0` |
| `GetAvailableMaps` | `0x46BFEE0` |
| Schedule apply | `0x46AE080` |
| `UMatchManagementScreen::SetMapsData` | `0x4BD4D70` |
| `UDBDGameInstance::ContentScheduleManager` | `+0x328` |
| `_availableMapLibrary` | `+0x138` |
| Theme map cache | `+0x48` |
| `UObjectLibrary` vtable clear, load, get list | `+0x2A0`, `+0x2D0`, `+0x298` |

### Backups and files

| Item | Location |
|---|---|
| Final deployed pak | `E:\DBD 6.7.2 PS\DeadByDaylight\Content\Paks\<mod pak>.pak` |
| Pak list | `...\Temp\opencode\umbra_pak_list.txt` (1,723 entries) |
| Removed files backup | `...\Temp\opencode\umbra_removed_backup` (includes the icon and 3 recovered packages) |
| Replaced old packages | `...\Temp\opencode\umbra_replaced_backup` (94 old + 6 new packages, `manifest.tsv`) |
| K32 original | `...\Temp\opencode\umbra_k32_original_backup` |
| AnimBP originals | `...\Temp\opencode\umbra_anim_original_backup` |
| Generator and tile originals | `...\Temp\opencode\umbra_gen_original_backup` |
| Material originals | `...\Temp\opencode\umbra_materials_original_backup` (154 packages) |
| Old donor sources | `...\Temp\opencode\old_sources_raw\DeadByDaylight\Content` (85 packages) |
| Matching plan | `...\Temp\opencode\umbra_match_plan.json` (119 records) |
| ASI source | `...\DBDAssetRegistry\DBDAssetRegistry\AssetRegistryAddons.cpp` |
| Config | `E:\DBD 6.7.2 PS\DeadByDaylight\Content\AssetRegistryAddons.txt` |

### Terms

- **Theme or realm:** A row in `LevelGen_ThemePropertiesDB` (`Name`, `TilePath`, `MapPath`, `ThemeNumber`).
- **Template:** The `PaperTileMap` asset for a map.
- **Tile:** A Blueprint under `Blueprints/Tiles/<Theme>/`.
- **Package:** A path without an extension. On disk, a package has `.uasset` and `.uexp` files, and sometimes a `.ubulk` file.
- **Donor:** An existing old-game package that supplies compatible cooked data. A donor is usually a material instance.
- **Staging:** The folder that contains the files for the mod `.pak`.
- **Cooking:** The conversion of editor assets to the game format. Cooked shader maps belong to a game build.

---

*This guide is based on the real Umbra `Uba_Level_01` backport from 7.0.0 to 6.7.2. The companion `HowToBackportAMap_ForAIAgents.md` contains the same data as a structured fact sheet for AI agents.*
