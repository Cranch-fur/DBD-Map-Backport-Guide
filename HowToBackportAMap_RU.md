# Как перенести карту Dead by Daylight в старую версию

### Из DBD 7.0.0 в DBD 6.7.2 — иллюстрированное практическое руководство

**Язык:** [English](HowToBackportAMap_EN.md) · **Русский** · [中文](HowToBackportAMap_CN.md) · [Факт-лист для ИИ](HowToBackportAMap_ForAIAgents.md)

![Перенос карты Dead by Daylight](guide_assets/ru/01_hero.png)

> **О руководстве.** Это руководство показывает, как перенести процедурную карту Dead by Daylight из новой игры 7.0.0 в старую игру 6.7.2. В качестве примера используется реальный бэкпорт карты **Umbra (`Uba_Level_01`)**. Руководство объясняет каждый шаг и показывает результат в игре.
>
> **Важно:** Бэкпорт карты — это не задача в одно нажатие. Нужно проверить, пропатчить, упаковать и протестировать cooked-ассеты, Blueprint-ы, материалы, DataTable-ы и кэши игры.

**Референсный бэкпорт**

| Пункт | Значение |
|---|---|
| Новая игра | DBD 7.0.0, сборка `784_1244155` |
| Старая игра | DBD 6.7.2, сборка `779_1221106` |
| Карта | Umbra |
| Шаблон карты | `Uba_Level_01` |
| Папка тайлов | `21-Umbra` |
| Финальный мод-пак | Один `.pak` с высоким номером чанка |
| Размер финального пака | 1 723 файла, 223 589 205 байт |
| Финальный результат теста | Загружено 56/56 тайлов. Заспавнено 43/43 актёров. Достигнут `BuildingDone`. 19 тем и 40 строк карт. 0 ошибок материалов или SuperStruct. |

---

## Содержание

