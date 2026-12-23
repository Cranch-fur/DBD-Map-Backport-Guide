# Map Backporting — AI Fact Sheet

**Human guides:** [English](HowToBackportAMap_EN.md) · [Русский](HowToBackportAMap_RU.md) · [中文](HowToBackportAMap_CN.md) · **AI fact sheet (this file)**

**Scope:** Backport a Dead by Daylight procedural map from **DBD 7.0.0** (build `784_1244155`) to **DBD 6.7.2** (build `779_1221106`).

**Reference map:** Umbra. Template: `Uba_Level_01`. Theme: `Umbra`. Tile folder: `21-Umbra`.

**Reference install:** `E:\DBD 6.7.2 PS`.

**Final reference pak:** `pakchunk9303(Toba Landing)-WindowsNoEditor.pak`. 1,723 files. 223,589,205 bytes. `UnrealPak -Verify` is healthy.

**Final verification:** 56/56 tiles loaded. 43/43 actors spawned. `BuildingDone` reached. 19 themes and 40 map rows. `Uba_Level_01` is row 0 with `SortingIndex=20` and icon `UI/Icons/Maps/Umbra/iconMap_Uba_Level01.png`. 0 material, shader, SuperStruct, DoorPanel, EscapeDoor, generator or basement errors.

> **Path and name note:** All concrete names, paths, builds, pak names and counts in this guide come from the reference backport process (Umbra, DBD 7.0.0 → 6.7.2). They are examples, not fixed requirements. When an AI agent applies this guide to another map or another installation, these values will almost certainly differ. Paths relative to the game or engine root — for example `DeadByDaylight\Binaries\Win64\Logs\DeadByDaylight.log`, `DeadByDaylight\Content\...` or `/Game/...` — are usually the same. The root folders will differ: the old and new game installs, the staging/mod folder and the temp workspace may be on other drives or under other user names. Always substitute the actual paths and names for the user's setup; do not copy the example root paths literally.

---

## 0. Terms and paths

| Entity | Example path |
|---|---|
| Old game (target) | `E:\DBD 6.7.2 PS` |
| Old Paks | `E:\DBD 6.7.2 PS\DeadByDaylight\Content\Paks` |
| Old exe | `E:\DBD 6.7.2 PS\DeadByDaylight\Binaries\Win64\DeadByDaylight-Win64-Shipping.exe` |
| Old log | `E:\DBD 6.7.2 PS\DeadByDaylight\Binaries\Win64\Logs\DeadByDaylight.log` |
| New game (source, 7.0.0) | `C:\Users\Cranch\Documents\Steam Depot Downloader\Game` |
| New Paks | `C:\Users\Cranch\Documents\Steam Depot Downloader\Game\DeadByDaylight\Content\Paks` |
| DLC export and staging root | `C:\Users\Cranch\Documents\Steam Depot Downloader\Game\Umbra\Umbra` |
| Staging content folder | `...\Umbra\Umbra\DeadByDaylight\Content` |
| AssetRegistry addon config | `E:\DBD 6.7.2 PS\DeadByDaylight\Content\AssetRegistryAddons.txt` |
| ASI mods | `E:\DBD 6.7.2 PS\DeadByDaylight\Binaries\ASI Mods` |
| UnrealPak (UE 4.27.2) | `E:\UE_4.27.2_CAS\Engine\Binaries\Win64\UnrealPak.exe` |
| Eefernal UnrealPak wrapper | `E:\DBD 6.7.2 PS\Resources\UnrealPak Example\UnrealPak.exe` |
| DBDProceduralPlanner | `C:\Users\Cranch\Documents\Visual Studio Projects\DBDProceduralPlanner\DBDProceduralPlanner\bin\Release\net10.0-windows\win-x64\DBDProceduralPlanner.exe` |
| DBDDlcExtractor | `C:\Users\Cranch\Documents\Visual Studio Projects\DBDDlcExtractor\DBDDlcExtractor\bin\Release\net10.0-windows\win-x64\DBDDlcExtractor.exe` |
| Temp workspace | `C:\Users\Cranch\AppData\Local\Temp\opencode` |

Terms:

- **Theme or realm:** A row in `LevelGen_ThemePropertiesDB` (`Name`, `TilePath`, `MapPath`, `ThemeNumber`).
- **Template:** A `PaperTileMap` asset under `ProceduralLevelGeneration/TiledMaps/Completed/<Theme>/`.
- **Tile:** A Blueprint under `Blueprints/Tiles/<Theme>/`. A tile descends from `TileBase01`, `BP_BaseEscapeTile` or `AEscapeTile`.
- **Package:** A path without an extension. On disk, a package has `.uasset` and `.uexp` files, and sometimes a `.ubulk` file.
- **Logical path:** `/Game/...` maps to `DeadByDaylight/Content/...`. `/Engine/...` maps to `Engine/Content/...`. `/Niagara/...` maps to `Engine/Plugins/FX/Niagara/Content/...`. `/Wwise/...` maps to `DeadByDaylight/Plugins/Wwise/Content/...`.
- **Donor:** An existing 6.7.2 package that supplies compatible cooked data.
- **Staging:** The folder that contains the files for the mod `.pak`.

---

## 1. Map architecture facts

### 1.1. Template (`PaperTileMap`)

- Layers:
  - `Type`: `0 None, 1 Blocker, 2 Any, 3 Forest, 4 Building, 5 Maze, 6 Landmark, 7 Signature`.
  - `Path`: `0 None, 1 Straight, 2 DeadEnd, 3 Corner, 4 Crossroads, 5 TJunction, 6 OrientationOnly, 7 Unspecified` (+8 OrientedCrossroads).
  - `Density`: `0 Unspecified, 1 Light, 2 Moderate, 3 Heavy, 4 Empty`.
  - `Number`: Group or realm number. For `Number > 0`, `realm = ceil(Number / 10)`.
  - `Variation`: Optional.
- Cell value = tile index + 1. Empty = 0.
- Rotation is in the high bits of `PackedTileIndex` on the `Path` layer: `0xA`=90°, `0xC`=180°, `0x6`=270°.
- The template stores **numbers only**. It has no tile asset references.
- The game loads the theme tile pool and shared `00-Common` tiles. The game selects tiles by type, path, density, number, size, spacing, maximum count and weight.
- The game handles escape tiles (`AEscapeTile`) separately from the normal tile pool.
- You must include the full theme tile pool. If you edit the template, every non-zero cell must have a matching tile.

### 1.2. Theme DataTable (`LevelGen_ThemePropertiesDB`)

Umbra row:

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

- `TilePath` and `MapPath` are folder names. They are not full paths.
- `SubstitutionElements` and `AudioThemeSoundBank` are soft references. The DataTable is a dependency source.
- **`DlcIDString`:** it must be a DLC ID that exists in the target game (6.7.2), or the standard/empty value. Umbra uses `Quantum`, which exists in 6.7.2. For a new map/theme whose DLC ID is absent in 6.7.2 (for example, `Wormhole`), do **not** reuse an unrelated existing DLC ID (for example, `Quantum`) and do **not** leave the new-version-only DLC ID. Set the theme row `DlcIDString` to empty/`None` (as in standard themes `Industrial`, `Farm`, `Common`) and set the `ProceduralMaps` row `DlcIDString` to `"0"` (as in standard maps `Ind_Foundry`, `Jnk_Garage`, `Wal_Level_01`). Otherwise `UContentScheduleManager::ApplyScheduleToThemeRecordWithDate` logs `UDataTable::FindRow : 'ID' requested row '<DlcID>' not in DataTable` and the map can be hidden from `GetAvailableMaps` / the Custom Game list.
- Match the target-game row struct: 7.6.2 `ProceduralMap` has an extra `AreEventSpawnersEnabled` property and 7.6.2 `ThemeProperties` has an extra `AdditionElements` property that 6.7.2 does not have. Remove those properties from the row for 6.7.2. If the 7.6.2 text properties use localization keys absent from 6.7.2, replace the display strings with literal text.

### 1.3. Procedural map table and icon

- DLC-scoped table: `/Game/Data/Dlc/Umbra/ProceduralMaps`. It comes from the 7.0.0 `ProceduralMaps` table. It contains **only** row `Uba_Level_01`.
- Do **not** override global `/Game/Data/ProceduralMaps`.
- Merged transient check: `ProceduralMaps` has 42 rows and includes `Uba_Level_01`. `LevelGen_ThemePropertiesDB` has 22 rows and includes `Umbra`.
- Row data: `SortingIndex=20`. Thumbnail: `UI/Icons/Maps/Umbra/iconMap_Uba_Level01.png`.
- `DlcIDString` in the `ProceduralMaps` row follows the same rule as the theme row: use `"0"` (standard maps such as `Ind_Foundry`, `Jnk_Garage`, `Wal_Level_01`) for a new map whose own DLC ID does not exist in 6.7.2, or a DLC ID that exists in 6.7.2 (`Quantum` for Umbra). Do not use a 7.6.2-only DLC ID or an unrelated DLC ID. The theme row uses empty/`None` for the standard case; the map row uses `"0"`.
- Icon asset: `UI/UMGAssets/Icons/Maps/Umbra/iconMap_Uba_Level01.uasset` and `.uexp`. It is a self-contained `Texture2D` with no imports. The pak and staging must contain the icon.

### 1.4. Sound

- Event and bank assets: `Audio/AudioEvents/...` and `Audio/SoundBanks/...`. These are normal `.uasset` files. They are part of the dependency graph.
- Bank payloads: `WwiseAudio/Windows/<Bank>.bnk` and `<Bank>.xml`. The DLC export does not include these files. Extract them from the 7.0.0 Paks.
- Umbra banks: `AMB_21`, `AlienBird_T21`, `AlienCentipede_T21`, `AlienFlower_T21` and `AlienSpider_T21`. Total: 5 `.bnk` files and 5 `.xml` files.
- The `AudioThemeEvent` and `AudioLimitPointEvent` names in the theme row must exist in the connected banks.

### 1.5. Runtime discovery chain (6.7.2)

- Cooked `AssetRegistry` is static. The game does not see new packages until you register them.
- `UContentScheduleManager` is at `UDBDGameInstance::ContentScheduleManager` (`+0x328`).
  - `_availableMapLibrary` (`UObjectLibrary*`) is at `+0x138`.
  - The theme-to-maps cache `TMap<FString, FThemeData>` is at `+0x48`. Outer element size = `0x70`. Inner element size = `0x38`.
- At startup, `ContentScheduleManager` fills `_availableMapLibrary` from `AssetRegistry` assets under `/Game/ProceduralLevelGeneration/TiledMaps/Completed`. Then it builds `+0x48`.
- For each `LevelGen_ThemePropertiesDB` row, the manager reads `MapPath` (`21-Umbra`). It matches assets with this text in the path. It adds each matching map to the theme entry.
- `MatchManagementContextComponent` calls `GetAvailableMaps` (`RVA 0x46BFEE0`) with `[UDBDGameInstance+0x328]`.
- `GetAvailableMaps` does these steps:
  1. It copies the cached theme map from `+0x48`.
  2. It applies the content schedule (`RVA 0x46AE080`).
  3. It matches `FProceduralMap.MapId` FNames without case sensitivity.
  4. It calls `UMatchManagementScreen::SetMapsData` (`RVA 0x4BD4D70`). This function sends the rows to Flash.
- `GetAvailableMaps` calls refresh (`RVA 0x46CF4F0`) **only when the theme cache is empty**. The check is `[manager+0x50] - [manager+0x7c] > 0`. After startup, the cache is not empty. Therefore, the game ignores maps that you scan later.
- The refresh routine (`RVA 0x46CF4F0`) does these steps:
  1. It checks or creates `_availableMapLibrary` at `+0x138`.
  2. It calls `UObjectLibrary` vtable `+0x2A0` (clear), `+0x2D0` (`LoadAssetsFromPath` with the path in `LevelGenerator_C`) and `+0x298` (`GetAssetDataList`).
  3. It rebuilds `+0x48`. It matches each theme row `MapPath` against the asset paths.
- Flash: `MAP_ELEMENTS_PER_PAGE=24`. `MapButton.SetMapData` sets `iconLoader.source = iconFilePath`. Flash does not filter rows by icon.
- Tile libraries use `UObjectLibrary::GetAssetDataList`. It is virtual at vtable **`+0x298`**. The layout is the same in UE 4.27.
- A cooked `AssetRegistry` scan makes Blueprint `FAssetData` records **without the `ParentClass` tag**. `UObjectLibrary` filters out these records. Only tiles in `AssetRegistry.bin` (`00-Common`) load. You must inject cached `FAssetData` records for tile libraries. A tile library has `bHasBlueprintClasses == true` and an `ObjectBaseClass` that descends from `ATile`.

### 1.6. Gameplay glue

- **Lighting:** `Blueprints/GameplayElements/Lighting/LightData` maps `ThemeName` to a lighting Blueprint (`LowMedium` and `HighUltra`).
- **Exit gates:** `ProceduralGenerationData.EscapeTypeActors` (the `EscapeDoor` list) must contain the escape gate class. If the class is missing, the log shows `EscapeDoor actor not found in tile ...`.
- **Generators:** 6.7.2 finds generator `TileSpawnPoint`s by an `ObjectSpawnModifier` with a class that descends from `GeneratorStandard_C`. `ComponentTags=["Generator01"]` alone is not sufficient.
- **Basement:** `EGameplayElementType::Basement_Attachments` = 15 for the attachment spawner. `MeatLocker_Big` is the real basement spawner.

### 1.7. Lighting data (`LightData`)

