# 如何将 Dead by Daylight 地图移植到旧版本

### 从 DBD 7.0.0 到 DBD 6.7.2 — 图文实战指南

**语言：** [English](HowToBackportAMap_EN.md) · [Русский](HowToBackportAMap_RU.md) · **中文** · [AI 事实表](HowToBackportAMap_ForAIAgents.md)

![移植 Dead by Daylight 地图](guide_assets/cn/01_hero.png)

> **关于本指南。** 本指南说明如何把新的 7.0.0 游戏中的程序化 Dead by Daylight 地图移植到旧的 6.7.2 游戏。指南使用真实的 **Umbra（`Uba_Level_01`）** 移植作为示例。它解释每个步骤，并展示游戏中的结果。
>
> **重要：** 地图移植不是一键任务。你必须检查、修补、打包并测试 cooked 资源、Blueprint、材质、DataTable 和游戏缓存。

**参考移植**

| 项目 | 值 |
|---|---|
| 新游戏 | DBD 7.0.0，构建 `784_1244155` |
| 旧游戏 | DBD 6.7.2，构建 `779_1221106` |
| 地图 | Umbra |
| 地图模板 | `Uba_Level_01` |
| 瓦片文件夹 | `21-Umbra` |
| 最终模组包 | 一个带较高 chunk 编号的 `.pak` |
| 最终包大小 | 1,723 个文件，223,589,205 字节 |
| 最终测试结果 | 已加载 56/56 个瓦片。已生成 43/43 个 Actor。已到达 `BuildingDone`。19 个主题和 40 行地图。0 个材质或 SuperStruct 错误。 |

---

## 目录