1. [Карта — это не один файл](#1-карта--это-не-один-файл)
2. [Порядок работы](#2-порядок-работы)
3. [Экспорт файлов из 7.0.0](#3-экспорт-файлов-из-700)
4. [Отбор файлов карты](#4-отбор-файлов-карты)
5. [Исправление ошибок Blueprint-ов в 6.7.2](#5-исправление-ошибок-blueprint-ов-в-672)
6. [Адаптация материалов под старые шейдеры](#6-адаптация-материалов-под-старые-шейдеры)
7. [Как сделать карту видимой для игры](#7-как-сделать-карту-видимой-для-игры)
8. [Упаковка, запуск и проверка](#8-упаковка-запуск-и-проверка)
9. [Чек-листы и поиск проблем](#9-чек-листы-и-поиск-проблем)
10. [Приложение: файлы, бэкапы и термины](#10-приложение-файлы-бэкапы-и-термины)

---

## 1. Карта — это не один файл

Карта Dead by Daylight — это не один файл `.umap`. Карта — это набор ассетов. Все ассеты должны работать вместе.

![Устройство карты Dead by Daylight](guide_assets/ru/02_anatomy.png)

### Шаблон карты

Шаблон карты — это ассет `PaperTileMap`:

```text
DeadByDaylight/Content/ProceduralLevelGeneration/TiledMaps/Completed/21-Umbra/Uba_Level_01.uasset
```

У шаблона 4 или 5 слоёв:

| Слой | Значения |
|---|---|
| `Type` | `0 None, 1 Blocker, 2 Any, 3 Forest, 4 Building, 5 Maze, 6 Landmark, 7 Signature` |
| `Path` | `0 None, 1 Straight, 2 DeadEnd, 3 Corner, 4 Crossroads, 5 TJunction, 6 OrientationOnly, 7 Unspecified` (+8 OrientedCrossroads) |
| `Density` | `0 Unspecified, 1 Light, 2 Moderate, 3 Heavy, 4 Empty` |
| `Number` | Номер группы или реалма. Для `Number > 0`: `realm = ceil(Number / 10)`. |
| `Variation` | Необязательный слой. |

Значение ячейки = индекс тайла + 1. Значение 0 означает пустую ячейку. Старшие биты `PackedTileIndex` в слое `Path` хранят поворот: `0xA` = 90°, `0xC` = 180°, `0x6` = 270°.

**Важно:** В шаблоне хранятся только числа. В нём нет имён тайлов. Игра загружает пул тайлов темы и общие тайлы. Затем игра выбирает тайлы по типу, пути, плотности, номеру, размеру, интервалу, максимальному количеству и весу.

Поэтому нужно включить **полный пул тайлов темы**. Не включайте только те ячейки, которые, по вашему мнению, использует шаблон. Игра обрабатывает escape-тайлы (`AEscapeTile`) отдельно от обычного пула тайлов.

### Пул тайлов

```text
DeadByDaylight/Content/Blueprints/Tiles/21-Umbra/      # 32 ассета: 31 тайл + BP_UBA_AssestList
DeadByDaylight/Content/Blueprints/Tiles/00-Common/     # общие тайлы (уже есть в 6.7.2)
DeadByDaylight/Content/Blueprints/Tiles/TileBase01     # базовый класс (уже есть в 6.7.2)
```

### Строка темы

`Data/Dlc/Umbra/LevelGen_ThemePropertiesDB` — это DataTable. Строка Umbra содержит такие поля:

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
SubstitutionElements = [ ... ]      # пример: BP_SmallMeatLocker_Umbra
DlcIDString = Quantum
```

`TilePath` и `MapPath` — это имена папок. Это не полные пути. `SubstitutionElements` и `AudioThemeSoundBank` — это мягкие ссылки. DataTable также является источником зависимостей.

> **ОСТОРОЖНО:** В 6.7.2 папка `Data/Dlc/Umbra` относится к другому DLC (End Transmission). Не перезаписывайте `DlcDB`, `CharacterDescriptionDB`, `CustomizationItemDB` и другие DB-файлы. Добавляйте в мод только нужные таблицы карты.

### Строка выбора карты и иконка

Списку карт Custom Game также нужны два элемента:

- Строка `ProceduralMaps` для карты. В финальном исправлении эта строка находится в **DLC-таблице**: `/Game/Data/Dlc/Umbra/ProceduralMaps`. Таблица содержит только `Uba_Level_01`. Не перезаписывайте глобальную `/Game/Data/ProceduralMaps`.
- Иконка карты: `UI/UMGAssets/Icons/Maps/Umbra/iconMap_Uba_Level01.uasset` и `.uexp`. Иконка — это `Texture2D` без импортов.

В строке указаны `SortingIndex = 20` и путь миниатюры `UI/Icons/Maps/Umbra/iconMap_Uba_Level01.png`. Не удаляйте иконку при чистке файлов.

### Зависимости и звук

Включите все ассеты, на которые ссылаются шаблон, тайлы, пропы, DataTable-ы и иконка: меши, материалы, текстуры, Niagara, анимационные Blueprint-ы и звуковые события. Также включите файлы Wwise:

```text
DeadByDaylight/Content/WwiseAudio/Windows/<Bank>.bnk
DeadByDaylight/Content/WwiseAudio/Windows/<Bank>.xml
```

Для Umbra добавьте `AMB_21`, `AlienBird_T21`, `AlienCentipede_T21`, `AlienFlower_T21` и `AlienSpider_T21` (5 файлов `.bnk` и 5 файлов `.xml`).

### Игровые элементы, которые легко пропустить

- **Освещение:** Игра выбирает освещение по имени темы через `Blueprints/GameplayElements/Lighting/LightData`.
- **Выходы:** Класс должен быть в `ProceduralGenerationData.EscapeTypeActors` (список `EscapeDoor`). Если класса нет, игра отклоняет спавнер.
- **Генераторы:** Игра находит генераторы по `ObjectSpawnModifier` на `TileSpawnPoint#23`. Одного тега компонента недостаточно.
- **Подвал:** Спавнер креплений использует `EGameplayElementType::Basement_Attachments` (15). `MeatLocker_Big` — это спавнер настоящего подвала.
- **Список карт:** Карте нужны иконка и строка `ProceduralMaps`. Без этих элементов карта не появится в списке Custom Game.

---

## 2. Порядок работы

![Процесс бэкпорта](guide_assets/ru/03_pipeline.png)

Бэкпорт состоит из семи шагов:

1. Экспортировать DLC из 7.0.0.
2. Построить граф зависимостей карты.
3. Сравнить файлы с 6.7.2.
4. Собрать строгий стейджинг.
5. Пропатчить и адаптировать ассеты.
6. Упаковать и развернуть мод.
7. Зарегистрировать ассеты и обновить кэши игры.

> **ГЛАВНОЕ ПРАВИЛО:** Не перезаписывайте существующий пакет 6.7.2. Делайте минимальный патч старого базового пакета только тогда, когда это необходимо. В бэкпорте Umbra патч получили только три старых пакета: `LightData`, `ProceduralGenerationData` и `BP_UBA_Escape01`.

### Перед началом

- Запишите исходную версию, целевую версию и все пути.
- Сделайте бэкап `AssetRegistryAddons.txt`, ASI-файлов, предыдущих мод-паков и всех ассетов, которые вы меняете или удаляете.
- Убедитесь, что исполняемый файл 6.7.2 принимает неподписанные паки. Убедитесь, что ASI-плагины загружаются.
- Держите папку стейджинга вне папки `Content` игры. Для Umbra используйте `...\Steam Depot Downloader\Game\Umbra\Umbra`.

---

## 3. Экспорт файлов из 7.0.0

### Используйте DBDDlcExtractor

1. Выберите папку **7.0.0** `DeadByDaylight\Content\Paks`.
2. Выберите движок UE 4.27. Добавьте AES-ключ или `.usmap`, если сборка этого требует.
3. Выберите DLC (`Umbra`).
4. Выберите глубину ссылок:
   - `0` экспортирует только файлы DLC.
   - `1` экспортирует файлы DLC и прямые ссылки. Этот вариант быстрый, но неполный.
   - `full` экспортирует транзитивное замыкание. Используйте этот вариант для карты, когда это возможно.
5. Проверьте `manifest.txt`. В нём должно быть `[Failed: 0]`.

Экспорт Umbra с глубиной 1 содержал:

```text
1187 assets (735 DLC files + 452 referenced)
2670 files on disk (.uasset/.uexp/.ubulk) + manifest.txt
```

Глубина 1 пропустила, например, такие ассеты: `AB_Escape_Umbra`, `BP_AlienBird01/02`, `BP_Alienspider01`, `BP_AlienCentipede01_TL_Fr_HD_201_B1`, `MI_Audio_Concrete`, `T_Decal_Crack4_01_BC/N`, `SK_UBA_ExitDoor_01_REF`, `SK_UBA_Hook_01_REF` и `AB_SmallMeatLocker_Umbra`. В экспорте также нет файлов Wwise `.bnk` и `.xml`.

В экспорте много файлов, которые вам не нужны: UI, персонажи, перки, аддоны, косметика, диалоги, лобби, контент K32 и некартовые файлы `Data/Dlc/Umbra/*DB`.

### Поиск отсутствующих файлов

- **Файл есть в паках 7.0.0, но его нет в 6.7.2:** извлеките файл. Самописный инструмент извлечения (`UmbraExtract`) читает список пакетов. Он извлекает файлы `.uasset`, `.uexp`, `.ubulk`, `.bnk` и `.xml` из паков. Он сохраняет структуру `DeadByDaylight/Content/...`. Сопоставление пакетов не учитывает регистр.
- **Файла нет ни в одной игре:** скорее всего, ссылка устарела или существует только в редакторе. Игнорируйте ссылку, если лог игры не показывает, что файл необходим.
- **Нужно осмотреть или изменить шаблон:** откройте шаблон в **DBDProceduralPlanner**. Загрузите архивы из паков. Откройте шаблон в 2D- или 3D-виде. Измените шаблон. Экспортируйте `Game package` (`.uasset` и `.uexp`).
- **Нужно осмотреть DataTable или пакет:** используйте `PakDump`, чтобы вывести список или дамп файлов в паках. Используйте `DumpAsset`, чтобы вывести импорты и свойства локального пакета через UAssetAPI.

### Другие инструменты

- **UAssetAPI 1.1.0:** библиотека .NET. Она читает и записывает пакеты UE 4.27. Все самописные патчеры используют эту библиотеку.
- **CUE4Parse 1.2.2:** монтирует паки для списков файлов, хешей и сырого извлечения.
- **FModel:** просматривает паки и пути `/Game/...`. Рантайм-мод реестра принимает формат путей FModel (`DeadByDaylight/Content/...`) и преобразует его.
- **UnrealPak (UE 4.27.2):** создаёт и проверяет файлы `.pak`. Обёртка Eefernal может передавать аргументы Oodle из `PackagingArguments.txt`.
- **Dumper-7:** сгенерированный SDK. Он даёт раскладку классов и смещения.
- **MinHook:** библиотека хуков для рантайм-ASI.
- **Инструменты анализа:** Capstone, pefile, Python, ctypes, dbghelp и PowerShell. Эти инструменты находят смещения и анализируют функции.

### Самописные вспомогательные инструменты

Вспомогательные инструменты — это небольшие программы в `C:\Users\Cranch\AppData\Local\Temp\opencode`.

| Инструмент | Функция |
|---|---|
| `PakDump` | Выводит список и дамп файлов в паках. |
| `UmbraImports` | Читает ссылки-зависимости из локальных файлов `.uasset`. Читает импорты, рекурсивные свойства и мягкие пути. |
| `UmbraExtract` | Извлекает выбранные пакеты и файлы Wwise из новых паков. |
| `UmbraDeps` | Сравнивает локальные пакеты со старой игрой по SHA-256 (`.uasset`, `.uexp`, `.ubulk`). |
| `AuditRefs` | Находит отсутствующие ссылки и импорты `/Script/...`. Также обрабатывает номера FName и строки UTF-16. |
| `PatchK32` | Перепаривает `K32KillerPodRestrictedZoneBox` с отсутствующего `/Script/TheK32`. |
| `PatchUmbra`, `PatchUmbraGen` | Патчат Blueprint-ы, модификаторы спавна генераторов, тип подвала и escape-тайлы. |
| `PatchLighting` | Копирует описание освещения `Umbra` в старый `LightData`. |
| `ProcMapsTool` | Создаёт DLC-таблицу `ProceduralMaps` с одной строкой. |
| `UmbraAdapt` | Основной адаптер материалов. Режимы: `adapt`, `verify`, `scanmats`. Также есть помощники для копирования, переименования и создания алиасов параметров. |
| `DBDAssetRegistry` (ASI) | Сканирует рантайм AssetRegistry. Внедряет кэш тайлов. Обновляет `ContentScheduleManager`. |
| `MapSelProbe`, `ProcMapsProbe`, `DBDTestTeleport` | Временные тестовые инструменты. Удалите все три после тестов. |

---

## 4. Отбор файлов карты

Экспорт DLC содержит больше файлов, чем нужно карте. Используйте шаги ниже, чтобы отобрать файлы карты.

### Шаг 1: Задайте корни карты

Для Umbra используйте такие корни:

```text
DeadByDaylight/Content/ProceduralLevelGeneration/TiledMaps/Completed/21-Umbra/Uba_Level_01
DeadByDaylight/Content/Blueprints/Tiles/21-Umbra/*
DeadByDaylight/Content/Blueprints/Props/21-Umbra/*
DeadByDaylight/Content/Data/Dlc/Umbra/LevelGen_ThemePropertiesDB
```

**Не включайте** `Data/Dlc/Umbra/LevelGen_KillerItemDependenciesDB` в бэкпорт только карты. Эта таблица описывает предметы силы убийцы K32: `VE_K32Power`, `BP_K32ItemBox`, `BP_K32ItemBoxSpawnerWeightStrategy` и `K32_TunableValue`. K32 нет в 6.7.2.

### Шаг 2: Пройдите по всем типам ссылок

Пакеты UE 4.27 содержат ссылки разных типов:

- **Жёсткие импорты:** `UAsset.Imports` с классом `Package`. Имя начинается с `/Game/`, `/Engine/`, `/Niagara/` или `/Wwise/`.
- **Мягкие ссылки:** `SoftObjectPropertyData` и `SoftObjectPathPropertyData`. В UE 4.27 путь находится в `AssetPath.AssetName` как `/Game/.../Asset.Asset`. Рекурсивно обходите структуры, массивы, карты и множества.
- **DataTable-ы:** `DataTableExport` — это не обычный экспорт с `Data`. Обходите строки отдельно. Можно также просканировать карту имён пакета на `/Game/...`. Это сканирование даёт больше ссылок, включая ссылки только для редактора.
- **Строки в `.uexp`:** сканируйте достижимые файлы `.uexp` на `/Game/`, `/Engine/`, `/Niagara/` и `/Wwise/`. Этот шаг находит строки, которых нет в карте имён `.uasset`.
- **Номера FName:** ссылка может использовать базовое имя и номер. Например, `MI_Umbra_LogoScreen` с номером 3 означает `MI_Umbra_LogoScreen_2`. Номер 4 означает `_3`. Некоторые ссылки — это **строки UTF-16 в `.uexp`**, например `NS_Umbra_DustDebris_Small_2`. Чистое ASCII-сканирование пропустило `MI_Umbra_LogoScreen_2`, `MI_Umbra_LogoScreen_3` и `NS_Umbra_DustDebris_Small_2`. Восстановите эти пакеты из бэкапа удалённых файлов. Всегда используйте импорты и свойства UAssetAPI, `FName.ToString()` и сканирование UTF-16.

Нормализуйте каждую ссылку перед сравнением:

| Логический путь | Путь пакета |
|---|---|
| `/Game/...` | `DeadByDaylight/Content/...` |
| `/Engine/...` | `Engine/Content/...` |
| `/Niagara/...` | `Engine/Plugins/FX/Niagara/Content/...` |
| `/Wwise/...` | `DeadByDaylight/Plugins/Wwise/Content/...` |
| `/Script/...` | Нативный модуль. Игнорируйте его при сопоставлении пакетов. |

Удалите суффиксы `:subpath` и `.Object`. Сравнивайте в нижнем регистре.

### Шаг 3: Постройте замыкание и классифицируйте ссылки

Запустите поиск в ширину (BFS) от корней по локальному экспорту. Для Umbra BFS нашёл **908 ассетов** из 1 187.

Ссылки вне экспорта делятся на три группы:

1. **Пакет есть в 6.7.2:** базовая игра удовлетворяет ссылку.
2. **Пакет есть в паках 7.0.0, но его нет в 6.7.2:** это новая зависимость. Извлеките её и добавьте.
3. **Пакета нет ни в одной игре:** ссылка устарела или существует только в редакторе. Игнорируйте её. Для Umbra было 9 таких ссылок:

```text
Audio/SoundBanks/AMB                         (артефакт разбора FName; реальный пакет — AMB_21)
Blueprints/Props/21-Umbra/BP_Umbra_MazeWall1
Blueprints/Props/21-Umbra/BP_Umbra_MazeWall2
Blueprints/Tiles/21-Umbra/BP_TL_Fr_LD
Blueprints/Tiles/21-Umbra/BP_TL_Fr_MD
Blueprints/Tiles/21-Umbra/BP_TL_Wl_Maze
Effects/Materials/MI_Spark_Level
Effects/VectorField/Environment/Asylum/VF_ChapelDust
Meshes/InteractableObjects/SpecialEvents/7thAnniversary/BP_7th_Basement_Deco_7thAnniversary1
```

### Шаг 4: Сравните с 6.7.2

1. Составьте список пакетов старой игры.
2. Сравните каждый пакет из замыкания экспорта со старой игрой. Используйте SHA-256 для каждого расширения: `.uasset`, `.uexp` и `.ubulk`.
3. Разделите пакеты на три группы:
   - **identical:** все расширения совпадают. Удалите пакет.
   - **changed:** старый пакет существует, но отличается. По умолчанию **не перезаписывайте** его. Игра 6.7.2 использует свою версию.
   - **new:** пакета нет в 6.7.2. Этот пакет — кандидат на включение.

Для Umbra 229 из 908 пакетов уже были в 6.7.2: 180 identical и 49 changed. Полное обновление всех изменённых старых пакетов добавило бы 147 пакетов. Такое обновление также добавило бы материалы персонажей, ИИ выживших, перки и другие несвязанные файлы. Не делайте полное обновление.

### Шаг 5: Соберите строгий стейджинг и удалите лишние файлы

Начните с новых пакетов из экспорта (для Umbra — 679). Пройдите по каждой ссылке:

- Пакета нет в старой игре и нет в стейджинге: извлеките пакет из паков 7.0.0. Добавьте пакет. Продолжите поиск.
- Пакет есть в старой игре, включая `changed`: остановитесь. Пакет поставляет базовая игра.
- Пакета нет ни в одной игре: игнорируйте его.

Затем снова посчитайте достижимость **без** перезаписей. Удалите каждый новый пакет, который достижим только через перезаписанный старый пакет. Для Umbra этот шаг удалил 6 пакетов:

```text
Blueprints/GameplayElements/Interactable/Window/BlockFeedback/BP_WindowBlocker_Audio
.../BP_WindowBlocker_Smoke_Other
.../BP_WindowBlocker_Smoke_Self
.../BP_WindowBlocker_Spikes
Materials/Masters/Environment/MF_overlay_backside
ProceduralLevelGeneration/TiledMaps/Textures/NumberedTile02
```

### Ключевые числа Umbra

![Ключевые числа Umbra](guide_assets/ru/04_numbers.png)

| Этап | Количество |
|---|---|
| Экспорт DLC (глубина 1) | 1 187 ассетов, 2 670 файлов + manifest |
| Достижимо от корней карты (без killer DB) | 908 ассетов |
| Уже есть в 6.7.2 | 229 (180 identical + 49 changed) |
| Новые ассеты из экспорта | 679 |
| Добавлено из паков 7.0.0 | 70 |
| Удалено (достижимо только через перезаписи) | 6 |
| Возвращено после проверки FName/UTF-16 | 3 (`MI_Umbra_LogoScreen_2`, `MI_Umbra_LogoScreen_3`, `NS_Umbra_DustDebris_Small_2`) |
| Итого в строгом стейджинге | **746 новых `.uasset`** + **10 файлов Wwise** = **1 709 файлов, около 600 МБ** |
| Старые пакеты 6.7.2, перезаписанные на этом этапе | **0** |

94 старых пакета из шага чистки (49 changed из экспорта + 45 direct changed, включая три `TileSets`) и 6 новых удалённых пакетов лежат в `umbra_replaced_backup` с `manifest.tsv`.

### Исключайте эти файлы по умолчанию

- UI: `UI/UMGAssets/*`, портреты, иконки, фоны магазина и подношения. **Исключение:** иконка карты.
- Персонажи: `Characters/Slashers/*`, `Characters/Campers/*`, косметика и брелоки. **Исключение:** реальные зависимости карты.
- Перки, аддоны и предметы: `Blueprints/Perks/*`, `ItemAddons/*`, `GameplayElements/Item/*` и `Data/ScoreCurves/*`. **Исключение:** ассеты, на которые ссылается карта, например `K32KillerPodRestrictedZoneBox`.
- Аудио-диалоги и звуковые события, на которые карта не ссылается.
- Лобби: `*_Lobby`, `LobbyTrees` и `LobbyUmbra.umap/.uexp`. Лобби — это отдельная карта в базовых паках 7.0.0. Игровой карте лобби не нужно.
- Некартовые DB: `DlcDB`, `CharacterDescriptionDB`, `CustomizationItemDB`, `ItemDB`, `ItemAddonDB`, `PerkDB`, `OfferingDB`, `ScoreDB`, `StatusEffectDB`, `SubtitlesDB` и `Charms/*`.
- `Data/Dlc/Umbra/LevelGen_KillerItemDependenciesDB` и зависимости K32 ItemBox, если вы не переносите K32.
- `manifest.txt`.
- Каждый пакет, который уже есть в 6.7.2 (`identical` или `changed`), если вы не выбрали осознанную перезапись.

### Особые случаи

- **`TileSets`:** в 6.7.2 есть `DbD_BaseTiles`, `DbD_TypeTyles` и `NumberedTile`. В 7.0.0 эти файлы изменены. `NumberedTile` вырос с 10×20 (200 тайлов, `NumberedTile`) до 10×30 (300 тайлов, `NumberedTile02`). Строгий режим исключает эти файлы. Игре они не нужны для `Uba_Level_01`, потому что шаблон хранит числа, а не ссылки на тайлы. Если планировщику нужно показывать номера больше 200, восстановите `NumberedTile` и `NumberedTile02` только для планировщика. Не кладите их в игровой пак.
- **Старая `Data/Dlc/Umbra`:** в 6.7.2 эта папка относится к другому DLC. Кладите в мод только `LevelGen_ThemePropertiesDB` карты (объединяйте строки при необходимости) и файлы конкретной карты.
- **K32:** `K32KillerPodRestrictedZoneBox` используется тайлами Umbra и `BP_UBA_Escape01`. Оставьте пакет и адаптируйте его (см. раздел 5).
- **Иконка карты:** восстановите `UI/UMGAssets/Icons/Maps/Umbra/iconMap_Uba_Level01.uasset` и `.uexp`, если чистка их удалила.
- **DLC `ProceduralMaps`:** создайте `/Game/Data/Dlc/Umbra/ProceduralMaps` из таблицы `ProceduralMaps` версии 7.0.0. Оставьте только строку `Uba_Level_01`. Используйте `ProcMapsTool make`. Не перезаписывайте глобальную `/Game/Data/ProceduralMaps`. Проверьте, что объединённая транзиентная таблица содержит 42 строки и включает `Uba_Level_01`.

---

## 5. Исправление ошибок Blueprint-ов в 6.7.2

![Исправления Blueprint-ов](guide_assets/ru/06_blueprint_fixes.png)

Новые ассеты 7.0.0 используют нативные классы и игровые правила, которых нет в 6.7.2. Используйте такой метод:

1. Запустите карту. Прочитайте `DeadByDaylight.log`.
2. Найдите в логе строки `Could not find SuperStruct`, `Couldn't find file for package /Script/...`, `EscapeDoor actor not found`, `Spawn waiting on interactable` и `Missing key element type`.
3. Выведите дамп проблемного ассета через UAssetAPI. Сравните импорты, экспорты и свойства с SDK 6.7.2.
4. Пропатчите импорты, родителей классов, родителей CDO, функции Blueprint, зависимости и пути полей. Сохраните оригиналы в бэкап. Прочитайте пакет снова и проверьте патч.
5. Проверьте каждый импорт `/Script/<Module>.<Class>` в финальном наборе по SDK 6.7.2 до запуска игры.

### Краш K32 killer pod

**Симптом:** Игра падает с ошибкой `Could not find SuperStruct GetStaticMesh to create GetStaticMesh`. В логе также есть `Couldn't find file for package /Script/TheK32`.

**Причина:** `Blueprints/GameplayElements/Item/K32Power/K32KillerPodRestrictedZoneBox` наследуется от `/Script/TheK32.K32KillerPodRestrictedZone`. Этого класса нет в 6.7.2. Тайлы Umbra и `BP_UBA_Escape01` ссылаются на пакет. Не удаляйте пакет.

**Исправление (`PatchK32`):**

- Замените импорт класса `/Script/TheK32.K32KillerPodRestrictedZone` на `/Script/Engine.Actor`.
- Замените импорт CDO `Default__K32KillerPodRestrictedZone` на `Default__Actor`. Измените `ClassPackage` с `/Script/TheK32` на `/Script/Engine`.
- Сделайте `GetStaticMesh` отдельной функцией Blueprint (`SuperIndex = 0`).
- Замените импортированную родительскую функцию на существующую `Actor.K2_GetActorLocation`.

### Краш Animation Blueprint

**Симптом:** Игра падает с ошибкой `Could not find SuperStruct AnyPlayerInRangeAnimInstance to create AB_Alienspider01_C`.

**Причина:** `AB_Alienspider01` и `AB_UBA_LandmarkPlant_01` наследуются от `/Script/DBDAnimation.AnyPlayerInRangeAnimInstance`. Этого класса нет в 6.7.2.

**Исправление:**

- Перепарьте оба Blueprint-а на `/Script/Engine.AnimInstance`. Замените импорт класса и CDO `Default__AnyPlayerInRangeAnimInstance` на `Default__AnimInstance` (`/Script/Engine`).
- Добавьте в сгенерированный класс два свойства Blueprint: `_nearbyRangeCm` (float) и `_isAnyPlayerInNearbyRange` (bool).
- В каждом `FFieldPath` (`ScriptBytecode` и `PropertyAccessLibrary.PathSegments`) измените `ResolvedOwner` с импорта `-8` на индекс экспорта класса (`4` или `3`).

Бэкпорт не реализует проверку близости. `_isAnyPlayerInNearbyRange` остаётся `false`. Паук проигрывает idle-анимацию. LandmarkPlant остаётся закрытым. Для карты этого достаточно.

### Компонент обратной связи окна

**Симптом:** В логе есть ошибки про `BlockFeedbackComponent` или `WindowLowerSideOffset`.

**Причина:** Новый `WindowLowerSideOffset` импортирует `BlockFeedback_GEN_VARIABLE` из нового `WindowStandard_C`. Класса `/Script/DBDGameplay.BlockFeedbackComponent` нет в 6.7.2.

**Исправление:**

- Перенаправьте импорт `BlockFeedback_GEN_VARIABLE` на существующий `Default__WindowStandard_C`. Задайте внешний пакет `WindowStandard`, `ClassPackage` `/Game/.../WindowStandard` и `ClassName` `WindowStandard_C`.
- Удалите зависимость `-3` из `SerializationBeforeSerializationDependencies` CDO.

### Зависание загрузки на 95% (генераторы)

**Симптом:** Экран загрузки остаётся на 95%. В логе есть `Spawn waiting on interactable [GeneratorStandard_C] 0/4`.

**Причина:** Новые тайлы помечают генераторный `TileSpawnPoint` (`TileSpawnPoint#23`) только тегом `ComponentTags=["Generator01"]`. 6.7.2 находит генераторные точки по `ObjectSpawnModifier` с классом-наследником `GeneratorStandard_C`. Без этого модификатора игра находит 0 генераторов из 4.

**Исправление (`PatchUmbraGen`):**

- Во все **24** тайла `21-Umbra` с `TileSpawnPoint#23` (включая `BP_TL_St_MainBuilding` и `BP_TL_St_Shack`) добавьте `ObjectSpawnModifier` с импортом `GeneratorStandard_C`.
- Исключения: `BP_TL_Fr_MD_203` и `BP_TL_Lm_SpaceRover` используют `GeneratorNoPole_C`. В `BP_TL_Fr_MD_203` замените существующее значение `BP_Editor_Generator_NoPole_C`.
- Добавьте в конец таблицы импортов импорт пакета `/Game/Blueprints/GameplayElements/Interactable/Generator/GeneratorStandard` (или `GeneratorNoPole`) и импорт класса `GeneratorStandard_C` (или `GeneratorNoPole_C`).
- Добавьте класс в `CreateBeforeSerializationDependencies`.

Результат: спавнится 4/4 генераторов. Игра достигает `BuildingDone`.

### Спавнер подвала в лачуге

**Симптом:** В логе есть `There are more than 1 basement spawner ...` и `Missing key element type=(15) on tile BP_TL_St_Shack`.

**Причина:** В новом `BP_TL_St_Shack` у `ActorSpawner_141` (`BP_Fl_UBA_16x16_Basement_shack`) тип `MeatLocker_Big`. 6.7.2 ожидает `Basement_Attachments` (15). В тайле получается два спавнера `MeatLocker_Big` и нет спавнера типа 15.

**Исправление:** Измените `Type` у `ActorSpawner_141` на `Basement_Attachments`. Тогда `basementSpawner02` остаётся единственным `MeatLocker_Big` (настоящий подвал).

### Выходы

**Симптом:** В логе есть `EscapeDoor actor not found in tile 'BP_TL_Bd_Escape201_C_...'`.

**Причина:** Спавнер тайла ссылается на новый класс `BP_UBA_Escape01.BP_UBA_Escape01_C`. В старом `ProceduralGenerationData.EscapeTypeActors` этого класса нет.

Есть два способа:

- **Запасной вариант:** Замените `Visualization` спавнера в тайле на старый `BP_IND_Escape_01.BP_IND_Escape_01_C`. Этот вариант работает, но показывает неправильную модель ворот.
- **Финальный способ (родные ворота карты):**
  1. Восстановите оригинальный `BP_TL_Bd_Escape201` из `umbra_gen_original_backup`. Оригинальный файл ссылается на `BP_UBA_Escape01.BP_UBA_Escape01_C`.
  2. Пропатчите **старый 6.7.2** `ProceduralGenerationData` в мод-паке. Добавьте `BP_UBA_Escape01.BP_UBA_Escape01_C` в список `EscapeDoor` (с 13 до 14 записей).
  3. В `BP_UBA_Escape01` удалите явные переопределения `Mobility=Static` у `DoorPanelB..J_GEN_VARIABLE`. Панели наследуют подвижность `DoorPanelA`. Без этого изменения в логе появляется `AttachTo ... is not static`.

Результат теста: 0 предупреждений `DoorPanel`. 0 ошибок `EscapeDoor actor not found`. Починка генератора работает. Выход открывается. Побег работает.

### Устаревшие мягкие ссылки

У `BP_TL_Wl_Maze_202` и `BP_TL_Wl_Maze_204` есть мягкие ссылки на `BP_Umbra_MazeWall1` и `BP_Umbra_MazeWall2`. Этих пакетов нет ни в одной игре. Предупреждения не фатальны. Игнорируйте их или очистите `SoftObjectPathPropertyData`.

### Освещение

**Симптом:** Umbra использует `BP_Lighting_01` вместо своего освещения.

**Причина:** `LightData` сопоставляет `ThemeName` с Blueprint-ом освещения. В старом `LightData` нет строки `Umbra`.

**Исправление (`PatchLighting`):**

- Скопируйте описание `Umbra` из нового `LightData` в **старый** `LightData`. Задайте для `LowMedium` и `HighUltra` значение `BP_Umbra_Lighting_C`.
- Добавьте `BP_Umbra_Lighting`. Этот Blueprint наследуется от старого `BP_Sky_Post_C`.
- Добавьте текстуры `T_UBA_LUT`, `T_Umbra_SKY`, `T_Umbra_SKY_Flowmap`, `T_Umbra_SKY_HDR` и `T_Umbra_SKY_Mask`.
- Не перезаписывайте старый `BP_Sky_Post`. Новый `BP_Sky_Post` добавляет переменные flowmap (`Custom vector flowmap`, `Pole to Pole Movement`, `Horizon Tint Falloff`, `Use Additive Flowmap`, `Flowmap Strenght`) и меняет `UpdateMaterials`. Карта работает и без этих изменений (фиолетовое небо и синий туман). Улучшение flowmap необязательно.

Подтверждение в логе: `Lighting : BP_Umbra_Lighting_C_... generated for theme: Umbra, world: ProceduralLevel`.

---

## 6. Адаптация материалов под старые шейдеры

![Адаптация материалов](guide_assets/ru/07_materials.png)

### Проблема

Новые материалы 7.0.0 содержат **cooked inline shader maps** в `NormalExport.Extras`. Новая игра скомпилировала эти карты шейдеров для шейдеров 7.0.0. В 6.7.2 таких шейдеров нет. В логе появляются `Tried to access an uncooked shader map ID in a cooked application`, `Invalid shader map ID` или `Can't compile ... with cooked content`. После этого игра использует материал по умолчанию.

**Не портируйте шейдеры.** Адаптируйте каждый материал к старой cooked-карте шейдеров из 6.7.2.

### Как работает адаптация

Cooked `MaterialInstanceConstant` хранит статический ресурс шейдера в `NormalExport.Extras`. Этот блок содержит собственную таблицу FName. Вы можете скопировать блок `Extras` из старого донора в новый пакет после перенацеливания FName. Также нужно скопировать правильные `StaticParameters` и `BasePropertyOverrides`. Если эти поля не совпадают, хеш базовых свойств или static combo может быть неправильным.

Соблюдайте правила:

- Каждый MI со скопированными `Extras` или `StaticParameters` **должен** иметь `bHasStaticPermutationResource = True`.
- Для осознанно **нестатического** MI удалите `bHasStaticPermutationResource` и `StaticParameters`. Очистите `Extras` до `byte[0]`.
- Не устанавливайте `HasOverridenBaseProperties()` в true (например, `bOverride_OpacityMaskClipValue=True`) без настоящего статического ресурса. Тогда `InitStaticPermutation` устанавливает `bHasStaticPermutationResource=true` и пытается собрать карту шейдеров для родительского мастера. В cooked-игре эта операция падает.
- UAssetAPI хранит имена с числовыми суффиксами как базовое имя и номер. Сравнивайте `FName.ToString()`, а не только `.Value.Value`.
- Имена параметров должны совпадать точно. Это правило включает префикс `|     ` у blend- и emissive-параметров.

### Первый проход: заставить карту загрузиться

Используйте `UmbraAdapt` (UAssetAPI). План сопоставления — `umbra_match_plan.json` (119 записей). Старые доноры лежат в `old_sources_raw\DeadByDaylight\Content` (85 пакетов).

1. **119 статических MI со старым корневым мастером:** восстановите оригинальные пакеты. Скопируйте в каждый пакет старые донорские `Extras` и `StaticParameters`. Установите `bHasStaticPermutationResource=True`. Выбирайте донора по корневому мастеру, эффективным static switches, маскам компонентов и базовым свойствам. 32 донора — точные совпадения. Сделайте два исправления базовых свойств:
   - `Effects/Materials/SlasherK32/MI_Umbra_Spores_03`: удалите `bOverride_TwoSided` и `TwoSided`. У старого донора `Mi_ConcreteChunksNiagara` значение `TwoSided=false`.
   - `Materials/Instances/Umbra/Vegetation/MI_UBA_BigLeafPurple_01_RGB`: добавьте `bOverride_CastMaskedMaterialShadow=True` и `CastMaskedMaterialShadow=True` (как у `MI_ASY_Bed_Wire01`).
2. **`Materials/Lighting/MI_LF_UBA_SmallScreen01`:** сделайте этот MI нестатическим. Он наследует карту шейдеров старого мастера `M_LF_TubeLight`. Удалите статический флаг и `StaticParameters`. Очистите `Extras`. Задайте базовые свойства `ShadingModel=MSM_Unlit` и `OpacityMaskClipValue=0.3333`.
3. **Экранные MI** (`MI_Umbra_LogoScreen`, `LogoScreen_2`, `LogoScreen_3`, `Screen2` и `Screen3`): перепарьте на старый `M_Ind_Camp_ComputerScreen_Master`.
   - `LogoScreen*`: скопируйте `Extras`, `StaticParameters` и `BasePropertyOverrides` из `MI_Ind_Camp_Screen_Logo`.
   - `Screen2` и `Screen3`: скопируйте эти поля из `MI_Ind_Camp_Screen_ScrollCode`.
   - Переименуйте параметры: `Texture` → `BaseTexture`; `Animation Speed` → `SubUV_Playrate`; `Brightness` → `ScreenEmissiveIntensity`; `Emissive` → `ScreenGlowIntensity`; `Glitch Panner X/Y` → `GlitchDistortion_PanSpeed_X/Y`.
4. **Голограммы:**
   - `MI_Umbra_Hologram_PlanetShip` → старый `M_Base_UnlitTranslucent`. Используйте донора `MI_LensFlare_4`. Переименуйте `Boost` → `Emissive Power` и `Color1` → `EmissiveColor`.
   - `MI_Umbra_Hologram_BG` → старый `MI_LensFlare_4` напрямую. У этого MI нет собственных Extras или StaticParameters. Используйте те же переименования. Скопируйте BaseProps.
5. **Удалите 4 новых мастера** из стейджинга: `M_Umbra_Screen`, `M_Umbra_Hologram`, `M_Umbra_Hologram_PRay` и `M_Umbra_Hologram_ProjectionRay`.
6. **Перенаправьте импорты мешей и Niagara:**
   - `SM_UBA_MainBase_Computers_Blocker_B`, `SM_UBA_MainBase_Int_Left_BigComputer` и `SM_UBA_MainBase_Wall_Computer`: замените `M_Umbra_Screen` на старый `MI_Ind_Camp_Screen_ScrollCode`.
   - `NS_Umbra_Hologram`: замените `M_Umbra_Hologram_PRay` и `M_Umbra_Hologram_ProjectionRay` на старый `MI_LightRaysBasement`.
7. **MI животных Umbra вне `Materials/`:** `MI_alienbird01`, `MI_AlienSpider01` и `MI_AlienCentipede01`. Оставьте их нестатическими дочерними MI старых `MI_Camper_Cust` и `MI_Camper_Cust_DS`. Удалите `bHasStaticPermutationResource` и `StaticParameters`. Очистите `Extras`. Удалите `bOverride_OpacityMaskClipValue`. Задайте `BasePropertyOverrides` со значением `OpacityMaskClipValue=0.3333` без флагов переопределения.

После этого прохода карта загрузилась без ошибок компиляции материалов. Тест загрузил 56/56 тайлов, заспавнил 43/43 актёров и достиг `BuildingDone`.

### Визуальные проверки: сделать карту правильной

![Визуальные проверки: до и после](guide_assets/ru/08_before_after.png)

На правом изображении показан скриншот `shot_v5_fix`.

Загрузка без ошибок — только часть работы. Старые мастера используют другие имена параметров, другие шкалы смешивания и яркие отладочные значения по умолчанию. Шаги ниже — это идемпотентные шаги 9–14 из `UmbraAdapt`.

| Область | Проблема | Исправление |
|---|---|---|
| **Деревья** | Другой визуальный мод перезаписывает эти материалы и использует фиктивного родителя `MIM_Simple_01_DISABLED`. | Перепарьте на старый `MIM_Simple_TreeTrunk`: `MI_UBA_BubbleGround_A_02`, `Fruit_A_01`, `Tree_A_Bark/Vines`, `Tree_B_Bark/Fruit_01/Vines_01`. |
| **Здания и пропы** | Старый шейдер сэмплил отладочные текстуры по умолчанию. | Переведите на старый `MI_Asy_BallGame_01`. Замените `T_Diffuse_Default` и `T_DiffuseWithAlpha_Default` на `T_Com_PaintedWoodWhite_BC`; замените `T_NormalMap_Default` на `T_Com_IronMetal_A_N`; замените `T_MRH_Default` на `T_Com_MetalPainted_B_HRM` (для `MainBase_Exterior` используйте `T_COM_MetalPaintedClean_ORM`). Создайте алиас `HRM\ORM Map` → `HRM\ORM Map .`. Для `MI_UBA_HumanTechMain1` используйте старый `MIM_Simple_01` и `MI_BRL_TPL_Column_02`. |
| **Растения-хищники** | Яркие векторы по умолчанию (`MIM_Simple_01 BaseColor` — маджента; `MIM_BlendMapRgb` — оранжевый, зелёный и синий) и отладочные текстуры. | Скопируйте недостающие векторы от старых доноров (`MI_BRL_MD_WoodLogsChopped`, `MI_Asylum_Chapel_CarpetDmg_...`). Сделайте цвета слоёв нейтральными. Замените отладочные текстуры на реальные `T_UBA_Carnivore*`. |
| **Красное зубастое растение: листья** | `MI_UBA_BigLeafPurple_01_RGB` использовал `MI_ASY_Bed_Wire01` (маска R вместо A). Игра замаскировала листья. | Перепарьте на старый `MI_Foliage_v2_Masked` с Extras от `MI_BRL_Larch_Leaves_01`. Создайте алиасы карт на `Main_BaseColor`, `Main_Normal` и `Main_ORM`. Задайте `Main_BaseColorTint` белым. |
| **Красное зубастое растение: тело** | `MI_UBA_VegetationBlocker_01` использовал `MI_MTR_OldStove_01`. Отсутствующий слой использовал отладочную текстуру. | Переведите на старый `MI_ECL_WoodDesk_Office_01` (та же раскладка слоёв: `.` + `   .` + `..`). Используйте карты `T_UBA_PurpleBark__01_*`. Задайте нейтральную `\|     Tint Opacity Map` = `T_Com_PaintedWoodWhite_BC`. |
| **Паразит и крюк** | `\|     Intensity ....` была равна 2.86592 от нового мастера. Усики светились ярким бело-голубым светом. | Задайте 0.05 для `MI_UBA_Parasite_01_Interactable` и 0.1 для `MI_UBA_Parasite_01`. Эти значения совпадают со старыми донорами. |
| **Мох лачуги** | Новая шкала смешивания (`Min=-0.1`, `Max=465`, `Contrast=0.8`, `Intensity=7`) устанавливала второй слой в 1 на всей стене. | Используйте значения старого `MI_Mtr_Concrete_01`: `Blending Intensity ..=12.2`, `Blend Min ..=0.024242`, `Blend Max ..=0.287746` и `Blend Contrast ..=4.055842`. Примените эти значения к `MI_UBA_AlienTechBase_moss`, `AlienTechPattern_moss` и `AlienTech_Cubes_Moss`. Имена включают префикс `\|     `. |
| **Гигантский LandmarkPlant** | Меш скелетный. У старых `M_Simple` и `MIM_Simple_01` нет `bUsedWithSkeletalMesh=True`. Игра показывала WorldGrid. | Перепарьте `MI_UBA_LandmarkPlant_Body_01` и `Flesh_01` на старый `MIM_Simple_InteractableObject`. Скопируйте Extras, StaticParameters и BaseProps из старого `MI_Pallet_02`. Создайте алиас `\|     Tint Map Intensity`. |

Проверки:

- `UmbraAdapt verify`: 0 импортов на удалённые мастера.
- `scanmats`: 142 строки, 0 плохих static-флагов.
- Лог игры: 0 `LogMaterial: Error`, 0 uncooked shader maps, 0 предупреждений об отсутствующем флаге skeletal.
- Визуальная проверка: крюк, мох лачуги, красное растение и гигантский цветок выглядят правильно.

> **ПРИМЕЧАНИЕ:** Вы можете запустить `UmbraAdapt` снова. `adapt` вызывает `RestoreAll` и снова применяет шаги 1–14. `RepointImports` пишет `already repointed`, когда работы не осталось. `RestoreAll` восстанавливает только `umbra_materials_original_backup`. Для отката MI животных, мешей и Niagara используйте исходный стейджинг или `umbra_removed_backup`.

---

## 7. Как сделать карту видимой для игры

![Рантайм-обнаружение: два кэша](guide_assets/ru/05_runtime.png)

Карта была упакована и загружена, но `Uba_Level_01` не появилась в списке Custom Game.

### AssetRegistry статичен в cooked-игре

`AssetRegistry` в cooked-игре статичен. Игра не видит новые пакеты в вашем паке, пока вы их не зарегистрируете. Есть два метода:

- **Статический метод:** добавьте новые записи в `AssetRegistry.bin`. Этот файл — большой общий базовый ассет. Нужно заменить или перегенерировать файл. У этого метода есть риски конфликтов и версий.
- **Рантайм-метод (использован здесь):** ASI-плагин читает `AssetRegistryAddons.txt`. После запуска игры плагин сканирует файлы и папки в живой `AssetRegistry`. Затем плагин обновляет кэши, которые игра построила до сканирования. Этот метод не заменяет общий базовый ассет.

### Кэш 1: карта тем `ContentScheduleManager`

`UContentScheduleManager` находится по адресу `UDBDGameInstance+0x328`. У него два поля:

- `_availableMapLibrary` на `+0x138` (`UObjectLibrary*`). Игра заполняет эту библиотеку ассетами `AssetRegistry` из `/Game/ProceduralLevelGeneration/TiledMaps/Completed`.
- Кэшированная карта «тема → карты» на `+0x48`.

При запуске менеджер строит карту тем. Для каждой строки `LevelGen_ThemePropertiesDB` менеджер берёт `MapPath` (`21-Umbra`) и ищет ассеты, в пути которых есть этот текст. Если игра сканирует вашу карту позже, карты в карте тем нет.

`GetAvailableMaps` (`RVA 0x46BFEE0`) вызывает функцию обновления (`RVA 0x46CF4F0`) только тогда, когда кэш тем пуст. После запуска кэш не пуст. Тогда `GetAvailableMaps` возвращает кэшированные 39 строк. **Не очищайте только `_availableMapLibrary` на `+0x138`.** Устаревшая карта `+0x48` остаётся.

Исправление — вызвать функцию обновления игры (`0x46CF4F0`) после сканирования `TiledMaps/Completed`. Функция очищает и заново загружает `_availableMapLibrary` через вызовы vtable `UObjectLibrary` (`+0x2A0` очистка, `+0x2D0` загрузка, `+0x298` получение списка). Затем она перестраивает `+0x48`.

### Кэш 2: `FAssetData` тайлов

Игра загружает Blueprint-ы тайлов через библиотеки `UObjectLibrary`. Она вызывает `UObjectLibrary::GetAssetDataList` (виртуальный метод по vtable `+0x298`).

Cooked-сканирование `AssetRegistry` создаёт записи `FAssetData` Blueprint-ов **без тега `ParentClass`**. Игра отфильтровывает эти записи. Загрузились только тайлы, которые уже были в `AssetRegistry.bin` (`00-Common`). Игра проигнорировала `21-Umbra`.

Исправление состоит из трёх частей:

1. Прочитайте настоящие записи `FAssetData` через `AssetRegistry.GetAssetsByPath` для настроенных папок тайлов. Сохраните записи в кэше.
2. Установите хук `UObjectLibrary::GetAssetDataList` через MinHook.
3. Когда библиотека является библиотекой тайлов (`bHasBlueprintClasses == true`, `ObjectBaseClass` — наследник `ATile`), добавьте каждую кэшированную запись, которой ещё нет. Используйте движковые `FMemory::Realloc` (RVA `0x528FA20`) и конструктор копирования `FAssetData` (RVA `0x4AB7390`).

### Что делает `DBDAssetRegistry.asi`

- ASI находит корень игры по расположению модуля. Файл конфигурации: `<gameRoot>\DeadByDaylight\Content\AssetRegistryAddons.txt`.
- Если файла конфигурации нет, ASI создаёт файл с английским заголовком.
- Парсер читает одну запись на строку. Он игнорирует пустые строки и строки, которые начинаются с `#`, `;` или `//`. Он принимает пути `/Game/...` и пути FModel (`DeadByDaylight/Content/...`). ASI преобразует пути FModel и пишет строку в лог.
- Парсер игнорирует пути вне `/Game/`. Он отклоняет небезопасные сегменты `..`, плохие расширения файлов и дубликаты.
- Для файловой записи ASI вызывает `ScanFilesSynchronous` с физическим путём. Для папки ASI вызывает `ScanPathsSynchronous` с виртуальным путём. Оба вызова используют `bForceRescan=true`.
- ASI пишет в лог время сканирования и количество ассетов для каждой записи.
- Для каждой папки в `/Game/Blueprints/Tiles/` ASI кэширует записи `FAssetData` из `GetAssetsByPath` и устанавливает хук тайлов.
- Если запись содержит `TiledMaps/Completed`, ASI вызывает функцию обновления `ContentScheduleManager` после сканирования. Строка лога: `Refreshed ContentScheduleManager theme record map from AssetRegistry (manager ..., result true)`.
- Если менеджера ещё нет, ASI пишет строку в лог. Затем менеджер загружает обновлённый реестр, когда игра его создаёт.
- В финальном ASI нет отладочного диагностического вывода.

Пример конфигурации для Umbra (6.7.2):

```text
# Umbra map/theme
/Game/Data/Dlc/Umbra/LevelGen_ThemePropertiesDB.uasset
/Game/Data/Dlc/Umbra/ProceduralMaps.uasset
/Game/ProceduralLevelGeneration/TiledMaps/Completed/21-Umbra
/Game/Blueprints/Tiles/21-Umbra
/Game/Blueprints/Props/21-Umbra
```

Записи папок дороже записей файлов. Используйте записи файлов, где это возможно. Запись `TiledMaps/Completed` запускает обновление кэша тем. Папка `Blueprints/Tiles/...` заполняет кэш тайлов.

### Как найти смещения

- **SDK Dumper-7** даёт раскладку классов и поля: `ContentScheduleManager` по адресу `UDBDGameInstance+0x328`, `_availableMapLibrary` на `+0x138`, `UObjectLibrary`, `ATile` и `FAssetData`.
- **Статический анализ** с Capstone и pefile (перекрёстные ссылки, ссылки на строки и границы функций `.pdata`) находит `GetAvailableMaps` (`0x46BFEE0`), функцию применения расписания (`0x46AE080`), `UMatchManagementScreen::SetMapsData` (`0x4BD4D70`) и функцию обновления (`0x46CF4F0`).
- **Временные рантайм-зонды** вызывают функции, выводят карту тем и результат `GetAvailableMaps` и подтверждают причину до изменения продакшн-кода.

### Проверьте результат

До исправления: `GetAvailableMaps` возвращал 39 строк без `Uba_Level_01`. В кэше тем было 18 тем. В объединённых таблицах было 22 строки тем и 42 строки процедурных карт.

После обновления: в кэше тем стало **19 тем**. `Umbra -> Uba_Level_01` получила вес 1.0. `GetAvailableMaps` вернул **40 строк**. `Uba_Level_01` была строкой 0 с `SortingIndex=20` и миниатюрой `UI/Icons/Maps/Umbra/iconMap_Uba_Level01.png`.

Чистый лог запуска:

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

## 8. Упаковка, запуск и проверка

### Структура стейджинга

Папка стейджинга должна повторять структуру корня игры:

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

Не кладите `manifest.txt` или другие файлы в корень стейджинга. Корень стейджинга Umbra был `C:\Users\Cranch\Documents\Steam Depot Downloader\Game\Umbra\Umbra`.

### Соберите пак

Для всей папки стейджинга:

```powershell
$unrealPak = "E:\UE_4.27.2_CAS\Engine\Binaries\Win64\UnrealPak.exe"
$stage     = "C:\Users\Cranch\Documents\Steam Depot Downloader\Game\Umbra\Umbra"
$list      = "C:\Temp\umbra_files.txt"

"`"$stage\*.*`" `"../../../*.*`"" | Set-Content -Encoding ASCII $list

& $unrealPak "E:\DBD 6.7.2 PS\DeadByDaylight\Content\Paks\pakchunkXXXX(Umbra Map)-WindowsNoEditor.pak" `
    -create="$list" -compress
```

Финальная сборка использовала явный список файлов (1 723 строки). В каждой строке есть исходный путь и путь монтирования: `"../../../DeadByDaylight/Content/..."`. Финальная сборка использовала такие аргументы Oodle:

```text
-compress -asynccompression -compressionformat=Oodle -compressmethod=Leviathan -compresslevel=6 -compressionblocksize=256KB -multiprocess
```

Проверьте пак:

```powershell
& $unrealPak $outPak -List
& $unrealPak $outPak -Verify
```

Вывод должен показать точку монтирования `../../../DeadByDaylight/Content/...`, все ожидаемые файлы и успешный результат `-Verify`.

### Имя пака и порядок загрузки

- Используйте формат имени: `pakchunkXXXX(ModName)-WindowsNoEditor.pak`.
- Диапазоны чанков: `3XXX` ядро Horologium, `4XXX` геймплей, `5XXX–6XXX` косметика, `7XXX` визуальные моды, карты и лобби, `8XXX` звук и локализация, `9XXX` прочее.
- Номер чанка должен быть выше базовых паков (базовые паки 6.7.2 доходят примерно до 348). Он также должен быть выше других модов, которые перезаписывают те же базовые ассеты. Бэкпорт Umbra патчит `LightData`, `ProceduralGenerationData` и `BP_UBA_Escape01`. Поэтому используйте номер чанка выше других модов, которые перезаписывают те же ассеты.
- Файл `.sig` не нужен, если исполняемый файл пропатчен для отключения проверки подписи. Не копируйте `.sig` из другого пака.

### Запустите игру для теста

```powershell
$exe = "E:\DBD 6.7.2 PS\DeadByDaylight\Binaries\Win64\DeadByDaylight-Win64-Shipping.exe"
$wd  = Split-Path $exe
$args = @('-eac-nop-loaded','-SaveToUserDir','-UserDir="User Data"','-stdout','-FullStdOutLogOutput','-versionText="Eefernal Fog 6.7.2"','-StreamingLobby=LobbyCustom','-useMonitorRefreshRate')
$p = Start-Process -FilePath $exe -ArgumentList $args -WorkingDirectory $wd -PassThru
```

Подождите около 25 секунд. Закройте игру. Прочитайте `DeadByDaylight.log`. Убедитесь, что процесс игры не работает, прежде чем менять пак или конфигурацию.

### Проверьте лог

Хорошие результаты в логе:

- `LogPakFile` монтирует пак. В логе нет `Pak was not signed!` или `Invalid format!`.
- `[DBDAssetRegistry]` показывает сканирования, кэш тайлов, внедрение и обновление.
- `Tiles to load before sort` содержит `/Game/Blueprints/Tiles/21-Umbra/...`.
- В логе есть `LoadingStatus -> WaitingForLevelToBeBuilt Uba_Level_01`.
- В логе есть `Completed loading 56/56 tiles`, `Spawned : 43/43` и `BuildingDone`.
- В логе есть `Lighting : BP_Umbra_Lighting_C_... generated for theme: Umbra, world: ProceduralLevel`.
- Эти счётчики должны быть равны 0: uncooked shader map ID, `Can't compile ... with cooked content`, `Failed to compile Material Instance`, `LogMaterial: Error`, отсутствующий `bUsedWithSkeletalMesh=True`, `Could not find SuperStruct`, `Couldn't find file for package /Script/...`, `EscapeDoor actor not found`, `DoorPanel ... is not static`, больше одного спавнера подвала, отсутствующий тип 15 и ожидание спавна генератора.

Известные нефатальные строки лога: 9 строк `Missing shader resource for hash ...` (несвязанные старые записи библиотеки шейдеров) и устаревшие мягкие ссылки `BP_Umbra_MazeWall1/2`.

### Финальный результат

![Финальный результат в игре](guide_assets/ru/09_gallery.png)

![Проверенный результат](guide_assets/ru/10_final_result.png)

### Очистка

Удалите временные зонды (`MapSelProbe.asi`, `ProcMapsProbe.asi`, `DBDTestTeleport.asi`) из `ASI Mods`. Восстановите каждое временное изменение конфигурации. Закройте игру. Сохраните бэкапы и предыдущие паки.

---

## 9. Чек-листы и поиск проблем

### Перед запуском игры

- [ ] В стейджинге есть `Uba_Level_01`, все тайлы `21-Umbra`, `LevelGen_ThemePropertiesDB`, DLC-таблица `ProceduralMaps` и иконка карты.
- [ ] Ни один пакет в стейджинге не существует в 6.7.2, кроме документированных минимальных патчей старых базовых пакетов: `LightData`, `ProceduralGenerationData` и `BP_UBA_Escape01`.
- [ ] Каждая ссылка указывает на стейджинг, на старые паки 6.7.2 или на существующий модуль `/Script` или движка.
- [ ] Ни одна ссылка не указывает на удалённый новый мастер: `M_Umbra_Screen`, `M_Umbra_Hologram`, `M_Umbra_Hologram_PRay` или `M_Umbra_Hologram_ProjectionRay`.
- [ ] `scanmats` показывает 0 плохих static-флагов. `verify` показывает 0 импортов на удалённые мастера.
- [ ] Файлы Wwise `.bnk` и `.xml` лежат в `DeadByDaylight/Content/WwiseAudio/Windows/`.
- [ ] `UnrealPak -List` показывает правильную точку монтирования. `-Verify` успешен.
- [ ] Пак лежит в папке `Paks` игры 6.7.2 с высоким номером чанка.
- [ ] `DBDAssetRegistry.asi` лежит в `ASI Mods`. В `AssetRegistryAddons.txt` есть записи темы, `ProceduralMaps`, шаблона, тайлов и пропов.
- [ ] Игра запускается. Карта загружается. Генераторы и выходы работают. Карта появляется в списке Custom Game с иконкой.
- [ ] Вы удалили временные зонды. Игра закрыта. Конфигурация восстановлена.

### Поиск проблем

| Симптом | Причина | Исправление |
|---|---|---|
| Карты нет в списке Custom Game. | Кэш тем `+0x48` построен до позднего сканирования. `GetAvailableMaps` использует этот кэш. | Вызовите обновление `0x46CF4F0` после сканирования `TiledMaps/Completed`. Не очищайте только `+0x138`. |
| Тайлов нет в `Tiles to load before sort`. Загружается только `00-Common`. | В cooked `FAssetData` нет тега `ParentClass`. `UObjectLibrary` отфильтровывает эти записи. | Кэшируйте записи `FAssetData` тайлов. Внедрите их в `UObjectLibrary::GetAssetDataList`. Проверьте строки лога `Cached` и `Injected`. |
| У плитки карты нет иконки. | Чистка удалила иконку как UI-мусор. | Восстановите `iconMap_Uba_Level01.uasset` и `.uexp` из бэкапа. |
| `Pak was not signed!` или `Invalid format!` | Файл — переименованный zip, или включена проверка подписи. | Соберите пак через UnrealPak. Используйте пропатченный exe. Не используйте чужой `.sig`. |
| Карта пустая или ячейки остаются пустыми. | Нет подходящих тайлов или пул тайлов темы не загрузился. | Проверьте `TilePath`, все `Blueprints/Tiles/<theme>/*`, `00-Common` и `LevelGen_ThemePropertiesDB`. Проверьте карту в планировщике. |
| Предупреждения про `BP_TL_Fr_LD` или `BP_Umbra_MazeWall1/2` | Устаревшие мягкие ссылки только для редактора есть в обеих играх. | Игнорируйте предупреждения или очистите мягкие ссылки. |
| Отсутствуют `AB_Escape_Umbra`, `BP_AlienBird01` или похожие файлы. | Экспорт с глубиной 1 пропустил транзитивные зависимости. | Извлеките файлы из паков 7.0.0. |
| Отсутствуют `MI_Umbra_LogoScreen_2/3` или `NS_Umbra_DustDebris_Small_2`. | ASCII-сканирование пропустило номера FName или ссылки UTF-16. | Проверьте через UAssetAPI, `FName.ToString()` и UTF-16. Восстановите пакеты. |
| У Umbra нет звука. | Файлов `.bnk` и `.xml` нет в паке. | Извлеките `WwiseAudio/Windows/{AMB_21,Alien*_T21}.{bnk,xml}`. |
| Краш: `Could not find SuperStruct GetStaticMesh`, `/Script/TheK32`. | `K32KillerPodRestrictedZoneBox` наследует отсутствующий класс. | Перепарьте на `Actor`. Используйте CDO `Default__Actor`. Сделайте `GetStaticMesh` отдельной функцией. Замените родительский импорт на `Actor.K2_GetActorLocation`. |
| Краш: `Could not find SuperStruct AnyPlayerInRangeAnimInstance`. | AnimBP наследуют отсутствующий класс `/Script/DBDAnimation`. | Перепарьте на `AnimInstance`. Добавьте свойства. Исправьте `FFieldPath.ResolvedOwner`. |
| Ошибки `BlockFeedbackComponent` или `WindowLowerSideOffset`. | Новый `WindowStandard_C` импортирует отсутствующий компонент. | Перенаправьте импорт на `Default__WindowStandard_C`. Удалите зависимость CDO `-3`. |
| Зависание на 95%: `Spawn waiting on interactable [GeneratorStandard_C] 0/4`. | В новых тайлах нет `ObjectSpawnModifier` на генераторной точке. | Добавьте `GeneratorStandard_C` (или `GeneratorNoPole_C`) на `TileSpawnPoint#23` в 24 тайла. Обновите импорты и зависимости. |
| `EscapeDoor actor not found`. | `BP_UBA_Escape01_C` нет в старом `EscapeTypeActors`. | Добавьте класс в старый `ProceduralGenerationData` `EscapeDoor` (13 → 14). Восстановите `BP_TL_Bd_Escape201`. Удалите Static mobility у DoorPanelB..J. |
| Больше 1 спавнера подвала или отсутствует тип 15. | У `BP_TL_St_Shack` `ActorSpawner_141` тип `MeatLocker_Big`. | Измените тип на `Basement_Attachments` (15). |
| Материалы используют материал по умолчанию. В логе `uncooked shader map ID` или `Can't compile`. | Новые cooked-данные `Extras` не совпадают с шейдерами 6.7.2. | Адаптируйте каждый MI к старым донорским `Extras`, `StaticParameters` и базовым свойствам. Удалите новые мастера. Перенаправьте импорты. Установите `bHasStaticPermutationResource=True`. |
| Визуальные проблемы: неоновые цвета, пропавшие слои, свечение или WorldGrid у цветка. | Значения по умолчанию старых мастеров, имена или шкалы параметров не совпадают. Нет флага skeletal. | Скопируйте недостающие векторы. Замените отладочные текстуры. Создайте алиасы или переименуйте параметры. Используйте значения старых доноров. Перепарьте LandmarkPlant на skeletal-совместимый мастер. |
| `AttachTo ... is not static` у DoorPanel. | У подвижной панели есть переопределение Static mobility. | Удалите Static-переопределения в `BP_UBA_Escape01`. |
| Неправильное освещение. | В старом `LightData` нет строки Umbra. | Добавьте скопированное описание Umbra (→ `BP_Umbra_Lighting_C`). Добавьте Blueprint освещения и текстуры неба. Оставьте старый `BP_Sky_Post`. |
| `TileSets` или `NumberedTile` отличаются. | Новый `NumberedTile` — 10×30 и использует `NumberedTile02`. | Не перезаписывайте эти файлы в игровом паке. Восстанавливайте их только для планировщика, когда это необходимо. |
| Конфликт с другим модом. | Оба мода используют одинаковые пути или у другого мода выше чанк. | Используйте более высокий номер чанка. |
| Конфликт со старой `Data/Dlc/Umbra`. | В 6.7.2 Umbra — это End Transmission. | Добавляйте только таблицы конкретной карты. Не перезаписывайте `DlcDB` и другие DB-файлы. |
| `Missing shader resource for hash ...` | Несвязанные старые записи библиотеки шейдеров. | Игнорируйте эти строки. |

---

## 10. Приложение: файлы, бэкапы и термины

### Референсные значения для 6.7.2 сборки 779_1221106

| Пункт | Значение |
|---|---|
| `FMemory::Realloc` | `0x528FA20` |
| Конструктор копирования `FAssetData` | `0x4AB7390` |
| Смещение vtable `UObjectLibrary::GetAssetDataList` | `0x298` |
| Обновление `ContentScheduleManager` | `0x46CF4F0` |
| `GetAvailableMaps` | `0x46BFEE0` |
| Применение расписания | `0x46AE080` |
| `UMatchManagementScreen::SetMapsData` | `0x4BD4D70` |
| `UDBDGameInstance::ContentScheduleManager` | `+0x328` |
| `_availableMapLibrary` | `+0x138` |
| Кэш тем | `+0x48` |
| Vtable `UObjectLibrary`: очистка, загрузка, получение списка | `+0x2A0`, `+0x2D0`, `+0x298` |

### Бэкапы и файлы

| Пункт | Расположение |
|---|---|
| Финальный развёрнутый пак | `E:\DBD 6.7.2 PS\DeadByDaylight\Content\Paks\<mod pak>.pak` |
| Список файлов пака | `...\Temp\opencode\umbra_pak_list.txt` (1 723 записи) |
| Бэкап удалённых файлов | `...\Temp\opencode\umbra_removed_backup` (включает иконку и 3 возвращённых пакета) |
| Заменённые старые пакеты | `...\Temp\opencode\umbra_replaced_backup` (94 старых + 6 новых пакетов, `manifest.tsv`) |
| Оригинал K32 | `...\Temp\opencode\umbra_k32_original_backup` |
| Оригиналы AnimBP | `...\Temp\opencode\umbra_anim_original_backup` |
| Оригиналы генераторов и тайлов | `...\Temp\opencode\umbra_gen_original_backup` |
| Оригиналы материалов | `...\Temp\opencode\umbra_materials_original_backup` (154 пакета) |
| Исходники старых доноров | `...\Temp\opencode\old_sources_raw\DeadByDaylight\Content` (85 пакетов) |
| План сопоставления | `...\Temp\opencode\umbra_match_plan.json` (119 записей) |
| Исходник ASI | `...\DBDAssetRegistry\DBDAssetRegistry\AssetRegistryAddons.cpp` |
| Конфигурация | `E:\DBD 6.7.2 PS\DeadByDaylight\Content\AssetRegistryAddons.txt` |

### Термины

- **Тема или реалм:** строка в `LevelGen_ThemePropertiesDB` (`Name`, `TilePath`, `MapPath`, `ThemeNumber`).
- **Шаблон:** ассет `PaperTileMap` для карты.
- **Тайл:** Blueprint в `Blueprints/Tiles/<Theme>/`.
- **Пакет:** путь без расширения. На диске у пакета есть файлы `.uasset` и `.uexp`, а иногда файл `.ubulk`.
- **Донор:** существующий пакет старой игры, который даёт совместимые cooked-данные. Обычно донор — это экземпляр материала.
- **Стейджинг:** папка с файлами для мод-пака `.pak`.
- **Cooked:** преобразование ассетов редактора в игровой формат. Cooked-карты шейдеров принадлежат конкретной сборке игры.

---

*Это руководство основано на реальном бэкпорте Umbra `Uba_Level_01` из 7.0.0 в 6.7.2. В сопроводительном файле `HowToBackportAMap_ForAIAgents.md` те же данные собраны в структурированный факт-лист для ИИ-агентов.*