- Path: `/Game/Blueprints/GameplayElements/Lighting/LightData` (`Blueprints/GameplayElements/Lighting/LightData.uasset` + `.uexp`). It is a single **global** `ULightingData` asset. There is no per-DLC `LightData` in 6.7.2; DLC-scoped folders contain `LevelGen_ThemePropertiesDB` and `ProceduralMaps`, not `LightData`.
- Top-level properties: `DefaultLighting` (soft class, `BP_Lighting_01.BP_Lighting_01_C` in 6.7.2), `DefaultAtlantaLighting` (`BP_IndustrialLighting_Atl.BP_IndustrialLighting_Atl_C`), `Descriptions` (array of structs), `AdaptiveShadowMapControllersActor` (`BP_AdaptiveShadowMapControllers.BP_AdaptiveShadowMapControllers_C`).
- Each `Descriptions` element has:
  - `ThemeName` (`NameProperty`): matches `Name` in `LevelGen_ThemePropertiesDB` (for example `Wormhole`, `Umbra`, `Qatar`), not `DisplayName` or map name.
  - `LightingDetailsLowMedium.LightBlueprint` (soft class path): low/medium lighting Blueprint.
  - `LightingDetailsHighUltra.LightBlueprint` (soft class path): main lighting Blueprint.
  - `LightingAtlanta.LightBlueprint` (soft class path or `None`): optional Atlanta variant.
  - `TextureCube` (soft object path or `None`): optional sky cubemap.
- Soft class path format: `/Game/Blueprints/GameplayElements/Lighting/BP_<Name>_Lighting.BP_<Name>_Lighting_C`; low-end: `.../BP_<Name>_Lighting_LowEnd.BP_<Name>_Lighting_LowEnd_C`. `TextureCube` uses `/Game/Textures/.../T_<Name>_HDR.T_<Name>_HDR` without `_C`.
- Examples:
  - `Wormhole`: LowMedium `/Game/Blueprints/GameplayElements/Lighting/BP_Wormhole_Lighting_LowEnd.BP_Wormhole_Lighting_LowEnd_C`; HighUltra `/Game/Blueprints/GameplayElements/Lighting/BP_Wormhole_Lighting.BP_Wormhole_Lighting_C`; Atlanta `None`; TextureCube `None`.
  - `Umbra`: LowMedium and HighUltra both `/Game/Blueprints/GameplayElements/Lighting/BP_Umbra_Lighting.BP_Umbra_Lighting_C`; Atlanta `None`; TextureCube `None`.
  - `Industrial`: LowMedium `BP_IndustrialLighting_LowEnd.BP_IndustrialLighting_LowEnd_C`; HighUltra `BP_IndustrialLighting_01.BP_IndustrialLighting_01_C`; Atlanta `BP_IndustrialLighting_Atl.BP_IndustrialLighting_Atl_C`; TextureCube `/Game/Textures/Environment/Sky/T_Industrial_HDR.T_Industrial_HDR`.
  - `Qatar`: LowMedium `BP_Qatar_Lighting_LowEnd.BP_Qatar_Lighting_LowEnd_C`; HighUltra `BP_Qatar_Lighting.BP_Qatar_Lighting_C`; Atlanta `BP_Qatar_Lighting_Atl.BP_Qatar_Lighting_Atl_C`; TextureCube `/Game/Textures/Environment/Sky/T_Haiti_HDR.T_Haiti_HDR`.
- Missing theme row: the game falls back to `DefaultLighting` (`BP_Lighting_01_C`). Log line: `LogRenderingSequencer: Lighting : <BP>_C_<id> generated for theme: <Theme>, world: ProceduralLevel`.
- Naming: lighting Blueprints are separate assets under `/Game/Blueprints/GameplayElements/Lighting/`; common names are `BP_<Theme>_Lighting`, `BP_<Theme>_Lighting_LowEnd`, `BP_<Theme>_Lighting_Atl`, but some themes use special names (for example `BP_Quantum_Lighting_Blueprint_Var2_C`, `BP_Halloween2023_Lighting_C`, `BP_K33Tunnels_Lighting_C`, `BP_Applepie_Lighting_Lowend_C`). Map folders under `/Game/ProceduralLevelGeneration/TiledMaps/Completed/<NN-Theme>` help identify new themes (for example `23-Applepie`, `24-Gelato`, `25-Quiche`); `ThemeName` still comes from `LevelGen_ThemePropertiesDB.Name`.
- Shared global data: the 6.7.2 private server ships with `pakchunk9399(Procedural Data)-WindowsNoEditor.pak`, which already contains a large generalized `ProceduralGenerationData` and `LightData` with content data up to the game version current at the time this guide was written. Do not override these global packages in individual map mods; rely on the shared `Procedural Data` pak and keep only map-specific assets (including lighting Blueprints/textures and DLC-scoped `LevelGen_ThemePropertiesDB`/`ProceduralMaps`) in the map mod.

---

## 2. Tools

### 2.1. Ready-made tools

| Tool | Function |
|---|---|
| **DBDDlcExtractor** | Extracts a DLC from the 7.0.0 Paks. Select the Paks, engine version, AES key or `.usmap`, DLC and reference depth. Output: `<Output>\<DLC>\...` and `manifest.txt` (`[DLC files]`, `[Referenced files]`, `[Failed]`). Depth `0` = DLC files only. Depth `1` = DLC files and direct references. Depth `full` = transitive closure. The tool does not export `.bnk` or `.xml`. Depth 1 misses transitive dependencies. |
| **DBDProceduralPlanner** | Views and edits templates. `Load archives`, 2D and 3D view, tile validation, import and export of `Game package` (`.uasset` and `.uexp`). |
| **UnrealPak (UE 4.27.2)** | Creates and verifies UE4 paks. `-create=<list> -compress` uses Zlib. `-List` and `-Verify` inspect the pak. |
| **Eefernal UnrealPak wrapper** | Reads `PackagingArguments.txt` (`-compress -asynccompression -compressionformat=Oodle -compressmethod=Leviathan -compresslevel=6 -compressionblocksize=256KB -multiprocess`) and `UnrealEnginePath.txt`. Set the engine path to an Oodle-enabled engine. |
| **UAssetAPI 1.1.0** | .NET read and write of UE 4.27 packages: imports, exports, name map, DataTables, properties, structs, `NormalExport.Extras`, `StaticParameters`, `BasePropertyOverrides`, FName handling and Blueprint edits. |
| **CUE4Parse 1.2.2.202611** | Mounts the Paks. Gives `provider.Files` and `SaveAsset` for raw extraction and comparison. |
| **FModel** | Browses the Paks and `/Game/...` paths. Source of the FModel path format (`DeadByDaylight/Content/...`). |
| **Dumper-7** | Generated SDK. Gives class layouts and offsets (`ContentScheduleManager` `+0x328`, `_availableMapLibrary` `+0x138`, `FAssetData`, `UObjectLibrary`, `ATile`). |
| **MinHook** | API hooking for `DBDAssetRegistry`. |
| **Ultimate ASI Loader** | Loads `*.asi` files from `DeadByDaylight\Binaries\ASI Mods`. |
| **Capstone, pefile, Python, ctypes, dbghelp, PowerShell** | PE mapping, RVA to offset conversion, cross-reference and string scans, `.pdata` function boundaries, disassembly, PDB enumeration and automation. |

### 2.2. Custom tools (functional descriptions)

| Tool | Function |
|---|---|
| **PakDump** | `PakDump.exe <PaksDir> list [filter]` and `dump [filter]`. Lists and dumps files in the Paks with CUE4Parse. |
| **UmbraExtract** | `UmbraExtract.exe <PaksDir> <pkgList.txt> <outDir>`. Extracts `.uasset`, `.uexp`, `.ubulk`, `.bnk` and `.xml` files. Keeps the `DeadByDaylight/Content/...` structure. Package matching ignores case. |
| **UmbraImports** | Reads dependency references from local `.uasset` files into a TSV file. Reads hard package imports and recursive properties (`SoftObjectPropertyData`, `SoftObjectPathPropertyData`, mount-prefixed `FString` and `FName`, structs, arrays, maps and sets). |
| **UmbraDeps** | Compares local packages with old Paks by SHA-256 for `.uasset`, `.uexp` and `.ubulk`. CSV fields: `package, oldExists, matchAll, detail, oldSizes, localSizes`. |
| **DumpAsset** | Dumps imports and properties of a `.uasset` with UAssetAPI. |
| **AuditRefs, AuditScripts** | Audits references in a set of assets. Uses UAssetAPI imports and properties, raw ASCII and UTF-16 scans and path normalization. Reports unresolved packages, `/Script/<Module>.<Class>` imports and FName-number suffixes (`Name#N` = `Name_{N-1}`). |
| **InspectUmbra, InspectAnim, InspectMaps** | Inspect specific asset families. |
| **PatchK32** | Reparents `K32KillerPodRestrictedZoneBox` from `/Script/TheK32` to `Actor`. Uses CDO `Default__Actor`. Makes `GetStaticMesh` standalone. Changes the parent import to `Actor.K2_GetActorLocation`. |
| **PatchUmbra, PatchUmbraGen** | Patch Blueprints and tiles: generator `ObjectSpawnModifier`, basement type and escape tile edits. |
| **PatchLighting** | Copies the `Umbra` description from new `LightData` into old 6.7.2 `LightData`. Sets `LowMedium` and `HighUltra` to `BP_Umbra_Lighting_C`. |
| **ProcMapsTool** | Modes: `names`, `dump`, `row`, `make`. `make <src ProceduralMaps> <rowName> <outPath> [newPackageName]` keeps one row. It sets name-map entry 0 to `/Game/Data/Dlc/Umbra/ProceduralMaps`. It writes `.uasset` and `.uexp`, reads the result again and verifies it. |
| **UmbraAdapt** | Material adapter with UAssetAPI. Modes: `adapt` (`RestoreAll` and steps 1–14, idempotent), `verify` (no imports to removed masters), `scanmats` (static flag audit), `testwrite`, `fnamedump`, `exportinfo`, `settex`, `proplist`, `impdump`, `texparamsbatch`, `paramnamesbatch`, `extrasbatch`, `extrasnames`, `ctors`. Helpers: `Reparent`, `CopyStructProp`, `CopyStaticParams`, `EnsureStaticPermutation`, `RenameParams`, `SetTextureParam`, `AliasParamFrom`, `KeepParams`, `SetScalarParam`, `SetVectorParam`, `CopyMissingVectors`, `StripStatic`, `RepointImports`. |
| **FixUmbraMats, MatProbe, MeshProbe, TexStats, TexView** | Inspect materials, meshes and textures. |
| **DBDAssetRegistry (ASI)** | Runtime AssetRegistry scan, tile `UObjectLibrary` injection and `ContentScheduleManager` refresh. Source: `...\DBDAssetRegistry\DBDAssetRegistry\AssetRegistryAddons.cpp`. Build: MSBuild `Release|x64` to `x64\Release\DBDAssetRegistry.dll` (105,472 bytes). Deploy as `DBDAssetRegistry.asi` and `.pdb`. |
| **MapSelProbe, ProcMapsProbe, DBDTestTeleport** | Temporary probes. They call and inspect runtime functions, dump table rows and the theme cache, and move the camera for screenshots. Remove them after tests. |
| **SwfExtract** | Inspects the Flash UI (`MAP_ELEMENTS_PER_PAGE`, `MapButton.SetMapData`, icon behavior). |
| **Patch and documentation scripts** | Python and PowerShell scripts for pak lists, hashes, config restore, log parsing and documentation updates. |

---

## 3. Export facts (7.0.0 to staging)

- Run DBDDlcExtractor on the 7.0.0 Paks. Select DLC `Umbra`. Select engine UE 4.27. Prefer full depth.
- Umbra depth-1 export:
  - **1,187 assets** (735 DLC files + 452 referenced). **2,670 files** (`.uasset`, `.uexp`, `.ubulk`) + `manifest.txt`.
  - Missing transitive dependencies: `AB_Escape_Umbra`, `BP_AlienBird01/02`, `BP_Alienspider01`, `BP_AlienCentipede01_TL_Fr_HD_201_B1`, `MI_Audio_Concrete`, `T_Decal_Crack4_01_BC/N`, `SK_UBA_ExitDoor_01_REF`, `SK_UBA_Hook_01_REF`, `AB_SmallMeatLocker_Umbra`.
  - Missing non-uasset files: `.bnk` and `.xml`. `NumberedTile02` is also absent. Strict mode does not need `NumberedTile02`.
  - Extra files in the export: UI, characters, perks, addons, cosmetics, dialogues, lobby, K32 content, non-map `Data/Dlc/Umbra/*DB` files and `manifest.txt`.
- `manifest.txt` format: `[DLC files: N]`, `[Referenced files: N]`, `[Failed: 0]`.
- Extract missing packages from the 7.0.0 Paks with `UmbraExtract`.
- Extract Wwise `.bnk` and `.xml` files separately.

---

## 4. File selection algorithm

### 4.1. Roots (Umbra)

```text
DeadByDaylight/Content/ProceduralLevelGeneration/TiledMaps/Completed/21-Umbra/Uba_Level_01
DeadByDaylight/Content/Blueprints/Tiles/21-Umbra/*          (32 assets: 31 tiles + BP_UBA_AssestList)
DeadByDaylight/Content/Blueprints/Props/21-Umbra/*          (3 assets)
DeadByDaylight/Content/Data/Dlc/Umbra/LevelGen_ThemePropertiesDB
```

- Do **not** include `Data/Dlc/Umbra/LevelGen_KillerItemDependenciesDB` in a map-only backport. This table describes K32 killer power items: `VE_K32Power`, `BP_K32ItemBox`, `BP_K32ItemBoxSpawnerWeightStrategy` and `K32_TunableValue`. K32 does not exist in 6.7.2.
- Also add the map icon, the DLC-scoped `ProceduralMaps` row and the Wwise banks.

### 4.2. Dependency extraction

