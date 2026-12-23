# 如何将 Dead by Daylight 地图移植到旧版本

### 从 DBD 7.0.0 到 DBD 6.7.2 — 实用指南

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
| 示例地图 | Umbra |
| 地图模板 | `Uba_Level_01` |
| 瓦片文件夹 | `21-Umbra` |
| 结果 | 一个高 chunk 编号的模组 `.pak` |

---

## 目录

1. [地图不只是一个文件](#1-地图不只是一个文件)
2. [工作流程](#2-工作流程)
3. [从 7.0.0 导出文件](#3-从-700-导出文件)
4. [选择地图文件](#4-选择地图文件)
5. [修复 6.7.2 中的 Blueprint 错误](#5-修复-672-中的-blueprint-错误)
6. [让材质适配旧着色器](#6-让材质适配旧着色器)
7. [让游戏找到地图](#7-让游戏找到地图)
8. [打包、启动和验证](#8-打包启动和验证)
9. [检查清单和故障排除](#9-检查清单和故障排除)
10. [附录：术语和备份](#10-附录术语和备份)

---

## 1. 地图不只是一个文件

Dead by Daylight 地图不是一个 `.umap` 文件。它是一组资源，所有资源必须协同工作。

![Dead by Daylight 地图的组成](guide_assets/cn/02_anatomy.png)

### 地图模板

地图模板是一个 `PaperTileMap` 资源：

```text
DeadByDaylight/Content/ProceduralLevelGeneration/TiledMaps/Completed/21-Umbra/Uba_Level_01.uasset
```

模板只存储数字。每个单元格是 **瓦片索引 + 1**；`0` 表示空单元格。单元格还可以存储旋转。模板中没有瓦片名称。

运行时，游戏会加载主题瓦片池和共享瓦片，然后按类型、路径、密度、编号、尺寸、间距、最大数量和权重选择瓦片。

因此，请包含**完整的主题瓦片池**。不要只包含你认为模板会用到的单元格。游戏会单独处理逃生瓦片（`AEscapeTile`）。

### 瓦片池

```text
DeadByDaylight/Content/Blueprints/Tiles/21-Umbra/      # 32 个资源：31 个瓦片 + BP_UBA_AssestList
DeadByDaylight/Content/Blueprints/Tiles/00-Common/     # 共享瓦片（6.7.2 已有）
DeadByDaylight/Content/Blueprints/Tiles/TileBase01     # 基类（6.7.2 已有）
```

### 主题行

`Data/Dlc/Umbra/LevelGen_ThemePropertiesDB` 是一个 DataTable。Umbra 行设置关键值：`Name = Umbra`、`TilePath = 21-Umbra`、`MapPath = 21-Umbra`、`ThemeNumber = 21`、音频库和事件、`SubstitutionElements` 以及 `DlcIDString = Quantum`。

`TilePath` 和 `MapPath` 是文件夹名称，不是完整路径。`SubstitutionElements` 和 `AudioThemeSoundBank` 是软引用，因此 DataTable 也是依赖来源。

> **DlcIDString 备注：** `DlcIDString` 必须是目标游戏（6.7.2）中存在的 DLC ID，或者使用标准/空值。Umbra 示例中的 `Quantum` 是 6.7.2 已有的 DLC，所以可用。对于 6.7.2 中不存在对应 DLC ID 的新地图/主题（例如 `Wormhole`），不要复用其他无关的现有 DLC ID。主题行的 `DlcIDString` 留空/`None`（像标准主题 `Industrial`、`Farm`、`Common`），`ProceduralMaps` 行的 `DlcIDString` 设为 `"0"`（像标准地图）。否则游戏会记录 `UDataTable::FindRow` 警告（找不到该 DLC ID），并可能把地图从 Custom Game 列表中隐藏。

### 选择行和图标

Custom Game 地图列表还需要两个项目：

- 地图的 `ProceduralMaps` 行。在最终修复中，这一行位于 **DLC 表**：`/Game/Data/Dlc/Umbra/ProceduralMaps`。表里只有 `Uba_Level_01`。不要覆盖全局 `/Game/Data/ProceduralMaps`。
- 地图图标：`UI/UMGAssets/Icons/Maps/Umbra/iconMap_Uba_Level01.uasset` 和 `.uexp`。该行使用 `SortingIndex = 20` 和缩略图路径 `UI/Icons/Maps/Umbra/iconMap_Uba_Level01.png`。清理文件时不要删除图标。

### 光照与 `LightData`

`Blueprints/GameplayElements/Lighting/LightData` 是一个**全局** `ULightingData` 资源，不是按 DLC 拆分的表。6.7.2 中该路径只有一个包；DLC 文件夹里是 `LevelGen_ThemePropertiesDB` 和 `ProceduralMaps`，不是 `LightData`。

`LightData` 包含：

- `DefaultLighting` 和 `DefaultAtlantaLighting`：找不到主题行时使用的后备光照 Blueprint（默认 `BP_Lighting_01_C`）。
- `Descriptions`：主题行数组。每行包含：
  - `ThemeName`：来自 `LevelGen_ThemePropertiesDB` 的 `Name` 字段（例如 `Wormhole`、`Umbra`、`Qatar`），不是显示名称或地图名称。
  - `LightingDetailsLowMedium.LightBlueprint`：低/中画质光照 Blueprint 的 soft class path。
  - `LightingDetailsHighUltra.LightBlueprint`：主光照 Blueprint 的 soft class path。
  - `LightingAtlanta.LightBlueprint`：可选的 Atlanta 变体，通常为 `None`。
  - `TextureCube`：可选的天空立方体贴图 soft object path，通常为 `None`。

示例行：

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

Blueprint 的 soft class path 格式为 `/Game/.../BP_Name.BP_Name_C`；`TextureCube` 使用 `/Game/Textures/.../T_Name.T_Name`，不带 `_C`。光照 Blueprint 是 `Blueprints/GameplayElements/Lighting/` 下的独立资源，通常命名为 `BP_<Theme>_Lighting` 和 `BP_<Theme>_Lighting_LowEnd`。`ProceduralLevelGeneration/TiledMaps/Completed/<NN-Theme>` 下的地图文件夹有助于识别新主题；但行的 `ThemeName` 仍来自 `LevelGen_ThemePropertiesDB.Name`。如果当前版本的 `LightData` 为空，可以根据光照 Blueprint 路径手动补全这些行。

6.7.2 私服自带 `pakchunk9399(Procedural Data)-WindowsNoEditor.pak`，其中已经创建了大规模通用的 `ProceduralGenerationData` 和 `LightData`，包含截至本指南编写时当前游戏版本的内容信息。不要在单个地图模组中覆盖这些全局包；请使用共享的 `Procedural Data` pak，并在地图模组中只保留该地图专用资源。

### 依赖和声音

包含模板、瓦片、道具、DataTable 和图标引用的所有资源：网格体、材质、纹理、Niagara、动画 Blueprint 和音频事件。还要包含 Wwise 文件：

```text
DeadByDaylight/Content/WwiseAudio/Windows/<Bank>.bnk
DeadByDaylight/Content/WwiseAudio/Windows/<Bank>.xml
```

对于 Umbra，添加 `AMB_21`、`AlienBird_T21`、`AlienCentipede_T21`、`AlienFlower_T21` 和 `AlienSpider_T21`（5 个 `.bnk` 文件和 5 个 `.xml` 文件）。

### 容易遗漏的游戏元素

- **光照：** 游戏通过 `Blueprints/GameplayElements/Lighting/LightData` 按主题名称选择光照。
- **出口：** 类必须位于 `ProceduralGenerationData.EscapeTypeActors`（`EscapeDoor` 列表）中。如果缺少类，游戏会拒绝生成器。
- **发电机：** 游戏通过 `TileSpawnPoint#23` 上的 `ObjectSpawnModifier` 查找发电机。只有组件标签是不够的。
- **地下室：** 地下室生成器使用 `EGameplayElementType::Basement_Attachments`（15）。`MeatLocker_Big` 是真正的地下室生成器。
- **地图列表：** 地图需要图标和 `ProceduralMaps` 行。没有这些项目，地图不会显示在 Custom Game 列表中。

---

## 2. 工作流程

![移植工作流程](guide_assets/cn/03_pipeline.png)

移植分为七个步骤：

1. 从 7.0.0 导出 DLC。
2. 构建地图的依赖图。
3. 与 6.7.2 比较文件。
4. 构建严格暂存区。
5. 修补并适配资源。
6. 打包并部署模组。
7. 注册资源并刷新游戏缓存。

> **主要规则：** 不要覆盖已有的 6.7.2 包。只在必要时对旧基础包做最小修补。在 Umbra 移植中，只有三个旧包被修补：`LightData`、`ProceduralGenerationData` 和 `BP_UBA_Escape01`。

### 开始之前

- 记录源版本、目标版本和所有路径。
- 备份 `AssetRegistryAddons.txt`、ASI 文件、之前的模组包，以及所有你修改或删除的资源。
- 确保 6.7.2 可执行文件接受未签名的 pak。确保 ASI 插件能够加载。
- 将暂存文件夹放在游戏 `Content` 文件夹之外。

---

## 3. 从 7.0.0 导出文件

### 使用 DBDDlcExtractor

1. 选择 **7.0.0** 的 `DeadByDaylight\Content\Paks` 文件夹。
2. 选择 UE 4.27 引擎。如果构建需要，添加 AES 密钥或 `.usmap`。
3. 选择 DLC（`Umbra`）。
4. 选择引用深度：
   - `0` 只导出 DLC 文件。
   - `1` 导出 DLC 文件和直接引用。这个选项很快，但不完整。
   - `full` 导出传递闭包。处理地图时尽量使用这个选项。
5. 检查 `manifest.txt`。它必须显示 `[Failed: 0]`。

深度 1 的导出会遗漏传递依赖和 Wwise `.bnk` / `.xml` 文件。导出还包含许多地图不需要的文件：UI、角色、技能、附加品、外观、对话、大厅内容和 K32 杀手内容。稍后你会清理这些文件。

### 查找缺失文件

- **文件在 7.0.0 的 Paks 中，但不在 6.7.2 中：** 从 Paks 提取文件，并保留 `DeadByDaylight/Content/...` 结构。
- **文件在两个游戏中都不存在：** 该引用可能只用于编辑器，或者是过期的软引用。除非游戏日志表明文件必需，否则忽略它。
- **需要检查或修改模板：** 在 **DBDProceduralPlanner** 中打开模板，从 Paks 加载归档，编辑模板并导出 `Game package`（`.uasset` 和 `.uexp`）。
- **需要检查 DataTable 或包：** 使用 FModel、CUE4Parse 或 UAssetAPI 列出文件、导入和属性。

### 使用的工具

- **DBDDlcExtractor：** 导出 DLC 文件及其引用。
- **DBDProceduralPlanner：** 打开并导出地图模板。
- **FModel / CUE4Parse：** 浏览 Paks 并提取文件。
- **UAssetAPI：** 读写 UE 4.27 包。参考移植使用基于 UAssetAPI 的小型辅助工具进行批量修改。本指南说明这些工具改了什么，方便你用自己的工具复现。
- **UnrealPak（UE 4.27.2）：** 构建并检查 `.pak` 文件。Eefernal 包装器可以传递 `PackagingArguments.txt` 中的 Oodle 参数。
- **DBDAssetRegistry.asi：** 在运行时注册新资源并刷新地图和瓦片缓存。

---

## 4. 选择地图文件

DLC 导出包含的文件比地图需要的多。使用以下步骤选择地图文件。除非修复需要，否则不要覆盖旧包。

### 步骤 1：设置地图根节点

对于 Umbra，使用这些根节点：

```text
DeadByDaylight/Content/ProceduralLevelGeneration/TiledMaps/Completed/21-Umbra/Uba_Level_01
DeadByDaylight/Content/Blueprints/Tiles/21-Umbra/*
DeadByDaylight/Content/Blueprints/Props/21-Umbra/*
DeadByDaylight/Content/Data/Dlc/Umbra/LevelGen_ThemePropertiesDB
```

**不要**在只移植地图时包含 `Data/Dlc/Umbra/LevelGen_KillerItemDependenciesDB`。这个表描述 K32 杀手力量物品。6.7.2 中没有 K32。只有同时移植 K32 时才包含它。

### 步骤 2：跟踪所有引用类型

UE 4.27 包之间有多种引用方式：

- **硬导入：** `UAsset.Imports` 中类为 `Package` 的项。名称以 `/Game/`、`/Engine/`、`/Niagara/` 或 `/Wwise/` 开头。
- **软引用：** `SoftObjectPropertyData` 和 `SoftObjectPathPropertyData`。在 UE 4.27 中，路径位于 `AssetPath.AssetName`，格式为 `/Game/.../Asset.Asset`。递归遍历结构体、数组、映射和集合。
- **DataTable：** 单独遍历行。也可以扫描包的 name map 查找 `/Game/...`。
- **`.uexp` 字符串和 FName 编号：** 扫描 `.uexp` 中的 `/Game/`、`/Engine/`、`/Niagara/` 和 `/Wwise/`。引用可能由基础名称和编号组成：`MI_Umbra_LogoScreen` 编号 3 表示 `MI_Umbra_LogoScreen_2`。有些引用是 UTF-16 字符串，例如 `NS_Umbra_DustDebris_Small_2`。始终使用 UAssetAPI 的导入和属性、`FName.ToString()` 以及 UTF-16 扫描。

比较前先规范化每个引用：

| 逻辑路径 | 包路径 |
|---|---|
| `/Game/...` | `DeadByDaylight/Content/...` |
| `/Engine/...` | `Engine/Content/...` |
| `/Niagara/...` | `Engine/Plugins/FX/Niagara/Content/...` |
| `/Wwise/...` | `DeadByDaylight/Plugins/Wwise/Content/...` |
| `/Script/...` | 原生模块。匹配包时忽略。 |

删除 `:subpath` 和 `.Object` 后缀。使用小写比较。

### 步骤 3：构建闭包并分类引用

从地图根节点开始，在本地导出中跟踪引用。每个被引用的包属于以下三类之一：

1. **包存在于 6.7.2：** 基础游戏满足该引用。
2. **包存在于 7.0.0 Paks，但不在 6.7.2：** 这是新依赖。提取并添加它。
3. **包在两个游戏中都不存在：** 引用已过期或只用于编辑器。忽略它。

### 步骤 4：与 6.7.2 比较

1. 列出旧游戏包。
2. 将导出闭包中的每个包与旧游戏比较。对每个扩展名使用 SHA-256：`.uasset`、`.uexp` 和 `.ubulk`。
3. 将每个包分入一组：
   - **相同：** 所有扩展名都匹配。删除该包。
   - **已更改：** 旧包存在但不同。默认**不要**覆盖它。6.7.2 游戏使用自己的版本。
   - **新包：** 6.7.2 中不存在该包。这是候选包。

不要对所有已更改的包做全量更新。那会带入无关的角色材质、幸存者 AI、技能和其他文件。

### 步骤 5：构建严格暂存区并删除未使用文件

从导出中的新包开始。跟踪每个引用：

- 包在旧游戏中不存在，且不在暂存区：从 7.0.0 Paks 提取它，添加并继续。
- 包在旧游戏中存在（包括 `已更改`）：停止。基础游戏提供该包。
- 包在两个游戏中都不存在：忽略它。

然后**不包含覆盖**重新计算可达性。删除只能通过被覆盖的旧包到达的新包。

### 默认排除这些文件

- UI：`UI/UMGAssets/*`、头像、图标、商店背景和祭品。**例外：** 地图图标。
- 角色：`Characters/Slashers/*`、`Characters/Campers/*`、外观和护符。**例外：** 地图的真实依赖。
- 技能、附加品和物品：`Blueprints/Perks/*`、`ItemAddons/*`、`GameplayElements/Item/*` 和 `Data/ScoreCurves/*`。**例外：** 地图引用的资源，例如 `K32KillerPodRestrictedZoneBox`。
- 地图未引用的音频对话和音频事件。
- 大厅：`*_Lobby`、`LobbyTrees` 和 `LobbyUmbra.umap/.uexp`。
- 非地图 DB：`DlcDB`、`CharacterDescriptionDB`、`CustomizationItemDB`、`ItemDB`、`ItemAddonDB`、`PerkDB`、`OfferingDB`、`ScoreDB`、`StatusEffectDB`、`SubtitlesDB` 和 `Charms/*`。
- `Data/Dlc/Umbra/LevelGen_KillerItemDependenciesDB` 和 K32 ItemBox 依赖，除非你也移植 K32。
- `manifest.txt`。
- 已经存在于 6.7.2 的每个包，除非你选择有针对性的覆盖。

### 特殊情况

- **`TileSets`：** 6.7.2 有 `DbD_BaseTiles`、`DbD_TypeTyles` 和 `NumberedTile`。7.0.0 修改了这些文件。`NumberedTile` 从 10×20 增加到 10×30，并使用 `NumberedTile02`。严格暂存区排除这些文件。`Uba_Level_01` 不需要它们，因为模板存储的是数字，不是瓦片链接。如果规划器需要显示大于 200 的编号，只为规划器恢复 `NumberedTile` 和 `NumberedTile02`。不要把它们放进游戏 pak。
- **旧 `Data/Dlc/Umbra`：** 在 6.7.2 中，这个文件夹属于另一个 DLC。只把地图的 `LevelGen_ThemePropertiesDB`（必要时合并行）和地图专用文件放进模组。
- **K32：** Umbra 瓦片和 `BP_UBA_Escape01` 引用 `K32KillerPodRestrictedZoneBox`。保留该包并适配它（见第 5 节）。
- **地图图标：** 如果清理删除了 `UI/UMGAssets/Icons/Maps/Umbra/iconMap_Uba_Level01.uasset` 和 `.uexp`，请恢复它们。
- **DLC `ProceduralMaps`：** 从 7.0.0 的 `ProceduralMaps` 表创建 `/Game/Data/Dlc/Umbra/ProceduralMaps`。只保留 `Uba_Level_01` 行。不要覆盖全局 `/Game/Data/ProceduralMaps`。检查合并后的表包含 `Uba_Level_01`。

---

## 5. 修复 6.7.2 中的 Blueprint 错误

![Blueprint 修复](guide_assets/cn/06_blueprint_fixes.png)

新的 7.0.0 资源使用 6.7.2 中不存在的原生类和游戏规则。使用以下方法：

1. 启动地图。读取 `DeadByDaylight.log`。
2. 在日志中搜索 `Could not find SuperStruct`、`Couldn't find file for package /Script/...`、`EscapeDoor actor not found`、`Spawn waiting on interactable` 和 `Missing key element type`。
3. 使用 UAssetAPI 检查出错资源。将导入、导出和属性与 6.7.2 SDK 比较。
4. 修补导入、类父级、CDO 父级、Blueprint 函数、依赖和字段路径。保留原始文件备份。重新读取包并验证修补。
5. 启动游戏前，对照 6.7.2 SDK 审查最终集合中的每个 `/Script/<Module>.<Class>` 导入。

### K32 killer pod 崩溃

**症状：** 游戏崩溃并显示 `Could not find SuperStruct GetStaticMesh to create GetStaticMesh`。日志还显示 `Couldn't find file for package /Script/TheK32`。

**原因：** `Blueprints/GameplayElements/Item/K32Power/K32KillerPodRestrictedZoneBox` 继承 `/Script/TheK32.K32KillerPodRestrictedZone`。6.7.2 中没有这个类。Umbra 瓦片和 `BP_UBA_Escape01` 引用该包。不要删除这个包。

**修复：** 将类父级改为 `/Script/Engine.Actor`。将 CDO 改为 `Default__Actor`（`ClassPackage` = `/Script/Engine`）。让 `GetStaticMesh` 成为独立的 Blueprint 函数。将导入的父函数替换为现有的 `Actor.K2_GetActorLocation`。

### Animation Blueprint 崩溃

**症状：** 游戏崩溃并显示 `Could not find SuperStruct AnyPlayerInRangeAnimInstance to create AB_Alienspider01_C`。

**原因：** `AB_Alienspider01` 和 `AB_UBA_LandmarkPlant_01` 继承 `/Script/DBDAnimation.AnyPlayerInRangeAnimInstance`。6.7.2 中没有这个类。

**修复：** 将两个 Blueprint 的父级改为 `/Script/Engine.AnimInstance`，并将 CDO 替换为 `Default__AnimInstance`。向生成的类添加两个 Blueprint 属性：`_nearbyRangeCm`（float）和 `_isAnyPlayerInNearbyRange`（bool）。将 `ScriptBytecode` 和 `PropertyAccessLibrary.PathSegments` 中的 `FFieldPath` 所有者更新为新类导出。

移植没有实现距离检查。`_isAnyPlayerInNearbyRange` 保持 `false`。蜘蛛播放待机动画，LandmarkPlant 保持关闭。这足以满足地图需要。

### 窗口反馈组件

**症状：** 日志显示关于 `BlockFeedbackComponent` 或 `WindowLowerSideOffset` 的错误。

**原因：** 新的 `WindowLowerSideOffset` 从新的 `WindowStandard_C` 导入 `BlockFeedback_GEN_VARIABLE`。6.7.2 中没有类 `/Script/DBDGameplay.BlockFeedbackComponent`。

**修复：** 将 `BlockFeedback_GEN_VARIABLE` 重定向到现有的 `Default__WindowStandard_C`（外部包 `WindowStandard`，类包 `/Game/.../WindowStandard`，类名 `WindowStandard_C`）。从 CDO 的 `SerializationBeforeSerializationDependencies` 中删除依赖 `-3`。

### 加载卡在 95%（发电机）

**症状：** 加载画面停在 95%。日志显示 `Spawn waiting on interactable [GeneratorStandard_C] 0/4`。

**原因：** 新瓦片只用 `ComponentTags=["Generator01"]` 标记发电机 `TileSpawnPoint`（`TileSpawnPoint#23`）。6.7.2 通过派生自 `GeneratorStandard_C` 的类上的 `ObjectSpawnModifier` 查找发电机点。没有这个修饰器，游戏找到 0/4 个发电机。

**修复：** 在所有带 `TileSpawnPoint#23` 的 **24** 个 `21-Umbra` 瓦片中（包括 `BP_TL_St_MainBuilding` 和 `BP_TL_St_Shack`），添加带 `GeneratorStandard_C` 的 `ObjectSpawnModifier`。例外：`BP_TL_Fr_MD_203` 和 `BP_TL_Lm_SpaceRover` 使用 `GeneratorNoPole_C`。在 `BP_TL_Fr_MD_203` 中，替换现有的 `BP_Editor_Generator_NoPole_C` 值。添加匹配的包和类导入以及序列化依赖。

结果：4/4 个发电机生成。游戏到达 `BuildingDone`。

### 小屋地下室生成器

**症状：** 日志显示 `There are more than 1 basement spawner ...` 和 `Missing key element type=(15) on tile BP_TL_St_Shack`。

**原因：** 在新的 `BP_TL_St_Shack` 中，`ActorSpawner_141`（`BP_Fl_UBA_16x16_Basement_shack`）的类型是 `MeatLocker_Big`。6.7.2 期望 `Basement_Attachments`（15）。因此该瓦片有两个 `MeatLocker_Big` 生成器，没有类型 15 的生成器。

**修复：** 将 `ActorSpawner_141` 的 `Type` 改为 `Basement_Attachments`。这样 `basementSpawner02` 就是唯一的 `MeatLocker_Big` 生成器。

### 出口

**症状：** 日志显示 `EscapeDoor actor not found in tile 'BP_TL_Bd_Escape201_C_...'`。

**原因：** 瓦片生成器引用新类 `BP_UBA_Escape01.BP_UBA_Escape01_C`。旧的 `ProceduralGenerationData.EscapeTypeActors` 不包含这个类。

有两种方法：

- **备用方法：** 将瓦片中生成器的 `Visualization` 改为旧的 `BP_IND_Escape_01.BP_IND_Escape_01_C`。方法有效，但会显示错误的门模型。
- **最终方法（地图原生门）：**
  1. 从备份恢复原始 `BP_TL_Bd_Escape201`。它引用 `BP_UBA_Escape01.BP_UBA_Escape01_C`。
  2. 修补模组包中的**旧 6.7.2** `ProceduralGenerationData`。将 `BP_UBA_Escape01.BP_UBA_Escape01_C` 追加到 `EscapeDoor` 列表（13 → 14 项）。
  3. 在 `BP_UBA_Escape01` 中，移除 `DoorPanelB..J_GEN_VARIABLE` 的显式 `Mobility=Static` 覆盖。面板将继承 `DoorPanelA` 的移动性。没有这个修改，日志会显示 `AttachTo ... is not static`。

### 过期的软引用

`BP_TL_Wl_Maze_202` 和 `BP_TL_Wl_Maze_204` 对 `BP_Umbra_MazeWall1` 和 `BP_Umbra_MazeWall2` 有软引用。这两个包在两个游戏中都不存在。警告不致命。忽略警告或清除 `SoftObjectPathPropertyData`。

### 光照

**症状：** Umbra 使用 `BP_Lighting_01`，而不是自己的光照。

**原因：** `LightData` 将 `ThemeName` 映射到光照 Blueprint。旧 `LightData` 中没有 `Umbra` 行。

**修复：** 将新 `LightData` 中的 `Umbra` 描述复制到**旧** `LightData`。将 `LowMedium` 和 `HighUltra` 设为 `BP_Umbra_Lighting_C`。添加 `BP_Umbra_Lighting`（它继承旧 `BP_Sky_Post_C`）和纹理 `T_UBA_LUT`、`T_Umbra_SKY`、`T_Umbra_SKY_Flowmap`、`T_Umbra_SKY_HDR` 和 `T_Umbra_SKY_Mask`。不要覆盖旧 `BP_Sky_Post`。新的 flowmap 功能是可选的；没有它地图也能工作。

预期日志行：`Lighting : BP_Umbra_Lighting_C_... generated for theme: Umbra, world: ProceduralLevel`。

---

## 6. 让材质适配旧着色器

![材质适配](guide_assets/cn/07_materials.png)

### 问题

新的 7.0.0 材质在 `NormalExport.Extras` 中包含 **cooked 内联着色器映射**。新游戏为 7.0.0 着色器编译了这些映射。6.7.2 没有这些着色器。日志会显示 `Tried to access an uncooked shader map ID in a cooked application`、`Invalid shader map ID` 或 `Can't compile ... with cooked content`。随后游戏使用默认材质。

**不要移植着色器。** 将每个材质适配到 6.7.2 的旧 cooked 着色器映射。

### 适配原理

cooked `MaterialInstanceConstant` 将静态着色器资源存储在 `NormalExport.Extras` 中。这个块有自己的 FName 表。从旧 donor 复制 `Extras`、`StaticParameters` 和 `BasePropertyOverrides` 到新包，并重新定位 FName。

遵循这些规则：

- 每个复制了 `Extras` 或 `StaticParameters` 的 MI **必须**设置 `bHasStaticPermutationResource = True`。
- 对于有意设为**非静态**的 MI，移除 `bHasStaticPermutationResource` 和 `StaticParameters`。将 `Extras` 清空为 `byte[0]`。
- 如果没有真正的静态资源，不要把 `HasOverridenBaseProperties()` 设为 true（例如 `bOverride_OpacityMaskClipValue=True`）。否则 `InitStaticPermutation` 会尝试为父主材质构建着色器映射，这在 cooked 游戏中会失败。
- UAssetAPI 将带数字后缀的名称存储为基础名称和编号。比较 `FName.ToString()`，而不只是 `.Value.Value`。
- 参数名称必须完全匹配，包括混合和自发光参数上的 `|     ` 前缀。
- 将基础属性覆盖与 donor 匹配。`TwoSided` 或 `CastMaskedMaterialShadow` 等小差异也可能改变结果。
- 在 MI 上添加或修改参数时，请根据父主材质的 `CachedExpressionData` → `Parameters` → `RuntimeEntries`（`ParameterInfos` 与 `ExpressionGuids` 是并行数组）设置其 `ExpressionGUID`。重命名或添加参数时不要克隆 donor 的 GUID；错误的 GUID 会使覆盖失效。
- 忽略或移除旧主材质中不存在的 7.0.0 参数名。它们是无效参数，不影响渲染。
- 替换纹理时，同时更新 `Package` 导入和 `Texture2D` 导入，并更新 `TextureStreamingData` 中对应的 `TextureName` 条目。

### 第一遍：让地图加载

参考流程使用基于 UAssetAPI 的材质适配器。它做以下修改：

| 情况 | 修改 |
|---|---|
| 使用旧根主材质的静态 MI | 恢复原始包。从匹配的旧 donor 复制 `Extras`、`StaticParameters` 和 `BasePropertyOverrides`。设置 `bHasStaticPermutationResource=True`。按根主材质、静态开关、组件掩码和基础属性匹配 donor。 |
| `Materials/Lighting/MI_LF_UBA_SmallScreen01` | 将此 MI 设为非静态。它继承旧 `M_LF_TubeLight` 的着色器映射。移除静态标志和 `StaticParameters`；清空 `Extras`；设置 `ShadingModel=MSM_Unlit` 和 `OpacityMaskClipValue=0.3333`。 |
| 屏幕 MI（`MI_Umbra_LogoScreen`、`_2`、`_3`、`Screen2`、`Screen3`） | 从旧 `M_Ind_Camp_ComputerScreen_Master` 下匹配的 6.7.2 donor MI 重新构建：`LogoScreen*` 使用 `MI_Ind_Camp_Screen_Logo`（序列帧变体），`Screen2/3` 使用 `MI_Ind_Camp_Screen_ScrollCode`（`BaseTexture` 变体）。复制 donor 的完整参数集、`Extras`、`StaticParameters` 和 `BasePropertyOverrides`；只替换纹理并调整数值。不要保留无效的 7.0.0 参数，也不要只依赖重命名旧值。参见“在 6.7.2 上修复 7.0.0 屏幕材质”。 |
| 全息图 | `MI_Umbra_Hologram_PlanetShip` → 旧 `M_Base_UnlitTranslucent`，donor `MI_LensFlare_4`；重命名 `Boost` → `Emissive Power`、`Color1` → `EmissiveColor`。`MI_Umbra_Hologram_BG` → 直接使用旧 `MI_LensFlare_4`；使用相同重命名并复制 BaseProps。 |
| 新主材质 | 从暂存区移除 `M_Umbra_Screen`、`M_Umbra_Hologram`、`M_Umbra_Hologram_PRay` 和 `M_Umbra_Hologram_ProjectionRay`。 |
| 网格体和 Niagara 导入 | `SM_UBA_MainBase_Computers_Blocker_B`、`SM_UBA_MainBase_Int_Left_BigComputer`、`SM_UBA_MainBase_Wall_Computer`：将 `M_Umbra_Screen` 改为 `MI_Umbra_LogoScreen`（`BigComputer` 上的 `LogoScreen_2/3` 导入保持不变）。`NS_Umbra_Hologram`：将 `M_Umbra_Hologram_PRay` 和 `M_Umbra_Hologram_ProjectionRay` 改为旧 `MI_LightRaysBasement`。 |
| `Materials/` 之外的动物 MI | `MI_alienbird01`、`MI_AlienSpider01`、`MI_AlienCentipede01`：保留为旧 `MI_Camper_Cust` 和 `MI_Camper_Cust_DS` 的非静态子 MI。移除 `bHasStaticPermutationResource`、`StaticParameters`、`Extras` 和 `bOverride_OpacityMaskClipValue`。将 `BasePropertyOverrides` 设为 `OpacityMaskClipValue=0.3333`，不带覆盖标志。 |

这一遍之后，地图加载时没有材质编译错误。测试加载了 56/56 个瓦片，生成了 43/43 个 Actor，并到达 `BuildingDone`。

### 视觉检查：让地图外观正确

![视觉检查：之前和之后](guide_assets/cn/08_before_after.png)

没有错误地加载只是工作的一部分。旧主材质使用不同的参数名称、混合比例和明亮的调试默认值。将每个材质与旧 donor 比较并修正外观：

| 区域 | 问题 | 修复 |
|---|---|---|
| **树木** | 另一个视觉模组用假的 `MIM_Simple_01_DISABLED` 父级覆盖这些材质。 | 重新挂接到旧 `MIM_Simple_TreeTrunk`：`MI_UBA_BubbleGround_A_02`、`Fruit_A_01`、`Tree_A_Bark/Vines`、`Tree_B_Bark/Fruit_01/Vines_01`。 |
| **建筑和道具** | 旧着色器采样了调试默认纹理。 | 改为旧 `MI_Asy_BallGame_01`。将 `T_Diffuse_Default` 和 `T_DiffuseWithAlpha_Default` 替换为 `T_Com_PaintedWoodWhite_BC`；将 `T_NormalMap_Default` 替换为 `T_Com_IronMetal_A_N`；将 `T_MRH_Default` 替换为 `T_Com_MetalPainted_B_HRM`（对于 `MainBase_Exterior`，使用 `T_COM_MetalPaintedClean_ORM`）。创建别名 `HRM\ORM Map` → `HRM\ORM Map .`。对于 `MI_UBA_HumanTechMain1`，使用旧 `MIM_Simple_01` 和 `MI_BRL_TPL_Column_02`。 |
| **食肉植物** | 明亮的默认向量和调试纹理。 | 从旧 donor 复制缺失向量（`MI_BRL_MD_WoodLogsChopped`、`MI_Asylum_Chapel_CarpetDmg_...`）。将层颜色设为中性。将调试纹理替换为真实的 `T_UBA_Carnivore*`。 |
| **红色锯齿植物：叶子** | `MI_UBA_BigLeafPurple_01_RGB` 使用 `MI_ASY_Bed_Wire01`（R 掩码而不是 A）。游戏遮罩掉了叶子。 | 重新挂接到旧 `MI_Foliage_v2_Masked`，Extras 来自 `MI_BRL_Larch_Leaves_01`。将贴图别名到 `Main_BaseColor`、`Main_Normal` 和 `Main_ORM`。将 `Main_BaseColorTint` 设为白色。 |
| **红色锯齿植物：身体** | `MI_UBA_VegetationBlocker_01` 使用 `MI_MTR_OldStove_01`。缺失的层使用了调试纹理。 | 改为旧 `MI_ECL_WoodDesk_Office_01`（相同层布局：`.` + `   .` + `..`）。使用 `T_UBA_PurpleBark__01_*` 贴图。将中性 `\|     Tint Opacity Map` 设为 `T_Com_PaintedWoodWhite_BC`。 |
| **寄生体和钩子** | `\|     Intensity ....` 来自新主材质，值为 2.86592。触须发出明亮的白蓝色光。 | 为 `MI_UBA_Parasite_01_Interactable` 设置 0.05，为 `MI_UBA_Parasite_01` 设置 0.1。这些值与旧 donor 匹配。 |
| **小屋苔藓** | 新的混合比例（`Min=-0.1`、`Max=465`、`Contrast=0.8`、`Intensity=7`）将第二层在整个墙上设为 1。 | 使用旧 `MI_Mtr_Concrete_01` 值：`Blending Intensity ..=12.2`、`Blend Min ..=0.024242`、`Blend Max ..=0.287746` 和 `Blend Contrast ..=4.055842`。将这些值应用到 `MI_UBA_AlienTechBase_moss`、`AlienTechPattern_moss` 和 `AlienTech_Cubes_Moss`。名称包含 `\|     ` 前缀。 |
| **巨型 LandmarkPlant** | 网格体是骨骼网格体。旧 `M_Simple` 和 `MIM_Simple_01` 没有 `bUsedWithSkeletalMesh=True`。游戏显示 WorldGrid。 | 将 `MI_UBA_LandmarkPlant_Body_01` 和 `Flesh_01` 重新挂接到旧 `MIM_Simple_InteractableObject`。从旧 `MI_Pallet_02` 复制 Extras、StaticParameters 和 BaseProps。创建别名 `\|     Tint Map Intensity`。 |
| **出现 BLEND 纹理的方块** | `MI_UBA_AlienTech_Cubes_01` 和 `MI_UBA_AlienTech_Cubes_Moss` 启用了 `Use Tint Opacity Map=True`，但 `\|     Tint Opacity Map` 为空（null）。旧混合母材质因此使用默认的 `T_RgbMaskWithAlpha_Default`——带有 **BLEND** 字样的调试纹理。 | 在两个 MI 中将 `\|     Tint Opacity Map` 设为 `/Game/Textures/Environment/Tiles/Black`（`Black`，8×8 黑色纹理）。当 `Use ... Map` 开关开启而贴图参数为空时，会显示旧母材质的调试默认贴图。 |
| **带 BLEND 的尸体头盔** | `MI_UBA_CorpseS37_Helmet_01`（用于所有 `SM_UBA_CorpseS37_*` 网格体、`SM_UBA_CorpseS37_Helmet_01` 和 `SM_UBA_CorpseS37_Light_01`）的 6.7.2 着色器排列（`Extras`）来自旧 donor，且该 donor 的 `Use Emissive Map ....=True`，因此旧着色器在面罩上采样了继承的默认 `Emissive Map ....`（`T_RgbMaskWithAlpha_Default`，BLEND 调试纹理）。 | 将旧 6.7.2 `MI_ECL_LightFixture_Off_02`（`Use Emissive=False`、`Use Emissive Map ....=True`、`Use Opacity Map ....=False`）的 `Extras` 和 `StaticParameters` 复制到 `MI_UBA_CorpseS37_Helmet_01`。保留 Helmet 纹理和 `BasePropertyOverrides`。这会关闭头盔自发光并呈现 7.0.0 的深色面罩。 |
| **显示器屏幕：Umbra 标志** | `MI_Umbra_LogoScreen`、`_2`、`_3` 使用 Umbra 标志序列帧。使用 7.0.0 风格的旧值时材质配置错误：错误的 `SubUV_Scale` 会显示多个单元格（标志很小）；`OverlayVisibility=1` 叠加了 Skull Merchant 覆盖层；外观是黑白的而不是蓝色。15×15 的 `T_Umbra_Camp_Logo_Anim6` 保持帧本身也有抖动，因此标志在入场动画后会抖动。 | 从旧 6.7.2 `MI_Ind_Camp_Screen_Logo` 重建三个 MI：`SubUVTexture=T_Umbra_Camp_Logo_Anim`（8×8，保持帧稳定；`Anim6` 为 15×15 且会抖动）、`BaseTexture=T_Perlin_Noise_M`、`SubUVImages_X/Y=8`、`SubUV_Scale=1.0`、`SubUV_Playrate=0.26`（`_2`/`_3`：`0.21`）、`ScreenEmissiveIntensity=0.35`、`ScreenGlowIntensity=0`、`GlitchDistortion=0`、`GlitchDistortion_PanSpeed_X/Y=0`、`GlitchDistortion_Offset_X/Y=0`、`GlitchDistortion_Tiling_X/Y=1`、`OverlayVisibility=0`、`OverlayColor=(0,0,0,1)`、`SubUV_Tint=(1,1,1,1)`、`UseSubUVTexture=True`。将故障扭曲参数归零也能消除抖动；playrate 控制调整后的动画速度。雷达网格覆盖层替代了之前的噪点“雾”背景，`ScreenEmissiveIntensity=0.35` 让屏幕保持足够暗，以显示标志细节。在 6.7.2 主材质中可见 UV 范围为 `1 / (SubUV_Scale * SubUVImages)`，因此 `1.0` 正好显示一帧。最终蓝色外观：设置 `SubUV_Tint=(0.55,0.8,1.0,1)`，并启用 `Overlay=T_UBA_ScreenDisplay03_02_BC`、`OverlayColor=(0.006,0.016,0.06,1)`、`OverlayVisibility=1`、`OverlayPulse_Max/Min=1`、`OverlayPulse_Speed=0`、`Overlay_Tiling_X/Y=1`。不要使用 `(0.12,0.32,1.0)` 这类明亮的覆盖层颜色：叠加式覆盖层会过曝并遮住标志。 |
| **显示器屏幕：雷达** | `MI_Umbra_Screen3`（位于 `SM_UBA_Pannels_03`）使用 `BaseTexture`（`UseSubUVTexture=False`）。复用 ScrollCode donor 的数值时平移仍然启用（`BaseTexture_PanSpeed_Y=0.03`、`SteppedPanSpeed=5`），导致雷达向上滚动；缺少 donor 的遮罩和渐变值也会产生类似故障的输出。 | 从旧 6.7.2 `MI_Ind_Camp_Screen_ScrollCode` 重建：`BaseTexture=T_UBA_ScreenDisplay03_02_BC`（`/Game/Textures/Environment/Umbra/Props/T_UBA_ScreenDisplay03_02_BC`）、`BaseTexture_Mask=White_Linear`、`OverlayColor=(0,0,0,1)`、`OverlayVisibility=0`、`GlitchDistortion=0`、`GlitchDistortion_Tiling_X=0.05`、`ScreenGradientVisibility=1`、`ScreenGradientHeight=0.25`、`SubUVImages_X/Y=8`、`SubUV_Playrate=30`、`ScreenEmissiveIntensity=1`、`UseSubUVTexture=False`。设置 `BaseTexture_PanSpeed_Y=0` 和 `SteppedPanSpeed=1` 以停止滚动。`MI_Umbra_Screen2` 使用相同设置，纹理为 `T_UBA_ScreenDisplay01_BC`。 |

### 在 6.7.2 上修复 7.0.0 屏幕材质

7.0.0 主材质（`M_Umbra_Screen` 和三个全息主材质）无法在 6.7.2 cooked 游戏中编译：日志显示 `Tried to access an uncooked shader map ID in a cooked application` 和 `Can't compile ... with cooked content`。虽然两个版本都是 UE4.27.2，但 cooked 着色器映射属于不同的引擎构建。请使用具有兼容着色器的 6.7.2 主材质重建外观。

1. 选择具有相同根主材质和所需着色器变体的可用 6.7.2 donor MI：`UseSubUVTexture=True` 序列帧使用 `MI_Ind_Camp_Screen_Logo`，`UseSubUVTexture=False` 的 `BaseTexture` 屏幕使用 `MI_Ind_Camp_Screen_ScrollCode`。两者都使用 `M_Ind_Camp_ComputerScreen_Master`。
2. 克隆 donor MI：将导出重命名为目标 MI，替换纹理的 `Package` 和 `Texture2D` 导入，更新 `TextureStreamingData`，调整标量和向量参数。保留 donor 的 `Extras`、`StaticParameters`、`BasePropertyOverrides` 以及 `bHasStaticPermutationResource=True`，以使用 6.7.2 着色器变体。
3. 根据父主材质的 `CachedExpressionData`（`RuntimeEntries` → `ParameterInfos`/`ExpressionGuids`）修正每个 `ExpressionGUID`。如果 donor 缺少所需参数，克隆一个同类型的现有参数、重命名并赋予主材质的 GUID。
4. 重新指向正确的网格体：`SM_UBA_MainBase_Computers_Blocker_B`、`SM_UBA_MainBase_Wall_Computer` 以及 `SM_UBA_MainBase_Int_Left_BigComputer` 的 `M_Umbra_Screen` 槽位 → `MI_Umbra_LogoScreen`；`SM_UBA_Pannels_03` 已经使用 `MI_Umbra_Screen3`（雷达）。不要把这些电脑网格体指向 `MI_Ind_Camp_Screen_ScrollCode` 或 `MI_Umbra_Screen3`。
5. 视觉检查：雷达屏幕静止并显示完整蓝色雷达；标志屏幕在深蓝色雷达网格背景上显示一个填满屏幕的蓝色 Umbra 标志帧，亮度足够暗以显示标志细节，按预期速度播放，且没有 Skull Merchant 覆盖层。

检查：

- 游戏日志：0 个 `LogMaterial: Error`，0 个 uncooked shader map，0 个缺失骨骼使用标志警告。
- 视觉检查：钩子、小屋苔藓、红色植物和巨型花朵外观正确；方块上没有 BLEND 纹理；标志屏幕在深蓝色雷达网格背景上显示一个填满屏幕的蓝色动画帧；雷达屏幕静止且干净。

---

## 7. 让游戏找到地图

![运行时发现：两个缓存](guide_assets/cn/05_runtime.png)

地图可能已经打包并加载，但 `Uba_Level_01` 不会出现在 Custom Game 列表中。游戏在启动时构建资源注册表和两个缓存，这时还看不到模组包里的新文件。

### 为什么地图需要运行时插件

cooked 游戏中的 `AssetRegistry` 是静态的。在你注册之前，游戏看不到 pak 中的新包。编辑 `AssetRegistry.bin` 风险很高，因为它是大型共享基础游戏文件。改用运行时方法：`DBDAssetRegistry.asi` 读取 `AssetRegistryAddons.txt`，将配置的文件和文件夹扫描进实时注册表，并修复两个缓存：

- **地图列表缓存（`ContentScheduleManager`）：** 游戏在启动时只建立一次主题到地图的映射。如果地图之后才被扫描，它不会出现在缓存中。当配置包含 `TiledMaps/Completed` 路径时，插件会在扫描后调用游戏自己的刷新函数。
- **瓦片缓存（`UObjectLibrary`）：** 新 Blueprint 瓦片的 cooked 注册表记录没有 `ParentClass` 标签，所以游戏会过滤它们，只加载 `00-Common`。插件缓存每个配置的 `Blueprints/Tiles/` 文件夹中真实的 `FAssetData` 记录，并将它们注入瓦片库。

### 配置 `AssetRegistryAddons.txt`

配置路径：`<gameRoot>\DeadByDaylight\Content\AssetRegistryAddons.txt`。

Umbra（6.7.2）的配置示例：

```text
# Umbra map/theme
/Game/Data/Dlc/Umbra/LevelGen_ThemePropertiesDB.uasset
/Game/Data/Dlc/Umbra/ProceduralMaps.uasset
/Game/ProceduralLevelGeneration/TiledMaps/Completed/21-Umbra
/Game/Blueprints/Tiles/21-Umbra
/Game/Blueprints/Props/21-Umbra
```

- 每行一个条目。空行和以 `#`、`;` 或 `//` 开头的行会被忽略。
- 接受 `/Game/...` 路径和 FModel 路径（`DeadByDaylight/Content/...`）。
- 文件夹条目扫描的文件比文件条目多。尽可能使用文件条目。
- `TiledMaps/Completed` 条目触发地图列表缓存刷新。
- `Blueprints/Tiles/<theme>` 条目填充瓦片缓存。

### 检查结果

预期日志行：

```text
[DBDAssetRegistry] Scanning folder "/Game/ProceduralLevelGeneration/TiledMaps/Completed" ... 52 asset(s)
[DBDAssetRegistry] Scanning folder "/Game/Blueprints/Tiles/21-Umbra" ... 32 asset(s)
[DBDAssetRegistry] Tile asset cache: 32 package(s) in 1 folder(s)
[DBDAssetRegistry] Refreshed ContentScheduleManager theme record map from AssetRegistry (..., result true)
```

地图会带着图标出现在 Custom Game 列表中，并且可以被选择。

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

不要把 `manifest.txt` 或其他文件放在暂存根目录中。

### 构建 pak

整个暂存文件夹的示例。将路径替换为你自己的路径：

```powershell
$unrealPak = "<UE4.27>\Engine\Binaries\Win64\UnrealPak.exe"
$stage     = "<staging>"
$list      = "<temp>\pak_list.txt"
$outPak    = "<6.7.2 Paks>\pakchunkXXXX(ModName)-WindowsNoEditor.pak"

"`"$stage\*.*`" `"../../../*.*`"" | Set-Content -Encoding ASCII $list

& $unrealPak $outPak -create="$list" -compress
```

如果构建需要 Oodle，使用 Eefernal 包装器或传递以下参数：

```text
-compress -asynccompression -compressionformat=Oodle -compressmethod=Leviathan -compresslevel=6 -compressionblocksize=256KB -multiprocess
```

### pak 名称和加载顺序

- 使用名称格式：`pakchunkXXXX(ModName)-WindowsNoEditor.pak`。
- chunk 范围：`3XXX` Horologium 核心，`4XXX` 游戏玩法，`5XXX–6XXX` 外观，`7XXX` 视觉模组、地图和大厅，`8XXX` 音频和本地化，`9XXX` 其他。
- chunk 编号必须高于基础包（6.7.2 基础包大约到 348）。它还必须高于覆盖相同基础资源的其他模组。Umbra 移植修补 `LightData`、`ProceduralGenerationData` 和 `BP_UBA_Escape01`。因此，使用高于覆盖相同资源的其他模组的 chunk 编号。
- 如果可执行文件已修补以关闭签名检查，则不需要 `.sig` 文件。不要复制其他包的 `.sig`。

### 启动游戏进行测试

带日志启动 6.7.2。示例：

```text
DeadByDaylight-Win64-Shipping.exe -eac-nop-loaded -SaveToUserDir -UserDir="User Data" -stdout -FullStdOutLogOutput -StreamingLobby=LobbyCustom -useMonitorRefreshRate
```

等待约 25 秒。关闭游戏。读取 `DeadByDaylight.log`。修改 pak 或配置前，确保没有游戏进程在运行。

### 检查日志

日志中的良好结果：

- `LogPakFile` 挂载 pak。日志中没有 `Pak was not signed!` 或 `Invalid format!`。
- `[DBDAssetRegistry]` 显示扫描、瓦片缓存和刷新。
- `Tiles to load before sort` 包含 `/Game/Blueprints/Tiles/21-Umbra/...`。
- 日志显示 `LoadingStatus -> WaitingForLevelToBeBuilt Uba_Level_01`。
- 日志显示 `Completed loading 56/56 tiles`、`Spawned : 43/43` 和 `BuildingDone`。
- 日志显示 `Lighting : BP_Umbra_Lighting_C_... generated for theme: Umbra, world: ProceduralLevel`。
- 以下计数必须为 0：uncooked shader map ID、`Can't compile ... with cooked content`、`Failed to compile Material Instance`、`LogMaterial: Error`、缺失 `bUsedWithSkeletalMesh=True`、`Could not find SuperStruct`、`Couldn't find file for package /Script/...`、`EscapeDoor actor not found`、`DoorPanel ... is not static`、多于一个地下室生成器、缺失类型 15 和发电机生成等待。

已知非致命日志：9 行 `Missing shader resource for hash ...`（无关的旧着色器库条目）和过期的 `BP_Umbra_MazeWall1/2` 软引用。

### 最终结果

![游戏中的最终结果](guide_assets/cn/09_gallery.png)

![验证结果](guide_assets/cn/10_final_result.png)

### 清理

从 `ASI Mods` 移除任何临时诊断 ASI 插件，并恢复每个临时配置修改。关闭游戏。保留备份和之前的 pak。

---

## 9. 检查清单和故障排除

### 启动游戏之前

- [ ] 暂存区包含 `Uba_Level_01`、所有 `21-Umbra` 瓦片、`LevelGen_ThemePropertiesDB`、DLC `ProceduralMaps` 表和地图图标。
- [ ] 暂存区中没有包存在于 6.7.2，除了已记录的最小旧基础包修补：`LightData`、`ProceduralGenerationData` 和 `BP_UBA_Escape01`。
- [ ] 每个引用都指向暂存区、旧 6.7.2 Paks，或现有的 `/Script` 或引擎模块。
- [ ] 没有引用指向已移除的新主材质：`M_Umbra_Screen`、`M_Umbra_Hologram`、`M_Umbra_Hologram_PRay` 或 `M_Umbra_Hologram_ProjectionRay`。
- [ ] Wwise `.bnk` 和 `.xml` 文件位于 `DeadByDaylight/Content/WwiseAudio/Windows/`。
- [ ] 包位于 6.7.2 的 `Paks` 文件夹中，并带有较高的 chunk 编号。
- [ ] `DBDAssetRegistry.asi` 位于 `ASI Mods`。`AssetRegistryAddons.txt` 包含主题、`ProceduralMaps`、模板、瓦片和道具条目。
- [ ] 游戏启动。地图加载。发电机和出口工作。地图带图标出现在 Custom Game 列表中。
- [ ] 你移除了临时诊断文件。游戏已关闭。配置已恢复。

### 故障排除

| 症状 | 原因 | 修复 |
|---|---|---|
| 地图不在 Custom Game 列表中。 | 地图列表缓存在扫描前构建。 | 确保 `DBDAssetRegistry.asi` 已加载，且 `AssetRegistryAddons.txt` 包含 `TiledMaps/Completed`。在日志中检查 `Refreshed ... result true`。 |
| 瓦片不在 `Tiles to load before sort` 中。只有 `00-Common` 加载。 | 新瓦片记录没有 `ParentClass` 标签，游戏会过滤它们。 | 将 `Blueprints/Tiles/<theme>` 文件夹加入配置。检查日志中的瓦片缓存行。 |
| 地图瓦片没有图标。 | 清理把图标当作 UI 垃圾删除了。 | 从备份恢复 `iconMap_Uba_Level01.uasset` 和 `.uexp`。 |
| `Pak was not signed!` 或 `Invalid format!` | 文件是重命名的 zip，或签名检查开启。 | 使用 UnrealPak 构建包。使用已修补的 exe。不要使用外来的 `.sig`。 |
| 地图为空或单元格保持为空。 | 缺少匹配瓦片，或主题瓦片池未加载。 | 检查 `TilePath`、所有 `Blueprints/Tiles/<theme>/*`、`00-Common` 和 `LevelGen_ThemePropertiesDB`。在规划器中检查地图。 |
| 缺少 `AB_Escape_Umbra`、`BP_AlienBird01` 或类似文件。 | 深度 1 导出遗漏了传递依赖项。 | 从 7.0.0 Paks 中提取文件。 |
| 缺少 `MI_Umbra_LogoScreen_2/3` 或 `NS_Umbra_DustDebris_Small_2`。 | ASCII 扫描遗漏了 FName 编号或 UTF-16 引用。 | 使用 UAssetAPI、`FName.ToString()` 和 UTF-16 审查。恢复这些包。 |
| Umbra 没有声音。 | `.bnk` 和 `.xml` 文件不在 pak 中。 | 提取 `WwiseAudio/Windows/{AMB_21,Alien*_T21}.{bnk,xml}`。 |
| 崩溃：`Could not find SuperStruct GetStaticMesh`、`/Script/TheK32`。 | `K32KillerPodRestrictedZoneBox` 继承缺失的类。 | 重新挂接到 `Actor`，使用 CDO `Default__Actor`，让 `GetStaticMesh` 独立，将父调用替换为 `Actor.K2_GetActorLocation`。 |
| 崩溃：`Could not find SuperStruct AnyPlayerInRangeAnimInstance`。 | AnimBP 继承缺失的 `/Script/DBDAnimation` 类。 | 重新挂接到 `AnimInstance`，添加属性并更新字段路径所有者。 |
| `BlockFeedbackComponent` 或 `WindowLowerSideOffset` 错误。 | 新 `WindowStandard_C` 导入缺失的组件。 | 将导入重定向到 `Default__WindowStandard_C`，并删除 CDO 依赖 `-3`。 |
| 卡在 95%：`Spawn waiting on interactable [GeneratorStandard_C] 0/4`。 | 新瓦片的发电机点没有 `ObjectSpawnModifier`。 | 在 24 个瓦片的 `TileSpawnPoint#23` 上添加 `GeneratorStandard_C`（或 `GeneratorNoPole_C`）。更新导入和依赖。 |
| `EscapeDoor actor not found`。 | `BP_UBA_Escape01_C` 不在旧 `EscapeTypeActors` 中。 | 将类追加到旧 `ProceduralGenerationData` 的 `EscapeDoor`（13 → 14）。恢复 `BP_TL_Bd_Escape201`。移除 DoorPanelB..J 的 Static mobility。 |
| 多于 1 个地下室生成器，或缺失类型 15。 | `BP_TL_St_Shack` 的 `ActorSpawner_141` 类型为 `MeatLocker_Big`。 | 将类型改为 `Basement_Attachments`（15）。 |
| 材质使用默认材质。日志显示 `uncooked shader map ID` 或 `Can't compile`。 | 新的 cooked `Extras` 数据与 6.7.2 着色器不匹配。 | 将每个 MI 适配到旧 donor 的 `Extras`、`StaticParameters` 和基础属性。移除新主材质。重新指向导入。设置 `bHasStaticPermutationResource=True`。 |
| 视觉问题：霓虹颜色、缺失层、发光或花朵 WorldGrid。 | 旧主材质默认值、参数名称或比例不匹配。缺少骨骼使用标志。 | 复制缺失向量。替换调试纹理。创建别名或重命名参数。使用旧 donor 值。将 LandmarkPlant 重新挂接到支持骨骼的母材质。 |
| 方块或混合材质上出现带有 **BLEND** 字样的调试纹理。 | MI 启用了 `Use Tint Opacity Map`（或其他 `Use ... Map` 开关），但贴图参数为空，旧母材质因此使用 `T_RgbMaskWithAlpha_Default`。 | 将参数设为真实贴图。对于 `MI_UBA_AlienTech_Cubes_01` 和 `MI_UBA_AlienTech_Cubes_Moss`，将 `\|     Tint Opacity Map` 设为 `Black`（`/Game/Textures/Environment/Tiles/Black`）。注意 `\|     ` 前缀。 |
| 显示器显示平铺的动画帧网格、标志很小、标志抖动，或屏幕被 Skull Merchant 覆盖层遮挡。 | 屏幕 MI 仍使用旧的 7.0.0 参数；`SubUV_Scale` 错误；`OverlayVisibility` 默认为 `1`，使用 `T_Ind_Camp_VideoUI_WIP`；15×15 的 `T_Umbra_Camp_Logo_Anim6` 保持帧抖动。 | 从旧 `MI_Ind_Camp_Screen_Logo` 或 `MI_Ind_Camp_Screen_ScrollCode` 重建 MI。使用 `T_Umbra_Camp_Logo_Anim`（8×8）、`SubUVImages_X/Y=8`、`SubUV_Scale=1.0`（`可见 UV = 1 / (SubUV_Scale * SubUVImages)`）、`SubUV_Playrate=0.26`/`0.21`、`ScreenEmissiveIntensity=0.35`。将 `GlitchDistortion`、`GlitchDistortion_PanSpeed_X/Y`、`GlitchDistortion_Offset_X/Y` 归零并设置 `GlitchDistortion_Tiling_X/Y=1`。最终蓝色雷达网格外观：设置 `SubUV_Tint=(0.55,0.8,1.0,1)`、`Overlay=T_UBA_ScreenDisplay03_02_BC`、`OverlayColor=(0.006,0.016,0.06,1)`、`OverlayVisibility=1`、`OverlayPulse_Max/Min=1`、`OverlayPulse_Speed=0`、`Overlay_Tiling_X/Y=1`。 |
| 雷达屏幕向上滚动。 | 从 ScrollCode donor 复制了 `BaseTexture_PanSpeed_Y=0.03` 和 `SteppedPanSpeed=5`。 | 在 `MI_Umbra_Screen3`（以及 `Screen2`）上设置 `BaseTexture_PanSpeed_Y=0` 和 `SteppedPanSpeed=1`。 |
| 蓝色标志屏幕过曝，标志不可见。 | 叠加式蓝色覆盖层过亮（`OverlayColor` 接近 `(0.12,0.32,1.0)`）或屏幕自发光强度过高。 | 使用深蓝色 `OverlayColor=(0.006,0.016,0.06,1)`，保留 `SubUV_Tint=(0.55,0.8,1.0,1)`，设置 `ScreenEmissiveIntensity=0.35`，并设置 `OverlayPulse_Max/Min=1`、`OverlayPulse_Speed=0`。 |
| 标志屏幕背景看起来像噪点雾，不符合显示器风格。 | 覆盖层使用了 `T_Perlin_Noise_M`（云状噪点）而不是屏幕纹理。 | 设置 `Overlay=T_UBA_ScreenDisplay03_02_BC`（`/Game/Textures/Environment/Umbra/Props/T_UBA_ScreenDisplay03_02_BC`）、`OverlayColor=(0.006,0.016,0.06,1)`、`OverlayVisibility=1`、`Overlay_Tiling_X/Y=1`。这样得到静态深蓝色雷达网格背景。 |
| 尸体头盔面罩上显示发光的 BLEND 文字。 | `MI_UBA_CorpseS37_Helmet_01` 使用了来自旧 donor 的 `Extras` 排列，该 donor 的 `Use Emissive Map ....=True`；旧着色器会采样继承的 `Emissive Map ....` = `T_RgbMaskWithAlpha_Default`。 | 将旧 `MI_ECL_LightFixture_Off_02`（`Use Emissive=False`）的 `Extras` 和 `StaticParameters` 复制到 `MI_UBA_CorpseS37_Helmet_01`。这会关闭头盔自发光并显示深色面罩。 |
| 光照错误。 | 旧 `LightData` 没有 Umbra 行。 | 添加复制的 Umbra 描述（→ `BP_Umbra_Lighting_C`）。添加光照 Blueprint 和天空纹理。保留旧 `BP_Sky_Post`。 |
| `TileSets` 或 `NumberedTile` 不同。 | 新 `NumberedTile` 为 10×30，并使用 `NumberedTile02`。 | 不要在游戏 pak 中覆盖这些文件。仅在需要时为规划器恢复它们。 |
| 与其他模组冲突。 | 两个模组使用相同路径，或另一个模组的 chunk 更高。 | 使用更高的 chunk 编号。 |
| 旧 `Data/Dlc/Umbra` 冲突。 | 在 6.7.2 中，Umbra 是 End Transmission。 | 只添加地图专用表。不要覆盖 `DlcDB` 或其他 DB 文件。 |
| `Missing shader resource for hash ...` | 无关的旧着色器库条目。 | 忽略这些行。 |

---

## 10. 附录：术语和备份

### 术语

- **主题或 realm：** `LevelGen_ThemePropertiesDB` 中的一行（`Name`、`TilePath`、`MapPath`、`ThemeNumber`）。
- **模板：** 地图的 `PaperTileMap` 资源。
- **瓦片：** `Blueprints/Tiles/<Theme>/` 下的 Blueprint。
- **包：** 不带扩展名的路径。在磁盘上，包由 `.uasset` 和 `.uexp` 文件组成，有时还有 `.ubulk` 文件。
- **Donor：** 提供兼容 cooked 数据的旧游戏包。Donor 通常是材质实例。
- **暂存区：** 存放模组 `.pak` 文件的文件夹。
- **Cooking：** 将编辑器资源转换为游戏格式。Cooked 着色器映射属于特定游戏构建。

### 备份

保留以下备份：

- 清理前和材质适配前的暂存文件夹；
- 你修补的包的原始版本（`LightData`、`ProceduralGenerationData`、`BP_UBA_Escape01`、Blueprint 和材质实例）；
- `AssetRegistryAddons.txt`、ASI 文件和之前的模组 pak。

在新 pak 通过游戏内测试之前，保留之前可用的 pak。

---

*本指南基于真实的 Umbra `Uba_Level_01` 从 7.0.0 到 6.7.2 的移植。配套文件 `HowToBackportAMap_ForAIAgents.md` 以结构化事实表的形式为 AI 代理提供相同数据。*
