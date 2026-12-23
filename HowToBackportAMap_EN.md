# How to Backport a Dead by Daylight Map

### From DBD 7.0.0 to DBD 6.7.2 — a practical field guide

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
| Example map | Umbra |
| Map template | `Uba_Level_01` |
| Tile folder | `21-Umbra` |
| Result | One mod `.pak` with a high chunk number |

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
10. [Appendix: terms and backups](#10-appendix-terms-and-backups)

---

## 1. A map is not one file

A Dead by Daylight map is not one `.umap` file. It is a set of assets. All assets must work together.

![Anatomy of a Dead by Daylight map](guide_assets/en/02_anatomy.png)

### The map template

The map template is a `PaperTileMap` asset:

```text
DeadByDaylight/Content/ProceduralLevelGeneration/TiledMaps/Completed/21-Umbra/Uba_Level_01.uasset
```

The template stores numbers only. Each cell is **tile index + 1**; `0` means an empty cell. Cells can also store rotation. The template has no tile names.

At runtime, the game loads the theme tile pool and the shared tiles. It then selects tiles by type, path, density, number, size, spacing, maximum count and weight.

Therefore, include the **full theme tile pool**. Do not include only the cells that you think the template uses. The game handles escape tiles (`AEscapeTile`) separately from the normal tile pool.

### The tile pool

```text
DeadByDaylight/Content/Blueprints/Tiles/21-Umbra/      # 32 assets: 31 tiles + BP_UBA_AssestList
DeadByDaylight/Content/Blueprints/Tiles/00-Common/     # shared tiles (already in 6.7.2)
DeadByDaylight/Content/Blueprints/Tiles/TileBase01     # base class (already in 6.7.2)
```

### The theme row

`Data/Dlc/Umbra/LevelGen_ThemePropertiesDB` is a DataTable. The Umbra row sets the key values: `Name = Umbra`, `TilePath = 21-Umbra`, `MapPath = 21-Umbra`, `ThemeNumber = 21`, audio banks and events, `SubstitutionElements`, and `DlcIDString = Quantum`.

`TilePath` and `MapPath` are folder names, not full paths. `SubstitutionElements` and `AudioThemeSoundBank` are soft references, so the DataTable is also a source of dependencies.

> **DlcIDString remark:** `DlcIDString` must be valid in the target game (6.7.2) or use the standard/empty value. `Quantum` in the Umbra example is an existing 6.7.2 DLC, so it works. For a new map/theme whose DLC ID does not exist in 6.7.2 (for example, `Wormhole`), do not reuse an unrelated existing DLC ID. Set the theme row `DlcIDString` to empty/`None` (like standard themes `Industrial`, `Farm`, `Common`) and the `ProceduralMaps` row `DlcIDString` to `"0"` (like standard maps). Otherwise the game logs `UDataTable::FindRow` warnings for the missing DLC ID and can hide the map from the Custom Game list.

### The selection row and the icon

The Custom Game map list also needs two items:

- A `ProceduralMaps` row for the map. In the final fix, this row is in a **DLC-scoped** table: `/Game/Data/Dlc/Umbra/ProceduralMaps`. The table contains only `Uba_Level_01`. Do not overwrite the global `/Game/Data/ProceduralMaps`.
- The map icon: `UI/UMGAssets/Icons/Maps/Umbra/iconMap_Uba_Level01.uasset` and `.uexp`. The row uses `SortingIndex = 20` and the thumbnail path `UI/Icons/Maps/Umbra/iconMap_Uba_Level01.png`. Do not remove the icon during file cleanup.

### Lighting and `LightData`

`Blueprints/GameplayElements/Lighting/LightData` is a **single global** `ULightingData` asset, not a per-DLC table. In 6.7.2 there is only one package at that path; DLC folders contain `LevelGen_ThemePropertiesDB` and `ProceduralMaps`, not `LightData`.

`LightData` contains:

- `DefaultLighting` and `DefaultAtlantaLighting`: fallback lighting Blueprints used when no theme row matches (`BP_Lighting_01_C` for the default).
- `Descriptions`: an array of theme rows. Each row has:
  - `ThemeName`: the theme `Name` from `LevelGen_ThemePropertiesDB` (for example `Wormhole`, `Umbra`, `Qatar`), not the display name or map name.
  - `LightingDetailsLowMedium.LightBlueprint`: soft class path to the low/medium lighting Blueprint.
  - `LightingDetailsHighUltra.LightBlueprint`: soft class path to the main lighting Blueprint.
  - `LightingAtlanta.LightBlueprint`: optional Atlanta variant; often `None`.
  - `TextureCube`: optional sky cubemap soft object path; often `None`.

Example rows:

```text
ThemeName = Wormhole
LowMedium = /Game/Blueprints/GameplayElements/Lighting/BP_Wormhole_Lighting_LowEnd.BP_Wormhole_Lighting_LowEnd_C
HighUltra = /Game/Blueprints/GameplayElements/Lighting/BP_Wormhole_Lighting.BP_Wormhole_Lighting_C
Atlanta = None
TextureCube = None

ThemeName = Umbra
LowMedium = /Game/Blueprints/GameplayElements/Lighting/BP_Umbra_Lighting.BP_Umbra_Lighting_C
HighUltra = /Game/Blueprints/GameplayElements/Lighting/BP_Umbra_Lighting.BP_Umbra_Lighting_C
Atlanta = None
TextureCube = None
```

Blueprint soft class paths use the form `/Game/.../BP_Name.BP_Name_C`; `TextureCube` uses `/Game/Textures/.../T_Name.T_Name` without `_C`. Lighting Blueprints are separate assets under `Blueprints/GameplayElements/Lighting/` and usually follow the names `BP_<Theme>_Lighting` and `BP_<Theme>_Lighting_LowEnd`. Map folders under `ProceduralLevelGeneration/TiledMaps/Completed/<NN-Theme>` help identify new themes; the row `ThemeName` still comes from `LevelGen_ThemePropertiesDB.Name`. If a current game version has an empty `LightData`, the rows can be reconstructed manually from the lighting Blueprint paths.

The 6.7.2 private server ships with `pakchunk9399(Procedural Data)-WindowsNoEditor.pak`, which contains a large generalized `ProceduralGenerationData` and `LightData` with content data up to the game version current at the time this guide was written. Do not override these global packages in individual map mods; use the shared `Procedural Data` pak and keep only map-specific assets in the map mod.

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
- Keep the staging folder outside the game `Content` folder.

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

A depth-1 export misses transitive dependencies and Wwise `.bnk` / `.xml` files. The export also contains many files that the map does not need: UI, characters, perks, addons, cosmetics, dialogues, lobby content and K32 killer content. You will prune these files later.

### Find missing files

- **The file is in the 7.0.0 Paks but not in 6.7.2:** extract the file from the Paks and keep the `DeadByDaylight/Content/...` structure.
- **The file is in neither game:** the reference is probably an editor-only or stale soft reference. Ignore it unless the game log shows that the file is necessary.
- **You need to inspect or change the template:** open it in **DBDProceduralPlanner**, load the archives from the Paks, edit the template and export the `Game package` (`.uasset` and `.uexp`).
- **You need to inspect a DataTable or a package:** use FModel, CUE4Parse or UAssetAPI to list files, imports and properties.

### Tools used

- **DBDDlcExtractor:** exports DLC files and their references.
- **DBDProceduralPlanner:** opens and exports the map template.
- **FModel / CUE4Parse:** browses the Paks and extracts files.
- **UAssetAPI:** reads and writes UE 4.27 packages. The reference workflow used small UAssetAPI-based helpers for bulk edits. This guide describes what they change so you can reproduce it with your own tools.
- **UnrealPak (UE 4.27.2):** builds and checks `.pak` files. The Eefernal wrapper can pass Oodle arguments from `PackagingArguments.txt`.
- **DBDAssetRegistry.asi:** registers the new assets at runtime and refreshes the map and tile caches.

---

## 4. Select the map files

The DLC export contains more files than the map needs. Use the steps below to select the map files. Never overwrite old packages unless a fix requires it.

### Step 1: Set the map roots

For Umbra, use these roots:

```text
DeadByDaylight/Content/ProceduralLevelGeneration/TiledMaps/Completed/21-Umbra/Uba_Level_01
DeadByDaylight/Content/Blueprints/Tiles/21-Umbra/*
DeadByDaylight/Content/Blueprints/Props/21-Umbra/*
DeadByDaylight/Content/Data/Dlc/Umbra/LevelGen_ThemePropertiesDB
```

Do **not** include `Data/Dlc/Umbra/LevelGen_KillerItemDependenciesDB` in a map-only backport. This table describes K32 killer power items. K32 does not exist in 6.7.2. Include it only if you also backport K32.

### Step 2: Follow all reference types

UE 4.27 packages reference each other in several ways:

- **Hard imports:** `UAsset.Imports` with class `Package`. The name starts with `/Game/`, `/Engine/`, `/Niagara/` or `/Wwise/`.
- **Soft references:** `SoftObjectPropertyData` and `SoftObjectPathPropertyData`. In UE 4.27, the path is in `AssetPath.AssetName` as `/Game/.../Asset.Asset`. Recurse through structs, arrays, maps and sets.
- **DataTables:** traverse the rows separately. You can also scan the package name map for `/Game/...`.
- **`.uexp` strings and FName numbers:** scan `.uexp` files for `/Game/`, `/Engine/`, `/Niagara/` and `/Wwise/`. A reference can use a base name and a number: `MI_Umbra_LogoScreen` with number 3 means `MI_Umbra_LogoScreen_2`. Some references are UTF-16 strings, for example `NS_Umbra_DustDebris_Small_2`. Always use UAssetAPI imports and properties, `FName.ToString()` and a UTF-16 scan.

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

Walk the references from the map roots over the local export. Each referenced package belongs to one of three groups:

1. **The package exists in 6.7.2:** the base game satisfies the reference.
2. **The package exists in the 7.0.0 Paks but not in 6.7.2:** this is a new dependency. Extract it and add it.
3. **The package exists in neither game:** the reference is stale or editor-only. Ignore it.

### Step 4: Compare with 6.7.2

1. List the old game packages.
2. Compare each package in the export closure with the old game. Use SHA-256 for each extension: `.uasset`, `.uexp` and `.ubulk`.
3. Put each package into one group:
   - **identical:** all extensions match. Remove the package.
   - **changed:** the old package exists but it is different. By default, do **not** overwrite it. The 6.7.2 game uses its own version.
   - **new:** the package is not in 6.7.2. This package is a candidate.

Do not do a full update of all changed packages. It pulls in unrelated character materials, survivor AI, perks and other files.

### Step 5: Build strict staging and remove unused files

Start with the new packages from the export. Follow each reference:

- The package is missing in the old game and not in staging: extract it from the 7.0.0 Paks, add it and continue.
- The package exists in the old game, including `changed`: stop. The base game supplies the package.
- The package is missing in both games: ignore it.

Then calculate reachability again **without** overrides. Remove each new package that is reachable only through an overridden old package.

### Exclude these files by default

- UI: `UI/UMGAssets/*`, portraits, icons, store backgrounds and favors. **Exception:** the map icon.
- Characters: `Characters/Slashers/*`, `Characters/Campers/*`, cosmetics and charms. **Exception:** real map dependencies.
- Perks, addons and items: `Blueprints/Perks/*`, `ItemAddons/*`, `GameplayElements/Item/*` and `Data/ScoreCurves/*`. **Exception:** assets that the map references, for example `K32KillerPodRestrictedZoneBox`.
- Audio dialogues and audio events that the map does not reference.
- Lobby: `*_Lobby`, `LobbyTrees` and `LobbyUmbra.umap/.uexp`.
- Non-map DBs: `DlcDB`, `CharacterDescriptionDB`, `CustomizationItemDB`, `ItemDB`, `ItemAddonDB`, `PerkDB`, `OfferingDB`, `ScoreDB`, `StatusEffectDB`, `SubtitlesDB` and `Charms/*`.
- `Data/Dlc/Umbra/LevelGen_KillerItemDependenciesDB` and K32 ItemBox dependencies, unless you also backport K32.
- `manifest.txt`.
- Each package that already exists in 6.7.2, unless you select a targeted override.

### Special cases

- **`TileSets`:** 6.7.2 has `DbD_BaseTiles`, `DbD_TypeTyles` and `NumberedTile`. 7.0.0 changed these files. `NumberedTile` grew from 10×20 to 10×30 and uses `NumberedTile02`. Strict staging excludes these files. The game does not need them for `Uba_Level_01`, because the template stores numbers, not tile links. If the planner must show numbers above 200, restore `NumberedTile` and `NumberedTile02` only for the planner. Do not put them in the game pak.
- **Old `Data/Dlc/Umbra`:** in 6.7.2, this folder is another DLC. Put only the map `LevelGen_ThemePropertiesDB` (merge rows when necessary) and map-specific files into the mod.
- **K32:** `K32KillerPodRestrictedZoneBox` is referenced by Umbra tiles and `BP_UBA_Escape01`. Keep the package and adapt it (see Section 5).
- **Map icon:** restore `UI/UMGAssets/Icons/Maps/Umbra/iconMap_Uba_Level01.uasset` and `.uexp` when the cleanup removed them.
- **DLC `ProceduralMaps`:** create `/Game/Data/Dlc/Umbra/ProceduralMaps` from the 7.0.0 `ProceduralMaps` table. Keep only the `Uba_Level_01` row. Do not overwrite the global `/Game/Data/ProceduralMaps`. Check that the merged table includes `Uba_Level_01`.

---

## 5. Fix Blueprint errors in 6.7.2

![Blueprint fixes](guide_assets/en/06_blueprint_fixes.png)

New 7.0.0 assets use native classes and gameplay rules that do not exist in 6.7.2. Use this method:

1. Start the map. Read `DeadByDaylight.log`.
2. Search the log for `Could not find SuperStruct`, `Couldn't find file for package /Script/...`, `EscapeDoor actor not found`, `Spawn waiting on interactable` and `Missing key element type`.
3. Inspect the failing asset with UAssetAPI. Compare the imports, exports and properties with the 6.7.2 SDK.
4. Patch the imports, class parents, CDO parents, Blueprint functions, dependencies and field paths. Keep the original files in backups. Read the package again and verify the patch.
5. Audit each `/Script/<Module>.<Class>` import in the final set against the 6.7.2 SDK before you start the game.

### K32 killer pod crash

**Symptom:** The game crashes with `Could not find SuperStruct GetStaticMesh to create GetStaticMesh`. The log also shows `Couldn't find file for package /Script/TheK32`.

**Cause:** `Blueprints/GameplayElements/Item/K32Power/K32KillerPodRestrictedZoneBox` inherits `/Script/TheK32.K32KillerPodRestrictedZone`. This class does not exist in 6.7.2. Umbra tiles and `BP_UBA_Escape01` reference the package. Do not remove the package.

**Fix:** Reparent the class to `/Script/Engine.Actor`. Change the CDO to `Default__Actor` (`ClassPackage` = `/Script/Engine`). Make `GetStaticMesh` a standalone Blueprint function. Replace the imported parent function with existing `Actor.K2_GetActorLocation`.

### Animation Blueprint crash

**Symptom:** The game crashes with `Could not find SuperStruct AnyPlayerInRangeAnimInstance to create AB_Alienspider01_C`.

**Cause:** `AB_Alienspider01` and `AB_UBA_LandmarkPlant_01` inherit `/Script/DBDAnimation.AnyPlayerInRangeAnimInstance`. This class does not exist in 6.7.2.

**Fix:** Reparent both Blueprints to `/Script/Engine.AnimInstance` and replace the CDO with `Default__AnimInstance`. Add two Blueprint properties to the generated class: `_nearbyRangeCm` (float) and `_isAnyPlayerInNearbyRange` (bool). Update the `FFieldPath` owners in `ScriptBytecode` and `PropertyAccessLibrary.PathSegments` to the new class export.

The backport does not implement the proximity check. `_isAnyPlayerInNearbyRange` stays `false`. The spider plays its idle animation and the LandmarkPlant stays closed. This behavior is sufficient for the map.

### Window feedback component

**Symptom:** The log shows errors about `BlockFeedbackComponent` or `WindowLowerSideOffset`.

**Cause:** New `WindowLowerSideOffset` imports `BlockFeedback_GEN_VARIABLE` from the new `WindowStandard_C`. The class `/Script/DBDGameplay.BlockFeedbackComponent` does not exist in 6.7.2.

**Fix:** Redirect `BlockFeedback_GEN_VARIABLE` to existing `Default__WindowStandard_C` (outer package `WindowStandard`, class package `/Game/.../WindowStandard`, class name `WindowStandard_C`). Remove dependency `-3` from the CDO `SerializationBeforeSerializationDependencies`.

### Loading hang at 95% (generators)

**Symptom:** The loading screen stays at 95%. The log shows `Spawn waiting on interactable [GeneratorStandard_C] 0/4`.

**Cause:** New tiles mark the generator `TileSpawnPoint` (`TileSpawnPoint#23`) with `ComponentTags=["Generator01"]` only. 6.7.2 finds generator points by an `ObjectSpawnModifier` with a class that derives from `GeneratorStandard_C`. Without this modifier, the game finds 0 of 4 generators.

**Fix:** In all **24** `21-Umbra` tiles with `TileSpawnPoint#23` (including `BP_TL_St_MainBuilding` and `BP_TL_St_Shack`), add an `ObjectSpawnModifier` with `GeneratorStandard_C`. Exceptions: `BP_TL_Fr_MD_203` and `BP_TL_Lm_SpaceRover` use `GeneratorNoPole_C`. In `BP_TL_Fr_MD_203`, replace the existing `BP_Editor_Generator_NoPole_C` value. Add the matching package and class imports and the serialization dependency.

Result: 4/4 generators spawn. The game reaches `BuildingDone`.

### Shack basement spawner

**Symptom:** The log shows `There are more than 1 basement spawner ...` and `Missing key element type=(15) on tile BP_TL_St_Shack`.

**Cause:** In new `BP_TL_St_Shack`, `ActorSpawner_141` (`BP_Fl_UBA_16x16_Basement_shack`) has type `MeatLocker_Big`. 6.7.2 expects `Basement_Attachments` (15). The tile then has two `MeatLocker_Big` spawners and no type-15 spawner.

**Fix:** Change the `Type` of `ActorSpawner_141` to `Basement_Attachments`. Then `basementSpawner02` is the only `MeatLocker_Big` spawner.

### Exit gates

**Symptom:** The log shows `EscapeDoor actor not found in tile 'BP_TL_Bd_Escape201_C_...'`.

**Cause:** The tile spawner references new class `BP_UBA_Escape01.BP_UBA_Escape01_C`. Old `ProceduralGenerationData.EscapeTypeActors` does not contain this class.

There are two methods:

- **Fallback:** Change the spawner `Visualization` in the tile to old `BP_IND_Escape_01.BP_IND_Escape_01_C`. This method works, but it shows the wrong gate model.
- **Final method (map gate):**
  1. Restore the original `BP_TL_Bd_Escape201` from backup. It references `BP_UBA_Escape01.BP_UBA_Escape01_C`.
  2. Patch the **old 6.7.2** `ProceduralGenerationData` in the mod pak. Append `BP_UBA_Escape01.BP_UBA_Escape01_C` to the `EscapeDoor` list (13 → 14 entries).
  3. In `BP_UBA_Escape01`, remove the explicit `Mobility=Static` overrides from `DoorPanelB..J_GEN_VARIABLE`. The panels then inherit the mobility of `DoorPanelA`. Without this change, the log shows `AttachTo ... is not static`.

### Stale soft references

`BP_TL_Wl_Maze_202` and `BP_TL_Wl_Maze_204` have soft references to `BP_Umbra_MazeWall1` and `BP_Umbra_MazeWall2`. These packages exist in neither game. The warnings are not fatal. Ignore the warnings or clear the `SoftObjectPathPropertyData`.

### Lighting

**Symptom:** Umbra uses `BP_Lighting_01` instead of its own lighting.

**Cause:** `LightData` maps `ThemeName` to a lighting Blueprint. Old `LightData` has no `Umbra` row.

**Fix:** Copy the `Umbra` description from new `LightData` into the **old** `LightData`. Set `LowMedium` and `HighUltra` to `BP_Umbra_Lighting_C`. Add `BP_Umbra_Lighting` (it inherits old `BP_Sky_Post_C`) and the textures `T_UBA_LUT`, `T_Umbra_SKY`, `T_Umbra_SKY_Flowmap`, `T_Umbra_SKY_HDR` and `T_Umbra_SKY_Mask`. Do not override old `BP_Sky_Post`. The new flowmap features are optional; the map works without them.

Expected log line: `Lighting : BP_Umbra_Lighting_C_... generated for theme: Umbra, world: ProceduralLevel`.

---

## 6. Adapt materials to old shaders

![Material adaptation](guide_assets/en/07_materials.png)

### The problem

New 7.0.0 materials contain **cooked inline shader maps** in `NormalExport.Extras`. The new game compiled these shader maps for 7.0.0 shaders. 6.7.2 does not have these shaders. The log shows `Tried to access an uncooked shader map ID in a cooked application`, `Invalid shader map ID` or `Can't compile ... with cooked content`. The game then uses the default material.

**Do not port the shaders.** Adapt each material to an old cooked shader map from 6.7.2.

### How the adaptation works

A cooked `MaterialInstanceConstant` stores its static shader resource in `NormalExport.Extras`. This block contains its own FName table. Copy `Extras`, `StaticParameters` and `BasePropertyOverrides` from an old donor into the new package, retargeting the FNames.

Follow these rules:

- Each MI with copied `Extras` or `StaticParameters` **must** have `bHasStaticPermutationResource = True`.
- For a deliberate **non-static** MI, remove `bHasStaticPermutationResource` and `StaticParameters`. Clear `Extras` to `byte[0]`.
- Do not set `HasOverridenBaseProperties()` to true (for example, `bOverride_OpacityMaskClipValue=True`) without a real static resource. `InitStaticPermutation` then tries to build a shader map for the parent master. This operation fails in a cooked game.
- UAssetAPI stores names with numeric suffixes as a base name and a number. Compare `FName.ToString()`, not only `.Value.Value`.
- Parameter names must match exactly. This rule includes the `|     ` prefix on blend and emissive parameters.
- Match base-property overrides to the donor. Small differences such as `TwoSided` or `CastMaskedMaterialShadow` can change the result.
- When you add or change a parameter on an MI, set its `ExpressionGUID` to the value from the parent master's `CachedExpressionData` → `Parameters` → `RuntimeEntries` (`ParameterInfos` and `ExpressionGuids` are parallel arrays). Do not clone a donor's GUID when you rename or add a parameter; a wrong GUID can make the override ineffective.
- Ignore or remove 7.0.0 parameter names that do not exist in the old master. They are dead parameters and do not affect rendering.
- When you replace a texture, update both the `Package` import and the `Texture2D` import, and update the matching `TextureName` entries in `TextureStreamingData`.

### First pass: make the map load

The reference workflow used an UAssetAPI-based material adapter. These are the changes it makes:

| Case | Change |
|---|---|
| Static MIs with an old root master | Restore the original packages. Copy `Extras`, `StaticParameters` and `BasePropertyOverrides` from a matching old donor. Set `bHasStaticPermutationResource=True`. Match by root master, static switches, component masks and base properties. |
| `Materials/Lighting/MI_LF_UBA_SmallScreen01` | Make this MI non-static. It inherits the shader map of old `M_LF_TubeLight`. Remove the static flag and `StaticParameters`; clear `Extras`; set `ShadingModel=MSM_Unlit` and `OpacityMaskClipValue=0.3333`. |
| Screen MIs (`MI_Umbra_LogoScreen`, `_2`, `_3`, `Screen2`, `Screen3`) | Rebuild the MI from the matching 6.7.2 donor MI under old `M_Ind_Camp_ComputerScreen_Master`: `MI_Ind_Camp_Screen_Logo` for `LogoScreen*` (flipbook permutation) and `MI_Ind_Camp_Screen_ScrollCode` for `Screen2/3` (BaseTexture permutation). Copy the donor's full parameter set, `Extras`, `StaticParameters` and `BasePropertyOverrides`; only replace the textures and tune the values. Do not keep dead 7.0.0 parameters or rely on renamed old values alone. See "Repairing 7.0.0 screen materials on 6.7.2". |
| Holograms | `MI_Umbra_Hologram_PlanetShip` → old `M_Base_UnlitTranslucent`, donor `MI_LensFlare_4`; rename `Boost` → `Emissive Power`, `Color1` → `EmissiveColor`. `MI_Umbra_Hologram_BG` → old `MI_LensFlare_4` directly; use the same renames and copy BaseProps. |
| New masters | Remove `M_Umbra_Screen`, `M_Umbra_Hologram`, `M_Umbra_Hologram_PRay` and `M_Umbra_Hologram_ProjectionRay` from staging. |
| Mesh and Niagara imports | `SM_UBA_MainBase_Computers_Blocker_B`, `SM_UBA_MainBase_Int_Left_BigComputer`, `SM_UBA_MainBase_Wall_Computer`: change `M_Umbra_Screen` to `MI_Umbra_LogoScreen` (the `LogoScreen_2/3` imports on `BigComputer` stay). `NS_Umbra_Hologram`: change `M_Umbra_Hologram_PRay` and `M_Umbra_Hologram_ProjectionRay` to old `MI_LightRaysBasement`. |
| Animal MIs outside `Materials/` | `MI_alienbird01`, `MI_AlienSpider01`, `MI_AlienCentipede01`: keep them as non-static children of old `MI_Camper_Cust` and `MI_Camper_Cust_DS`. Remove `bHasStaticPermutationResource`, `StaticParameters`, `Extras` and `bOverride_OpacityMaskClipValue`. Set `BasePropertyOverrides` to `OpacityMaskClipValue=0.3333` without override flags. |

After this pass, the map loaded without material compilation errors. The test loaded 56/56 tiles, spawned 43/43 actors and reached `BuildingDone`.

### Visual checks: make the map look correct

![Visual checks: before and after](guide_assets/en/08_before_after.png)

Loading without errors is only part of the work. Old masters use different parameter names, different blend scales and bright debug defaults. Compare each material with an old donor and fix the look:

| Area | Problem | Fix |
|---|---|---|
| **Trees** | Another visual mod overrides these materials with a fake `MIM_Simple_01_DISABLED` parent. | Reparent to old `MIM_Simple_TreeTrunk`: `MI_UBA_BubbleGround_A_02`, `Fruit_A_01`, `Tree_A_Bark/Vines`, `Tree_B_Bark/Fruit_01/Vines_01`. |
| **Buildings and props** | The old shader sampled debug default textures. | Move to old `MI_Asy_BallGame_01`. Replace `T_Diffuse_Default` and `T_DiffuseWithAlpha_Default` with `T_Com_PaintedWoodWhite_BC`; replace `T_NormalMap_Default` with `T_Com_IronMetal_A_N`; replace `T_MRH_Default` with `T_Com_MetalPainted_B_HRM` (for `MainBase_Exterior`, use `T_COM_MetalPaintedClean_ORM`). Alias `HRM\ORM Map` to `HRM\ORM Map .`. For `MI_UBA_HumanTechMain1`, use old `MIM_Simple_01` and `MI_BRL_TPL_Column_02`. |
| **Carnivore plants** | Bright default vectors and debug textures. | Copy missing vectors from old donors (`MI_BRL_MD_WoodLogsChopped`, `MI_Asylum_Chapel_CarpetDmg_...`). Set layer colours to neutral. Replace debug textures with real `T_UBA_Carnivore*` textures. |
| **Red toothy plant: leaves** | `MI_UBA_BigLeafPurple_01_RGB` used `MI_ASY_Bed_Wire01` (R mask instead of A). The game masked out the leaves. | Reparent to old `MI_Foliage_v2_Masked` with Extras from `MI_BRL_Larch_Leaves_01`. Alias maps to `Main_BaseColor`, `Main_Normal` and `Main_ORM`. Set `Main_BaseColorTint` to white. |
| **Red toothy plant: body** | `MI_UBA_VegetationBlocker_01` used `MI_MTR_OldStove_01`. A missing layer used a debug texture. | Move to old `MI_ECL_WoodDesk_Office_01` (same layer layout: `.` + `   .` + `..`). Use `T_UBA_PurpleBark__01_*` maps. Set neutral `\|     Tint Opacity Map` to `T_Com_PaintedWoodWhite_BC`. |
| **Parasite and hook** | `\|     Intensity ....` was 2.86592 from the new master. The tendrils glowed bright white-blue. | Set 0.05 for `MI_UBA_Parasite_01_Interactable` and 0.1 for `MI_UBA_Parasite_01`. These values match the old donors. |
| **Shack moss** | The new blend scale (`Min=-0.1`, `Max=465`, `Contrast=0.8`, `Intensity=7`) set the second layer to 1 on the full wall. | Use old `MI_Mtr_Concrete_01` values: `Blending Intensity ..=12.2`, `Blend Min ..=0.024242`, `Blend Max ..=0.287746` and `Blend Contrast ..=4.055842`. Apply these values to `MI_UBA_AlienTechBase_moss`, `AlienTechPattern_moss` and `AlienTech_Cubes_Moss`. The names include the `\|     ` prefix. |
| **Giant LandmarkPlant** | The mesh is skeletal. Old `M_Simple` and `MIM_Simple_01` do not have `bUsedWithSkeletalMesh=True`. The game showed WorldGrid. | Reparent `MI_UBA_LandmarkPlant_Body_01` and `Flesh_01` to old `MIM_Simple_InteractableObject`. Copy Extras, StaticParameters and BaseProps from old `MI_Pallet_02`. Alias `\|     Tint Map Intensity`. |
| **Cubes with BLEND texture** | `MI_UBA_AlienTech_Cubes_01` and `MI_UBA_AlienTech_Cubes_Moss` have `Use Tint Opacity Map=True` but `\|     Tint Opacity Map` is null. The old blend master then uses its default `T_RgbMaskWithAlpha_Default`, a debug texture with the word **BLEND**. | Set `\|     Tint Opacity Map` to `/Game/Textures/Environment/Tiles/Black` (`Black`, 8×8 black texture) in both MIs. A null map parameter with an enabled `Use ... Map` switch shows the old master debug default. |
| **Corpse helmet with BLEND** | `MI_UBA_CorpseS37_Helmet_01` (used by all `SM_UBA_CorpseS37_*` meshes, `SM_UBA_CorpseS37_Helmet_01` and `SM_UBA_CorpseS37_Light_01`) had a 6.7.2 shader permutation (`Extras`) from an old donor with `Use Emissive Map ....=True`, so the old shader sampled the inherited default `Emissive Map ....` (`T_RgbMaskWithAlpha_Default`, the BLEND debug texture) on the visor. | Copy `Extras` and `StaticParameters` from old 6.7.2 `MI_ECL_LightFixture_Off_02` (`Use Emissive=False`, `Use Emissive Map ....=True`, `Use Opacity Map ....=False`) to `MI_UBA_CorpseS37_Helmet_01`. Keep its Helmet textures and `BasePropertyOverrides`. This disables emissive on the helmet and renders the dark visor as in 7.0.0. |
| **Monitor screens: Umbra logo** | `MI_Umbra_LogoScreen`, `_2`, `_3` use an Umbra logo flipbook. With the old 7.0.0-style values the material was misconfigured: wrong `SubUV_Scale` showed many cells (tiny logo); `OverlayVisibility=1` added the Skull Merchant overlay; the look was black-and-white instead of blue. The 15×15 `T_Umbra_Camp_Logo_Anim6` hold frames also have source jitter, so the logo shakes after the intro. | Rebuild all three MIs from old 6.7.2 `MI_Ind_Camp_Screen_Logo`: `SubUVTexture=T_Umbra_Camp_Logo_Anim` (8×8, stable hold frames; `Anim6` is 15×15 and jitters), `BaseTexture=T_Perlin_Noise_M`, `SubUVImages_X/Y=8`, `SubUV_Scale=1.0`, `SubUV_Playrate=0.26` (`_2`/`_3`: `0.21`), `ScreenEmissiveIntensity=0.35`, `ScreenGlowIntensity=0`, `GlitchDistortion=0`, `GlitchDistortion_PanSpeed_X/Y=0`, `GlitchDistortion_Offset_X/Y=0`, `GlitchDistortion_Tiling_X/Y=1`, `OverlayVisibility=0`, `OverlayColor=(0,0,0,1)`, `SubUV_Tint=(1,1,1,1)`, `UseSubUVTexture=True`. The zero glitch values also stop shaking; the playrate sets the tuned animation speed. The radar-grid overlay replaces the earlier noise-fog background, and `ScreenEmissiveIntensity=0.35` keeps the screen dim enough to show logo details. In the 6.7.2 master the visible UV range is `1 / (SubUV_Scale * SubUVImages)`, so `1.0` shows exactly one frame. For the final blue look set `SubUV_Tint=(0.55,0.8,1.0,1)` and enable `Overlay=T_UBA_ScreenDisplay03_02_BC`, `OverlayColor=(0.006,0.016,0.06,1)`, `OverlayVisibility=1`, `OverlayPulse_Max/Min=1`, `OverlayPulse_Speed=0`, `Overlay_Tiling_X/Y=1`. Do not use a bright overlay colour such as `(0.12,0.32,1.0)`: the additive overlay overexposes the screen and hides the logo. |
| **Monitor screens: radar** | `MI_Umbra_Screen3` (on `SM_UBA_Pannels_03`) uses `BaseTexture` (`UseSubUVTexture=False`). Reusing the ScrollCode donor values left the pan active (`BaseTexture_PanSpeed_Y=0.03`, `SteppedPanSpeed=5`), so the radar scrolled upward; missing donor masks/gradient values also caused glitch-like output. | Rebuild from old 6.7.2 `MI_Ind_Camp_Screen_ScrollCode`: `BaseTexture=T_UBA_ScreenDisplay03_02_BC` (`/Game/Textures/Environment/Umbra/Props/T_UBA_ScreenDisplay03_02_BC`), `BaseTexture_Mask=White_Linear`, `OverlayColor=(0,0,0,1)`, `OverlayVisibility=0`, `GlitchDistortion=0`, `GlitchDistortion_Tiling_X=0.05`, `ScreenGradientVisibility=1`, `ScreenGradientHeight=0.25`, `SubUVImages_X/Y=8`, `SubUV_Playrate=30`, `ScreenEmissiveIntensity=1`, `UseSubUVTexture=False`. Set `BaseTexture_PanSpeed_Y=0` and `SteppedPanSpeed=1` to stop scrolling. `MI_Umbra_Screen2` uses the same setup with `T_UBA_ScreenDisplay01_BC`. |

### Repairing 7.0.0 screen materials on 6.7.2

The 7.0.0 masters (`M_Umbra_Screen` and the three hologram masters) cannot compile in the 6.7.2 cooked game: the log shows `Tried to access an uncooked shader map ID in a cooked application` and `Can't compile ... with cooked content`. Even though both versions use UE4.27.2, the cooked shader maps belong to different engine builds. Recreate the look with a 6.7.2 master that has compatible shaders.

1. Pick a working 6.7.2 donor MI with the same root master and the needed shader permutation: `MI_Ind_Camp_Screen_Logo` for `UseSubUVTexture=True` flipbooks, `MI_Ind_Camp_Screen_ScrollCode` for `UseSubUVTexture=False` BaseTexture screens. Both use `M_Ind_Camp_ComputerScreen_Master`.
2. Clone the donor MI: rename the export to the target MI, replace the `Package` and `Texture2D` imports for the texture, update `TextureStreamingData`, and adjust scalar/vector parameters. Keep the donor's `Extras`, `StaticParameters`, `BasePropertyOverrides` and `bHasStaticPermutationResource=True` so the 6.7.2 shader permutation is used.
3. Fix every `ExpressionGUID` from the parent master's `CachedExpressionData` (`RuntimeEntries` → `ParameterInfos`/`ExpressionGuids`). If a needed parameter is absent in the donor, clone an existing parameter of the same type, rename it, and assign the master's GUID.
4. Repoint the correct meshes: `SM_UBA_MainBase_Computers_Blocker_B`, `SM_UBA_MainBase_Wall_Computer` and the `M_Umbra_Screen` slot of `SM_UBA_MainBase_Int_Left_BigComputer` → `MI_Umbra_LogoScreen`; `SM_UBA_Pannels_03` already uses `MI_Umbra_Screen3` (radar). Do not repoint these computer meshes to `MI_Ind_Camp_Screen_ScrollCode` or `MI_Umbra_Screen3`.
5. Visual checks: the radar screen is static and shows the full blue radar; logo screens show one blue-tinted Umbra logo frame filling the screen on a dark-blue radar-grid background, dimmed enough to show logo details, animate at the intended speed, and have no Skull Merchant overlay.

Checks:

- Game log: 0 `LogMaterial: Error`, 0 uncooked shader maps, 0 missing skeletal usage flags.
- Visual check: the hook, shack moss, red plant and giant flower look correct; cubes show no BLEND texture; logo screens show one blue-tinted animated frame filling the screen on a dark-blue radar-grid background; the radar screen is static and clean.

---

## 7. Make the game find the map

![Runtime discovery: two caches](guide_assets/en/05_runtime.png)

The map may be packed and load, but `Uba_Level_01` does not show in the Custom Game list. The game builds its asset registry and two caches at startup, before it sees the new files in your mod pak.

### Why the map needs a runtime plugin

`AssetRegistry` in a cooked game is static. The game does not see new packages in your pak until you register them. Editing `AssetRegistry.bin` is risky because it is a large shared base-game file. Use the runtime method instead: `DBDAssetRegistry.asi` reads `AssetRegistryAddons.txt`, scans the configured files and folders into the live registry, and repairs the two caches:

- **Map list cache (`ContentScheduleManager`):** the game maps themes to maps once at startup. If your map is scanned later, it is missing from that cache. When the config includes a `TiledMaps/Completed` path, the plugin calls the game's refresh routine after the scan.
- **Tile cache (`UObjectLibrary`):** cooked registry records for new Blueprint tiles have no `ParentClass` tag, so the game filters them out and only `00-Common` loads. The plugin caches the real `FAssetData` records for each configured `Blueprints/Tiles/` folder and injects them into the tile library.

### Configure `AssetRegistryAddons.txt`

Config path: `<gameRoot>\DeadByDaylight\Content\AssetRegistryAddons.txt`.

Example config for Umbra (6.7.2):

```text
# Umbra map/theme
/Game/Data/Dlc/Umbra/LevelGen_ThemePropertiesDB.uasset
/Game/Data/Dlc/Umbra/ProceduralMaps.uasset
/Game/ProceduralLevelGeneration/TiledMaps/Completed/21-Umbra
/Game/Blueprints/Tiles/21-Umbra
/Game/Blueprints/Props/21-Umbra
```

- One entry per line. Empty lines and lines that start with `#`, `;` or `//` are ignored.
- Accepts `/Game/...` paths and FModel paths (`DeadByDaylight/Content/...`).
- Folder entries scan more files than file entries. Prefer file entries where possible.
- A `TiledMaps/Completed` entry triggers the map-list cache refresh.
- A `Blueprints/Tiles/<theme>` entry fills the tile cache.

### Check the result

Expected log lines:

```text
[DBDAssetRegistry] Scanning folder "/Game/ProceduralLevelGeneration/TiledMaps/Completed" ... 52 asset(s)
[DBDAssetRegistry] Scanning folder "/Game/Blueprints/Tiles/21-Umbra" ... 32 asset(s)
[DBDAssetRegistry] Tile asset cache: 32 package(s) in 1 folder(s)
[DBDAssetRegistry] Refreshed ContentScheduleManager theme record map from AssetRegistry (..., result true)
```

The map appears in the Custom Game list with its icon and can be selected.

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

Do not put `manifest.txt` or other files in the staging root.

### Build the pak

Example for a full staging folder. Replace the paths with your own:

```powershell
$unrealPak = "<UE4.27>\Engine\Binaries\Win64\UnrealPak.exe"
$stage     = "<staging>"
$list      = "<temp>\pak_list.txt"
$outPak    = "<6.7.2 Paks>\pakchunkXXXX(ModName)-WindowsNoEditor.pak"

"`"$stage\*.*`" `"../../../*.*`"" | Set-Content -Encoding ASCII $list

& $unrealPak $outPak -create="$list" -compress
```

If your build needs Oodle, use the Eefernal wrapper or pass these arguments:

```text
-compress -asynccompression -compressionformat=Oodle -compressmethod=Leviathan -compresslevel=6 -compressionblocksize=256KB -multiprocess
```

### Pak name and load order

- Use this name format: `pakchunkXXXX(ModName)-WindowsNoEditor.pak`.
- Chunk ranges: `3XXX` Horologium core, `4XXX` gameplay, `5XXX–6XXX` cosmetics, `7XXX` visual mods, maps and lobbies, `8XXX` audio and localization, `9XXX` other.
- The chunk number must be above the base paks (6.7.2 base paks go up to about 348). It must also be above other mods that override the same base assets. The Umbra backport patches `LightData`, `ProceduralGenerationData` and `BP_UBA_Escape01`. Therefore, use a chunk number above other mods that override the same assets.
- You do not need a `.sig` file when the executable is patched against signature checks. Do not copy a `.sig` file from another pak.

### Start the game for a test

Start 6.7.2 with logging. Example:

```text
DeadByDaylight-Win64-Shipping.exe -eac-nop-loaded -SaveToUserDir -UserDir="User Data" -stdout -FullStdOutLogOutput -StreamingLobby=LobbyCustom -useMonitorRefreshRate
```

Wait about 25 seconds. Close the game. Read `DeadByDaylight.log`. Make sure no game process runs before you change a pak or the config.

### Check the log

Good results in the log:

- `LogPakFile` mounts the pak. The log has no `Pak was not signed!` or `Invalid format!`.
- `[DBDAssetRegistry]` shows the scans, the tile cache and the refresh.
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

Remove any temporary diagnostic ASI plugins from `ASI Mods` and restore each temporary config change. Close the game. Keep the backups and the previous paks.

---

## 9. Checklists and troubleshooting

### Before you start the game

- [ ] Staging has `Uba_Level_01`, all `21-Umbra` tiles, `LevelGen_ThemePropertiesDB`, the DLC `ProceduralMaps` table and the map icon.
- [ ] No package in staging exists in 6.7.2, except the documented minimal old-base patches: `LightData`, `ProceduralGenerationData` and `BP_UBA_Escape01`.
- [ ] Each reference points to staging, to old 6.7.2 Paks or to an existing `/Script` or engine module.
- [ ] No reference points to a removed new master: `M_Umbra_Screen`, `M_Umbra_Hologram`, `M_Umbra_Hologram_PRay` or `M_Umbra_Hologram_ProjectionRay`.
- [ ] The Wwise `.bnk` and `.xml` files are in `DeadByDaylight/Content/WwiseAudio/Windows/`.
- [ ] The pak is in the 6.7.2 `Paks` folder with a high chunk number.
- [ ] `DBDAssetRegistry.asi` is in `ASI Mods`. `AssetRegistryAddons.txt` has the theme, `ProceduralMaps`, template, tiles and props entries.
- [ ] The game starts. The map loads. Generators and exits work. The map shows in the Custom Game list with its icon.
- [ ] You removed temporary diagnostic files. The game is closed. The config is restored.

### Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| The map is not in the Custom Game list. | The map-list cache was built before the scan. | Make sure `DBDAssetRegistry.asi` is loaded and `AssetRegistryAddons.txt` includes `TiledMaps/Completed`. Check for `Refreshed ... result true` in the log. |
| Tiles are not in `Tiles to load before sort`. Only `00-Common` loads. | New tile records have no `ParentClass` tag, so the game filters them out. | Add the `Blueprints/Tiles/<theme>` folder to the config. Check for cached tile lines in the log. |
| The map tile has no icon. | The cleanup removed the icon as UI junk. | Restore `iconMap_Uba_Level01.uasset` and `.uexp` from the backup. |
| `Pak was not signed!` or `Invalid format!` | The file is a renamed zip, or the signature check is on. | Build the pak with UnrealPak. Use the patched exe. Do not use a foreign `.sig`. |
| The map is empty or cells stay empty. | Matching tiles are missing, or the theme pool did not load. | Check `TilePath`, all `Blueprints/Tiles/<theme>/*`, `00-Common` and `LevelGen_ThemePropertiesDB`. Check the map in the planner. |
| `AB_Escape_Umbra`, `BP_AlienBird01` or similar files are missing. | The depth-1 export missed transitive dependencies. | Extract the files from the 7.0.0 Paks. |
| `MI_Umbra_LogoScreen_2/3` or `NS_Umbra_DustDebris_Small_2` is missing. | An ASCII scan missed FName numbers or UTF-16 references. | Audit with UAssetAPI, `FName.ToString()` and UTF-16. Restore the packages. |
| Umbra has no sound. | The `.bnk` and `.xml` files are not in the pak. | Extract `WwiseAudio/Windows/{AMB_21,Alien*_T21}.{bnk,xml}`. |
| Crash: `Could not find SuperStruct GetStaticMesh`, `/Script/TheK32`. | `K32KillerPodRestrictedZoneBox` inherits a missing class. | Reparent to `Actor`, use CDO `Default__Actor`, make `GetStaticMesh` standalone, replace the parent call with `Actor.K2_GetActorLocation`. |
| Crash: `Could not find SuperStruct AnyPlayerInRangeAnimInstance`. | The AnimBPs inherit a missing `/Script/DBDAnimation` class. | Reparent to `AnimInstance`, add the properties and update the field-path owners. |
| `BlockFeedbackComponent` or `WindowLowerSideOffset` errors. | New `WindowStandard_C` imports a missing component. | Redirect the import to `Default__WindowStandard_C` and remove CDO dependency `-3`. |
| Hang at 95%: `Spawn waiting on interactable [GeneratorStandard_C] 0/4`. | New tiles have no `ObjectSpawnModifier` on the generator point. | Add `GeneratorStandard_C` (or `GeneratorNoPole_C`) to `TileSpawnPoint#23` in 24 tiles. Update the imports and dependencies. |
| `EscapeDoor actor not found`. | `BP_UBA_Escape01_C` is not in old `EscapeTypeActors`. | Append the class to old `ProceduralGenerationData` `EscapeDoor` (13 → 14). Restore `BP_TL_Bd_Escape201`. Remove Static mobility on DoorPanelB..J. |
| More than 1 basement spawner, or missing type 15. | `BP_TL_St_Shack` `ActorSpawner_141` has type `MeatLocker_Big`. | Change the type to `Basement_Attachments` (15). |
| Materials use the default material. The log shows `uncooked shader map ID` or `Can't compile`. | New cooked `Extras` data does not match 6.7.2 shaders. | Adapt each MI to old donor `Extras`, `StaticParameters` and base properties. Remove the new masters. Repoint imports. Set `bHasStaticPermutationResource=True`. |
| Visual problems: neon colours, missing layers, glow or flower WorldGrid. | Old master defaults, parameter names or scales do not match. A skeletal usage flag is missing. | Copy missing vectors. Replace debug textures. Alias or rename parameters. Use old donor values. Reparent the LandmarkPlant to a skeletal-enabled master. |
| A debug texture with the word **BLEND** appears on cubes or blend materials. | The MI enables `Use Tint Opacity Map` (or another `Use ... Map` switch) but the texture parameter is null, so the old master uses `T_RgbMaskWithAlpha_Default`. | Set the parameter to a real texture. For `MI_UBA_AlienTech_Cubes_01` and `MI_UBA_AlienTech_Cubes_Moss`, set `\|     Tint Opacity Map` to `Black` (`/Game/Textures/Environment/Tiles/Black`). Check the `\|     ` prefix. |
| A monitor shows a tiled grid of animation frames, a tiny logo, a shaking logo, or the Skull Merchant overlay covers the screen. | The screen MI still uses old 7.0.0 parameters; `SubUV_Scale` is wrong; `OverlayVisibility` defaults to `1` with `T_Ind_Camp_VideoUI_WIP`; the 15×15 `T_Umbra_Camp_Logo_Anim6` hold frames jitter. | Rebuild the MI from old `MI_Ind_Camp_Screen_Logo` or `MI_Ind_Camp_Screen_ScrollCode`. Use `T_Umbra_Camp_Logo_Anim` (8×8), `SubUVImages_X/Y=8`, `SubUV_Scale=1.0` (`visible UV = 1 / (SubUV_Scale * SubUVImages)`), `SubUV_Playrate=0.26`/`0.21`, `ScreenEmissiveIntensity=0.35`. Zero `GlitchDistortion`, `GlitchDistortion_PanSpeed_X/Y`, `GlitchDistortion_Offset_X/Y` and set `GlitchDistortion_Tiling_X/Y=1`. For the final blue radar-grid look set `SubUV_Tint=(0.55,0.8,1.0,1)`, `Overlay=T_UBA_ScreenDisplay03_02_BC`, `OverlayColor=(0.006,0.016,0.06,1)`, `OverlayVisibility=1`, `OverlayPulse_Max/Min=1`, `OverlayPulse_Speed=0`, `Overlay_Tiling_X/Y=1`. |
| The radar screen scrolls upward. | `BaseTexture_PanSpeed_Y=0.03` and `SteppedPanSpeed=5` were copied from the ScrollCode donor. | Set `BaseTexture_PanSpeed_Y=0` and `SteppedPanSpeed=1` on `MI_Umbra_Screen3` (and `Screen2`). |
| The blue logo screen is overexposed and the logo is invisible. | The additive blue overlay is too bright (`OverlayColor` near `(0.12,0.32,1.0)`), or the screen emissive intensity is too high. | Use a dark blue `OverlayColor=(0.006,0.016,0.06,1)`, keep `SubUV_Tint=(0.55,0.8,1.0,1)`, set `ScreenEmissiveIntensity=0.35`, and set `OverlayPulse_Max/Min=1`, `OverlayPulse_Speed=0`. |
| The logo screen background looks like noisy fog and does not fit the monitor. | The overlay uses `T_Perlin_Noise_M` (cloudy noise) instead of a screen texture. | Set `Overlay=T_UBA_ScreenDisplay03_02_BC` (`/Game/Textures/Environment/Umbra/Props/T_UBA_ScreenDisplay03_02_BC`), `OverlayColor=(0.006,0.016,0.06,1)`, `OverlayVisibility=1`, `Overlay_Tiling_X/Y=1`. This gives a static dark-blue radar-grid background. |
| A corpse helmet visor shows the glowing BLEND text. | `MI_UBA_CorpseS37_Helmet_01` uses an `Extras` permutation from an old donor with `Use Emissive Map ....=True`; the old shader samples the inherited `Emissive Map ....` = `T_RgbMaskWithAlpha_Default`. | Copy `Extras` and `StaticParameters` from old `MI_ECL_LightFixture_Off_02` (`Use Emissive=False`) to `MI_UBA_CorpseS37_Helmet_01`. This disables helmet emissive and shows the dark visor. |
| Wrong lighting. | Old `LightData` has no Umbra row. | Add the copied Umbra description (→ `BP_Umbra_Lighting_C`). Add the lighting Blueprint and sky textures. Keep old `BP_Sky_Post`. |
| `TileSets` or `NumberedTile` is different. | New `NumberedTile` is 10×30 and uses `NumberedTile02`. | Do not overwrite these files in the game pak. Restore them only for the planner when necessary. |
| Conflict with another mod. | Both mods use the same paths, or the other mod has a higher chunk. | Use a higher chunk number. |
| Old `Data/Dlc/Umbra` conflict. | In 6.7.2, Umbra is End Transmission. | Add only map-specific tables. Do not overwrite `DlcDB` or other DB files. |
| `Missing shader resource for hash ...` | Unrelated old shader library entries. | Ignore these lines. |

---

## 10. Appendix: terms and backups

### Terms

- **Theme or realm:** A row in `LevelGen_ThemePropertiesDB` (`Name`, `TilePath`, `MapPath`, `ThemeNumber`).
- **Template:** The `PaperTileMap` asset for a map.
- **Tile:** A Blueprint under `Blueprints/Tiles/<Theme>/`.
- **Package:** A path without an extension. On disk, a package has `.uasset` and `.uexp` files, and sometimes a `.ubulk` file.
- **Donor:** An existing old-game package that supplies compatible cooked data. A donor is usually a material instance.
- **Staging:** The folder that contains the files for the mod `.pak`.
- **Cooking:** The conversion of editor assets to the game format. Cooked shader maps belong to a game build.

### Backups

Keep backups of:

- the staging folder before pruning and before material adaptation;
- original versions of packages you patch (`LightData`, `ProceduralGenerationData`, `BP_UBA_Escape01`, Blueprints and material instances);
- `AssetRegistryAddons.txt`, the ASI files and previous mod paks.

Keep the previous working pak until the new one passes the in-game test.

---

*This guide is based on the real Umbra `Uba_Level_01` backport from 7.0.0 to 6.7.2. The companion `HowToBackportAMap_ForAIAgents.md` contains the same data as a structured fact sheet for AI agents.*