1. Index `.uasset` files in the export: `lowercase(relative_path_without_.uasset) -> actual_relative_path`.
2. For each `.uasset`:
   - **Hard package imports:** `UAsset.Imports` where `ClassName == "Package"` and `ObjectName` starts with `/Game/`, `/Engine/`, `/Niagara/` or `/Wwise/`.
   - **Soft references:** Recurse through `NormalExport.Data` of each export:
     - `SoftObjectPropertyData` and `SoftObjectPathPropertyData`: `FSoftObjectPath`. In UE 4.27, the path is in `AssetPath.AssetName` (FName) as `/Game/.../Asset.Asset`. Use `ToString()` and the regex `/(?:Game|Engine|Niagara|Wwise)/[A-Za-z0-9_\-/\.]+`.
     - `FString` and `FName` values that start with a mount prefix.
     - Recurse through `StructPropertyData`, `ArrayPropertyData`, `MapPropertyData` and `SetPropertyData`.
     - Do not skip all `UAssetAPI.*` objects. This skip also skips `SoftObjectPropertyData`. Exclude only the `UAsset` object and the reader.
   - **DataTables:** `DataTableExport` is not a `NormalExport` with `Data`. Traverse the rows separately. You can also scan the package name map for `/Game/...`. This scan gives more references, including editor-only references.
   - **`.uexp` insurance:** Scan reachable `.uexp` files for `/Game/`, `/Engine/`, `/Niagara/` and `/Wwise/`. This scan added `engine/content/animation/defaultanimcurvecompressionsettings`.
   - **FName numbers and UTF-16:** An FName can have a base name and a number. `MI_Umbra_LogoScreen` with number 3 = `_2`. Number 4 = `_3`. A `.uexp` file can contain UTF-16 strings, for example `NS_Umbra_DustDebris_Small_2`. Use UAssetAPI imports and properties, `FName.ToString()` or `Number`, and a UTF-16 scan. An ASCII-only scan missed `MI_Umbra_LogoScreen_2`, `MI_Umbra_LogoScreen_3` and `NS_Umbra_DustDebris_Small_2`. Restore these packages from `umbra_removed_backup`.
3. Normalize each reference to a package:
   - Remove `:subpath`.
   - In the last segment after `/`, remove `.Object` (all text after the first dot).
   - `/Game/...` → `DeadByDaylight/Content/...`.
   - `/Engine/...` → `Engine/Content/...`.
   - `/Niagara/...` → `Engine/Plugins/FX/Niagara/Content/...`.
   - `/Wwise/...` → `DeadByDaylight/Plugins/Wwise/Content/...`.
   - Ignore `/Script/...`.
   - Convert to lowercase for matching.

### 4.3. Closure and missing reference groups

- BFS from the roots inside the export. For Umbra without the killer DB: **908 assets** out of 1,187.
- References outside the export:
  - The package exists in 6.7.2: the base game satisfies the reference.
  - The package exists in the 7.0.0 Paks but not in 6.7.2: extract it and add it.
  - The package exists in neither game: the reference is stale or editor-only. Ignore it. Umbra has 9:
    - `Audio/SoundBanks/AMB` (FName parsing artifact; the real package is `AMB_21`, which is present).
    - `Blueprints/Props/21-Umbra/BP_Umbra_MazeWall1` and `BP_Umbra_MazeWall2`.
    - `Blueprints/Tiles/21-Umbra/BP_TL_Fr_LD`, `BP_TL_Fr_MD` and `BP_TL_Wl_Maze`.
    - `Effects/Materials/MI_Spark_Level`.
    - `Effects/VectorField/Environment/Asylum/VF_ChapelDust`.
    - `Meshes/InteractableObjects/SpecialEvents/7thAnniversary/BP_7th_Basement_Deco_7thAnniversary1`.

### 4.4. Old-game delta (SHA-256)

- List old packages with `PakDump.exe "E:\DBD 6.7.2 PS\DeadByDaylight\Content\Paks" list "" > old_files.txt`. PowerShell 5 writes UTF-16. Read the file with BOM awareness. You can also use CUE4Parse `provider.Files`.
- Compare `.uasset`, `.uexp` and `.ubulk` per package with `UmbraDeps`:
  - `identical`: all extensions match. Remove the package.
  - `changed`: the package exists in the old game but is different. Exclude it by default. The old game uses its own version. Add it only as a deliberate minimal override.
  - `new`: the package is not in the old game. This package is a candidate.
- Umbra delta: 908 packages. 229 packages exist in 6.7.2 (180 identical, 49 changed). `kept_export` = 679 new + 49 changed = 728. 180 identical packages are removed.
- Full delta cascade: 147 changed-old packages. This cascade adds character materials, survivor AI, perks and addons. Do not expand the cascade.

### 4.5. Strict no-overwrite policy and pruning

- Start with the new packages from the export closure (Umbra: 679). Follow each reference:
  - The package is absent in the old game and not in staging: extract it from the 7.0.0 Paks. Add it. Continue the search.
  - The package exists in the old game (including `changed`): stop. Use the old version.
  - The package is missing in both games: ignore it.
- Do not include `changed-old` or `direct_changed` by default. Umbra has 94 such packages: 49 `changed` from the export and 45 `direct_changed`. Add one only if the user permits it or if the map or a visual breaks.
- Calculate reachability again without overrides. Remove each new package that is reachable only through an overridden old package. Umbra removes 6:
  - `Blueprints/GameplayElements/Interactable/Window/BlockFeedback/BP_WindowBlocker_Audio`
  - `.../BP_WindowBlocker_Smoke_Other`
  - `.../BP_WindowBlocker_Smoke_Self`
  - `.../BP_WindowBlocker_Spikes`
  - `Materials/Masters/Environment/MF_overlay_backside`
  - `ProceduralLevelGeneration/TiledMaps/Textures/NumberedTile02`
- Umbra strict result:
  - New from the export: **679**.
  - Added from the 7.0.0 Paks: **70**.
  - Removed because they are reachable only through overrides: **6**.
  - Existing 6.7.2 packages in the mod: **0** at this stage. Later minimal targeted patches: `LightData`, `ProceduralGenerationData`, `BP_UBA_Escape01`.
  - Recovered from `umbra_removed_backup`: 3 (`MI_Umbra_LogoScreen_2`, `MI_Umbra_LogoScreen_3`, `NS_Umbra_DustDebris_Small_2`).
  - `K32KillerPodRestrictedZoneBox`: kept and adapted.
  - Total: **746 `.uasset`** packages. All are absent in 6.7.2. The set resolves **66 unique old packages** through the base game.
  - Wwise: **10 files** (`AMB_21`, `AlienBird_T21`, `AlienCentipede_T21`, `AlienFlower_T21`, `AlienSpider_T21`). Each bank has `.bnk` and `.xml`.
  - Initial staging: **1,709 files, about 600 MB**.
- Historical overrides variant (not used): 728 kept_export + 70 from Paks + 45 direct_changed = 843 assets, 1,907 files, about 619 MB. 94 old packages and 6 new packages are in `umbra_replaced_backup` (204 files, `manifest.tsv`).

### 4.6. Exclusions (unless explicitly required)

- UI: `UI/UMGAssets/*`, portraits, icons, store backgrounds and favors. Exception: the map icon `UI/UMGAssets/Icons/Maps/Umbra/iconMap_Uba_Level01.uasset` and `.uexp`.
- Characters: `Characters/Slashers/*`, `Characters/Campers/*`, cosmetics and charms. Exception: real map dependencies.
- Perks, addons and items: `Blueprints/Perks/*`, `Blueprints/ItemAddons/*`, `Blueprints/GameplayElements/Item/*` and `Data/ScoreCurves/*`. Exception: referenced and adapted `K32KillerPodRestrictedZoneBox`.
- Audio dialogues and unrelated audio events: `Audio/AudioEvents/Dialog/*` and unrelated `Audio/AudioEvents/*`.
- Lobby: `*_Lobby`, `LobbyTrees` and `LobbyUmbra.umap/.uexp`. The lobby is a separate map in the 7.0.0 base Paks.
- Non-map DBs: `Data/Dlc/<DLC>/DlcDB`, `CharacterDescriptionDB`, `CustomizationItemDB`, `ItemDB`, `ItemAddonDB`, `PerkDB`, `OfferingDB`, `ScoreDB`, `StatusEffectDB`, `SubtitlesDB` and `Charms/*`.
- `Data/Dlc/Umbra/LevelGen_KillerItemDependenciesDB` and K32 ItemBox dependencies, unless you also backport K32.
- `manifest.txt`.
- Packages that already exist in 6.7.2 (`identical`, `changed`), unless you select a deliberate override.

### 4.7. Special cases

- **`TileSets`:** 6.7.2 has `DbD_BaseTiles`, `DbD_TypeTyles` and `NumberedTile`. 7.0.0 changed these files. `NumberedTile` is 10×20 (200 tiles, `NumberedTile`) in 6.7.2 and 10×30 (300 tiles, `NumberedTile02`) in 7.0.0. `DbD_TypeTyles` has a different size. `DbD_BaseTiles` has a different `.uasset`. Strict mode excludes these files. The game does not need them for `Uba_Level_01`, because the template stores numbers, not tile links. `SelectedTileSet` is mostly for the editor and planner. If the planner must show numbers above 200, restore `NumberedTile` and `NumberedTile02` only for the planner. Do not put them in the game pak.
- **Old `Data/Dlc/Umbra`:** in 6.7.2, this folder is End Transmission. Do not overwrite its DB files. Add only `LevelGen_ThemePropertiesDB` (merge rows) and map-specific files. If a name conflict occurs, merge or rename the theme and update `TilePath`, `MapPath` and the folders.
- **K32:** The killer power does not exist in 6.7.2. Umbra tiles and `BP_UBA_Escape01` reference `K32KillerPodRestrictedZoneBox`. Keep the package and adapt it. Exclude `LevelGen_KillerItemDependenciesDB` and ItemBox assets.
- **Icon and DLC `ProceduralMaps`:**
  - Restore `UI/UMGAssets/Icons/Maps/Umbra/iconMap_Uba_Level01.uasset` and `.uexp` from `umbra_removed_backup` into staging and the pak list.
  - Create `/Game/Data/Dlc/Umbra/ProceduralMaps` with only row `Uba_Level_01` with `ProcMapsTool make`. Do not override global `/Game/Data/ProceduralMaps`.

### 4.8. Backups

| Backup | Contents |
|---|---|
| `...\Temp\opencode\umbra_removed_backup` | Files removed during pruning. Includes the icon and 3 recovered packages. |
| `...\umbra_replaced_backup` | 94 existing 6.7.2 packages (including 3 `TileSets`) + 6 new pruned packages. 204 files + `manifest.tsv`. |
| `...\umbra_k32_original_backup` | Original `K32KillerPodRestrictedZoneBox`. |
| `...\umbra_anim_original_backup` | Original `AB_Alienspider01`, `AB_UBA_LandmarkPlant_01` and `WindowLowerSideOffset`. |
| `...\umbra_gen_original_backup` | Original Umbra tiles (generator, basement and escape). |
| `...\umbra_materials_original_backup` | 154 material packages. Includes duplicate `Effects/Materials/Umbra` packages that are not in staging. |
| `...\old_sources_raw\DeadByDaylight\Content` | 85 old donor packages (71 from `old_sources_list.tsv` + masters and special donors). |
| `...\umbra_match_plan.json` | 119 MI matching records. |

---

## 5. Blueprint and asset compatibility patches

Method: Start the map. Read the log (`Could not find SuperStruct`, `Couldn't find file for package /Script/...`, `EscapeDoor actor not found`, `Spawn waiting on interactable ...`, `Missing key element type`). Dump imports, exports and properties with UAssetAPI. Compare them with the 6.7.2 SDK. Patch parents, CDOs, imports, functions, dependencies and field paths. Keep the original files. Read the package again and verify the patch. Audit all `/Script/<Module>.<Class>` imports against the 6.7.2 SDK.

### 5.1. `K32KillerPodRestrictedZoneBox`

- Path: `Blueprints/GameplayElements/Item/K32Power/K32KillerPodRestrictedZoneBox`.
- Symptom: Fatal `Could not find SuperStruct GetStaticMesh to create GetStaticMesh`. Log: `Couldn't find file for package /Script/TheK32`.
- Cause: The package inherits `/Script/TheK32.K32KillerPodRestrictedZone`. This class is absent in 6.7.2. Umbra tiles and `BP_UBA_Escape01` reference the package.
- Patch (`PatchK32`):
  - Class import `/Script/TheK32.K32KillerPodRestrictedZone` → `/Script/Engine.Actor`.
  - CDO import `Default__K32KillerPodRestrictedZone` → `Default__Actor`. `ClassPackage` `/Script/TheK32` → `/Script/Engine`.
  - Make `GetStaticMesh` a standalone BP function (`SuperIndex=0`).
  - Replace the imported parent function with existing `Actor.K2_GetActorLocation`.
- Original: `umbra_k32_original_backup`.

### 5.2. `AB_Alienspider01` and `AB_UBA_LandmarkPlant_01`

- Paths:
  - `Meshes/InteractableObjects/Animals/AlienSpider01/Blueprints/AB_Alienspider01`
  - `Meshes/Environment/Umbra/Vegetation/UBA_LandMarkPlant_01/Blueprints/AB_UBA_LandmarkPlant_01`
- Symptom: Fatal `Could not find SuperStruct AnyPlayerInRangeAnimInstance to create AB_Alienspider01_C`. The same error occurs for the LandmarkPlant.
- Cause: The Blueprints inherit `/Script/DBDAnimation.AnyPlayerInRangeAnimInstance`. This class is absent in 6.7.2.
- Patch (originals: `umbra_anim_original_backup`):
  - Reparent to `/Script/Engine.AnimInstance`. Replace the class import and the CDO `Default__AnyPlayerInRangeAnimInstance` with `Default__AnimInstance` (`/Script/Engine`).
  - Add `LoadedProperties` BP properties: `_nearbyRangeCm` (FloatProperty) and `_isAnyPlayerInNearbyRange` (BoolProperty).
  - In each `FFieldPath` (`ScriptBytecode` and `PropertyAccessLibrary.PathSegments`), change `ResolvedOwner` from import index `-8` to the class-export index (`4` or `3`).
- The backport does not implement the proximity logic. `_isAnyPlayerInNearbyRange` stays `false`. The spider plays its idle animation. The LandmarkPlant stays closed.

### 5.3. `WindowLowerSideOffset`

- Symptom: Errors or warnings for `BlockFeedbackComponent` or `Couldn't find ... WindowLowerSideOffset`.
- Cause: The package imports `BlockFeedback_GEN_VARIABLE` from new `WindowStandard_C`. `/Script/DBDGameplay.BlockFeedbackComponent` is absent in 6.7.2. The parent `WindowStandard_C` is old.
- Patch:
  - Redirect the `BlockFeedback_GEN_VARIABLE` import to existing `Default__WindowStandard_C`. Set outer package `WindowStandard`, `ClassPackage` `/Game/.../WindowStandard` and `ClassName` `WindowStandard_C`.
  - Remove dependency `-3` from CDO `SerializationBeforeSerializationDependencies`.