1. [地图不是一个文件](#1-地图不是一个文件)
2. [工作流程](#2-工作流程)
3. [从 7.0.0 导出文件](#3-从-700-导出文件)
4. [选择地图文件](#4-选择地图文件)
5. [修复 6.7.2 中的 Blueprint 错误](#5-修复-672-中的-blueprint-错误)
6. [让材质适配旧着色器](#6-让材质适配旧着色器)
7. [让游戏找到地图](#7-让游戏找到地图)
8. [打包、启动和验证](#8-打包启动和验证)
9. [检查清单和故障排除](#9-检查清单和故障排除)
10. [附录：文件、备份和术语](#10-附录文件备份和术语)

---

## 1. 地图不是一个文件

Dead by Daylight 地图不是一个 `.umap` 文件。地图是一组资源。所有资源必须协同工作。

![Dead by Daylight 地图的组成](guide_assets/cn/02_anatomy.png)

### 地图模板

地图模板是一个 `PaperTileMap` 资源：

```text
DeadByDaylight/Content/ProceduralLevelGeneration/TiledMaps/Completed/21-Umbra/Uba_Level_01.uasset
```

模板有 4 层或 5 层：

| 层 | 值 |
|---|---|
| `Type` | `0 None, 1 Blocker, 2 Any, 3 Forest, 4 Building, 5 Maze, 6 Landmark, 7 Signature` |
| `Path` | `0 None, 1 Straight, 2 DeadEnd, 3 Corner, 4 Crossroads, 5 TJunction, 6 OrientationOnly, 7 Unspecified` (+8 OrientedCrossroads) |
| `Density` | `0 Unspecified, 1 Light, 2 Moderate, 3 Heavy, 4 Empty` |
| `Number` | 组或领域编号。当 `Number > 0` 时，`realm = ceil(Number / 10)`。 |
| `Variation` | 可选层。 |

单元格值 = 瓦片索引 + 1。值 0 表示空单元格。`Path` 层中 `PackedTileIndex` 的高位保存旋转：`0xA` = 90°，`0xC` = 180°，`0x6` = 270°。

**重要：** 模板只保存数字。模板没有瓦片名称。游戏加载主题瓦片池和共享瓦片。然后游戏按类型、路径、密度、编号、尺寸、间距、最大数量和权重选择瓦片。

因此，你必须包含**完整的主题瓦片池**。不要只包含你认为模板会使用的单元格。游戏把 escape 瓦片（`AEscapeTile`）与普通瓦片池分开处理。

### 瓦片池

```text
DeadByDaylight/Content/Blueprints/Tiles/21-Umbra/      # 32 个资源：31 个瓦片 + BP_UBA_AssestList
DeadByDaylight/Content/Blueprints/Tiles/00-Common/     # 共享瓦片（6.7.2 中已有）
DeadByDaylight/Content/Blueprints/Tiles/TileBase01     # 基类（6.7.2 中已有）
```

### 主题行

`Data/Dlc/Umbra/LevelGen_ThemePropertiesDB` 是一个 DataTable。Umbra 行包含以下字段：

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
SubstitutionElements = [ ... ]      # 示例：BP_SmallMeatLocker_Umbra
DlcIDString = Quantum
```

`TilePath` 和 `MapPath` 是文件夹名称。它们不是完整路径。`SubstitutionElements` 和 `AudioThemeSoundBank` 是软引用。DataTable 也是依赖项来源。

> **注意：** 在 6.7.2 中，文件夹 `Data/Dlc/Umbra` 属于另一个 DLC（End Transmission）。不要覆盖 `DlcDB`、`CharacterDescriptionDB`、`CustomizationItemDB` 或其他 DB 文件。只把地图需要的表放入模组。

### 选择行和图标

Custom Game 地图列表还需要两个项目：

- 地图的 `ProceduralMaps` 行。在最终修复中，这一行位于 **DLC 作用域**表：`/Game/Data/Dlc/Umbra/ProceduralMaps`。该表只包含 `Uba_Level_01`。不要覆盖全局 `/Game/Data/ProceduralMaps`。
- 地图图标：`UI/UMGAssets/Icons/Maps/Umbra/iconMap_Uba_Level01.uasset` 和 `.uexp`。图标是一个没有导入的 `Texture2D`。

该行包含 `SortingIndex = 20` 和缩略图路径 `UI/Icons/Maps/Umbra/iconMap_Uba_Level01.png`。清理文件时不要删除图标。

### 依赖项和声音

包含模板、瓦片、道具、DataTable 和图标引用的所有资源：网格体、材质、纹理、Niagara、动画 Blueprint 和音频事件。还要包含 Wwise 文件：

```text
DeadByDaylight/Content/WwiseAudio/Windows/<Bank>.bnk
DeadByDaylight/Content/WwiseAudio/Windows/<Bank>.xml
```

对于 Umbra，添加 `AMB_21`、`AlienBird_T21`、`AlienCentipede_T21`、`AlienFlower_T21` 和 `AlienSpider_T21`（5 个 `.bnk` 文件和 5 个 `.xml` 文件）。

### 容易遗漏的游戏要素

- **光照：** 游戏通过 `Blueprints/GameplayElements/Lighting/LightData` 按主题名称选择光照。
- **出口：** 类必须在 `ProceduralGenerationData.EscapeTypeActors`（`EscapeDoor` 列表）中。如果类缺失，游戏会拒绝生成器。
- **发电机：** 游戏通过 `TileSpawnPoint#23` 上的 `ObjectSpawnModifier` 查找发电机。仅有一个组件标签不够。
- **地下室：** 附件生成器使用 `EGameplayElementType::Basement_Attachments`（15）。`MeatLocker_Big` 是真正的地下室生成器。
- **地图列表：** 地图需要图标和 `ProceduralMaps` 行。缺少这些项目时，地图不会出现在 Custom Game 列表中。

---

## 2. 工作流程

![移植工作流程](guide_assets/cn/03_pipeline.png)

移植包含七个步骤：

1. 从 7.0.0 导出 DLC。
2. 构建地图的依赖图。
3. 与 6.7.2 比较文件。
4. 构建严格暂存区。
5. 修补并适配资源。
6. 打包并部署模组。
7. 注册资源并刷新游戏缓存。

> **主要规则：** 不要覆盖已有的 6.7.2 包。只有在必要时，才对旧基础包做最小修补。在 Umbra 移植中，只有三个旧包收到修补：`LightData`、`ProceduralGenerationData` 和 `BP_UBA_Escape01`。

### 开始之前

- 记录源版本、目标版本和所有路径。
- 备份 `AssetRegistryAddons.txt`、ASI 文件、之前的模组包，以及你更改或删除的所有资源。
- 确保 6.7.2 可执行文件接受未签名的包。确保 ASI 插件可以加载。
- 将暂存文件夹放在游戏 `Content` 文件夹之外。对于 Umbra，使用 `...\Steam Depot Downloader\Game\Umbra\Umbra`。

---

## 3. 从 7.0.0 导出文件

### 使用 DBDDlcExtractor

1. 选择 **7.0.0** 的 `DeadByDaylight\Content\Paks` 文件夹。
2. 选择引擎 UE 4.27。如果该构建需要，添加 AES 密钥或 `.usmap`。
3. 选择 DLC（`Umbra`）。
4. 选择引用深度：
   - `0` 只导出 DLC 文件。
   - `1` 导出 DLC 文件和直接引用。这个选项很快，但不完整。
   - `full` 导出传递闭包。只要可能，就为地图使用这个选项。
5. 检查 `manifest.txt`。它必须显示 `[Failed: 0]`。

Umbra 深度 1 导出包含：

```text
1187 assets (735 DLC files + 452 referenced)
2670 files on disk (.uasset/.uexp/.ubulk) + manifest.txt
```

深度 1 遗漏了这些资源，例如：`AB_Escape_Umbra`、`BP_AlienBird01/02`、`BP_Alienspider01`、`BP_AlienCentipede01_TL_Fr_HD_201_B1`、`MI_Audio_Concrete`、`T_Decal_Crack4_01_BC/N`、`SK_UBA_ExitDoor_01_REF`、`SK_UBA_Hook_01_REF` 和 `AB_SmallMeatLocker_Umbra`。导出也不包含 Wwise `.bnk` 或 `.xml` 文件。

导出包含许多你不需要的文件：UI、角色、技能、附加品、外观、对话、大厅内容、K32 杀手内容和与地图无关的 `Data/Dlc/Umbra/*DB` 文件。

### 查找缺失文件

- **文件在 7.0.0 的 Paks 中，但不在 6.7.2 中：** 提取该文件。自定义提取工具（`UmbraExtract`）读取包列表。它从 Paks 中提取 `.uasset`、`.uexp`、`.ubulk`、`.bnk` 和 `.xml` 文件。它保留 `DeadByDaylight/Content/...` 结构。包匹配不区分大小写。
- **文件在两个游戏中都不存在：** 该引用可能是仅编辑器使用或过期的软引用。除非游戏日志表明该文件必需，否则忽略该引用。
- **你必须检查或更改模板：** 在 **DBDProceduralPlanner** 中打开模板。从 Paks 加载归档。在 2D 或 3D 视图中打开模板。编辑模板。导出 `Game package`（`.uasset` 和 `.uexp`）。
- **你必须检查 DataTable 或包：** 使用 `PakDump` 列出或转储 Paks 中的文件。使用 `DumpAsset` 通过 UAssetAPI 转储本地包的导入和属性。

### 其他工具

- **UAssetAPI 1.1.0：** 一个 .NET 库。它读写 UE 4.27 包。所有自定义修补器都使用这个库。
- **CUE4Parse 1.2.2：** 挂载 Paks，用于文件列表、哈希和原始提取。
- **FModel：** 浏览 Paks 和 `/Game/...` 路径。运行时注册表模组接受 FModel 路径格式（`DeadByDaylight/Content/...`）并转换它。
- **UnrealPak（UE 4.27.2）：** 创建并验证 `.pak` 文件。Eefernal 包装器可以从 `PackagingArguments.txt` 发送 Oodle 参数。
- **Dumper-7：** 生成的 SDK。它提供类布局和偏移。
- **MinHook：** 运行时 ASI 使用的 hook 库。
- **分析工具：** Capstone、pefile、Python、ctypes、dbghelp 和 PowerShell。这些工具用于查找偏移和分析函数。

### 自定义辅助工具

这些辅助工具是 `C:\Users\Cranch\AppData\Local\Temp\opencode` 中的小程序。

| 工具 | 功能 |
|---|---|
| `PakDump` | 列出并转储 Paks 中的文件。 |
| `UmbraImports` | 从本地 `.uasset` 文件读取依赖引用。它读取导入、递归属性和软路径。 |
| `UmbraExtract` | 从新 Paks 中提取选定的包和 Wwise 文件。 |
| `UmbraDeps` | 通过 SHA-256 将本地包与旧游戏比较（`.uasset`、`.uexp`、`.ubulk`）。 |
| `AuditRefs` | 查找缺失引用和 `/Script/...` 导入。它也处理 FName 编号和 UTF-16 字符串。 |
| `PatchK32` | 将 `K32KillerPodRestrictedZoneBox` 从缺失的 `/Script/TheK32` 重新挂接。 |
| `PatchUmbra`、`PatchUmbraGen` | 修补 Blueprint、发电机生成修饰器、地下室类型和 escape 瓦片。 |
| `PatchLighting` | 将 `Umbra` 光照描述复制到旧 `LightData`。 |
| `ProcMapsTool` | 创建单行 DLC `ProceduralMaps` 表。 |
| `UmbraAdapt` | 主要材质适配器。模式：`adapt`、`verify`、`scanmats`。它还有用于克隆、重命名和别名参数的辅助功能。 |
| `DBDAssetRegistry`（ASI） | 扫描运行时 AssetRegistry。注入瓦片缓存。刷新 `ContentScheduleManager`。 |
| `MapSelProbe`、`ProcMapsProbe`、`DBDTestTeleport` | 临时测试工具。测试后删除这三个工具。 |

---

## 4. 选择地图文件

DLC 导出包含的文件比地图需要的多。使用以下步骤选择地图文件。

### 步骤 1：设置地图根节点

对于 Umbra，使用这些根节点：

```text
DeadByDaylight/Content/ProceduralLevelGeneration/TiledMaps/Completed/21-Umbra/Uba_Level_01
DeadByDaylight/Content/Blueprints/Tiles/21-Umbra/*
DeadByDaylight/Content/Blueprints/Props/21-Umbra/*
DeadByDaylight/Content/Data/Dlc/Umbra/LevelGen_ThemePropertiesDB
```

**不要**将 `Data/Dlc/Umbra/LevelGen_KillerItemDependenciesDB` 放入仅地图的移植。该表描述 K32 杀手力量物品：`VE_K32Power`、`BP_K32ItemBox`、`BP_K32ItemBoxSpawnerWeightStrategy` 和 `K32_TunableValue`。K32 在 6.7.2 中不存在。

### 步骤 2：跟踪所有引用类型

UE 4.27 包包含不同类型的引用：

- **硬导入：** `UAsset.Imports` 中类为 `Package` 的项。名称以 `/Game/`、`/Engine/`、`/Niagara/` 或 `/Wwise/` 开头。
- **软引用：** `SoftObjectPropertyData` 和 `SoftObjectPathPropertyData`。在 UE 4.27 中，路径位于 `AssetPath.AssetName`，格式为 `/Game/.../Asset.Asset`。递归遍历结构体、数组、映射和集合。
- **DataTable：** `DataTableExport` 不是带 `Data` 的普通导出。单独遍历行。你也可以扫描包名称映射中的 `/Game/...`。该扫描给出更多引用，包括仅编辑器使用的引用。
- **`.uexp` 字符串：** 扫描可达 `.uexp` 文件中的 `/Game/`、`/Engine/`、`/Niagara/` 和 `/Wwise/`。该步骤找到 `.uasset` 名称映射中没有的字符串。
- **FName 编号：** 引用可以使用基础名称和编号。例如，`MI_Umbra_LogoScreen` 编号为 3 表示 `MI_Umbra_LogoScreen_2`。编号 4 表示 `_3`。某些引用是 **`.uexp` 中的 UTF-16 字符串**，例如 `NS_Umbra_DustDebris_Small_2`。纯 ASCII 扫描遗漏了 `MI_Umbra_LogoScreen_2`、`MI_Umbra_LogoScreen_3` 和 `NS_Umbra_DustDebris_Small_2`。从删除备份中恢复这些包。始终使用 UAssetAPI 导入和属性、`FName.ToString()` 以及 UTF-16 扫描。

在比较之前规范化每个引用：

| 逻辑路径 | 包路径 |
|---|---|
| `/Game/...` | `DeadByDaylight/Content/...` |
| `/Engine/...` | `Engine/Content/...` |
| `/Niagara/...` | `Engine/Plugins/FX/Niagara/Content/...` |
| `/Wwise/...` | `DeadByDaylight/Plugins/Wwise/Content/...` |
| `/Script/...` | 原生模块。包匹配时忽略它。 |

移除 `:subpath` 和 `.Object` 后缀。使用小写进行比较。

### 步骤 3：构建闭包并分类引用

从根节点对本地导出执行广度优先搜索（BFS）。对于 Umbra，BFS 在 1,187 个资源中找到了 **908 个资源**。

导出之外的引用分为三组：

1. **包存在于 6.7.2：** 基础游戏满足该引用。
2. **包存在于 7.0.0 Paks，但不存在于 6.7.2：** 这是新依赖项。提取并添加它。
3. **包在两个游戏中都不存在：** 引用已过期或仅编辑器使用。忽略它。对于 Umbra，有 9 个这样的引用：

```text
Audio/SoundBanks/AMB                         （FName 解析伪影；真实包是 AMB_21）
Blueprints/Props/21-Umbra/BP_Umbra_MazeWall1
Blueprints/Props/21-Umbra/BP_Umbra_MazeWall2
Blueprints/Tiles/21-Umbra/BP_TL_Fr_LD
Blueprints/Tiles/21-Umbra/BP_TL_Fr_MD
Blueprints/Tiles/21-Umbra/BP_TL_Wl_Maze
Effects/Materials/MI_Spark_Level
Effects/VectorField/Environment/Asylum/VF_ChapelDust
Meshes/InteractableObjects/SpecialEvents/7thAnniversary/BP_7th_Basement_Deco_7thAnniversary1
```

### 步骤 4：与 6.7.2 比较

1. 列出旧游戏的包。
2. 将导出闭包中的每个包与旧游戏比较。对每个扩展名使用 SHA-256：`.uasset`、`.uexp` 和 `.ubulk`。
3. 将每个包放入一组：
   - **identical：** 所有扩展名匹配。移除该包。
   - **changed：** 旧包存在，但不同。默认情况下，**不要覆盖**它。6.7.2 游戏使用自己的版本。
   - **new：** 包不在 6.7.2 中。该包是候选。

对于 Umbra，908 个包中有 229 个已存在于 6.7.2：180 个 identical 和 49 个 changed。完整更新所有已更改的旧包会添加 147 个包。该更新还会添加角色材质、逃生者 AI、技能和其他无关文件。不要执行完整更新。

### 步骤 5：构建严格暂存区并移除未使用文件

从导出中的新包开始（Umbra 为 679 个）。跟踪每个引用：

- 包在旧游戏中缺失，且不在暂存区中：从 7.0.0 Paks 中提取该包。添加该包。继续搜索。
- 包存在于旧游戏中，包括 `changed`：停止。基础游戏提供该包。
- 包在两个游戏中都缺失：忽略它。

然后**在不使用覆盖的情况下**重新计算可达性。移除仅通过被覆盖的旧包才能到达的每个新包。对于 Umbra，该步骤移除了 6 个包：

```text
Blueprints/GameplayElements/Interactable/Window/BlockFeedback/BP_WindowBlocker_Audio
.../BP_WindowBlocker_Smoke_Other
.../BP_WindowBlocker_Smoke_Self
.../BP_WindowBlocker_Spikes
Materials/Masters/Environment/MF_overlay_backside
ProceduralLevelGeneration/TiledMaps/Textures/NumberedTile02
```

### Umbra 关键数字

![Umbra 关键数字](guide_assets/cn/04_numbers.png)

| 阶段 | 数量 |
|---|---|
| DLC 导出（深度 1） | 1,187 个资源，2,670 个文件 + manifest |
| 从地图根节点可达（不含 killer DB） | 908 个资源 |
| 6.7.2 中已存在 | 229 个（180 个 identical + 49 个 changed） |
| 导出中的新资源 | 679 个 |
| 从 7.0.0 Paks 添加 | 70 个 |
| 已移除（仅通过覆盖可达） | 6 个 |
| 在 FName/UTF-16 审计后恢复 | 3 个（`MI_Umbra_LogoScreen_2`、`MI_Umbra_LogoScreen_3`、`NS_Umbra_DustDebris_Small_2`） |
| 严格暂存区总计 | **746 个新 `.uasset`** + **10 个 Wwise 文件** = **1,709 个文件，约 600 MB** |
| 此阶段被覆盖的旧 6.7.2 包 | **0** |

清理步骤中的 94 个旧包（来自导出的 49 个 changed + 45 个 direct changed，包括三个 `TileSets`）和 6 个新的被移除包位于 `umbra_replaced_backup`，并带有 `manifest.tsv`。

### 默认排除这些文件

- UI：`UI/UMGAssets/*`、头像、图标、商店背景和祭品。**例外：** 地图图标。
- 角色：`Characters/Slashers/*`、`Characters/Campers/*`、外观和护符。**例外：** 真实的地图依赖项。
- 技能、附加品和物品：`Blueprints/Perks/*`、`ItemAddons/*`、`GameplayElements/Item/*` 和 `Data/ScoreCurves/*`。**例外：** 地图引用的资源，例如 `K32KillerPodRestrictedZoneBox`。
- 地图不引用的音频对话和音频事件。
- 大厅：`*_Lobby`、`LobbyTrees` 和 `LobbyUmbra.umap/.uexp`。大厅是 7.0.0 基础 Paks 中的单独地图。可玩地图不需要大厅。
- 非地图 DB：`DlcDB`、`CharacterDescriptionDB`、`CustomizationItemDB`、`ItemDB`、`ItemAddonDB`、`PerkDB`、`OfferingDB`、`ScoreDB`、`StatusEffectDB`、`SubtitlesDB` 和 `Charms/*`。
- `Data/Dlc/Umbra/LevelGen_KillerItemDependenciesDB` 和 K32 ItemBox 依赖项，除非你也移植 K32。
- `manifest.txt`。
- 每个已存在于 6.7.2 的包（`identical` 或 `changed`），除非你选择有意覆盖。

### 特殊情况

- **`TileSets`：** 6.7.2 有 `DbD_BaseTiles`、`DbD_TypeTyles` 和 `NumberedTile`。7.0.0 更改了这些文件。`NumberedTile` 从 10×20（200 个瓦片，`NumberedTile`）增长到 10×30（300 个瓦片，`NumberedTile02`）。严格模式排除这些文件。游戏不需要它们来加载 `Uba_Level_01`，因为模板保存数字，而不是瓦片链接。如果规划器必须显示大于 200 的编号，只为规划器恢复 `NumberedTile` 和 `NumberedTile02`。不要把它们放入游戏包。
- **旧 `Data/Dlc/Umbra`：** 在 6.7.2 中，该文件夹属于另一个 DLC。只将地图的 `LevelGen_ThemePropertiesDB`（必要时合并行）和地图专用文件放入模组。
- **K32：** Umbra 瓦片和 `BP_UBA_Escape01` 引用 `K32KillerPodRestrictedZoneBox`。保留该包并适配它（见第 5 节）。
- **地图图标：** 如果清理删除了 `UI/UMGAssets/Icons/Maps/Umbra/iconMap_Uba_Level01.uasset` 和 `.uexp`，请恢复它们。
- **DLC `ProceduralMaps`：** 从 7.0.0 的 `ProceduralMaps` 表创建 `/Game/Data/Dlc/Umbra/ProceduralMaps`。只保留 `Uba_Level_01` 行。使用 `ProcMapsTool make`。不要覆盖全局 `/Game/Data/ProceduralMaps`。检查合并后的瞬态表有 42 行并包含 `Uba_Level_01`。

---

## 5. 修复 6.7.2 中的 Blueprint 错误

![Blueprint 修复](guide_assets/cn/06_blueprint_fixes.png)

新的 7.0.0 资源使用 6.7.2 中不存在的原生类和游戏规则。使用以下方法：

1. 启动地图。读取 `DeadByDaylight.log`。
2. 在日志中搜索 `Could not find SuperStruct`、`Couldn't find file for package /Script/...`、`EscapeDoor actor not found`、`Spawn waiting on interactable` 和 `Missing key element type`。
3. 使用 UAssetAPI 转储失败的资源。将导入、导出和属性与 6.7.2 SDK 比较。
4. 修补导入、类父级、CDO 父级、Blueprint 函数、依赖项和字段路径。将原始文件保存在备份中。再次读取包并验证修补。
5. 在启动游戏之前，根据 6.7.2 SDK 审计最终集合中的每个 `/Script/<Module>.<Class>` 导入。

### K32 killer pod 崩溃

**症状：** 游戏崩溃并显示 `Could not find SuperStruct GetStaticMesh to create GetStaticMesh`。日志还显示 `Couldn't find file for package /Script/TheK32`。

**原因：** `Blueprints/GameplayElements/Item/K32Power/K32KillerPodRestrictedZoneBox` 继承 `/Script/TheK32.K32KillerPodRestrictedZone`。该类在 6.7.2 中不存在。Umbra 瓦片和 `BP_UBA_Escape01` 引用该包。不要移除该包。

**修复（`PatchK32`）：**

- 将类导入 `/Script/TheK32.K32KillerPodRestrictedZone` 替换为 `/Script/Engine.Actor`。
- 将 CDO 导入 `Default__K32KillerPodRestrictedZone` 替换为 `Default__Actor`。将 `ClassPackage` 从 `/Script/TheK32` 改为 `/Script/Engine`。
- 将 `GetStaticMesh` 设为独立的 Blueprint 函数（`SuperIndex = 0`）。
- 将导入的父函数替换为现有的 `Actor.K2_GetActorLocation`。

### 动画 Blueprint 崩溃

**症状：** 游戏崩溃并显示 `Could not find SuperStruct AnyPlayerInRangeAnimInstance to create AB_Alienspider01_C`。

**原因：** `AB_Alienspider01` 和 `AB_UBA_LandmarkPlant_01` 继承 `/Script/DBDAnimation.AnyPlayerInRangeAnimInstance`。该类在 6.7.2 中不存在。

**修复：**

- 将两个 Blueprint 重新挂接到 `/Script/Engine.AnimInstance`。将类导入和 CDO `Default__AnyPlayerInRangeAnimInstance` 替换为 `Default__AnimInstance`（`/Script/Engine`）。
- 向生成的类添加两个 Blueprint 属性：`_nearbyRangeCm`（float）和 `_isAnyPlayerInNearbyRange`（bool）。
- 在每个 `FFieldPath`（`ScriptBytecode` 和 `PropertyAccessLibrary.PathSegments`）中，将 `ResolvedOwner` 从导入 `-8` 改为类导出索引（`4` 或 `3`）。

移植不实现接近检测。`_isAnyPlayerInNearbyRange` 保持为 `false`。蜘蛛播放 idle 动画。LandmarkPlant 保持关闭。对于地图来说，这已经足够。

### 窗口反馈组件

**症状：** 日志显示关于 `BlockFeedbackComponent` 或 `WindowLowerSideOffset` 的错误。

**原因：** 新的 `WindowLowerSideOffset` 从新的 `WindowStandard_C` 导入 `BlockFeedback_GEN_VARIABLE`。类 `/Script/DBDGameplay.BlockFeedbackComponent` 在 6.7.2 中不存在。

**修复：**

- 将导入 `BlockFeedback_GEN_VARIABLE` 重定向到现有的 `Default__WindowStandard_C`。设置外部包 `WindowStandard`、`ClassPackage` `/Game/.../WindowStandard` 和 `ClassName` `WindowStandard_C`。
- 从 CDO 的 `SerializationBeforeSerializationDependencies` 中移除依赖 `-3`。

### 加载在 95% 时挂起（发电机）

**症状：** 加载画面停在 95%。日志显示 `Spawn waiting on interactable [GeneratorStandard_C] 0/4`。

**原因：** 新瓦片只用 `ComponentTags=["Generator01"]` 标记发电机 `TileSpawnPoint`（`TileSpawnPoint#23`）。6.7.2 通过 `ObjectSpawnModifier` 查找发电机点，其类继承 `GeneratorStandard_C`。没有该修饰器，游戏在 4 个发电机中找到 0 个。

**修复（`PatchUmbraGen`）：**

- 在所有带 `TileSpawnPoint#23` 的 **24** 个 `21-Umbra` 瓦片中（包括 `BP_TL_St_MainBuilding` 和 `BP_TL_St_Shack`），添加带 `GeneratorStandard_C` 导入的 `ObjectSpawnModifier`。
- 例外：`BP_TL_Fr_MD_203` 和 `BP_TL_Lm_SpaceRover` 使用 `GeneratorNoPole_C`。在 `BP_TL_Fr_MD_203` 中，替换现有的 `BP_Editor_Generator_NoPole_C` 值。
- 将包导入 `/Game/Blueprints/GameplayElements/Interactable/Generator/GeneratorStandard`（或 `GeneratorNoPole`）和类导入 `GeneratorStandard_C`（或 `GeneratorNoPole_C`）追加到导入表末尾。
- 将类添加到 `CreateBeforeSerializationDependencies`。

结果：4/4 个发电机生成。游戏到达 `BuildingDone`。

### 小屋地下室生成器

**症状：** 日志显示 `There are more than 1 basement spawner ...` 和 `Missing key element type=(15) on tile BP_TL_St_Shack`。

**原因：** 在新的 `BP_TL_St_Shack` 中，`ActorSpawner_141`（`BP_Fl_UBA_16x16_Basement_shack`）的类型为 `MeatLocker_Big`。6.7.2 期望 `Basement_Attachments`（15）。于是瓦片有两个 `MeatLocker_Big` 生成器，没有类型 15 的生成器。

**修复：** 将 `ActorSpawner_141` 的 `Type` 改为 `Basement_Attachments`。然后 `basementSpawner02` 是唯一的 `MeatLocker_Big` 生成器（真正的地下室）。

### 出口大门

**症状：** 日志显示 `EscapeDoor actor not found in tile 'BP_TL_Bd_Escape201_C_...'`。

**原因：** 瓦片生成器引用新类 `BP_UBA_Escape01.BP_UBA_Escape01_C`。旧的 `ProceduralGenerationData.EscapeTypeActors` 不包含该类。

有两种方法：

- **回退方法：** 将瓦片中的生成器 `Visualization` 改为旧的 `BP_IND_Escape_01.BP_IND_Escape_01_C`。该方法有效，但显示错误的大门模型。
- **最终方法（地图自己的大门）：**
  1. 从 `umbra_gen_original_backup` 恢复原始 `BP_TL_Bd_Escape201`。原始文件引用 `BP_UBA_Escape01.BP_UBA_Escape01_C`。
  2. 修补模组包中的**旧 6.7.2** `ProceduralGenerationData`。将 `BP_UBA_Escape01.BP_UBA_Escape01_C` 追加到 `EscapeDoor` 列表（13 → 14 项）。
  3. 在 `BP_UBA_Escape01` 中，移除 `DoorPanelB..J_GEN_VARIABLE` 的显式 `Mobility=Static` 覆盖。面板随后继承 `DoorPanelA` 的移动性。没有该更改时，日志显示 `AttachTo ... is not static`。

测试结果：0 个 `DoorPanel` 警告。0 个 `EscapeDoor actor not found` 错误。发电机修复有效。出口打开。逃生有效。

### 过期的软引用

`BP_TL_Wl_Maze_202` 和 `BP_TL_Wl_Maze_204` 有指向 `BP_Umbra_MazeWall1` 和 `BP_Umbra_MazeWall2` 的软引用。这些包在两个游戏中都不存在。警告不是致命的。忽略警告或清除 `SoftObjectPathPropertyData`。

### 光照

**症状：** Umbra 使用 `BP_Lighting_01`，而不是自己的光照。

**原因：** `LightData` 将 `ThemeName` 映射到光照 Blueprint。旧 `LightData` 没有 `Umbra` 行。

**修复（`PatchLighting`）：**

- 将 `Umbra` 描述从新的 `LightData` 复制到**旧** `LightData`。将 `LowMedium` 和 `HighUltra` 设为 `BP_Umbra_Lighting_C`。
- 添加 `BP_Umbra_Lighting`。该 Blueprint 继承旧的 `BP_Sky_Post_C`。
- 添加纹理 `T_UBA_LUT`、`T_Umbra_SKY`、`T_Umbra_SKY_Flowmap`、`T_Umbra_SKY_HDR` 和 `T_Umbra_SKY_Mask`。
- 不要覆盖旧的 `BP_Sky_Post`。新的 `BP_Sky_Post` 添加 flowmap 变量（`Custom vector flowmap`、`Pole to Pole Movement`、`Horizon Tint Falloff`、`Use Additive Flowmap`、`Flowmap Strenght`）并更改 `UpdateMaterials`。没有这些更改地图也能工作（紫色天空和蓝色雾气）。flowmap 改进是可选的。

日志确认：`Lighting : BP_Umbra_Lighting_C_... generated for theme: Umbra, world: ProceduralLevel`。

---

## 6. 让材质适配旧着色器

![材质适配](guide_assets/cn/07_materials.png)

### 问题

新的 7.0.0 材质在 `NormalExport.Extras` 中包含 **cooked 内联着色器映射**。新游戏为 7.0.0 着色器编译了这些映射。6.7.2 没有这些着色器。日志显示 `Tried to access an uncooked shader map ID in a cooked application`、`Invalid shader map ID` 或 `Can't compile ... with cooked content`。然后游戏使用默认材质。

**不要移植着色器。** 将每个材质适配到 6.7.2 的旧 cooked 着色器映射。

### 适配如何工作

Cooked `MaterialInstanceConstant` 将静态着色器资源存储在 `NormalExport.Extras` 中。该块包含自己的 FName 表。在重定向 FName 后，你可以将旧 donor 的 `Extras` 块复制到新包中。你还必须复制正确的 `StaticParameters` 和 `BasePropertyOverrides`。如果这些字段不匹配，基础属性哈希或静态组合可能不正确。

遵循以下规则：

- 每个带有复制 `Extras` 或 `StaticParameters` 的 MI **必须**设置 `bHasStaticPermutationResource = True`。
- 对于有意的**非静态** MI，移除 `bHasStaticPermutationResource` 和 `StaticParameters`。将 `Extras` 清除为 `byte[0]`。
- 没有真正静态资源时，不要将 `HasOverridenBaseProperties()` 设为 true（例如 `bOverride_OpacityMaskClipValue=True`）。此时 `InitStaticPermutation` 会设置 `bHasStaticPermutationResource=true`，并尝试为父主材质构建着色器映射。该操作在 cooked 游戏中失败。
- UAssetAPI 将带数字后缀的名称存储为基础名称和编号。比较 `FName.ToString()`，不要只比较 `.Value.Value`。
- 参数名称必须完全匹配。该规则包括混合和自发光参数上的 `|     ` 前缀。

### 第一遍：让地图加载

使用 `UmbraAdapt`（UAssetAPI）。匹配计划是 `umbra_match_plan.json`（119 条记录）。旧 donor 位于 `old_sources_raw\DeadByDaylight\Content`（85 个包）。

1. **119 个带旧根主材质的静态 MI：** 恢复原始包。将旧 donor 的 `Extras` 和 `StaticParameters` 复制到每个包。设置 `bHasStaticPermutationResource=True`。按根主材质、有效静态开关、组件掩码和基础属性选择 donor。32 个 donor 完全匹配。进行两个基础属性修复：
   - `Effects/Materials/SlasherK32/MI_Umbra_Spores_03`：移除 `bOverride_TwoSided` 和 `TwoSided`。旧 donor `Mi_ConcreteChunksNiagara` 的值为 `TwoSided=false`。
   - `Materials/Instances/Umbra/Vegetation/MI_UBA_BigLeafPurple_01_RGB`：添加 `bOverride_CastMaskedMaterialShadow=True` 和 `CastMaskedMaterialShadow=True`（与 `MI_ASY_Bed_Wire01` 相同）。
2. **`Materials/Lighting/MI_LF_UBA_SmallScreen01`：** 将该 MI 设为非静态。它继承旧主材质 `M_LF_TubeLight` 的着色器映射。移除静态标志和 `StaticParameters`。清除 `Extras`。设置基础属性 `ShadingModel=MSM_Unlit` 和 `OpacityMaskClipValue=0.3333`。
3. **屏幕 MI**（`MI_Umbra_LogoScreen`、`LogoScreen_2`、`LogoScreen_3`、`Screen2` 和 `Screen3`）：重新挂接到旧的 `M_Ind_Camp_ComputerScreen_Master`。
   - `LogoScreen*`：从 `MI_Ind_Camp_Screen_Logo` 复制 `Extras`、`StaticParameters` 和 `BasePropertyOverrides`。
   - `Screen2` 和 `Screen3`：从 `MI_Ind_Camp_Screen_ScrollCode` 复制这些字段。
   - 重命名参数：`Texture` → `BaseTexture`；`Animation Speed` → `SubUV_Playrate`；`Brightness` → `ScreenEmissiveIntensity`；`Emissive` → `ScreenGlowIntensity`；`Glitch Panner X/Y` → `GlitchDistortion_PanSpeed_X/Y`。
4. **全息图：**
   - `MI_Umbra_Hologram_PlanetShip` → 旧的 `M_Base_UnlitTranslucent`。使用 donor `MI_LensFlare_4`。重命名 `Boost` → `Emissive Power` 和 `Color1` → `EmissiveColor`。
   - `MI_Umbra_Hologram_BG` → 直接使用旧的 `MI_LensFlare_4`。该 MI 没有自己的 Extras 或 StaticParameters。使用相同的重命名。复制 BaseProps。
5. **从暂存区移除 4 个新主材质：** `M_Umbra_Screen`、`M_Umbra_Hologram`、`M_Umbra_Hologram_PRay` 和 `M_Umbra_Hologram_ProjectionRay`。
6. **重定向网格体和 Niagara 导入：**
   - `SM_UBA_MainBase_Computers_Blocker_B`、`SM_UBA_MainBase_Int_Left_BigComputer` 和 `SM_UBA_MainBase_Wall_Computer`：将 `M_Umbra_Screen` 改为旧的 `MI_Ind_Camp_Screen_ScrollCode`。
   - `NS_Umbra_Hologram`：将 `M_Umbra_Hologram_PRay` 和 `M_Umbra_Hologram_ProjectionRay` 改为旧的 `MI_LightRaysBasement`。
7. **`Materials/` 之外的 Umbra 动物 MI：** `MI_alienbird01`、`MI_AlienSpider01` 和 `MI_AlienCentipede01`。将它们保留为旧 `MI_Camper_Cust` 和 `MI_Camper_Cust_DS` 的非静态子 MI。移除 `bHasStaticPermutationResource` 和 `StaticParameters`。清除 `Extras`。移除 `bOverride_OpacityMaskClipValue`。将 `BasePropertyOverrides` 设为 `OpacityMaskClipValue=0.3333`，不带覆盖标志。

这一遍之后，地图加载时没有材质编译错误。测试加载了 56/56 个瓦片，生成了 43/43 个 Actor，并到达 `BuildingDone`。

### 视觉检查：让地图外观正确

![视觉检查：之前和之后](guide_assets/cn/08_before_after.png)

右图是 `shot_v5_fix` 截图。

没有错误地加载只是工作的一部分。旧主材质使用不同的参数名称、不同的混合比例和明亮的调试默认值。以下步骤是 `UmbraAdapt` 中幂等的步骤 9–14。

| 区域 | 问题 | 修复 |
|---|---|---|
| **树木** | 另一个视觉模组覆盖这些材质，并使用假的 `MIM_Simple_01_DISABLED` 父级。 | 重新挂接到旧的 `MIM_Simple_TreeTrunk`：`MI_UBA_BubbleGround_A_02`、`Fruit_A_01`、`Tree_A_Bark/Vines`、`Tree_B_Bark/Fruit_01/Vines_01`。 |
| **建筑和道具** | 旧着色器采样了调试默认纹理。 | 改为旧的 `MI_Asy_BallGame_01`。将 `T_Diffuse_Default` 和 `T_DiffuseWithAlpha_Default` 替换为 `T_Com_PaintedWoodWhite_BC`；将 `T_NormalMap_Default` 替换为 `T_Com_IronMetal_A_N`；将 `T_MRH_Default` 替换为 `T_Com_MetalPainted_B_HRM`（对于 `MainBase_Exterior`，使用 `T_COM_MetalPaintedClean_ORM`）。创建别名 `HRM\ORM Map` → `HRM\ORM Map .`。对于 `MI_UBA_HumanTechMain1`，使用旧的 `MIM_Simple_01` 和 `MI_BRL_TPL_Column_02`。 |
| **食肉植物** | 明亮的默认向量（`MIM_Simple_01 BaseColor` 洋红；`MIM_BlendMapRgb` 橙色、绿色和蓝色）以及调试纹理。 | 从旧 donor 复制缺失的向量（`MI_BRL_MD_WoodLogsChopped`、`MI_Asylum_Chapel_CarpetDmg_...`）。将层颜色设为中性。将调试纹理替换为真实的 `T_UBA_Carnivore*`。 |
| **红色锯齿植物：叶子** | `MI_UBA_BigLeafPurple_01_RGB` 使用 `MI_ASY_Bed_Wire01`（R 掩码而不是 A）。游戏遮罩掉了叶子。 | 重新挂接到旧的 `MI_Foliage_v2_Masked`，Extras 来自 `MI_BRL_Larch_Leaves_01`。将贴图别名到 `Main_BaseColor`、`Main_Normal` 和 `Main_ORM`。将 `Main_BaseColorTint` 设为白色。 |
| **红色锯齿植物：身体** | `MI_UBA_VegetationBlocker_01` 使用 `MI_MTR_OldStove_01`。缺失的层使用了调试纹理。 | 改为旧的 `MI_ECL_WoodDesk_Office_01`（相同层布局：`.` + `   .` + `..`）。使用 `T_UBA_PurpleBark__01_*` 贴图。将中性 `\|     Tint Opacity Map` 设为 `T_Com_PaintedWoodWhite_BC`。 |
| **寄生体和钩子** | `\|     Intensity ....` 来自新主材质，值为 2.86592。触须发出明亮的白蓝色光。 | 为 `MI_UBA_Parasite_01_Interactable` 设置 0.05，为 `MI_UBA_Parasite_01` 设置 0.1。这些值与旧 donor 匹配。 |
| **小屋苔藓** | 新的混合比例（`Min=-0.1`、`Max=465`、`Contrast=0.8`、`Intensity=7`）将第二层在整个墙上设为 1。 | 使用旧的 `MI_Mtr_Concrete_01` 值：`Blending Intensity ..=12.2`、`Blend Min ..=0.024242`、`Blend Max ..=0.287746` 和 `Blend Contrast ..=4.055842`。将这些值应用到 `MI_UBA_AlienTechBase_moss`、`AlienTechPattern_moss` 和 `AlienTech_Cubes_Moss`。名称包含 `\|     ` 前缀。 |
| **巨型 LandmarkPlant** | 网格体是骨骼网格体。旧的 `M_Simple` 和 `MIM_Simple_01` 没有 `bUsedWithSkeletalMesh=True`。游戏显示 WorldGrid。 | 将 `MI_UBA_LandmarkPlant_Body_01` 和 `Flesh_01` 重新挂接到旧的 `MIM_Simple_InteractableObject`。从旧的 `MI_Pallet_02` 复制 Extras、StaticParameters 和 BaseProps。创建别名 `\|     Tint Map Intensity`。 |

检查：

- `UmbraAdapt verify`：0 个指向已移除主材质的导入。
- `scanmats`：142 行，0 个错误静态标志。
- 游戏日志：0 个 `LogMaterial: Error`，0 个 uncooked shader map，0 个缺失骨骼使用标志警告。
- 视觉检查：钩子、小屋苔藓、红色植物和巨型花朵外观正确。

> **注意：** 你可以再次运行 `UmbraAdapt`。`adapt` 调用 `RestoreAll` 并再次应用步骤 1–14。当没有剩余工作时，`RepointImports` 写入 `already repointed`。`RestoreAll` 只恢复 `umbra_materials_original_backup`。要回滚动物 MI、网格体和 Niagara，请使用原始暂存区或 `umbra_removed_backup`。

---

## 7. 让游戏找到地图

![运行时发现：两个缓存](guide_assets/cn/05_runtime.png)

地图已打包并加载，但 `Uba_Level_01` 没有出现在 Custom Game 列表中。

### AssetRegistry 在 cooked 游戏中的静态性质

cooked 游戏中的 `AssetRegistry` 是静态的。在你注册新包之前，游戏看不到包中的新包。有两种方法：

- **静态方法：** 将新条目添加到 `AssetRegistry.bin`。该文件是一个大型共享基础资源。你必须替换或重新生成该文件。该方法有冲突和版本风险。
- **运行时方法（此处使用）：** ASI 插件读取 `AssetRegistryAddons.txt`。游戏启动后，插件将文件和文件夹扫描到活动的 `AssetRegistry`。然后插件刷新游戏在扫描之前构建的缓存。该方法不替换共享基础资源。

### 缓存 1：`ContentScheduleManager` 主题映射

`UContentScheduleManager` 位于 `UDBDGameInstance+0x328`。它有两个字段：

- `_availableMapLibrary` 位于 `+0x138`（`UObjectLibrary*`）。游戏用 `/Game/ProceduralLevelGeneration/TiledMaps/Completed` 下的 `AssetRegistry` 资源填充该库。
- 缓存的主题到地图映射位于 `+0x48`。

启动时，管理器构建主题映射。对于每个 `LevelGen_ThemePropertiesDB` 行，管理器读取 `MapPath`（`21-Umbra`）并查找路径中包含该文本的资源。如果游戏稍后扫描你的地图，主题映射中没有该地图。

`GetAvailableMaps`（`RVA 0x46BFEE0`）仅在主题缓存为空时调用刷新函数（`RVA 0x46CF4F0`）。启动后缓存不为空。然后 `GetAvailableMaps` 返回缓存的 39 行。**不要只清除 `+0x138` 处的 `_availableMapLibrary`。** 过期的 `+0x48` 映射仍然存在。

修复方法是在扫描 `TiledMaps/Completed` 之后调用游戏刷新函数（`0x46CF4F0`）。该函数通过 `UObjectLibrary` vtable 调用清除并重新加载 `_availableMapLibrary`（`+0x2A0` 清除，`+0x2D0` 加载，`+0x298` 获取列表）。然后它重建 `+0x48`。

### 缓存 2：瓦片 `FAssetData`

游戏通过 `UObjectLibrary` 瓦片库加载瓦片 Blueprint。它调用 `UObjectLibrary::GetAssetDataList`（vtable `+0x298` 处的虚方法）。

cooked `AssetRegistry` 扫描创建 Blueprint `FAssetData` 记录时**没有 `ParentClass` 标签**。游戏随后过滤掉这些记录。只有已在 `AssetRegistry.bin`（`00-Common`）中的瓦片被加载。游戏忽略了 `21-Umbra`。

修复包含三个部分：

1. 使用 `AssetRegistry.GetAssetsByPath` 为配置的瓦片文件夹读取真实的 `FAssetData` 记录。将记录保存在缓存中。
2. 使用 MinHook 挂接 `UObjectLibrary::GetAssetDataList`。
3. 当库是瓦片库时（`bHasBlueprintClasses == true`，`ObjectBaseClass` 是 `ATile` 的子类），追加每个尚不存在的缓存记录。使用引擎的 `FMemory::Realloc`（RVA `0x528FA20`）和 `FAssetData` 复制构造函数（RVA `0x4AB7390`）。

### `DBDAssetRegistry.asi` 做什么

- ASI 从模块位置查找游戏根目录。配置文件是 `<gameRoot>\DeadByDaylight\Content\AssetRegistryAddons.txt`。
- 如果配置文件缺失，ASI 创建带英文标题的文件。
- 解析器每行读取一个条目。它忽略空行以及以 `#`、`;` 或 `//` 开头的行。它接受 `/Game/...` 路径和 FModel 路径（`DeadByDaylight/Content/...`）。ASI 转换 FModel 路径并写入日志行。
- 解析器忽略 `/Game/` 之外的路径。它拒绝不安全的 `..` 段、错误的文件扩展名和重复条目。
- 对于文件条目，ASI 使用物理路径调用 `ScanFilesSynchronous`。对于文件夹条目，ASI 使用虚拟路径调用 `ScanPathsSynchronous`。两个调用都使用 `bForceRescan=true`。
- ASI 将每个条目的扫描时间和资源数量写入日志。
- 对于 `/Game/Blueprints/Tiles/` 下的每个文件夹，ASI 从 `GetAssetsByPath` 缓存 `FAssetData` 记录并安装瓦片 hook。
- 如果条目包含 `TiledMaps/Completed`，ASI 在扫描后调用 `ContentScheduleManager` 刷新函数。日志行是 `Refreshed ContentScheduleManager theme record map from AssetRegistry (manager ..., result true)`。
- 如果管理器尚未存在，ASI 写入日志行。游戏创建管理器后，它会加载更新后的注册表。
- 最终 ASI 没有诊断调试输出。

Umbra 的示例配置（6.7.2）：

```text
# Umbra map/theme
/Game/Data/Dlc/Umbra/LevelGen_ThemePropertiesDB.uasset
/Game/Data/Dlc/Umbra/ProceduralMaps.uasset
/Game/ProceduralLevelGeneration/TiledMaps/Completed/21-Umbra
/Game/Blueprints/Tiles/21-Umbra
/Game/Blueprints/Props/21-Umbra
```

文件夹条目比文件条目更昂贵。尽可能使用文件条目。`TiledMaps/Completed` 条目启动主题缓存刷新。`Blueprints/Tiles/...` 文件夹填充瓦片缓存。

### 如何找到偏移

- **Dumper-7 SDK** 提供类布局和字段：`ContentScheduleManager` 位于 `UDBDGameInstance+0x328`，`_availableMapLibrary` 位于 `+0x138`，以及 `UObjectLibrary`、`ATile` 和 `FAssetData`。
- **静态分析**使用 Capstone 和 pefile（交叉引用、字符串引用和 `.pdata` 函数边界）找到 `GetAvailableMaps`（`0x46BFEE0`）、调度应用函数（`0x46AE080`）、`UMatchManagementScreen::SetMapsData`（`0x4BD4D70`）和刷新函数（`0x46CF4F0`）。
- **临时运行时探针**调用函数，转储主题映射和 `GetAvailableMaps` 输出，并在更改生产代码之前确认原因。

### 检查结果

修复前：`GetAvailableMaps` 返回 39 行，没有 `Uba_Level_01`。主题缓存有 18 个主题。合并表有 22 行主题和 42 行程序化地图。

刷新后：主题缓存有 **19 个主题**。`Umbra -> Uba_Level_01` 权重为 1.0。`GetAvailableMaps` 返回 **40 行**。`Uba_Level_01` 是第 0 行，`SortingIndex=20`，缩略图为 `UI/Icons/Maps/Umbra/iconMap_Uba_Level01.png`。

干净的启动日志：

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

## 8. 打包、启动和验证

### 暂存区结构

暂存文件夹必须与游戏根目录结构一致：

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

不要把 `manifest.txt` 或其他文件放在暂存根目录中。Umbra 暂存根目录是 `C:\Users\Cranch\Documents\Steam Depot Downloader\Game\Umbra\Umbra`。

### 构建包

对于整个暂存文件夹：

```powershell
$unrealPak = "E:\UE_4.27.2_CAS\Engine\Binaries\Win64\UnrealPak.exe"
$stage     = "C:\Users\Cranch\Documents\Steam Depot Downloader\Game\Umbra\Umbra"
$list      = "C:\Temp\umbra_files.txt"

"`"$stage\*.*`" `"../../../*.*`"" | Set-Content -Encoding ASCII $list

& $unrealPak "E:\DBD 6.7.2 PS\DeadByDaylight\Content\Paks\pakchunkXXXX(Umbra Map)-WindowsNoEditor.pak" `
    -create="$list" -compress
```

最终构建使用显式文件列表（1,723 行）。每行有源路径和挂载路径：`"../../../DeadByDaylight/Content/..."`。最终构建使用以下 Oodle 参数：

```text
-compress -asynccompression -compressionformat=Oodle -compressmethod=Leviathan -compresslevel=6 -compressionblocksize=256KB -multiprocess
```

验证包：

```powershell
& $unrealPak $outPak -List
& $unrealPak $outPak -Verify
```

输出必须显示挂载点 `../../../DeadByDaylight/Content/...`、所有预期文件以及成功的 `-Verify` 结果。

### 包名称和加载顺序

- 使用名称格式：`pakchunkXXXX(ModName)-WindowsNoEditor.pak`。
- chunk 范围：`3XXX` Horologium 核心，`4XXX` 游戏玩法，`5XXX–6XXX` 外观，`7XXX` 视觉模组、地图和大厅，`8XXX` 音频和本地化，`9XXX` 其他。
- chunk 编号必须高于基础包（6.7.2 基础包大约到 348）。它还必须高于覆盖相同基础资源的其他模组。Umbra 移植修补 `LightData`、`ProceduralGenerationData` 和 `BP_UBA_Escape01`。因此，使用高于覆盖相同资源的其他模组的 chunk 编号。
- 如果可执行文件已修补以关闭签名检查，则不需要 `.sig` 文件。不要复制其他包的 `.sig`。

### 启动游戏进行测试

```powershell
$exe = "E:\DBD 6.7.2 PS\DeadByDaylight\Binaries\Win64\DeadByDaylight-Win64-Shipping.exe"
$wd  = Split-Path $exe
$args = @('-eac-nop-loaded','-SaveToUserDir','-UserDir="User Data"','-stdout','-FullStdOutLogOutput','-versionText="Eefernal Fog 6.7.2"','-StreamingLobby=LobbyCustom','-useMonitorRefreshRate')
$p = Start-Process -FilePath $exe -ArgumentList $args -WorkingDirectory $wd -PassThru
```

等待约 25 秒。关闭游戏。读取 `DeadByDaylight.log`。在更改包或配置之前，确保没有游戏进程在运行。

### 检查日志

日志中的良好结果：

- `LogPakFile` 挂载包。日志中没有 `Pak was not signed!` 或 `Invalid format!`。
- `[DBDAssetRegistry]` 显示扫描、瓦片缓存、注入和刷新。
- `Tiles to load before sort` 包含 `/Game/Blueprints/Tiles/21-Umbra/...`。
- 日志显示 `LoadingStatus -> WaitingForLevelToBeBuilt Uba_Level_01`。
- 日志显示 `Completed loading 56/56 tiles`、`Spawned : 43/43` 和 `BuildingDone`。
- 日志显示 `Lighting : BP_Umbra_Lighting_C_... generated for theme: Umbra, world: ProceduralLevel`。
- 以下计数必须为 0：uncooked shader map ID、`Can't compile ... with cooked content`、`Failed to compile Material Instance`、`LogMaterial: Error`、缺失 `bUsedWithSkeletalMesh=True`、`Could not find SuperStruct`、`Couldn't find file for package /Script/...`、`EscapeDoor actor not found`、`DoorPanel ... is not static`、超过一个地下室生成器、缺失类型 15 和发电机生成等待。

已知非致命日志行：9 行 `Missing shader resource for hash ...`（无关的旧着色器库条目）和过期的 `BP_Umbra_MazeWall1/2` 软引用。

### 最终结果

![游戏内最终结果](guide_assets/cn/09_gallery.png)

![验证结果](guide_assets/cn/10_final_result.png)

### 清理

从 `ASI Mods` 中移除临时探针（`MapSelProbe.asi`、`ProcMapsProbe.asi`、`DBDTestTeleport.asi`）。恢复每个临时配置更改。关闭游戏。保留备份和之前的包。

---

## 9. 检查清单和故障排除

### 启动游戏之前

- [ ] 暂存区包含 `Uba_Level_01`、所有 `21-Umbra` 瓦片、`LevelGen_ThemePropertiesDB`、DLC `ProceduralMaps` 表和地图图标。
- [ ] 暂存区中没有包存在于 6.7.2，除了已记录的最小旧基础包修补：`LightData`、`ProceduralGenerationData` 和 `BP_UBA_Escape01`。
- [ ] 每个引用都指向暂存区、旧 6.7.2 Paks，或现有的 `/Script` 或引擎模块。
- [ ] 没有引用指向已移除的新主材质：`M_Umbra_Screen`、`M_Umbra_Hologram`、`M_Umbra_Hologram_PRay` 或 `M_Umbra_Hologram_ProjectionRay`。
- [ ] `scanmats` 显示 0 个错误静态标志。`verify` 显示 0 个指向已移除主材质的导入。
- [ ] Wwise `.bnk` 和 `.xml` 文件位于 `DeadByDaylight/Content/WwiseAudio/Windows/`。
- [ ] `UnrealPak -List` 显示正确的挂载点。`-Verify` 成功。
- [ ] 包位于 6.7.2 的 `Paks` 文件夹中，并带有较高的 chunk 编号。
- [ ] `DBDAssetRegistry.asi` 位于 `ASI Mods`。`AssetRegistryAddons.txt` 包含主题、`ProceduralMaps`、模板、瓦片和道具条目。
- [ ] 游戏启动。地图加载。发电机和出口工作。地图带图标出现在 Custom Game 列表中。
- [ ] 你移除了临时探针。游戏已关闭。配置已恢复。

### 故障排除

| 症状 | 原因 | 修复 |
|---|---|---|
| 地图不在 Custom Game 列表中。 | 主题缓存 `+0x48` 在延迟扫描之前构建。`GetAvailableMaps` 使用该缓存。 | 在扫描 `TiledMaps/Completed` 后调用刷新 `0x46CF4F0`。不要只清除 `+0x138`。 |
| 瓦片不在 `Tiles to load before sort` 中。只有 `00-Common` 加载。 | Cooked `FAssetData` 没有 `ParentClass` 标签。`UObjectLibrary` 过滤这些记录。 | 缓存瓦片 `FAssetData` 记录。将它们注入 `UObjectLibrary::GetAssetDataList`。检查 `Cached` 和 `Injected` 日志行。 |
| 地图瓦片没有图标。 | 清理把图标当作 UI 垃圾删除了。 | 从备份恢复 `iconMap_Uba_Level01.uasset` 和 `.uexp`。 |
| `Pak was not signed!` 或 `Invalid format!` | 文件是重命名的 zip，或签名检查开启。 | 使用 UnrealPak 构建包。使用已修补的 exe。不要使用外来的 `.sig`。 |
| 地图为空或单元格保持为空。 | 缺少匹配瓦片，或主题瓦片池未加载。 | 检查 `TilePath`、所有 `Blueprints/Tiles/<theme>/*`、`00-Common` 和 `LevelGen_ThemePropertiesDB`。在规划器中检查地图。 |
| 关于 `BP_TL_Fr_LD` 或 `BP_Umbra_MazeWall1/2` 的警告 | 过期的仅编辑器软引用在两个游戏中都不存在。 | 忽略警告或清除软引用。 |
| 缺少 `AB_Escape_Umbra`、`BP_AlienBird01` 或类似文件。 | 深度 1 导出遗漏了传递依赖项。 | 从 7.0.0 Paks 中提取文件。 |
| 缺少 `MI_Umbra_LogoScreen_2/3` 或 `NS_Umbra_DustDebris_Small_2`。 | ASCII 扫描遗漏了 FName 编号或 UTF-16 引用。 | 使用 UAssetAPI、`FName.ToString()` 和 UTF-16 审计。恢复包。 |
| Umbra 没有声音。 | 包中没有 `.bnk` 和 `.xml` 文件。 | 提取 `WwiseAudio/Windows/{AMB_21,Alien*_T21}.{bnk,xml}`。 |
| 崩溃：`Could not find SuperStruct GetStaticMesh`，`/Script/TheK32`。 | `K32KillerPodRestrictedZoneBox` 继承缺失的类。 | 重新挂接到 `Actor`。使用 CDO `Default__Actor`。将 `GetStaticMesh` 设为独立函数。将父导入改为 `Actor.K2_GetActorLocation`。 |
| 崩溃：`Could not find SuperStruct AnyPlayerInRangeAnimInstance`。 | AnimBP 继承缺失的 `/Script/DBDAnimation` 类。 | 重新挂接到 `AnimInstance`。添加属性。修复 `FFieldPath.ResolvedOwner`。 |
| `BlockFeedbackComponent` 或 `WindowLowerSideOffset` 错误。 | 新的 `WindowStandard_C` 导入缺失组件。 | 将导入重定向到 `Default__WindowStandard_C`。移除 CDO 依赖 `-3`。 |
| 在 95% 挂起：`Spawn waiting on interactable [GeneratorStandard_C] 0/4`。 | 新瓦片在发电机生成点上没有 `ObjectSpawnModifier`。 | 在 24 个瓦片的 `TileSpawnPoint#23` 上添加 `GeneratorStandard_C`（或 `GeneratorNoPole_C`）。更新导入和依赖项。 |
| `EscapeDoor actor not found`。 | `BP_UBA_Escape01_C` 不在旧 `EscapeTypeActors` 中。 | 将类追加到旧 `ProceduralGenerationData` 的 `EscapeDoor`（13 → 14）。恢复 `BP_TL_Bd_Escape201`。移除 DoorPanelB..J 的 Static mobility。 |
| 超过 1 个地下室生成器或缺失类型 15。 | `BP_TL_St_Shack` 的 `ActorSpawner_141` 类型为 `MeatLocker_Big`。 | 将类型改为 `Basement_Attachments`（15）。 |
| 材质使用默认材质。日志显示 `uncooked shader map ID` 或 `Can't compile`。 | 新的 cooked `Extras` 数据与 6.7.2 着色器不匹配。 | 将每个 MI 适配到旧 donor 的 `Extras`、`StaticParameters` 和基础属性。移除新主材质。重定向导入。设置 `bHasStaticPermutationResource=True`。 |
| 视觉问题：霓虹颜色、缺失层、发光或花朵 WorldGrid。 | 旧主材质默认值、参数名称或比例不匹配。缺少骨骼使用标志。 | 复制缺失向量。替换调试纹理。为参数创建别名或重命名。使用旧 donor 值。将 LandmarkPlant 重新挂接到支持骨骼的主材质。 |
| DoorPanel 上 `AttachTo ... is not static`。 | 可移动面板有 Static mobility 覆盖。 | 移除 `BP_UBA_Escape01` 中的 Static 覆盖。 |
| 光照错误。 | 旧 `LightData` 没有 Umbra 行。 | 添加复制的 Umbra 描述（→ `BP_Umbra_Lighting_C`）。添加光照 Blueprint 和天空纹理。保留旧 `BP_Sky_Post`。 |
| `TileSets` 或 `NumberedTile` 不同。 | 新 `NumberedTile` 是 10×30 并使用 `NumberedTile02`。 | 不要在游戏包中覆盖这些文件。仅在必要时为规划器恢复它们。 |
| 与另一个模组冲突。 | 两个模组使用相同路径，或另一个模组有更高的 chunk。 | 使用更高的 chunk 编号。 |
| 旧 `Data/Dlc/Umbra` 冲突。 | 在 6.7.2 中，Umbra 是 End Transmission。 | 只添加地图专用表。不要覆盖 `DlcDB` 或其他 DB 文件。 |
| `Missing shader resource for hash ...` | 无关的旧着色器库条目。 | 忽略这些行。 |

---

## 10. 附录：文件、备份和术语

### 6.7.2 构建 779_1221106 的参考值

| 项目 | 值 |
|---|---|
| `FMemory::Realloc` | `0x528FA20` |
| `FAssetData` 复制构造函数 | `0x4AB7390` |
| `UObjectLibrary::GetAssetDataList` vtable 偏移 | `0x298` |
| `ContentScheduleManager` 刷新 | `0x46CF4F0` |
| `GetAvailableMaps` | `0x46BFEE0` |
| 调度应用 | `0x46AE080` |
| `UMatchManagementScreen::SetMapsData` | `0x4BD4D70` |
| `UDBDGameInstance::ContentScheduleManager` | `+0x328` |
| `_availableMapLibrary` | `+0x138` |
| 主题映射缓存 | `+0x48` |
| `UObjectLibrary` vtable 清除、加载、获取列表 | `+0x2A0`、`+0x2D0`、`+0x298` |

### 备份和文件

| 项目 | 位置 |
|---|---|
| 最终部署包 | `E:\DBD 6.7.2 PS\DeadByDaylight\Content\Paks\<mod pak>.pak` |
| 包列表 | `...\Temp\opencode\umbra_pak_list.txt`（1,723 条） |
| 已移除文件备份 | `...\Temp\opencode\umbra_removed_backup`（包含图标和 3 个恢复的包） |
| 被替换的旧包 | `...\Temp\opencode\umbra_replaced_backup`（94 个旧包 + 6 个新包，`manifest.tsv`） |
| K32 原始文件 | `...\Temp\opencode\umbra_k32_original_backup` |
| AnimBP 原始文件 | `...\Temp\opencode\umbra_anim_original_backup` |
| 发电机和瓦片原始文件 | `...\Temp\opencode\umbra_gen_original_backup` |
| 材质原始文件 | `...\Temp\opencode\umbra_materials_original_backup`（154 个包） |
| 旧 donor 源文件 | `...\Temp\opencode\old_sources_raw\DeadByDaylight\Content`（85 个包） |
| 匹配计划 | `...\Temp\opencode\umbra_match_plan.json`（119 条记录） |
| ASI 源码 | `...\DBDAssetRegistry\DBDAssetRegistry\AssetRegistryAddons.cpp` |
| 配置 | `E:\DBD 6.7.2 PS\DeadByDaylight\Content\AssetRegistryAddons.txt` |

### 术语

- **主题或领域：** `LevelGen_ThemePropertiesDB` 中的一行（`Name`、`TilePath`、`MapPath`、`ThemeNumber`）。
- **模板：** 地图的 `PaperTileMap` 资源。
- **瓦片：** `Blueprints/Tiles/<Theme>/` 下的 Blueprint。
- **包：** 不带扩展名的路径。在磁盘上，包有 `.uasset` 和 `.uexp` 文件，有时还有 `.ubulk` 文件。
- **Donor：** 提供兼容 cooked 数据的现有旧游戏包。Donor 通常是材质实例。
- **暂存区：** 包含模组 `.pak` 文件的文件夹。
- **Cooking：** 将编辑器资源转换为游戏格式。Cooked 着色器映射属于特定游戏构建。

---

*本指南基于真实的 Umbra `Uba_Level_01` 从 7.0.0 到 6.7.2 的移植。配套文件 `HowToBackportAMap_ForAIAgents.md` 以结构化事实表的形式包含相同数据，供 AI 代理使用。*