### 5.4. Generator spawn hang

- Symptom: Loading hangs at 95%. Log: `Spawn waiting on interactable [GeneratorStandard_C] 0/4`.
- Cause: New Umbra tiles mark the generator `TileSpawnPoint` (`TileSpawnPoint#23`) only with `ComponentTags=["Generator01"]`. 6.7.2 needs an `ObjectSpawnModifier` with a class that descends from `GeneratorStandard_C`.
- Patch (`PatchUmbraGen`; originals: `umbra_gen_original_backup`):
  - In all **24** `21-Umbra` tiles with `TileSpawnPoint#23` (including `BP_TL_St_MainBuilding` and `BP_TL_St_Shack`), add an `ObjectSpawnModifier` with import `GeneratorStandard_C`.
  - `BP_TL_Fr_MD_203`: use `GeneratorNoPole_C`. Replace the existing `BP_Editor_Generator_NoPole_C` value.
  - `BP_TL_Lm_SpaceRover`: use `GeneratorNoPole_C`.
  - Append the package import `/Game/Blueprints/GameplayElements/Interactable/Generator/GeneratorStandard` (or `GeneratorNoPole`) and the class import `GeneratorStandard_C` (or `GeneratorNoPole_C`) to the end of the import table.
  - Add the class to `CreateBeforeSerializationDependencies`.
- Result: 4/4 generators. The game reaches `BuildingDone`.

### 5.5. Shack basement spawner

- Symptom: `There are more than 1 basement spawner ...` and `Missing key element type=(15) on tile BP_TL_St_Shack`.
- Cause: In `BP_TL_St_Shack`, `ActorSpawner_141` (`BP_Fl_UBA_16x16_Basement_shack`) has type `MeatLocker_Big`. 6.7.2 expects `Basement_Attachments` (15). The tile has two `MeatLocker_Big` spawners and no type-15 spawner.
- Patch: Change `ActorSpawner_141.Type` to `EGameplayElementType::Basement_Attachments`. `basementSpawner02` is then the only `MeatLocker_Big` spawner.

### 5.6. Exit gates

- Symptom: `EscapeDoor actor not found in tile 'BP_TL_Bd_Escape201_C_...'`.
- Cause: The spawner references `BP_UBA_Escape01.BP_UBA_Escape01_C`. Old `ProceduralGenerationData.EscapeTypeActors` does not contain this class.
- Final solution (map gate):
  1. Restore original `BP_TL_Bd_Escape201` from `umbra_gen_original_backup`. The file references `BP_UBA_Escape01.BP_UBA_Escape01_C`.
  2. Patch **old 6.7.2** `ProceduralGenerationData` in the mod pak. Append `BP_UBA_Escape01.BP_UBA_Escape01_C` to the `EscapeDoor` list (`EscapeTypeActors` and `EscapeDoor.EscapeObjects`). The list changes from 13 to 14 entries. Keep the original old package in the temp extraction folders.
  3. In `BP_UBA_Escape01`, remove explicit `Mobility=Static` overrides from `DoorPanelB..J_GEN_VARIABLE`. The root component is movable. The log shows `AttachTo ... is not static` without this patch. The panels then inherit `DoorPanelA`.
- Superseded fallback: Change the tile spawner `ActorSpawnerA226...` `Visualization` to old `BP_IND_Escape_01.BP_IND_Escape_01_C`.
- Verified: 0 `DoorPanel` warnings. 0 `EscapeDoor actor not found` errors. The generator repair works. The exit opens. The escape works.

### 5.7. Stale soft references

- `BP_TL_Wl_Maze_202` and `BP_TL_Wl_Maze_204` have soft references to `BP_Umbra_MazeWall1` and `BP_Umbra_MazeWall2`. These packages exist in neither game. The warnings are not fatal. Ignore them or clear the `SoftObjectPathPropertyData`.

### 5.8. Lighting

- `Blueprints/GameplayElements/Lighting/LightData` is a single global asset that maps `ThemeName` to a lighting Blueprint. Old 6.7.2 has no `Umbra` row. It uses `BP_Lighting_01`.
- See section 1.7 for the full `LightData` structure and examples. `LightData` is global, not DLC-scoped: the 6.7.2 private server already provides the generalized shared `ProceduralGenerationData` and `LightData` in `pakchunk9399(Procedural Data)-WindowsNoEditor.pak`; do not override these global packages in individual map mods.
- Patch (`PatchLighting` and staging):
  - Copy the `Umbra` description from new `LightData` into old 6.7.2 `LightData`. Set `LowMedium` and `HighUltra` to `BP_Umbra_Lighting_C`.
  - Add `BP_Umbra_Lighting`. It inherits old `BP_Sky_Post_C`.
  - Add textures `T_UBA_LUT`, `T_Umbra_SKY`, `T_Umbra_SKY_Flowmap`, `T_Umbra_SKY_HDR` and `T_Umbra_SKY_Mask`.
  - Do not override old `BP_Sky_Post`. New `BP_Sky_Post` adds flowmap variables (`Custom vector flowmap`, `Pole to Pole Movement`, `Horizon Tint Falloff`, `Use Additive Flowmap`, `Flowmap Strenght`) and changes `UpdateMaterials`. The map works without these changes. The flowmap improvement is optional.
- Log: `Lighting : BP_Umbra_Lighting_C_... generated for theme: Umbra, world: ProceduralLevel`.

---

## 6. Material adaptation

### 6.1. Problem and mechanics

- 7.0.0 Umbra materials: 4 masters and about 130 `MaterialInstanceConstant` assets. They contain cooked inline shader maps in `NormalExport.Extras`. The new game compiled these maps for 7.0.0 shaders.
- 6.7.2 errors: `LogMaterial: Error: Tried to access an uncooked shader map ID in a cooked application`, `Invalid shader map ID caching shaders for '...'`, `Can't compile ... with cooked content` and `Failed to compile Material Instance`. The game then uses the default material.
- Do not port shaders. Adapt each material to an existing 6.7.2 cooked shader map.
- `NormalExport.Extras` contains its own FName table. You can copy old `Extras` into a new package after you retarget the FNames.
- `StaticParameters` and `BasePropertyOverrides` must match the old donor or master. They control the base-property hash and the static combo. At runtime the game uses `Extras`. `InitStaticPermutation` and editor checks use these fields.
- Each adapted MI with copied `Extras` or `StaticParameters` must have `bHasStaticPermutationResource=True`.
- For a non-static MI: remove `bHasStaticPermutationResource` and `StaticParameters`. Clear `Extras` to `byte[0]`.
- Do not set `HasOverridenBaseProperties()==true` (for example, `bOverride_OpacityMaskClipValue=True`) without a real static resource. `InitStaticPermutation` then sets `bHasStaticPermutationResource=true` and tries to build a shader map for the parent master. This operation fails in a cooked game.
- UAssetAPI stores names with numeric suffixes as a base name and a number. Compare `FName.ToString()`, not only `.Value.Value`.
- Parameter names must match exactly. The `|     ` prefix is part of the names of blend and emissive parameters.
- A null texture parameter whose `Use ... Map` static switch is enabled falls back to the old master default. For example, `T_RgbMaskWithAlpha_Default` is a debug texture with the word **BLEND**. Check every enabled map switch against `TextureParameterValues`.

### 6.2. Tooling facts

- `UmbraAdapt`: `C:\Users\Cranch\AppData\Local\Temp\opencode\UmbraAdapt` (UAssetAPI 1.1.0).
- Staging constant: `C:\Users\Cranch\Documents\Steam Depot Downloader\Game\Umbra\Umbra\DeadByDaylight\Content`.
- Old donors: `old_sources_raw\DeadByDaylight\Content` (85 packages), `old_sources_list.tsv` and `umbra_match_plan.json` (119 records: new asset, root master, old donor, base-property difference, missing and extra parameters, component-mask badness and exact flag).
- `adapt`: Runs `RestoreAll` and steps 1–14. The steps are idempotent. `RepointImports` logs `already repointed` when no work remains.
- `RestoreAll` restores only `umbra_materials_original_backup`. To roll back the 3 animal packages, meshes and Niagara, use `umbra_removed_backup` or the original staging folder.
- `verify`: Checks imports to removed masters. Unused raw-byte name-map records can remain. Result: 12 candidate files mentioned removed masters in raw bytes. 0 files had imports. The 4 masters are absent.
- `scanmats`: Audits staged MIs. Final result: **142 rows, 0 bad static flags**.
- Helper operations:
  - `Reparent`: Change the parent import and package import to an old asset.
  - `CopyStructProp`, `CopyStaticParams`: Copy `Extras`, `StaticParameters` and `BasePropertyOverrides` with FName retargeting.
  - `EnsureStaticPermutation`: Set `bHasStaticPermutationResource=True` when static data is copied.
  - `StripStatic`: Remove `bHasStaticPermutationResource` and `StaticParameters`. Clear `Extras`.
  - `RenameParams`: Rename MI parameter struct names.
  - `SetTextureParam`, `EnsureTextureImport`: Set a texture parameter and add an import when missing.
  - `AliasParamFrom`: Copy a parameter under another name.
  - `KeepParams`: Remove parameters that the old master does not use.
  - `SetScalarParam`, `SetVectorParam`: Set an exact-name scalar or vector override. Include the `|     ` prefix. `UmbraAdapt setscalar <uasset> <param> <value>` writes a scalar override and adds it when missing (clones an existing scalar parameter struct).
  - `CopyMissingVectors`: Copy vector overrides from an old donor when the old master defaults are bright debug colours.
  - `RepointImports`: Replace object and package imports in meshes and Niagara.

### 6.3. First pass (steps 1–8)

1. **119 static MIs with an old root master** (out of 120 static):
   - Restore the original packages.
   - Inject `Extras` and `StaticParameters` from an old 6.7.2 donor MI. Select the donor by root master, effective static switches, component masks and base properties. 32 donors are exact matches.
   - `Effects/Materials/SlasherK32/MI_Umbra_Spores_03`: remove `bOverride_TwoSided` and `TwoSided`. Old donor `Mi_ConcreteChunksNiagara` has `TwoSided=false`.
   - `Materials/Instances/Umbra/Vegetation/MI_UBA_BigLeafPurple_01_RGB`: add `bOverride_CastMaskedMaterialShadow=True` and `CastMaskedMaterialShadow=True` (same as `MI_ASY_Bed_Wire01`).
2. **`Materials/Lighting/MI_LF_UBA_SmallScreen01`**:
   - Remove `bHasStaticPermutationResource` and `StaticParameters`. Clear `Extras` to `byte[0]`.
   - The MI is non-static. It inherits the shader map of old `M_LF_TubeLight`.
   - Base properties: `ShadingModel=MSM_Unlit` and `OpacityMaskClipValue=0.3333` (same as old MIs).
3. **Screen MIs** (`Effects/Materials/Environment/Umbra/MI_Umbra_LogoScreen`, `LogoScreen_2`, `LogoScreen_3`, `Screen2` and `Screen3`):
   - The 7.0.0 master `M_Umbra_Screen` cannot be used directly in the 6.7.2 cooked game: its cooked shader maps fail with `Tried to access an uncooked shader map ID in a cooked application` / `Can't compile ... with cooked content` even though both versions are UE4.27.2.
   - Rebuild each MI from a working 6.7.2 donor MI under old `M_Ind_Camp_ComputerScreen_Master` (`/Game/Effects/Materials/Environment/Ind/SkullMerchant/M_Ind_Camp_ComputerScreen_Master`, class `Material`): `MI_Ind_Camp_Screen_Logo` for `LogoScreen*` (`UseSubUVTexture=True`) and `MI_Ind_Camp_Screen_ScrollCode` for `Screen2/3` (`UseSubUVTexture=False`).
   - Clone the donor MI: rename the export, copy its full parameter set, `Extras`, `StaticParameters`, `BasePropertyOverrides` and `bHasStaticPermutationResource=True`, then replace the texture imports and tune values. Do not keep dead 7.0.0 parameters (`Power (S)`, `Power Base`, `Power Lines`, `Param` vectors) and do not rely on renamed old values alone.
   - Fix every `ExpressionGUID` from the parent master's `CachedExpressionData` → `Parameters` → `RuntimeEntries` (`ParameterInfos` and `ExpressionGuids` are parallel arrays). When adding a missing parameter, clone a parameter of the same type, rename it and assign the master GUID for that name.
   - `LogoScreen*` base flipbook values (before the blue overlay): `SubUVTexture=T_Umbra_Camp_Logo_Anim` (`/Game/Effects/Textures/Environment/Umbra/T_Umbra_Camp_Logo_Anim`, 8×8; the 15×15 `Anim6` hold frames jitter), `BaseTexture=T_Perlin_Noise_M` (`/Game/StarterContent/Textures/T_Perlin_Noise_M`), `SubUVImages_X=8`, `SubUVImages_Y=8`, `SubUV_Scale=1.0`, `SubUV_Playrate=0.26` (`LogoScreen`), `0.21` (`_2`/`_3`), `ScreenEmissiveIntensity=0.35`, `ScreenGlowIntensity=0`, `GlitchDistortion=0`, `GlitchDistortion_PanSpeed_X=0`, `GlitchDistortion_PanSpeed_Y=0`, `GlitchDistortion_Offset_X=0`, `GlitchDistortion_Offset_Y=0`, `GlitchDistortion_Tiling_X=1`, `GlitchDistortion_Tiling_Y=1`, `OverlayVisibility=0`, `OverlayColor=(0,0,0,1)`, `SubUV_Tint=(1,1,1,1)`, `UseSubUVTexture=True`. Visible UV range on the 6.7.2 master is `1 / (SubUV_Scale * SubUVImages)`, so `SubUV_Scale=1.0` shows exactly one 8×8 frame. Zero glitch values also stop shaking; the playrate sets the tuned animation speed. `ScreenEmissiveIntensity=0.35` keeps the screen dim enough to show logo details.
   - Blue tint and background: `SubUV_Tint=(0.55,0.8,1.0,1)`, `Overlay=T_UBA_ScreenDisplay03_02_BC`, `OverlayColor=(0.006,0.016,0.06,1)`, `OverlayVisibility=1`, `OverlayPulse_Max=1`, `OverlayPulse_Min=1`, `OverlayPulse_Speed=0`, `Overlay_Tiling_X=1`, `Overlay_Tiling_Y=1`. The overlay uses the Umbra radar texture as a static dark-blue grid background instead of the earlier `T_Perlin_Noise_M` noise overlay. A bright overlay such as `(0.12,0.32,1.0)` overexposes the additive overlay and hides the logo. If `OverlayPulse_Max/Min` are absent in the donor, add them by cloning an existing scalar parameter.
   - `Screen3` (used by `SM_UBA_Pannels_03`) final values: rebuilt from `MI_Ind_Camp_Screen_ScrollCode`; `BaseTexture=T_UBA_ScreenDisplay03_02_BC` (`/Game/Textures/Environment/Umbra/Props/T_UBA_ScreenDisplay03_02_BC`), `BaseTexture_Mask=White_Linear`, `OverlayColor=(0,0,0,1)`, `OverlayVisibility=0`, `GlitchDistortion=0`, `GlitchDistortion_Tiling_X=0.05`, `ScreenGradientVisibility=1`, `ScreenGradientHeight=0.25`, `SubUVImages_X=8`, `SubUVImages_Y=8`, `SubUV_Playrate=30`, `ScreenEmissiveIntensity=1`, `UseSubUVTexture=False`, `BaseTexture_PanSpeed_Y=0`, `SteppedPanSpeed=1`. The pan values from the donor (`0.03`/`5`) make the radar scroll upward. `Screen2` uses the same setup with `T_UBA_ScreenDisplay01_BC`.
4. **Holograms**:
   - `MI_Umbra_Hologram_PlanetShip`: Reparent to old `M_Base_UnlitTranslucent` (`/Game/Effects/Materials/M_Base_UnlitTranslucent`, class `Material`). Copy `Extras`, `StaticParameters` and `BasePropertyOverrides` from old `MI_LensFlare_4`. Rename `Boost`→`Emissive Power` and `Color1`→`EmissiveColor`.
   - `MI_Umbra_Hologram_BG`: Reparent directly to old `MI_LensFlare_4` (`/Game/Effects/Materials/MI_LensFlare_4`, class `MaterialInstanceConstant`). Do not add own `Extras` or `StaticParameters`. Use the same renames. Copy `BasePropertyOverrides` from `MI_LensFlare_4`.
5. **Remove the 4 new master packages** (`.uasset` and `.uexp`):
   - `Effects/Materials/Environment/Umbra/M_Umbra_Screen`
   - `M_Umbra_Hologram`
   - `M_Umbra_Hologram_PRay`
   - `M_Umbra_Hologram_ProjectionRay`
6. **Repoint mesh and Niagara imports**:
   - `Meshes/Environment/Umbra/Blockers/SM_UBA_MainBase_Computers_Blocker_B`
   - `Meshes/Environment/Umbra/Structures/MainBase/SM_UBA_MainBase_Int_Left_BigComputer`
   - `Meshes/Environment/Umbra/Structures/MainBase/SM_UBA_MainBase_Wall_Computer`
     Change `M_Umbra_Screen` asset and package imports to `MI_Umbra_LogoScreen` (`/Game/Effects/Materials/Environment/Umbra/MI_Umbra_LogoScreen`, class `MaterialInstanceConstant`). `SM_UBA_MainBase_Int_Left_BigComputer` keeps its existing `LogoScreen_2`/`LogoScreen_3` imports in the other slots.
   - `Effects/Niagara/NiagaraParticleSystem/Maps/Umbra/NS_Umbra_Hologram`: Change `M_Umbra_Hologram_PRay` and `M_Umbra_Hologram_ProjectionRay` to old `MI_LightRaysBasement` (`/Game/Effects/Materials/MI_LightRaysBasement`, class `MaterialInstanceConstant`).
7. **Animal MIs outside `Materials/`**:
   - `Meshes/InteractableObjects/Animals/AlienBird01/Textures/MI_alienbird01`
   - `AlienSpider01/Textures/MI_AlienSpider01`
   - `AlienCentipede01/Textures/MI_AlienCentipede01`
   - Keep them as non-static children of old `MI_Camper_Cust` and `MI_Camper_Cust_DS`.
   - Remove `bHasStaticPermutationResource` and `StaticParameters`. Clear `Extras`.
   - Remove `bOverride_OpacityMaskClipValue`. Set `BasePropertyOverrides` to `OpacityMaskClipValue=0.3333` without override flags (same as old child `MI_AVWatch_Acc001`).

First-pass verification: The pak was rebuilt at this point (1,701 files, healthy). The test log had 0 `Tried to access an uncooked shader map ID`, 0 `Can't compile` and 0 `Failed to compile Material Instance`. The test loaded 56/56 tiles, spawned 43/43 actors and reached `BuildingDone`. Remaining non-fatal lines: 9 `Missing shader resource for hash ...` lines (unrelated) and stale `BP_Umbra_MazeWall1/2` warnings.

### 6.4. Visual passes (steps 9–14, idempotent)

| Step | Assets | Problem | Fix |
|---|---|---|---|
| 9a Trees | `MI_UBA_BubbleGround_A_02`, `Fruit_A_01`, `Tree_A_Bark`, `Tree_A_Vines`, `Tree_B_Bark`, `Tree_B_Fruit_01`, `Tree_B_Vines_01` | The materials fall under the `pakchunk9001(Disable Pink Dissolve)` override with fake parent `MIM_Simple_01_DISABLED`. | Reparent to old `MIM_Simple_TreeTrunk`. |
| 9b Buildings and props | `MI_UBA_HumanTechMain`, `MainBase`, `MainBase_Exterior`, `MainBase_Exterior_Ground`, `Luggage_03`, `Crate_01..04`, `UBM_Pannals_04`, `Barrel_01/02`, `CloningPod_01`, `Container_01` | The old shader samples debug default textures. | Move to old `MI_Asy_BallGame_01`. Replace `T_Diffuse_Default` and `T_DiffuseWithAlpha_Default` with `T_Com_PaintedWoodWhite_BC`. Replace `T_NormalMap_Default` with `T_Com_IronMetal_A_N`. Replace `T_MRH_Default` with `T_Com_MetalPainted_B_HRM` (for `MainBase_Exterior`: `T_COM_MetalPaintedClean_ORM`). Alias `HRM\ORM Map` to `HRM\ORM Map .`. |
| 9c | `MI_UBA_HumanTechMain1` (outside the materials backup) | Same debug textures. | Old `MIM_Simple_01` + `MI_BRL_TPL_Column_02`. Same texture replacements. |
| 10 Plants | `MI_UBA_CarnivorePlant_01`, `MI_UBA_CarnivoreBark_01/02` | Bright debug vectors (`MIM_Simple_01 BaseColor` magenta; `MIM_BlendMapRgb` orange, green and blue) and debug textures. | Copy missing vectors from old donors: `MI_BRL_MD_WoodLogsChopped` for `\|Tint Color` and `BaseColor ..`; `MI_Asylum_Chapel_CarpetDmg_...` for `BaseColor .` black. Set layer colours to neutral. Replace debug `Carnivore*` textures with `T_UBA_Carnivore*`. |
| 11a Red plant leaves | `MI_UBA_BigLeafPurple_01_RGB` | The MI used `MI_ASY_Bed_Wire01` (R mask instead of A, wrong tint). The game masked out the leaves. | Reparent to old `MI_Foliage_v2_Masked` with `Extras` from `MI_BRL_Larch_Leaves_01`. Alias `BaseColor Map`→`Main_BaseColor`, `Normal Map`→`Main_Normal`, `HRM\ORM Map`→`Main_ORM`. Set `Main_BaseColorTint` to white. |
| 11b Red plant body | `MI_UBA_VegetationBlocker_01` | The MI used `MI_MTR_OldStove_01`. Missing `BaseColor Map  .` used an RGB debug texture. | Move to old `MI_ECL_WoodDesk_Office_01` (layout: `.` + `   .` + `..`). Use `T_UBA_PurpleBark__01_*`. Set neutral `\|     Tint Opacity Map` to `T_Com_PaintedWoodWhite_BC`. |
| 12 Parasite and hook | `MI_UBA_Parasite_01_Interactable`, `MI_UBA_Parasite_01` | Old `M_Simple_InteractableObject` and `M_Simple` use `\|     Intensity ....` as the direct emissive multiplier. 2.86592 from the new master made a bright white-blue glow. | Set **0.05** (interactable) and **0.1**. |
| 13 Shack moss | `MI_UBA_AlienTechBase_moss`, `MI_UBA_AlienTechPattern_moss`, `MI_UBA_AlienTech_Cubes_Moss` | New blend scale (`Blend Min ..=-0.1`, `Blend Max ..=465`, `Blend Contrast ..=0.8`, `Blending Intensity ..=7`) sets the second layer to 1 under old `M_Simple`. The full wall is covered with `T_Com_AtlasMoss2_BCA`. | Use old `MI_Mtr_Concrete_01` values (same `T_GrungeB456_M`, channel G): `Blending Intensity ..=12.2`, `Blend Min ..=0.024242`, `Blend Max ..=0.287746` and `Blend Contrast ..=4.055842`. The names include the `\|     ` prefix. |
| 14 Giant LandmarkPlant | `MI_UBA_LandmarkPlant_Body_01`, `MI_UBA_LandmarkPlant_Flesh_01` | `SK_UBA_LandmarkPlant_01_REF` is skeletal. Old `M_Simple` and `MIM_Simple_01` do not have `bUsedWithSkeletalMesh=True`. The log shows a warning and the game shows WorldGrid. | Reparent to old `MIM_Simple_InteractableObject` (its master has `bUsedWithSkeletalMesh=True`). Copy `Extras`, `StaticParameters` and `BasePropertyOverrides` from old `MI_Pallet_02` (same `BaseColor Map` + `Normal Map` + `HRM\ORM Map` + `BaseColor Tint Map`, Metallic B). Alias `Tint Map Intensity` with the `\|     ` prefix. The Flesh MI sets the unprefixed name. The donor samples the prefixed name. |
| 15 BLEND cubes | `MI_UBA_AlienTech_Cubes_01`, `MI_UBA_AlienTech_Cubes_Moss` | `Use Tint Opacity Map=True` but `\|     Tint Opacity Map` is null (ObjectProperty index 0). The old blend master falls back to its default `T_RgbMaskWithAlpha_Default`, a debug texture with the word **BLEND**. | Set `\|     Tint Opacity Map` to `/Game/Textures/Environment/Tiles/Black` (`Black`, 8×8 black texture) in both MIs. |
| 15b Corpse helmets | `MI_UBA_CorpseS37_Helmet_01` (used by all `SM_UBA_CorpseS37_*`, `SM_UBA_CorpseS37_Helmet_01`, `SM_UBA_CorpseS37_Light_01`) | The 7.0.0 MI was adapted with an `Extras` permutation from an old donor with `Use Emissive Map ....=True`; old 6.7.2 `M_Simple` then samples the inherited default `Emissive Map ....` = `T_RgbMaskWithAlpha_Default` (BLEND) on the visor. | Copy `Extras` (98154 bytes, SHA-256 prefix `F7476DC14A2009CF`) and `StaticParameters` from old `MI_ECL_LightFixture_Off_02` (`Use Emissive=False`, `Use Emissive Map ....=True`, `Use Opacity Map ....=False`, `Use BaseColor Map=True`, `Use Normal Map=True`, `Use HRM/ORM Map=True`, `Use BaseColor Adjustments=False`). This disables emissive on the helmet and renders the dark visor; keep `BasePropertyOverrides` and the Helmet BC/N/ORM textures. |
| 16 Monitor screens | `MI_Umbra_LogoScreen`, `_2`, `_3`, `MI_Umbra_Screen2`, `MI_Umbra_Screen3` | Old adaptation kept 7.0.0 parameters and only copied `Extras`/`StaticParameters`; `Power (S)`/`Power Base`/`Power Lines`/`Param` were dead, masks/gradient values were missing, `SubUV_Scale=2/15` showed ~7.5 cells (tiny logo), `BaseTexture_PanSpeed_Y=0.03` + `SteppedPanSpeed=5` scrolled the radar upward, `OverlayVisibility=1` added `T_Ind_Camp_VideoUI_WIP`, and the look was black-and-white. | Rebuild all MIs from the matching 6.7.2 donor MI (`MI_Ind_Camp_Screen_Logo` for `LogoScreen*`, `MI_Ind_Camp_Screen_ScrollCode` for `Screen2/3`) and fix GUIDs. `LogoScreen*`: `SubUVTexture=T_Umbra_Camp_Logo_Anim` (8×8; stable hold frames, unlike 15×15 `Anim6`), `BaseTexture=T_Perlin_Noise_M`, `SubUVImages_X/Y=8`, `SubUV_Scale=1.0` (`visible UV = 1/(SubUV_Scale*SubUVImages)`), `SubUV_Playrate=0.26`/`0.21`, `ScreenEmissiveIntensity=0.35`, `ScreenGlowIntensity=0`, `GlitchDistortion=0`, `GlitchDistortion_PanSpeed_X/Y=0`, `GlitchDistortion_Offset_X/Y=0`, `GlitchDistortion_Tiling_X/Y=1`, `SubUV_Tint=(0.55,0.8,1.0,1)`, `Overlay=T_UBA_ScreenDisplay03_02_BC`, `OverlayColor=(0.006,0.016,0.06,1)`, `OverlayVisibility=1`, `OverlayPulse_Max/Min=1`, `OverlayPulse_Speed=0`, `Overlay_Tiling_X/Y=1`. `Screen3`: `BaseTexture=T_UBA_ScreenDisplay03_02_BC`, `BaseTexture_Mask=White_Linear`, `OverlayVisibility=0`, `GlitchDistortion=0`, `GlitchDistortion_Tiling_X=0.05`, `ScreenGradientVisibility=1`, `ScreenGradientHeight=0.25`, `ScreenEmissiveIntensity=1`, `BaseTexture_PanSpeed_Y=0`, `SteppedPanSpeed=1`. `Screen2` uses the same setup with `BaseTexture=T_UBA_ScreenDisplay01_BC`. |

Verification after steps 9–14: 0 `missing usage flag` or `bUsedWithSkeletalMesh` warnings. 0 `LogMaterial: Error`. 0 uncooked shader maps. `scanmats`: 142 rows, 0 bad. `verify`: 0 imports to removed masters. The user confirmed that the hook, shack moss, red plant, flower and BLEND-free cubes look correct. Expected screen result after repack: one blue-tinted animated Umbra logo frame filling each `LogoScreen*` monitor on a dark-blue radar-grid background, dimmed with `ScreenEmissiveIntensity=0.35`; and a static full-screen radar on `SM_UBA_Pannels_03` (`MI_Umbra_Screen3`) with no scrolling or overlay.

### 6.5. Screen material adaptation details (final)

- **Why old masters fail:** `M_Umbra_Screen` and `M_Umbra_Hologram*` are 7.0.0 cooked materials. 6.7.2 rejects their shader maps with `Tried to access an uncooked shader map ID in a cooked application` and `Can't compile ... with cooked content`. Rebuild the look on 6.7.2 `M_Ind_Camp_ComputerScreen_Master`.
- **Donor cloning:** Clone `MI_Ind_Camp_Screen_Logo` (`UseSubUVTexture=True` permutation) or `MI_Ind_Camp_Screen_ScrollCode` (`UseSubUVTexture=False` permutation). Keep the donor `Extras` (e.g. 6492 bytes for the flipbook permutation, 6813 bytes for the BaseTexture permutation), `StaticParameters`, `BasePropertyOverrides` and `bHasStaticPermutationResource=True`. Replace the export name, texture `Package` + `Texture2D` imports, and `TextureStreamingData` names.
- **GUID correctness:** Set every `ExpressionGUID` from the master's `CachedExpressionData` `RuntimeEntries` (`ParameterInfos` ↔ `ExpressionGuids`). Master GUIDs used here: `BaseTexture=D1DE05B3-46DB-1F05-0150-B2B70135186E`, `BaseTexture_Mask=F504395F-4D01-00E4-585E-FD9FC5A1EAED`, `SubUVTexture=329868ED-4420-E76F-6149-7AAEFBF45EC8`, `SubUV_Scale=D47570F9-477C-6DD5-3C41-A6828E434567`, `SubUV_Playrate=5738552D-4442-9ECE-62DB-549C94565FA1`, `OverlayVisibility=EC8FB556-4F1C-3BDA-6FDA-69A61CDF81E9`, `OverlayColor=2A6498A4-4ADE-8290-A3AA-16B94DED4FB4`, `SubUV_Tint=28EB50A4-4FF9-F5F9-8874-5EA8858F0CE8`, `ScreenEmissiveIntensity=790D862F-4B90-8D84-CBA8-799A435A1D7B`, `OverlayPulse_Max=4B0AE57B-4617-7EB0-56B1-A6BC8895ABCD`, `OverlayPulse_Min=DBCFB3E7-449E-3A43-A808-25AAD34BC65A`, `OverlayPulse_Speed=6CB3524D-42B0-8AC5-F8AE-7A9A8FD4AC06`, `Overlay_Tiling_X=6B43CC1D-49BE-D826-EB93-D683045F0891`, `Overlay_Tiling_Y=104B7B83-48D5-F1A2-C35D-089954DCC98B`. Do not clone donor GUIDs when adding/renaming parameters.
- **Flipbook sizing:** Visible UV range on this master is `1 / (SubUV_Scale * SubUVImages)`. The final atlas is the 8×8 `T_Umbra_Camp_Logo_Anim` with `SubUVImages_X/Y=8`, `SubUV_Scale=1.0` (one frame fills the screen). Historical: the 15×15 `T_Umbra_Camp_Logo_Anim6` with `SubUV_Scale=2/15` showed ~7.5 cells and a tiny logo; `1.0` showed one frame but its hold frames jitter.
- **Jitter and speed:** The donor `MI_Ind_Camp_Screen_Logo` has `GlitchDistortion_PanSpeed_Y=5`, which makes the logo shake. Set `GlitchDistortion=0`, `GlitchDistortion_PanSpeed_X/Y=0`, `GlitchDistortion_Offset_X/Y=0`, `GlitchDistortion_Tiling_X/Y=1`. The 15×15 `T_Umbra_Camp_Logo_Anim6` hold frames also have source jitter (centroid moves several pixels between frames), so use the 8×8 `T_Umbra_Camp_Logo_Anim` (stable hold frames) with `SubUVImages_X/Y=8`, `SubUV_Scale=1.0`, and `SubUV_Playrate=0.26` (`LogoScreen`) / `0.21` (`_2`/`_3`).
- **Blue tint, background and exposure:** `SubUV_Tint=(0.55,0.8,1.0,1)` gives a cool logo. `Overlay=T_UBA_ScreenDisplay03_02_BC` (`/Game/Textures/Environment/Umbra/Props/T_UBA_ScreenDisplay03_02_BC`) with `OverlayColor=(0.006,0.016,0.06,1)`, `OverlayVisibility=1`, `OverlayPulse_Max/Min=1`, `OverlayPulse_Speed=0`, `Overlay_Tiling_X/Y=1` gives a static dark-blue radar-grid background; do not use `T_Perlin_Noise_M` here because it looks like fog. `ScreenEmissiveIntensity=0.35` keeps the screen dim enough to show logo details. Bright overlay colours such as `(0.12,0.32,1.0)` wash out the screen and hide the logo.
- **Radar static display:** From `MI_Ind_Camp_Screen_ScrollCode`, set `BaseTexture_PanSpeed_Y=0` and `SteppedPanSpeed=1`; otherwise `0.03`/`5` scroll the radar upward. Keep `BaseTexture_Mask=White_Linear`, `OverlayColor=(0,0,0,1)`, `OverlayVisibility=0`, `GlitchDistortion=0`, `GlitchDistortion_Tiling_X=0.05`, `ScreenGradientVisibility=1`, `ScreenGradientHeight=0.25`, `SubUVImages_X/Y=8`, `SubUV_Playrate=30`, `ScreenEmissiveIntensity=1`, `UseSubUVTexture=False`.
- **Mesh assignment:** `SM_UBA_MainBase_Computers_Blocker_B`, `SM_UBA_MainBase_Wall_Computer` and the `M_Umbra_Screen` slot of `SM_UBA_MainBase_Int_Left_BigComputer` use `MI_Umbra_LogoScreen`; `SM_UBA_MainBase_Int_Left_BigComputer` keeps `MI_Umbra_LogoScreen_2/3` in its other screen slots; `SM_UBA_Pannels_03` uses `MI_Umbra_Screen3` (radar). Do not repoint these meshes to `MI_Ind_Camp_Screen_ScrollCode` or `MI_Umbra_Screen3`.

---

## 7. Runtime registration (`DBDAssetRegistry.asi`)

### 7.1. Method

- Static method: add entries to `AssetRegistry.bin`. This file is a large shared base asset. It has overwrite and conflict risks. Do not use this method.
- Runtime method (implemented): the ASI scans configured entries into the live `AssetRegistry`. Then it refreshes both caches.

### 7.2. ASI behavior

- Location: `E:\DBD 6.7.2 PS\DeadByDaylight\Binaries\ASI Mods\DBDAssetRegistry.asi` and `.pdb`.
- The ASI finds the game root from the module location. `contentPath = <gameRoot>\DeadByDaylight\Content`. Config: `<gameRoot>\DeadByDaylight\Content\AssetRegistryAddons.txt`.
- If the config file is missing, the ASI creates it with an English header, comments and examples:

  ```text
  # AssetRegistryAddons.txt
  # This file adds extra asset files and folders to the game's runtime AssetRegistry.
  # Each non-empty line is one entry. Lines starting with #, ; or // are comments.
  #
  # File entry example (scans one specific asset or map file):
  # /Game/ProceduralLevelGeneration/TiledMaps/Completed/01-Industrial/Ind_Custom.uasset
  #
  # Folder entry example (recursively scans every asset and map in the folder):
  # /Game/ProceduralLevelGeneration/TiledMaps/Completed/
  #
  # Scanning a whole folder is more expensive than scanning a specific file,
  # so prefer file entries when possible.
  ```

- Parser:
  - Remove ASCII whitespace. Handle CRLF and LF. Ignore empty lines and lines that start with `#`, `;` or `//`.
  - Ignore invalid UTF-8 lines and write a log line.
  - Accept `/Game/...` and FModel paths (`DeadByDaylight/Content/...`). Convert FModel paths to `/Game/...` and write a log line.
  - Ignore paths outside `/Game/`. Reject unsafe relative segments (`..`).
  - A file entry must end with `.uasset` or `.umap`. Reject other dotted names. A folder entry has no dot or trailing slash, or it has a trailing slash.
  - Ignore duplicates. The duplicate key is case-insensitive and uses `F:` or `D:`.
  - A file entry resolves to the physical path `<contentPath>\<relative>`. A folder entry keeps the virtual `/Game/...` path.
- Scanning:
  - Folder: `AssetRegistry.ScanPathsSynchronous([virtualPath], bForceRescan=true)`.
  - File: `AssetRegistry.ScanFilesSynchronous([physicalPath], bForceRescan=true)`.
  - After each entry, query `GetAssetsByPath` (folder, recursive) or `GetAssetsByPackageName` (file). Write the elapsed time in ms and the asset count to the log.
- Tile cache:
  - For each **folder** entry whose virtual path starts with `/Game/Blueprints/Tiles/` (case-insensitive), call `GetAssetsByPath(..., recursive=true, bIncludeOnlyOnDiskAssets=false)`.
  - Copy the returned `FAssetData` array into the cache (`RawFAssetDataArray`: data, count, capacity).
  - Log: `Cached N tile asset(s) from "..."` and `Tile asset cache: N package(s) in M folder(s)`.
- Tile hook:
  - Resolve the `ObjectLibrary` CDO vtable entry at `0x298` (`UObjectLibrary::GetAssetDataList`) and `ATile::StaticClass()`.
  - Install the MinHook hook. Call the original function.
  - If `library->bHasBlueprintClasses` is true and `library->ObjectBaseClass->IsSubclassOf(tileBaseClass)` is true, append each cached entry that is not present. Dedupe by PackageName and AssetName.
  - Grow the array with `FMemory::Realloc` (RVA `0x528FA20`). Copy with the `FAssetData` copy constructor (RVA `0x4AB7390`).
  - Log once: `Injected N scanned tile asset(s) into UObjectLibrary::GetAssetDataList (library ..., base class "...")`.
- Map cache refresh:
  - If a parsed entry contains `TiledMaps/Completed` (case-insensitive), set `requiresMapLibraryRefresh=true`. Log: `TiledMaps/Completed entry detected, ContentScheduleManager map cache will be refreshed after scanning`.
  - After the scan and the tile hook, call `ResetMapLibraryCache()` once.
  - Get `UWorld::GetWorld()->OwningGameInstance` as `UDBDGameInstance`. Get `ContentScheduleManager` at `+0x328`.
  - If the manager is null, log: `ContentScheduleManager isn't created yet, no cached map library to reset; it will load the updated AssetRegistry when it is created`.
  - Otherwise call `bool(__fastcall*)(void*)` at RVA `0x46CF4F0`.
  - Log: `Refreshed ContentScheduleManager theme record map from AssetRegistry (manager ..., result true/false)`.
  - Clearing `_availableMapLibrary` (`+0x138`) alone is not sufficient. `GetAvailableMaps` uses the non-empty `+0x48` cache. The refresh routine clears and reloads the library and rebuilds `+0x48`.
- If there are no entries, log: `No entries to scan, nothing to do`.
- The game thread runs the update after game initialization. The scan runs once.

### 7.3. Offset derivation

- Dumper-7 SDK: `UContentScheduleManager::_availableMapLibrary` `+0x138`, `UDBDGameInstance::ContentScheduleManager` `+0x328`, `FAssetData`, `UObjectLibrary`, `ATile`.
- Static analysis with Capstone and pefile: cross-references, string references and `.pdata` boundaries found `GetAvailableMaps` (`0x46BFEE0`), schedule apply (`0x46AE080`), `SetMapsData` (`0x4BD4D70`), refresh (`0x46CF4F0`), the `LevelGenerator_C` string reference and the vtable offsets `+0x2A0`, `+0x2D0` and `+0x298`.
- Runtime probes called candidate functions, dumped the theme map (`+0x48`) and verified the `GetAvailableMaps` rows.

### 7.4. Config for Umbra

```text
# Umbra map/theme
/Game/Data/Dlc/Umbra/LevelGen_ThemePropertiesDB.uasset
/Game/Data/Dlc/Umbra/ProceduralMaps.uasset
/Game/ProceduralLevelGeneration/TiledMaps/Completed/21-Umbra
/Game/Blueprints/Tiles/21-Umbra
/Game/Blueprints/Props/21-Umbra
```

### 7.5. Verification evidence

- Before: `GetAvailableMaps` returned 39 rows and no `Uba_Level_01`. The theme cache had 18 themes. Merged `LevelGen_ThemePropertiesDB` had 22 rows including `Umbra`. Merged `ProceduralMaps` had 42 rows including `Uba_Level_01`.
- After refresh `0x46CF4F0`: the theme cache had 19 themes. `Umbra -> Uba_Level_01` had weight 1.0. `GetAvailableMaps` returned 40 rows. `Uba_Level_01` was row 0 with `SortingIndex=20` and thumbnail `UI/Icons/Maps/Umbra/iconMap_Uba_Level01.png`.
- Clean launch log:
  - `[DBDAssetRegistry] Scanning folder "/Game/ProceduralLevelGeneration/TiledMaps/Completed"` → 52 assets.
  - `Scanning folder "/Game/Blueprints/Tiles/21-Umbra"` → 32 assets.
  - `Scanning folder "/Game/Blueprints/Props/21-Umbra"` → 3 assets.
  - `Cached 32 tile asset(s)...` and `Tile asset cache: 32 package(s) in 1 folder(s)`.
  - `Hooked UObjectLibrary::GetAssetDataList ...`.
  - `Refreshed ContentScheduleManager theme record map from AssetRegistry (..., result true)`.
  - 0 debug `UObjectLibrary::GetAssetDataList: library=` lines.

---

## 8. Packaging and deployment

- Staging layout:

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

- Do not put `manifest.txt` or other files in the staging root. Umbra staging root: `...\Game\Umbra\Umbra`.
- Pak list formats:
  - Full folder: `"<stage>\*.*" "../../../*.*"`.
  - Explicit files: `"<source absolute>" "../../../DeadByDaylight/Content/<relative>"`. The final `umbra_pak_list.txt` has 1,723 lines.
- Commands:

  ```powershell
  $unrealPak = "E:\UE_4.27.2_CAS\Engine\Binaries\Win64\UnrealPak.exe"
  $stage     = "C:\Users\Cranch\Documents\Steam Depot Downloader\Game\Umbra\Umbra"
  $list      = "C:\Users\Cranch\AppData\Local\Temp\opencode\umbra_files.txt"
  "`"$stage\*.*`" `"../../../*.*`"" | Set-Content -Encoding ASCII $list
  & $unrealPak "<out.pak>" -create="$list" -compress
  ```

- Final Oodle arguments: `-compress -asynccompression -compressionformat=Oodle -compressmethod=Leviathan -compresslevel=6 -compressionblocksize=256KB -multiprocess`.
- Verify with `-List` and `-Verify`. The mount point must be `../../../DeadByDaylight/Content/...`. The result must be healthy.
- Name format: `pakchunkXXXX(ModName)-WindowsNoEditor.pak`.
- Chunk ranges: `3XXX` Horologium core, `4XXX` gameplay, `5XXX–6XXX` cosmetics, `7XXX` visual mods, maps and lobbies, `8XXX` audio and localization, `9XXX` other. The chunk number must be above the base paks (6.7.2 base paks go up to about 348) and above conflicting mods.
- `9300`–`93XX` is reserved for map-related paks. Numbers follow the chronological order in which the maps were released in the game:
  - `9300` — `pakchunk9300(Streaming Lobby Base)-WindowsNoEditor.pak` (shared streaming lobby base).
  - `9301` — `pakchunk9301(Custom Lobby)-WindowsNoEditor.pak` (custom lobby).
  - `9302` — reserved for `Hawkins Laboratory` (Qatar), the next map backport (`pakchunk9302(Hawkins Laboratory)-WindowsNoEditor.pak`).
  - `9303` — `pakchunk9303(Toba Landing)-WindowsNoEditor.pak` (Umbra, the final build in this guide).
  - `9304` — reserved for `Nostromo Landing`, the next map released in the game (`pakchunk9304(Nostromo Landing)-WindowsNoEditor.pak`).
  - For a new map, take the next unused number in this chronological sequence. Do not reuse a number already assigned to a map-related pak.
- The final Umbra chunk is `9303`.
- You do not need a `.sig` file when the exe is patched against signature checks (6.7.2 PS is patched). Do not reuse a foreign `.sig`.
- Final deployed pak: `E:\DBD 6.7.2 PS\DeadByDaylight\Content\Paks\pakchunk9303(Toba Landing)-WindowsNoEditor.pak`. Built from `pakchunk9303_new_20261221j.pak` (1,723 files, 223,589,205 bytes).

---

## 9. Testing and verification

- Launch command (6.7.2):

  ```powershell
  $exe = "E:\DBD 6.7.2 PS\DeadByDaylight\Binaries\Win64\DeadByDaylight-Win64-Shipping.exe"
  $wd  = Split-Path $exe
  $args = @('-eac-nop-loaded','-SaveToUserDir','-UserDir="User Data"','-stdout','-FullStdOutLogOutput','-versionText="Eefernal Fog 6.7.2"','-StreamingLobby=LobbyCustom','-useMonitorRefreshRate')
  $p = Start-Process -FilePath $exe -ArgumentList $args -WorkingDirectory $wd -PassThru
  ```

- Wait about 25 seconds. Close the game. Read `Logs\DeadByDaylight.log`. Make sure no game process runs before you change a pak or the config.
- Log checks:
  - `LogPakFile`: the pak mounts. There is no `Pak was not signed!` or `Invalid format!`.
  - `[DBDAssetRegistry]`: scans and counts, `Cached ...`, `Injected ...`, `Refreshed ... result true`. There are no debug lines.
  - `Tiles to load before sort` includes `/Game/Blueprints/Tiles/21-Umbra/...`.
  - `LoadingStatus -> WaitingForLevelToBeBuilt Uba_Level_01`.
  - `Completed loading 56/56 tiles`, `Spawned : 43/43` and `BuildingDone`.
  - `Lighting : BP_Umbra_Lighting_C_... generated for theme: Umbra, world: ProceduralLevel`.
  - These counts must be 0: uncooked shader map ID, `Can't compile ... with cooked content`, `Failed to compile Material Instance`, `LogMaterial: Error`, missing `bUsedWithSkeletalMesh=True` or `Material with missing usage flag`, `Could not find SuperStruct`, `Couldn't find file for package /Script/...`, `EscapeDoor actor not found`, `DoorPanel ... is not static`, `There are more than 1 basement spawner`, `Missing key element type=(15)` and `Spawn waiting on interactable [GeneratorStandard_C] 0/4`.
  - Known non-fatal lines: 9 `Missing shader resource for hash ...` lines and stale `BP_Umbra_MazeWall1/2` soft references.
- Temporary probes: `MapSelProbe.asi`, `ProcMapsProbe.asi` and `DBDTestTeleport.asi`. Remove them from `ASI Mods` after tests. Make sure no game process remains. Remove temporary config entries. Check the restored config hash.
- Do not leave diagnostic code in `DBDAssetRegistry`. Remove `loggedBlueprintCalls` and the first-6-call print.
- The game window must be in focus for screenshots.
- Manual test: The generator repair works. The exit gate opens. The escape completes. 0 `DoorPanel` warnings. 0 `EscapeDoor actor not found` errors.
- Visual checks: hook, shack moss, red plant and giant textured LandmarkPlant are correct.

---

## 10. Reference tables

### 10.1. RVAs and offsets (6.7.2 build 779_1221106)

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
| `UContentScheduleManager::_availableMapLibrary` | `+0x138` |
| `UContentScheduleManager` theme map | `+0x48` |
| `UObjectLibrary` vtable clear, load, get list | `+0x2A0`, `+0x2D0`, `+0x298` |

### 10.2. Material donor and parameter summary

| New MI or asset | Old master or donor | Key changes |
|---|---|---|
| 119 static MIs with old root master | Matched old MI (root master, effective switches and component masks, base properties; 32 exact) | Inject old `Extras` and `StaticParameters`. Set `bHasStaticPermutationResource=True`. Fixes for `MI_Umbra_Spores_03` and `MI_UBA_BigLeafPurple_01_RGB`. |
| `MI_LF_UBA_SmallScreen01` | Old `M_LF_TubeLight` | Non-static. Remove the static flag and parameters. Clear `Extras`. `MSM_Unlit`, `OpacityMaskClipValue=0.3333`. |
| `MI_Umbra_LogoScreen*` | Old `M_Ind_Camp_ComputerScreen_Master`, donor `MI_Ind_Camp_Screen_Logo` | Clone donor MI: copy params, Extras, StaticParameters and BaseProps. `SubUVTexture=T_Umbra_Camp_Logo_Anim` (8×8), `BaseTexture=T_Perlin_Noise_M`, `SubUVImages_X/Y=8`, `SubUV_Scale=1.0`, `SubUV_Playrate=0.26` (`_2`/`_3`: `0.21`), `ScreenEmissiveIntensity=0.35`, `ScreenGlowIntensity=0`, `GlitchDistortion=0`, `GlitchDistortion_PanSpeed_X/Y=0`, `GlitchDistortion_Offset_X/Y=0`, `GlitchDistortion_Tiling_X/Y=1`, `OverlayVisibility=0` (base) then final blue radar-grid look: `SubUV_Tint=(0.55,0.8,1.0,1)`, `Overlay=T_UBA_ScreenDisplay03_02_BC`, `OverlayColor=(0.006,0.016,0.06,1)`, `OverlayVisibility=1`, `OverlayPulse_Max/Min=1`, `OverlayPulse_Speed=0`, `Overlay_Tiling_X/Y=1`. Fix ExpressionGUIDs from master. |
| `MI_Umbra_Screen2/3` | Old `M_Ind_Camp_ComputerScreen_Master`, donor `MI_Ind_Camp_Screen_ScrollCode` | Clone donor MI: copy params, Extras, StaticParameters and BaseProps. `Screen3`: `BaseTexture=T_UBA_ScreenDisplay03_02_BC`, `BaseTexture_Mask=White_Linear`, `OverlayColor=(0,0,0,1)`, `OverlayVisibility=0`, `GlitchDistortion=0`, `GlitchDistortion_Tiling_X=0.05`, `ScreenGradientVisibility=1`, `ScreenGradientHeight=0.25`, `SubUVImages_X/Y=8`, `SubUV_Playrate=30`, `ScreenEmissiveIntensity=1`, `UseSubUVTexture=False`, `BaseTexture_PanSpeed_Y=0`, `SteppedPanSpeed=1`. `Screen2` uses the same setup with `BaseTexture=T_UBA_ScreenDisplay01_BC`. Fix ExpressionGUIDs from master. |
| `MI_UBA_CorpseS37_Helmet_01` | Old `MI_ECL_LightFixture_Off_02` (`Extras` 98154 bytes, hash prefix `F7476DC14A2009CF`) | Copy `Extras` + `StaticParameters`. `Use Emissive=False`; keeps `Use Emissive Map ....=True` and `Use Opacity Map ....=False` from donor. Avoids BLEND on visor. Keep Helmet BC/N/ORM. |
| `MI_Umbra_Hologram_PlanetShip` | Old `M_Base_UnlitTranslucent`, donor `MI_LensFlare_4` | Copy Extras, StaticParameters and BaseProps. `Boost`→`Emissive Power`, `Color1`→`EmissiveColor`. |
| `MI_Umbra_Hologram_BG` | Old `MI_LensFlare_4` directly | No own Extras or StaticParameters. Copy BaseProps. Same renames. |
| 3 computer meshes | `MI_Umbra_LogoScreen` | Repoint `M_Umbra_Screen` imports. `BigComputer` keeps its `LogoScreen_2/3` slots; `SM_UBA_Pannels_03` already uses `MI_Umbra_Screen3` (radar). |
| `NS_Umbra_Hologram` | Old `MI_LightRaysBasement` | Repoint PRay and ProjectionRay imports. |
| `MI_alienbird01`, `MI_AlienSpider01`, `MI_AlienCentipede01` | Old `MI_Camper_Cust` and `MI_Camper_Cust_DS` | Non-static. Remove the override opacity flag. `OpacityMaskClipValue=0.3333` without override. |
| Trees | Old `MIM_Simple_TreeTrunk` | Avoid the `Disable Pink Dissolve` override. |
| Buildings | Old `MI_Asy_BallGame_01` | Replace debug textures with `T_Com_PaintedWoodWhite_BC`, `T_Com_IronMetal_A_N` and `T_Com_MetalPainted_B_HRM` (or `T_COM_MetalPaintedClean_ORM`). Alias `HRM\ORM Map`. |
| `MI_UBA_HumanTechMain1` | Old `MIM_Simple_01` + `MI_BRL_TPL_Column_02` | Same texture replacements. |
| `MI_UBA_CarnivorePlant_01`, `CarnivoreBark_01/02` | Old donors `MI_BRL_MD_WoodLogsChopped`, `MI_Asylum_Chapel_CarpetDmg_...` | Copy vectors. Set `MIM_BlendMapRgb` colours to neutral. Use real `T_UBA_Carnivore*` textures. |
| `MI_UBA_BigLeafPurple_01_RGB` | Old `MI_Foliage_v2_Masked`, Extras `MI_BRL_Larch_Leaves_01` | Alias maps to `Main_BaseColor`, `Main_Normal` and `Main_ORM`. White `Main_BaseColorTint`. |
| `MI_UBA_VegetationBlocker_01` | Old `MI_ECL_WoodDesk_Office_01` | `T_UBA_PurpleBark__01_*`. Neutral `\|     Tint Opacity Map`. |
| `MI_UBA_Parasite_01_Interactable`, `MI_UBA_Parasite_01` | Old `M_Simple_InteractableObject` and `M_Simple` | `\|     Intensity ....`: 2.86592 → 0.05 and 0.1. |
| `MI_UBA_AlienTech*_moss` | Old `MI_Mtr_Concrete_01` values | `Blending Intensity ..=12.2`, `Blend Min ..=0.024242`, `Blend Max ..=0.287746`, `Blend Contrast ..=4.055842`. |
| `MI_UBA_LandmarkPlant_Body_01`, `Flesh_01` | Old `MIM_Simple_InteractableObject`, donor `MI_Pallet_02` | Skeletal-compatible. Copy Extras, StaticParameters and BaseProps. Alias `\|     Tint Map Intensity`. |
| `MI_UBA_AlienTech_Cubes_01`, `MI_UBA_AlienTech_Cubes_Moss` | Old blend master default | `\|     Tint Opacity Map` was null with `Use Tint Opacity Map=True`; set to `Black` (`/Game/Textures/Environment/Tiles/Black`) to avoid `T_RgbMaskWithAlpha_Default` BLEND texture. |

### 10.3. Artifacts and backups

| Artifact | Path |
|---|---|
| Final deployed pak | `E:\DBD 6.7.2 PS\DeadByDaylight\Content\Paks\pakchunk9303(Toba Landing)-WindowsNoEditor.pak` |
| Map-related pak numbers | `9300` Streaming Lobby Base, `9301` Custom Lobby, `9302` Hawkins Laboratory (reserved; next backport), `9303` Toba Landing (Umbra), `9304` Nostromo Landing (reserved; next map in release chronology) |
| Built pak copy | `...\Temp\opencode\pakchunk9303_new_20261221j.pak` (1,723 files, 223,589,205 bytes) |
| Pak list | `...\Temp\opencode\umbra_pak_list.txt` (1,723 entries) |
| Config | `E:\DBD 6.7.2 PS\DeadByDaylight\Content\AssetRegistryAddons.txt` |
| ASI | `E:\DBD 6.7.2 PS\DeadByDaylight\Binaries\ASI Mods\DBDAssetRegistry.asi` and `.pdb` |
| ASI source | `C:\Users\Cranch\Documents\Visual Studio Projects\DBDAssetRegistry\DBDAssetRegistry\AssetRegistryAddons.cpp` |
| Exe | `E:\DBD 6.7.2 PS\DeadByDaylight\Binaries\Win64\DeadByDaylight-Win64-Shipping.exe` |
| Icon backup | `...\umbra_removed_backup\DeadByDaylight\Content\UI\UMGAssets\Icons\Maps\Umbra\iconMap_Uba_Level01.uasset` and `.uexp` |
| DLC ProceduralMaps | `...\Game\Umbra\Umbra\DeadByDaylight\Content\Data\Dlc\Umbra\ProceduralMaps.uasset` and `.uexp` |
| Backups | `umbra_removed_backup`, `umbra_replaced_backup` (`manifest.tsv`), `umbra_k32_original_backup`, `umbra_anim_original_backup`, `umbra_gen_original_backup`, `umbra_materials_original_backup`, `old_sources_raw` |
| Guides | `HowToBackportAMap_EN.md`, `HowToBackportAMap_RU.md`, `HowToBackportAMap_CN.md` (illustrated human guides), `HowToBackportAMap_ForAIAgents.md` (this file), `Map_Backporting.md` and `Map_Backporting_AI.md` (Russian session notes) |

### 10.4. Umbra final numbers

- Export: 1,187 assets, 2,670 files + manifest.
- Closure without killer DB: 908 assets.
- In 6.7.2: 180 identical and 49 changed. Strict mode excludes all 229.
- New from export: 679. Added from 7.0.0 Paks: 70. Removed because they are reachable only through overrides: 6. Recovered missed packages: 3.
- Strict total: 746 assets + 10 Wwise files = 1,709 files, about 600 MB.
- Old packages backed up: 94 (+ 6 new).
- Final pak: 1,723 files, 223,589,205 bytes.
- Runtime: 56/56 tiles, 43/43 spawned, `BuildingDone`. 19 themes and 40 rows. `Uba_Level_01` is row 0 with `SortingIndex=20`. The icon is restored.
- Material audit: 142 rows, 0 bad static flags. 0 imports to removed masters. 0 material or shader errors. 0 skeletal usage warnings.

---

## 11. Troubleshooting matrix

| Symptom or situation | Cause | Fix |
|---|---|---|
| The game does not see the theme or map. | No AssetRegistry entry. Or the `ContentScheduleManager` cache was built before the late scan. | Add `AssetRegistryAddons.txt` and `DBDAssetRegistry.asi`. Call refresh `0x46CF4F0` after the scan of `TiledMaps/Completed`. Check `Refreshed ... result true`. |
| The map is in `ProceduralMaps` but not in Custom Game. | The theme map `+0x48` has no theme. `GetAvailableMaps` uses the non-empty cache. | Call refresh `0x46CF4F0`. Make sure the DLC `ProceduralMaps` and icon exist. |
| The map row exists in `ProceduralMaps`, but the map is absent from Custom Game; log has `UDataTable::FindRow : 'ID' requested row '<DlcID>' not in DataTable`. | `DlcIDString` in the theme row or `ProceduralMaps` row is not a valid 6.7.2 DLC ID (for example, a 7.6.2-only ID such as `Wormhole` or an unrelated DLC ID). | Set the theme row `DlcIDString` to empty/`None` (standard themes) and the `ProceduralMaps` row `DlcIDString` to `"0"` (standard maps), or use a DLC ID that exists in 6.7.2. Do not use an unrelated DLC ID. |
| Tiles are not in `Tiles to load before sort`. Only `00-Common` loads. | Cooked scan `FAssetData` has no `ParentClass` tag. `UObjectLibrary` filters the records. | Cache `FAssetData` for `/Game/Blueprints/Tiles/...`. Inject the records in `GetAssetDataList`. Check `Cached` and `Injected` logs. |
| The map tile has no icon. | The cleanup removed the icon as UI junk. | Restore `iconMap_Uba_Level01.uasset` and `.uexp` into staging and the pak. |
| `Pak was not signed!` or `Invalid format!` | The file is a renamed zip, or the signature check is on. | Use UnrealPak. Use the patched exe. Do not use a foreign `.sig`. |
| The map is empty or cells stay empty. | Matching tiles are missing, or the theme tiles did not load. | Check `TilePath`, `Blueprints/Tiles/<theme>/*`, `00-Common` and `LevelGen_ThemePropertiesDB`. Inspect the map in the planner. |
| Missing package warnings for `BP_TL_Fr_LD` or `BP_Umbra_MazeWall1/2`. | Stale editor-only soft references exist in neither game. | Ignore them or clear the soft references. Do not add dummy packages. |
| Missing `AB_Escape_Umbra` or `BP_AlienBird01`. | The depth-1 export missed transitive dependencies. | Extract the packages from the 7.0.0 Paks with `UmbraExtract`. |
| Missing `MI_Umbra_LogoScreen_2/3` or `NS_Umbra_DustDebris_Small_2`. | An ASCII scan missed FName numbers or UTF-16 references. | Audit with UAssetAPI, `FName.ToString()` and UTF-16. Restore the packages. |
| Umbra has no sound. | The Wwise `.bnk` and `.xml` files are not in the pak. | Extract `WwiseAudio/Windows/{AMB_21,Alien*_T21}.{bnk,xml}`. |
| Crash: `Could not find SuperStruct GetStaticMesh ...`, `/Script/TheK32`. | `K32KillerPodRestrictedZoneBox` inherits a missing native class. | Reparent to `/Script/Engine.Actor`. Use CDO `Default__Actor`. Make `GetStaticMesh` standalone. Change the parent import to `Actor.K2_GetActorLocation`. |
| Crash: `Could not find SuperStruct AnyPlayerInRangeAnimInstance ...`. | The AnimBPs inherit a missing `/Script/DBDAnimation` class. | Reparent to `/Script/Engine.AnimInstance`. Add the properties. Fix `FFieldPath.ResolvedOwner`. Keep the value `false` (idle and closed). |
| `BlockFeedbackComponent` or `WindowLowerSideOffset` errors. | New `WindowStandard_C` imports a missing component. | Redirect `BlockFeedback_GEN_VARIABLE` to `Default__WindowStandard_C`. Remove CDO dependency `-3`. |
| Hang at 95%: `Spawn waiting on interactable [GeneratorStandard_C] 0/4`. | New tiles have no `ObjectSpawnModifier` on the generator spawn point. | Add the `GeneratorStandard_C` modifier to `TileSpawnPoint#23` in 24 tiles. Use `GeneratorNoPole_C` for `BP_TL_Fr_MD_203` and `BP_TL_Lm_SpaceRover`. Add imports and `CreateBeforeSerializationDependencies`. |
| `EscapeDoor actor not found`. | `BP_UBA_Escape01_C` is not in old `EscapeTypeActors`. | Append `BP_UBA_Escape01.BP_UBA_Escape01_C` to old `ProceduralGenerationData` `EscapeDoor` (13 → 14). Restore `BP_TL_Bd_Escape201`. Remove Static mobility on DoorPanelB..J. Fallback: `BP_IND_Escape_01_C`. |
| More than 1 basement spawner or missing type 15. | `BP_TL_St_Shack` `ActorSpawner_141` has type `MeatLocker_Big`. | Change the type to `Basement_Attachments` (15). |
| Materials use the default material. Log: `uncooked shader map ID` or `Can't compile`. | New cooked `Extras` does not match 6.7.2 shaders. | Adapt each MI to old donor `Extras`, `StaticParameters` and base properties. Remove the new masters. Repoint imports. Set `bHasStaticPermutationResource=True`. |
| Wrong visuals: neon colours, missing layers, glow or flower WorldGrid. | Old master debug defaults, different parameter names or scales. A skeletal usage flag is missing. | Copy missing vectors. Replace debug textures. Alias or rename parameters. Use old donor values. Reparent the LandmarkPlant to a skeletal-enabled master. |
| A debug texture with the word BLEND appears on cubes or blend materials. | An enabled `Use ... Map` switch with a null texture parameter falls back to old master default `T_RgbMaskWithAlpha_Default`. | Set `\|     Tint Opacity Map` to `Black` (`/Game/Textures/Environment/Tiles/Black`) on `MI_UBA_AlienTech_Cubes_01` and `_Moss`; check parameter names include the `\|     ` prefix. |
| A monitor shows a tiled grid of animation frames, a tiny logo, a shaking logo, or the Skull Merchant overlay covers the screen. | The screen MI still uses old 7.0.0 parameters; `SubUV_Scale` is wrong; `OverlayVisibility` defaults to `1` with `T_Ind_Camp_VideoUI_WIP`; 15×15 `T_Umbra_Camp_Logo_Anim6` hold frames jitter. | Rebuild from old `MI_Ind_Camp_Screen_Logo` or `MI_Ind_Camp_Screen_ScrollCode`. Use `T_Umbra_Camp_Logo_Anim` (8×8), `SubUVImages_X/Y=8`, `SubUV_Scale=1.0` (`visible UV = 1 / (SubUV_Scale * SubUVImages)`), `SubUV_Playrate=0.26`/`0.21`, `ScreenEmissiveIntensity=0.35`. Zero `GlitchDistortion`, `GlitchDistortion_PanSpeed_X/Y`, `GlitchDistortion_Offset_X/Y` and set `GlitchDistortion_Tiling_X/Y=1`. For the blue radar-grid background set `SubUV_Tint=(0.55,0.8,1.0,1)`, `Overlay=T_UBA_ScreenDisplay03_02_BC`, `OverlayColor=(0.006,0.016,0.06,1)`, `OverlayVisibility=1`, `OverlayPulse_Max/Min=1`, `OverlayPulse_Speed=0`, `Overlay_Tiling_X/Y=1`. |
| A corpse helmet visor shows the glowing BLEND text. | `MI_UBA_CorpseS37_Helmet_01` has an `Extras` permutation from a donor with `Use Emissive Map ....=True`; old `M_Simple` samples `Emissive Map ....` = `T_RgbMaskWithAlpha_Default`. | Copy `Extras` + `StaticParameters` from old `MI_ECL_LightFixture_Off_02` (98154 bytes, hash prefix `F7476DC14A2009CF`, `Use Emissive=False`). Do not use the `Use Emissive=True` / `Use BaseColor Alpha as Emissive=True` donor `MI_MTR_EntranceLights_On_01` (99031 bytes) because its permutation samples `Emissive Map`. |
| The radar screen scrolls upward. | `BaseTexture_PanSpeed_Y=0.03` and `SteppedPanSpeed=5` were copied from the ScrollCode donor. | Set `BaseTexture_PanSpeed_Y=0` and `SteppedPanSpeed=1` on `MI_Umbra_Screen3` (and `Screen2`). |
| The blue logo screen is overexposed and the logo is invisible. | The additive blue overlay is too bright (`OverlayColor` near `(0.12,0.32,1.0)`) or `ScreenEmissiveIntensity` is too high. | Use a dark blue `OverlayColor=(0.006,0.016,0.06,1)`, keep `SubUV_Tint=(0.55,0.8,1.0,1)`, set `ScreenEmissiveIntensity=0.35`, and set `OverlayPulse_Max/Min=1`, `OverlayPulse_Speed=0`. |
| The logo screen background looks like noisy fog and does not fit the monitor. | The overlay uses `T_Perlin_Noise_M` (cloudy noise) instead of a screen texture. | Set `Overlay=T_UBA_ScreenDisplay03_02_BC` (`/Game/Textures/Environment/Umbra/Props/T_UBA_ScreenDisplay03_02_BC`), `OverlayColor=(0.006,0.016,0.06,1)`, `OverlayVisibility=1`, `Overlay_Tiling_X/Y=1`. This gives a static dark-blue radar-grid background. |
| `AttachTo ... is not static` on a DoorPanel. | A movable panel has a Static mobility override. | Remove the Static overrides in `BP_UBA_Escape01` DoorPanelB..J. |
| Wrong or missing Umbra lighting. | The shared `LightData` has no Umbra row, or a map mod overrides the global `LightData` and drops the Umbra row. | Use the shared `Procedural Data` pak (`pakchunk9399(Procedural Data)-WindowsNoEditor.pak`) that contains the generalized `LightData` and `ProceduralGenerationData`; do not override them per map mod. Add the lighting Blueprint and sky textures, and keep old `BP_Sky_Post`. If a row is missing, rebuild it from `Blueprints/GameplayElements/Lighting/BP_<Theme>_Lighting*` paths. |
| `TileSets` or `NumberedTile` is different. | New `NumberedTile` is 10×30 and uses `NumberedTile02`. Other tilesets changed. | Do not overwrite these files in the game pak. Restore them only for the planner when necessary. |
| Conflict with another mod. | Both mods use the same paths, or the other mod has a higher chunk. | Use the next unused number in the chronological `93XX` map sequence, above the conflicting mod. Do not reuse `9300`–`9304`. Check the load order. |
| Old `Data/Dlc/Umbra` conflict. | In 6.7.2, Umbra is End Transmission. | Add only map-specific tables. Do not overwrite `DlcDB` or other DB files. |
| You need the map but not the lobby. | `LobbyUmbra.umap` is in the 7.0.0 base Paks, not in the DLC map export. | Treat the lobby separately. The playable map does not need the lobby. |
| `Missing shader resource for hash ...`. | Unrelated old shader library entries. | Ignore these lines. |
