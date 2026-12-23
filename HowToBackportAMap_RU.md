# Как перенести карту Dead by Daylight в старую версию

### Из DBD 7.0.0 в DBD 6.7.2 — практическое руководство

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
| Пример карты | Umbra |
| Шаблон карты | `Uba_Level_01` |
| Папка тайлов | `21-Umbra` |
| Результат | Один мод-пак `.pak` с высоким номером чанка |

---

## Содержание

1. [Карта — это не один файл](#1-карта--это-не-один-файл)
2. [Порядок работы](#2-порядок-работы)
3. [Экспорт файлов из 7.0.0](#3-экспорт-файлов-из-700)
4. [Отбор файлов карты](#4-отбор-файлов-карты)
5. [Исправление ошибок Blueprint в 6.7.2](#5-исправление-ошибок-blueprint-в-672)
6. [Адаптация материалов под старые шейдеры](#6-адаптация-материалов-под-старые-шейдеры)
7. [Как сделать карту видимой для игры](#7-как-сделать-карту-видимой-для-игры)
8. [Упаковка, запуск и проверка](#8-упаковка-запуск-и-проверка)
9. [Чек-листы и поиск проблем](#9-чек-листы-и-поиск-проблем)
10. [Приложение: термины и бэкапы](#10-приложение-термины-и-бэкапы)

---

## 1. Карта — это не один файл

Карта Dead by Daylight — это не один файл `.umap`. Это набор ассетов. Все ассеты должны работать вместе.

![Устройство карты Dead by Daylight](guide_assets/ru/02_anatomy.png)

### Шаблон карты

Шаблон карты — это ассет `PaperTileMap`:

```text
DeadByDaylight/Content/ProceduralLevelGeneration/TiledMaps/Completed/21-Umbra/Uba_Level_01.uasset
```

Шаблон хранит только числа. Каждая ячейка — это **индекс тайла + 1**; `0` означает пустую ячейку. В ячейках также может храниться поворот. Имён тайлов в шаблоне нет.

Во время работы игра загружает пул тайлов темы и общие тайлы. Затем она выбирает тайлы по типу, пути, плотности, номеру, размеру, шагу, максимальному количеству и весу.

Поэтому включайте **весь пул тайлов темы**. Не берите только те ячейки, которые, как вам кажется, использует шаблон. Escape-тайлы (`AEscapeTile`) игра обрабатывает отдельно от обычного пула.

### Пул тайлов

```text
DeadByDaylight/Content/Blueprints/Tiles/21-Umbra/      # 32 ассета: 31 тайл + BP_UBA_AssestList
DeadByDaylight/Content/Blueprints/Tiles/00-Common/     # общие тайлы (уже есть в 6.7.2)
DeadByDaylight/Content/Blueprints/Tiles/TileBase01     # базовый класс (уже есть в 6.7.2)
```

### Строка темы

`Data/Dlc/Umbra/LevelGen_ThemePropertiesDB` — это DataTable. Строка Umbra задаёт ключевые значения: `Name = Umbra`, `TilePath = 21-Umbra`, `MapPath = 21-Umbra`, `ThemeNumber = 21`, звуковые банки и события, `SubstitutionElements` и `DlcIDString = Quantum`.

`TilePath` и `MapPath` — это имена папок, а не полные пути. `SubstitutionElements` и `AudioThemeSoundBank` — мягкие ссылки, поэтому DataTable тоже является источником зависимостей.

> **Ремарка про DlcIDString:** `DlcIDString` должен существовать в целевой игре (6.7.2) либо использовать стандартное/пустое значение. `Quantum` в примере Umbra — существующий DLC в 6.7.2, поэтому он работает. Для новой карты/темы, чей DLC ID отсутствует в 6.7.2 (например, `Wormhole`), не используйте ID другого существующего DLC. В строке темы оставьте `DlcIDString` пустым/`None` (как у стандартных тем `Industrial`, `Farm`, `Common`), а в строке `ProceduralMaps` задайте `DlcIDString = "0"` (как у стандартных карт). Иначе игра пишет в лог предупреждения `UDataTable::FindRow` для отсутствующего DLC ID и может скрыть карту из списка Custom Game.

### Строка выбора и иконка

Списку карт в Custom Game нужны ещё два элемента:

- Строка `ProceduralMaps` для карты. В финальном исправлении она находится в **DLC-таблице**: `/Game/Data/Dlc/Umbra/ProceduralMaps`. В таблице только `Uba_Level_01`. Не перезаписывайте глобальную `/Game/Data/ProceduralMaps`.
- Иконка карты: `UI/UMGAssets/Icons/Maps/Umbra/iconMap_Uba_Level01.uasset` и `.uexp`. Строка использует `SortingIndex = 20` и путь миниатюры `UI/Icons/Maps/Umbra/iconMap_Uba_Level01.png`. Не удаляйте иконку при чистке файлов.

### Освещение и `LightData`

`Blueprints/GameplayElements/Lighting/LightData` — это **один глобальный** ассет `ULightingData`, а не DLC-таблица. В 6.7.2 по этому пути существует только один пакет; в DLC-папках лежат `LevelGen_ThemePropertiesDB` и `ProceduralMaps`, но не `LightData`.

`LightData` содержит:

- `DefaultLighting` и `DefaultAtlantaLighting`: запасные Blueprint-ы освещения, если строка темы не найдена (по умолчанию `BP_Lighting_01_C`).
- `Descriptions`: массив строк тем. В каждой строке:
  - `ThemeName`: поле `Name` из `LevelGen_ThemePropertiesDB` (например, `Wormhole`, `Umbra`, `Qatar`), а не отображаемое имя или имя карты.
  - `LightingDetailsLowMedium.LightBlueprint`: soft class path к Blueprint-у освещения для Low/Medium.
  - `LightingDetailsHighUltra.LightBlueprint`: soft class path к основному Blueprint-у освещения.
  - `LightingAtlanta.LightBlueprint`: необязательный Atlanta-вариант; часто `None`.
  - `TextureCube`: необязательный soft object path к кубической текстуре неба; часто `None`.

Примеры строк:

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

Soft class path Blueprint-ов имеет формат `/Game/.../BP_Name.BP_Name_C`; `TextureCube` использует `/Game/Textures/.../T_Name.T_Name` без `_C`. Blueprint-ы освещения — это отдельные ассеты в `Blueprints/GameplayElements/Lighting/`, обычно с именами `BP_<Theme>_Lighting` и `BP_<Theme>_Lighting_LowEnd`. Папки карт в `ProceduralLevelGeneration/TiledMaps/Completed/<NN-Theme>` помогают определить новые темы; `ThemeName` всё равно берётся из `LevelGen_ThemePropertiesDB.Name`. Если в актуальной версии игры `LightData` пустой, строки можно собрать вручную по путям к Blueprint-ам освещения.

Приватный сервер 6.7.2 поставляется с `pakchunk9399(Procedural Data)-WindowsNoEditor.pak`, внутри которого уже созданы массивные обобщённые `ProceduralGenerationData` и `LightData` с информацией о контенте вплоть до актуальной на момент выхода руководства версии игры. Не перезаписывайте эти глобальные пакеты в отдельных карт-модах; используйте общий pak `Procedural Data` и держите в карт-моде только специфичные для карты ассеты.

### Зависимости и звук

Включайте все ассеты, на которые ссылаются шаблон, тайлы, пропы, DataTable-ы и иконка: меши, материалы, текстуры, Niagara, анимационные Blueprint-ы и звуковые события. Также включайте файлы Wwise:

```text
DeadByDaylight/Content/WwiseAudio/Windows/<Bank>.bnk
DeadByDaylight/Content/WwiseAudio/Windows/<Bank>.xml
```

Для Umbra добавьте `AMB_21`, `AlienBird_T21`, `AlienCentipede_T21`, `AlienFlower_T21` и `AlienSpider_T21` (5 файлов `.bnk` и 5 файлов `.xml`).

### Игровые элементы, которые легко пропустить

- **Освещение:** игра выбирает освещение по имени темы через `Blueprints/GameplayElements/Lighting/LightData`.
- **Выходы:** класс должен быть в `ProceduralGenerationData.EscapeTypeActors` (список `EscapeDoor`). Если класса нет, игра отклоняет спавнер.
- **Генераторы:** игра находит генераторы по `ObjectSpawnModifier` на `TileSpawnPoint#23`. Одного тега компонента недостаточно.
- **Подвал:** спавнер подвала использует `EGameplayElementType::Basement_Attachments` (15). `MeatLocker_Big` — это настоящий спавнер подвала.
- **Список карт:** карте нужны иконка и строка `ProceduralMaps`. Без них карта не появится в списке Custom Game.

---

## 2. Порядок работы

![Порядок работы над бэкпортом](guide_assets/ru/03_pipeline.png)

Бэкпорт состоит из семи шагов:

1. Экспортируйте DLC из 7.0.0.
2. Постройте граф зависимостей карты.
3. Сравните файлы с 6.7.2.
4. Соберите строгий стейджинг.
5. Пропатчьте и адаптируйте ассеты.
6. Упакуйте и установите мод.
7. Зарегистрируйте ассеты и обновите кэши игры.

> **ГЛАВНОЕ ПРАВИЛО:** Не перезаписывайте существующий пакет 6.7.2. Делайте минимальный патч старого базового пакета только при необходимости. В бэкпорте Umbra патч получили только три старых пакета: `LightData`, `ProceduralGenerationData` и `BP_UBA_Escape01`.

### Перед началом

- Запишите версию источника, целевую версию и все пути.
- Сделайте бэкап `AssetRegistryAddons.txt`, ASI-файлов, предыдущих мод-паков и всех ассетов, которые меняете или удаляете.
- Убедитесь, что exe-файл 6.7.2 принимает неподписанные паки. Убедитесь, что ASI-плагины загружаются.
- Держите папку стейджинга вне папки `Content` игры.

---

## 3. Экспорт файлов из 7.0.0

### Используйте DBDDlcExtractor

1. Выберите папку `DeadByDaylight\Content\Paks` игры **7.0.0**.
2. Выберите движок UE 4.27. Добавьте AES-ключ или `.usmap`, если сборка этого требует.
3. Выберите DLC (`Umbra`).
4. Выберите глубину ссылок:
   - `0` экспортирует только файлы DLC.
   - `1` экспортирует файлы DLC и прямые ссылки. Это быстро, но неполно.
   - `full` экспортирует транзитивное замыкание. Используйте этот вариант для карты, когда это возможно.
5. Проверьте `manifest.txt`. Там должно быть `[Failed: 0]`.

Экспорт с глубиной 1 пропускает транзитивные зависимости и файлы Wwise `.bnk` / `.xml`. В экспорте также много файлов, которые карте не нужны: UI, персонажи, перки, аддоны, косметика, диалоги, лобби и контент убийцы K32. Эти файлы вы отсеете позже.

### Поиск отсутствующих файлов

- **Файл есть в паках 7.0.0, но его нет в 6.7.2:** извлеките файл из паков и сохраните структуру `DeadByDaylight/Content/...`.
- **Файла нет ни в одной игре:** скорее всего, это ссылка только для редактора или устаревшая мягкая ссылка. Игнорируйте её, если лог игры не показывает, что файл необходим.
- **Нужно осмотреть или изменить шаблон:** откройте его в **DBDProceduralPlanner**, загрузите архивы из паков, отредактируйте шаблон и экспортируйте `Game package` (`.uasset` и `.uexp`).
- **Нужно осмотреть DataTable или пакет:** используйте FModel, CUE4Parse или UAssetAPI, чтобы вывести список файлов, импортов и свойств.

### Используемые инструменты

- **DBDDlcExtractor:** экспортирует файлы DLC и их зависимости.
- **DBDProceduralPlanner:** открывает и экспортирует шаблон карты.
- **FModel / CUE4Parse:** просматривают паки и извлекают файлы.
- **UAssetAPI:** читает и записывает пакеты UE 4.27. В референсном бэкпорте использовались небольшие помощники на UAssetAPI для массовых правок. В руководстве описано, что именно они меняют, чтобы вы могли повторить это своими инструментами.
- **UnrealPak (UE 4.27.2):** собирает и проверяет `.pak`. Обёртка Eefernal может передавать аргументы Oodle из `PackagingArguments.txt`.
- **DBDAssetRegistry.asi:** регистрирует новые ассеты во время работы игры и обновляет кэши карт и тайлов.

---

## 4. Отбор файлов карты

Экспорт DLC содержит больше файлов, чем нужно карте. Используйте шаги ниже, чтобы отобрать файлы карты. Не перезаписывайте старые пакеты, если этого не требует исправление.

### Шаг 1: Задайте корни карты

Для Umbra используйте эти корни:

```text
DeadByDaylight/Content/ProceduralLevelGeneration/TiledMaps/Completed/21-Umbra/Uba_Level_01
DeadByDaylight/Content/Blueprints/Tiles/21-Umbra/*
DeadByDaylight/Content/Blueprints/Props/21-Umbra/*
DeadByDaylight/Content/Data/Dlc/Umbra/LevelGen_ThemePropertiesDB
```

**Не включайте** `Data/Dlc/Umbra/LevelGen_KillerItemDependenciesDB` в бэкпорт только карты. Эта таблица описывает предметы силы убийцы K32. K32 в 6.7.2 не существует. Включайте её только вместе с бэкпортом K32.

### Шаг 2: Пройдите по всем типам ссылок

Пакеты UE 4.27 ссылаются друг на друга несколькими способами:

- **Жёсткие импорты:** `UAsset.Imports` с классом `Package`. Имя начинается с `/Game/`, `/Engine/`, `/Niagara/` или `/Wwise/`.
- **Мягкие ссылки:** `SoftObjectPropertyData` и `SoftObjectPathPropertyData`. В UE 4.27 путь лежит в `AssetPath.AssetName` как `/Game/.../Asset.Asset`. Рекурсивно обходите структуры, массивы, словари и множества.
- **DataTable-ы:** обходите строки отдельно. Можно также просканировать name map пакета на `/Game/...`.
- **Строки `.uexp` и номера FName:** сканируйте `.uexp` на `/Game/`, `/Engine/`, `/Niagara/` и `/Wwise/`. Ссылка может состоять из базового имени и номера: `MI_Umbra_LogoScreen` с номером 3 означает `MI_Umbra_LogoScreen_2`. Некоторые ссылки — это строки UTF-16, например `NS_Umbra_DustDebris_Small_2`. Всегда используйте импорты и свойства UAssetAPI, `FName.ToString()` и UTF-16-сканирование.

Нормализуйте каждую ссылку перед сравнением:

| Логический путь | Путь пакета |
|---|---|
| `/Game/...` | `DeadByDaylight/Content/...` |
| `/Engine/...` | `Engine/Content/...` |
| `/Niagara/...` | `Engine/Plugins/FX/Niagara/Content/...` |
| `/Wwise/...` | `DeadByDaylight/Plugins/Wwise/Content/...` |
| `/Script/...` | Нативный модуль. Игнорируйте при сопоставлении пакетов. |

Удалите суффиксы `:subpath` и `.Object`. Сравнивайте в нижнем регистре.

### Шаг 3: Постройте замыкание и классифицируйте ссылки

Пройдите по ссылкам от корней карты внутри локального экспорта. Каждый пакет из ссылок попадает в одну из трёх групп:

1. **Пакет есть в 6.7.2:** базовая игра удовлетворяет ссылку.
2. **Пакет есть в паках 7.0.0, но его нет в 6.7.2:** это новая зависимость. Извлеките её и добавьте.
3. **Пакета нет ни в одной игре:** ссылка устарела или существует только в редакторе. Игнорируйте её.

### Шаг 4: Сравните с 6.7.2

1. Составьте список пакетов старой игры.
2. Сравните каждый пакет из замыкания экспорта со старой игрой. Используйте SHA-256 для каждого расширения: `.uasset`, `.uexp` и `.ubulk`.
3. Разделите пакеты на группы:
   - **идентичные:** все расширения совпадают. Удалите пакет.
   - **изменённые:** старый пакет существует, но отличается. По умолчанию **не перезаписывайте** его. Игра 6.7.2 использует свою версию.
   - **новые:** пакета нет в 6.7.2. Это кандидат на добавление.

Не делайте полное обновление всех изменённых пакетов. Оно притащит чужие материалы персонажей, ИИ выживших, перки и другие файлы.

### Шаг 5: Соберите строгий стейджинг и удалите лишние файлы

Начните с новых пакетов из экспорта. Идите по ссылкам:

- Пакета нет в старой игре и его нет в стейджинге: извлеките его из паков 7.0.0, добавьте и продолжайте.
- Пакет есть в старой игре, включая `изменённые`: остановитесь. Базовый пакет даёт игра.
- Пакета нет ни в одной игре: игнорируйте.

Затем снова посчитайте достижимость **без** переопределений. Удалите каждый новый пакет, который достижим только через переопределённый старый пакет.

### Исключайте эти файлы по умолчанию

- UI: `UI/UMGAssets/*`, портреты, иконки, фоны магазина и подношения. **Исключение:** иконка карты.
- Персонажи: `Characters/Slashers/*`, `Characters/Campers/*`, косметика и брелоки. **Исключение:** реальные зависимости карты.
- Перки, аддоны и предметы: `Blueprints/Perks/*`, `ItemAddons/*`, `GameplayElements/Item/*` и `Data/ScoreCurves/*`. **Исключение:** ассеты, на которые ссылается карта, например `K32KillerPodRestrictedZoneBox`.
- Звуковые диалоги и звуковые события, на которые карта не ссылается.
- Лобби: `*_Lobby`, `LobbyTrees` и `LobbyUmbra.umap/.uexp`.
- Некарточные DB: `DlcDB`, `CharacterDescriptionDB`, `CustomizationItemDB`, `ItemDB`, `ItemAddonDB`, `PerkDB`, `OfferingDB`, `ScoreDB`, `StatusEffectDB`, `SubtitlesDB` и `Charms/*`.
- `Data/Dlc/Umbra/LevelGen_KillerItemDependenciesDB` и зависимости K32 ItemBox, если вы не переносите K32.
- `manifest.txt`.
- Каждый пакет, который уже есть в 6.7.2, если вам не нужен точечный override.

### Особые случаи

- **`TileSets`:** в 6.7.2 есть `DbD_BaseTiles`, `DbD_TypeTyles` и `NumberedTile`. В 7.0.0 эти файлы изменились. `NumberedTile` вырос с 10×20 до 10×30 и использует `NumberedTile02`. Строгий стейджинг исключает эти файлы. Игре они не нужны для `Uba_Level_01`, потому что шаблон хранит числа, а не ссылки на тайлы. Если планировщику нужно показывать номера выше 200, восстановите `NumberedTile` и `NumberedTile02` только для планировщика. Не кладите их в игровой пак.
- **Старая `Data/Dlc/Umbra`:** в 6.7.2 эта папка относится к другому DLC. Добавляйте в мод только карточную `LevelGen_ThemePropertiesDB` (объединяйте строки при необходимости) и файлы конкретной карты.
- **K32:** на `K32KillerPodRestrictedZoneBox` ссылаются тайлы Umbra и `BP_UBA_Escape01`. Оставьте пакет и адаптируйте его (см. раздел 5).
- **Иконка карты:** восстановите `UI/UMGAssets/Icons/Maps/Umbra/iconMap_Uba_Level01.uasset` и `.uexp`, если чистка их удалила.
- **DLC `ProceduralMaps`:** создайте `/Game/Data/Dlc/Umbra/ProceduralMaps` из таблицы `ProceduralMaps` версии 7.0.0. Оставьте только строку `Uba_Level_01`. Не перезаписывайте глобальную `/Game/Data/ProceduralMaps`. Проверьте, что объединённая таблица содержит `Uba_Level_01`.

---

## 5. Исправление ошибок Blueprint в 6.7.2

![Исправления Blueprint](guide_assets/ru/06_blueprint_fixes.png)

Новые ассеты 7.0.0 используют нативные классы и игровые правила, которых нет в 6.7.2. Используйте такой метод:

1. Запустите карту. Прочитайте `DeadByDaylight.log`.
2. Найдите в логе `Could not find SuperStruct`, `Couldn't find file for package /Script/...`, `EscapeDoor actor not found`, `Spawn waiting on interactable` и `Missing key element type`.
3. Осмотрите проблемный ассет через UAssetAPI. Сравните импорты, экспорты и свойства с SDK 6.7.2.
4. Пропатчьте импорты, родителей классов, родителей CDO, функции Blueprint, зависимости и пути полей. Сохраните оригиналы в бэкап. Прочитайте пакет заново и проверьте патч.
5. Проверьте каждый импорт `/Script/<Module>.<Class>` в финальном наборе по SDK 6.7.2 до запуска игры.

### Крэш K32 killer pod

**Симптом:** игра падает с `Could not find SuperStruct GetStaticMesh to create GetStaticMesh`. В логе также есть `Couldn't find file for package /Script/TheK32`.

**Причина:** `Blueprints/GameplayElements/Item/K32Power/K32KillerPodRestrictedZoneBox` наследует `/Script/TheK32.K32KillerPodRestrictedZone`. Этого класса нет в 6.7.2. На пакет ссылаются тайлы Umbra и `BP_UBA_Escape01`. Не удаляйте пакет.

**Исправление:** смените родителя класса на `/Script/Engine.Actor`. Замените CDO на `Default__Actor` (`ClassPackage` = `/Script/Engine`). Сделайте `GetStaticMesh` отдельной функцией Blueprint. Замените импорт родительской функции на существующую `Actor.K2_GetActorLocation`.

### Крэш Animation Blueprint

**Симптом:** игра падает с `Could not find SuperStruct AnyPlayerInRangeAnimInstance to create AB_Alienspider01_C`.

**Причина:** `AB_Alienspider01` и `AB_UBA_LandmarkPlant_01` наследуют `/Script/DBDAnimation.AnyPlayerInRangeAnimInstance`. Этого класса нет в 6.7.2.

**Исправление:** смените родителя обоих Blueprint-ов на `/Script/Engine.AnimInstance` и замените CDO на `Default__AnimInstance`. Добавьте в сгенерированный класс два свойства Blueprint: `_nearbyRangeCm` (float) и `_isAnyPlayerInNearbyRange` (bool). Обновите владельцев `FFieldPath` в `ScriptBytecode` и `PropertyAccessLibrary.PathSegments` на экспорт нового класса.

Бэкпорт не реализует проверку близости. `_isAnyPlayerInNearbyRange` остаётся `false`. Паук проигрывает анимацию покоя, а LandmarkPlant остаётся закрытым. Для карты этого достаточно.

### Компонент обратной связи окна

**Симптом:** в логе ошибки про `BlockFeedbackComponent` или `WindowLowerSideOffset`.

**Причина:** новый `WindowLowerSideOffset` импортирует `BlockFeedback_GEN_VARIABLE` из нового `WindowStandard_C`. Класса `/Script/DBDGameplay.BlockFeedbackComponent` в 6.7.2 нет.

**Исправление:** перенаправьте `BlockFeedback_GEN_VARIABLE` на существующий `Default__WindowStandard_C` (внешний пакет `WindowStandard`, пакет класса `/Game/.../WindowStandard`, имя класса `WindowStandard_C`). Удалите зависимость `-3` из `SerializationBeforeSerializationDependencies` у CDO.

### Зависание загрузки на 95% (генераторы)

**Симптом:** экран загрузки остаётся на 95%. В логе `Spawn waiting on interactable [GeneratorStandard_C] 0/4`.

**Причина:** новые тайлы помечают `TileSpawnPoint` генератора (`TileSpawnPoint#23`) только `ComponentTags=["Generator01"]`. В 6.7.2 игра ищет точки генераторов по `ObjectSpawnModifier` с классом, производным от `GeneratorStandard_C`. Без этого модификатора игра находит 0 из 4 генераторов.

**Исправление:** во всех **24** тайлах `21-Umbra` с `TileSpawnPoint#23` (включая `BP_TL_St_MainBuilding` и `BP_TL_St_Shack`) добавьте `ObjectSpawnModifier` с `GeneratorStandard_C`. Исключения: `BP_TL_Fr_MD_203` и `BP_TL_Lm_SpaceRover` используют `GeneratorNoPole_C`. В `BP_TL_Fr_MD_203` замените существующее значение `BP_Editor_Generator_NoPole_C`. Добавьте соответствующие импорты пакета и класса и зависимость сериализации.

Результат: спавнятся 4/4 генератора. Игра доходит до `BuildingDone`.

### Спавнер подвала в лачуге

**Симптом:** в логе `There are more than 1 basement spawner ...` и `Missing key element type=(15) on tile BP_TL_St_Shack`.

**Причина:** в новом `BP_TL_St_Shack` у `ActorSpawner_141` (`BP_Fl_UBA_16x16_Basement_shack`) тип `MeatLocker_Big`. 6.7.2 ожидает `Basement_Attachments` (15). В итоге у тайла два спавнера `MeatLocker_Big` и нет спавнера типа 15.

**Исправление:** измените `Type` у `ActorSpawner_141` на `Basement_Attachments`. Тогда `basementSpawner02` останется единственным спавнером `MeatLocker_Big`.

### Выходы

**Симптом:** в логе `EscapeDoor actor not found in tile 'BP_TL_Bd_Escape201_C_...'`.

**Причина:** спавнер тайла ссылается на новый класс `BP_UBA_Escape01.BP_UBA_Escape01_C`. В старом `ProceduralGenerationData.EscapeTypeActors` этого класса нет.

Есть два способа:

- **Запасной:** замените `Visualization` спавнера в тайле на старый `BP_IND_Escape_01.BP_IND_Escape_01_C`. Способ работает, но показывает неправильную модель ворот.
- **Финальный (родные ворота карты):**
  1. Восстановите оригинальный `BP_TL_Bd_Escape201` из бэкапа. Он ссылается на `BP_UBA_Escape01.BP_UBA_Escape01_C`.
  2. Пропатчьте **старый 6.7.2** `ProceduralGenerationData` в мод-паке. Добавьте `BP_UBA_Escape01.BP_UBA_Escape01_C` в список `EscapeDoor` (13 → 14 записей).
  3. В `BP_UBA_Escape01` удалите явные переопределения `Mobility=Static` у `DoorPanelB..J_GEN_VARIABLE`. Панели унаследуют подвижность `DoorPanelA`. Без этого в логе будет `AttachTo ... is not static`.

### Устаревшие мягкие ссылки

У `BP_TL_Wl_Maze_202` и `BP_TL_Wl_Maze_204` есть мягкие ссылки на `BP_Umbra_MazeWall1` и `BP_Umbra_MazeWall2`. Этих пакетов нет ни в одной игре. Предупреждения не критичны. Игнорируйте их или очистите `SoftObjectPathPropertyData`.

### Освещение

**Симптом:** Umbra использует `BP_Lighting_01` вместо собственного освещения.

**Причина:** `LightData` сопоставляет `ThemeName` с Blueprint-ом освещения. В старом `LightData` нет строки `Umbra`.

**Исправление:** скопируйте описание `Umbra` из нового `LightData` в **старый** `LightData`. Задайте `LowMedium` и `HighUltra` = `BP_Umbra_Lighting_C`. Добавьте `BP_Umbra_Lighting` (он наследует старый `BP_Sky_Post_C`) и текстуры `T_UBA_LUT`, `T_Umbra_SKY`, `T_Umbra_SKY_Flowmap`, `T_Umbra_SKY_HDR` и `T_Umbra_SKY_Mask`. Не перезаписывайте старый `BP_Sky_Post`. Новые возможности flowmap необязательны; карта работает и без них.

Ожидаемая строка лога: `Lighting : BP_Umbra_Lighting_C_... generated for theme: Umbra, world: ProceduralLevel`.

---

## 6. Адаптация материалов под старые шейдеры

![Адаптация материалов](guide_assets/ru/07_materials.png)

### Проблема

Новые материалы 7.0.0 содержат **cooked inline shader maps** в `NormalExport.Extras`. Новая игра скомпилировала эти карты шейдеров для шейдеров 7.0.0. В 6.7.2 таких шейдеров нет. В логе появляются `Tried to access an uncooked shader map ID in a cooked application`, `Invalid shader map ID` или `Can't compile ... with cooked content`. После этого игра использует материал по умолчанию.

**Не переносите шейдеры.** Адаптируйте каждый материал к старой cooked-карте шейдеров из 6.7.2.

### Как работает адаптация

Cooked `MaterialInstanceConstant` хранит статический ресурс шейдера в `NormalExport.Extras`. У этого блока своя таблица FName. Скопируйте `Extras`, `StaticParameters` и `BasePropertyOverrides` из старого донора в новый пакет и перенацельте FName.

Соблюдайте правила:

- Каждый MI со скопированными `Extras` или `StaticParameters` **должен** иметь `bHasStaticPermutationResource = True`.
- Для намеренно **нестатического** MI удалите `bHasStaticPermutationResource` и `StaticParameters`. Очистите `Extras` до `byte[0]`.
- Не ставьте `HasOverridenBaseProperties()` в true (например, `bOverride_OpacityMaskClipValue=True`) без настоящего статического ресурса. Иначе `InitStaticPermutation` попытается собрать карту шейдеров для родительского мастера. В cooked-игре это не сработает.
- UAssetAPI хранит имена с числовыми суффиксами как базовое имя и номер. Сравнивайте `FName.ToString()`, а не только `.Value.Value`.
- Имена параметров должны совпадать точно. Это касается и префикса `|     ` у параметров смешивания и свечения.
- Сверяйте переопределения базовых свойств с донором. Небольшие отличия вроде `TwoSided` или `CastMaskedMaterialShadow` могут изменить результат.
- Когда вы добавляете или меняете параметр в MI, задавайте его `ExpressionGUID` по значению из `CachedExpressionData` → `Parameters` → `RuntimeEntries` родительского мастера (`ParameterInfos` и `ExpressionGuids` — параллельные массивы). Не копируйте GUID донора при переименовании или добавлении параметра: неверный GUID может сделать переопределение неработающим.
- Игнорируйте или удаляйте имена параметров 7.0.0, которых нет в старом мастере. Это мёртвые параметры, они не влияют на рендер.
- При замене текстуры обновляйте и импорт `Package`, и импорт `Texture2D`, а также соответствующие записи `TextureName` в `TextureStreamingData`.

### Первый проход: заставить карту загрузиться

В референсном бэкпорте использовался адаптер материалов на UAssetAPI. Вот какие изменения он вносит:

| Случай | Изменение |
|---|---|
| Статические MI со старым корневым мастером | Восстановите оригинальные пакеты. Скопируйте `Extras`, `StaticParameters` и `BasePropertyOverrides` из подходящего старого донора. Задайте `bHasStaticPermutationResource=True`. Подбирайте донора по корневому мастеру, статическим переключателям, маскам компонентов и базовым свойствам. |
| `Materials/Lighting/MI_LF_UBA_SmallScreen01` | Сделайте MI нестатическим. Он наследует карту шейдеров старого `M_LF_TubeLight`. Удалите статический флаг и `StaticParameters`; очистите `Extras`; задайте `ShadingModel=MSM_Unlit` и `OpacityMaskClipValue=0.3333`. |
| Экранные MI (`MI_Umbra_LogoScreen`, `_2`, `_3`, `Screen2`, `Screen3`) | Пересоберите MI из подходящего донорского MI 6.7.2 под старым `M_Ind_Camp_ComputerScreen_Master`: `MI_Ind_Camp_Screen_Logo` для `LogoScreen*` (вариация-флипбук) и `MI_Ind_Camp_Screen_ScrollCode` для `Screen2/3` (вариация `BaseTexture`). Скопируйте полный набор параметров донора, `Extras`, `StaticParameters` и `BasePropertyOverrides`; заменяйте только текстуры и настраивайте значения. Не сохраняйте мёртвые параметры 7.0.0 и не полагайтесь только на переименование старых значений. См. «Ремонт экранных материалов 7.0.0 на 6.7.2». |
| Голограммы | `MI_Umbra_Hologram_PlanetShip` → старый `M_Base_UnlitTranslucent`, донор `MI_LensFlare_4`; переименуйте `Boost` → `Emissive Power`, `Color1` → `EmissiveColor`. `MI_Umbra_Hologram_BG` → старый `MI_LensFlare_4` напрямую; те же переименования и копирование BaseProps. |
| Новые мастера | Удалите из стейджинга `M_Umbra_Screen`, `M_Umbra_Hologram`, `M_Umbra_Hologram_PRay` и `M_Umbra_Hologram_ProjectionRay`. |
| Импорты мешей и Niagara | `SM_UBA_MainBase_Computers_Blocker_B`, `SM_UBA_MainBase_Int_Left_BigComputer`, `SM_UBA_MainBase_Wall_Computer`: замените `M_Umbra_Screen` на `MI_Umbra_LogoScreen` (импорты `LogoScreen_2/3` у `BigComputer` остаются). `NS_Umbra_Hologram`: замените `M_Umbra_Hologram_PRay` и `M_Umbra_Hologram_ProjectionRay` на старый `MI_LightRaysBasement`. |
| MI животных вне `Materials/` | `MI_alienbird01`, `MI_AlienSpider01`, `MI_AlienCentipede01`: оставьте их нестатическими дочерними MI старых `MI_Camper_Cust` и `MI_Camper_Cust_DS`. Удалите `bHasStaticPermutationResource`, `StaticParameters`, `Extras` и `bOverride_OpacityMaskClipValue`. Задайте `BasePropertyOverrides` с `OpacityMaskClipValue=0.3333` без флагов переопределения. |

После этого прохода карта загрузилась без ошибок компиляции материалов. Тест загрузил 56/56 тайлов, заспавнил 43/43 актёров и дошёл до `BuildingDone`.

### Визуальные проверки: сделать карту правильной

![Визуальные проверки: до и после](guide_assets/ru/08_before_after.png)

Загрузка без ошибок — только часть работы. Старые мастера используют другие имена параметров, другие шкалы смешивания и яркие отладочные значения по умолчанию. Сравнивайте каждый материал со старым донором и исправляйте внешний вид:

| Область | Проблема | Исправление |
|---|---|---|
| **Деревья** | Другой визуальный мод перезаписывает эти материалы и использует фиктивного родителя `MIM_Simple_01_DISABLED`. | Смените родителя на старый `MIM_Simple_TreeTrunk`: `MI_UBA_BubbleGround_A_02`, `Fruit_A_01`, `Tree_A_Bark/Vines`, `Tree_B_Bark/Fruit_01/Vines_01`. |
| **Здания и пропы** | Старый шейдер сэмплил отладочные текстуры по умолчанию. | Переведите на старый `MI_Asy_BallGame_01`. Замените `T_Diffuse_Default` и `T_DiffuseWithAlpha_Default` на `T_Com_PaintedWoodWhite_BC`; `T_NormalMap_Default` на `T_Com_IronMetal_A_N`; `T_MRH_Default` на `T_Com_MetalPainted_B_HRM` (для `MainBase_Exterior` используйте `T_COM_MetalPaintedClean_ORM`). Создайте алиас `HRM\ORM Map` → `HRM\ORM Map .`. Для `MI_UBA_HumanTechMain1` используйте старый `MIM_Simple_01` и `MI_BRL_TPL_Column_02`. |
| **Растения-хищники** | Яркие векторы по умолчанию и отладочные текстуры. | Скопируйте недостающие векторы от старых доноров (`MI_BRL_MD_WoodLogsChopped`, `MI_Asylum_Chapel_CarpetDmg_...`). Сделайте цвета слоёв нейтральными. Замените отладочные текстуры на реальные `T_UBA_Carnivore*`. |
| **Красное зубастое растение: листья** | `MI_UBA_BigLeafPurple_01_RGB` использовал `MI_ASY_Bed_Wire01` (маска R вместо A). Игра замаскировала листья. | Смените родителя на старый `MI_Foliage_v2_Masked` с Extras от `MI_BRL_Larch_Leaves_01`. Создайте алиасы карт на `Main_BaseColor`, `Main_Normal` и `Main_ORM`. Задайте `Main_BaseColorTint` белым. |
| **Красное зубастое растение: тело** | `MI_UBA_VegetationBlocker_01` использовал `MI_MTR_OldStove_01`. Отсутствующий слой использовал отладочную текстуру. | Переведите на старый `MI_ECL_WoodDesk_Office_01` (та же раскладка слоёв: `.` + `   .` + `..`). Используйте карты `T_UBA_PurpleBark__01_*`. Задайте нейтральную `\|     Tint Opacity Map` = `T_Com_PaintedWoodWhite_BC`. |
| **Паразит и крюк** | `\|     Intensity ....` была равна 2.86592 от нового мастера. Усики светились ярким бело-голубым светом. | Задайте 0.05 для `MI_UBA_Parasite_01_Interactable` и 0.1 для `MI_UBA_Parasite_01`. Эти значения совпадают со старыми донорами. |
| **Мох лачуги** | Новая шкала смешивания (`Min=-0.1`, `Max=465`, `Contrast=0.8`, `Intensity=7`) устанавливала второй слой в 1 на всей стене. | Используйте значения старого `MI_Mtr_Concrete_01`: `Blending Intensity ..=12.2`, `Blend Min ..=0.024242`, `Blend Max ..=0.287746` и `Blend Contrast ..=4.055842`. Примените их к `MI_UBA_AlienTechBase_moss`, `AlienTechPattern_moss` и `AlienTech_Cubes_Moss`. Имена включают префикс `\|     `. |
| **Гигантский LandmarkPlant** | Меш скелетный. У старых `M_Simple` и `MIM_Simple_01` нет `bUsedWithSkeletalMesh=True`. Игра показывала WorldGrid. | Смените родителя `MI_UBA_LandmarkPlant_Body_01` и `Flesh_01` на старый `MIM_Simple_InteractableObject`. Скопируйте Extras, StaticParameters и BaseProps из старого `MI_Pallet_02`. Создайте алиас `\|     Tint Map Intensity`. |
| **Кубы с текстурой BLEND** | У `MI_UBA_AlienTech_Cubes_01` и `MI_UBA_AlienTech_Cubes_Moss` включён `Use Tint Opacity Map=True`, но `\|     Tint Opacity Map` пуст (null). Старый blend-мастер использует значение по умолчанию `T_RgbMaskWithAlpha_Default` — отладочную текстуру со словом **BLEND**. | Задайте `\|     Tint Opacity Map` = `/Game/Textures/Environment/Tiles/Black` (`Black`, чёрная текстура 8×8) в обоих MI. Пустой параметр карты при включённом переключателе `Use ... Map` показывает отладочную текстуру старого мастера. |
| **Шлем трупа с BLEND** | У `MI_UBA_CorpseS37_Helmet_01` (используется всеми мешами `SM_UBA_CorpseS37_*`, `SM_UBA_CorpseS37_Helmet_01` и `SM_UBA_CorpseS37_Light_01`) была перестановка шейдера 6.7.2 (`Extras`) от старого донора с `Use Emissive Map ....=True`, поэтому старый шейдер сэмплировал унаследованную стандартную `Emissive Map ....` (`T_RgbMaskWithAlpha_Default`, отладочная текстура BLEND) на забрале. | Скопируйте `Extras` и `StaticParameters` из старого 6.7.2 `MI_ECL_LightFixture_Off_02` (`Use Emissive=False`, `Use Emissive Map ....=True`, `Use Opacity Map ....=False`) в `MI_UBA_CorpseS37_Helmet_01`. Сохраните текстуры Helmet и `BasePropertyOverrides`. Это отключает эмиссию шлема и даёт тёмное забрало, как в 7.0.0. |
| **Экраны мониторов: логотип Umbra** | `MI_Umbra_LogoScreen`, `_2`, `_3` используют флипбук логотипа Umbra. Со старыми значениями в стиле 7.0.0 материал был настроен неверно: неверный `SubUV_Scale` показывал множество ячеек (крошечный логотип); `OverlayVisibility=1` добавлял оверлей Skull Merchant; вид был чёрно-белым вместо синего. Кадры удержания в `T_Umbra_Camp_Logo_Anim6` (15×15) также имеют дрожание в исходном атласе, поэтому логотип трясётся после интро. | Пересоберите все три MI из старого 6.7.2 `MI_Ind_Camp_Screen_Logo`: `SubUVTexture=T_Umbra_Camp_Logo_Anim` (8×8, стабильные кадры удержания; `Anim6` — 15×15 и дрожит), `BaseTexture=T_Perlin_Noise_M`, `SubUVImages_X/Y=8`, `SubUV_Scale=1.0`, `SubUV_Playrate=0.26` (`_2`/`_3`: `0.21`), `ScreenEmissiveIntensity=0.35`, `ScreenGlowIntensity=0`, `GlitchDistortion=0`, `GlitchDistortion_PanSpeed_X/Y=0`, `GlitchDistortion_Offset_X/Y=0`, `GlitchDistortion_Tiling_X/Y=1`, `OverlayVisibility=0`, `OverlayColor=(0,0,0,1)`, `SubUV_Tint=(1,1,1,1)`, `UseSubUVTexture=True`. Обнулённые параметры глитча также убирают дрожание; playrate задаёт настроенную скорость анимации. Оверлей с радарной сеткой заменяет прежний шумовой «туман», а `ScreenEmissiveIntensity=0.35` сохраняет экран достаточно тёмным, чтобы были видны детали логотипа. В мастере 6.7.2 видимый диапазон UV равен `1 / (SubUV_Scale * SubUVImages)`, поэтому `1.0` показывает ровно один кадр. Для финального синего вида задайте `SubUV_Tint=(0.55,0.8,1.0,1)` и включите `Overlay=T_UBA_ScreenDisplay03_02_BC`, `OverlayColor=(0.006,0.016,0.06,1)`, `OverlayVisibility=1`, `OverlayPulse_Max/Min=1`, `OverlayPulse_Speed=0`, `Overlay_Tiling_X/Y=1`. Не используйте яркий цвет оверлея вроде `(0.12,0.32,1.0)`: аддитивный оверлей пересвечивает экран и скрывает логотип. |
| **Экраны мониторов: радар** | `MI_Umbra_Screen3` (на `SM_UBA_Pannels_03`) использует `BaseTexture` (`UseSubUVTexture=False`). При повторном использовании значений донора ScrollCode оставалась активной панорама (`BaseTexture_PanSpeed_Y=0.03`, `SteppedPanSpeed=5`), и радар уезжал вверх; отсутствие маски и градиентных значений донора также давало артефакты вроде глитча. | Пересоберите из старого 6.7.2 `MI_Ind_Camp_Screen_ScrollCode`: `BaseTexture=T_UBA_ScreenDisplay03_02_BC` (`/Game/Textures/Environment/Umbra/Props/T_UBA_ScreenDisplay03_02_BC`), `BaseTexture_Mask=White_Linear`, `OverlayColor=(0,0,0,1)`, `OverlayVisibility=0`, `GlitchDistortion=0`, `GlitchDistortion_Tiling_X=0.05`, `ScreenGradientVisibility=1`, `ScreenGradientHeight=0.25`, `SubUVImages_X/Y=8`, `SubUV_Playrate=30`, `ScreenEmissiveIntensity=1`, `UseSubUVTexture=False`. Задайте `BaseTexture_PanSpeed_Y=0` и `SteppedPanSpeed=1`, чтобы остановить прокрутку. `MI_Umbra_Screen2` настраивается так же с `T_UBA_ScreenDisplay01_BC`. |

### Ремонт экранных материалов 7.0.0 на 6.7.2

Мастера 7.0.0 (`M_Umbra_Screen` и три мастера голограмм) не могут скомпилироваться в cooked-игре 6.7.2: в логе появляются `Tried to access an uncooked shader map ID in a cooked application` и `Can't compile ... with cooked content`. Хотя обе версии на UE4.27.2, cooked-карты шейдеров принадлежат разным сборкам движка. Воссоздавайте внешний вид через мастер 6.7.2 с совместимыми шейдерами.

1. Выберите рабочий донорский MI 6.7.2 с тем же корневым мастером и нужной вариацией шейдера: `MI_Ind_Camp_Screen_Logo` для флипбуков `UseSubUVTexture=True`, `MI_Ind_Camp_Screen_ScrollCode` для экранов `UseSubUVTexture=False` с `BaseTexture`. Оба используют `M_Ind_Camp_ComputerScreen_Master`.
2. Склонируйте донорский MI: переименуйте экспорт в целевой MI, замените импорты `Package` и `Texture2D` для текстуры, обновите `TextureStreamingData`, настройте скалярные и векторные параметры. Сохраните `Extras`, `StaticParameters`, `BasePropertyOverrides` донора и `bHasStaticPermutationResource=True`, чтобы использовалась вариация шейдера 6.7.2.
3. Исправьте каждый `ExpressionGUID` по `CachedExpressionData` родительского мастера (`RuntimeEntries` → `ParameterInfos`/`ExpressionGuids`). Если нужного параметра нет у донора, склонируйте существующий параметр того же типа, переименуйте и назначьте GUID мастера.
4. Перенаправьте нужные меши: `SM_UBA_MainBase_Computers_Blocker_B`, `SM_UBA_MainBase_Wall_Computer` и слот `M_Umbra_Screen` у `SM_UBA_MainBase_Int_Left_BigComputer` → `MI_Umbra_LogoScreen`; `SM_UBA_Pannels_03` уже использует `MI_Umbra_Screen3` (радар). Не перенаправляйте эти компьютерные меши на `MI_Ind_Camp_Screen_ScrollCode` или `MI_Umbra_Screen3`.
5. Визуальные проверки: радарный экран статичен и показывает полный синий радар; экраны с логотипом показывают один синий кадр логотипа Umbra на весь экран на тёмно-синем фоне с радарной сеткой, достаточно приглушённом, чтобы были видны детали логотипа, анимируются с нужной скоростью и не имеют оверлея Skull Merchant.

Проверки:

- Лог игры: 0 `LogMaterial: Error`, 0 uncooked shader maps, 0 предупреждений об отсутствующем флаге skeletal.
- Визуальная проверка: крюк, мох лачуги, красное растение и гигантский цветок выглядят правильно; на кубах нет текстуры BLEND; экраны с логотипом показывают один синий анимированный кадр на весь экран на тёмно-синем фоне с радарной сеткой; радарный экран статичен и без артефактов.

---

## 7. Как сделать карту видимой для игры

![Обнаружение во время работы: два кэша](guide_assets/ru/05_runtime.png)

Карта может быть упакована и загружена, но `Uba_Level_01` не появится в списке Custom Game. Игра строит реестр ассетов и два кэша при запуске, до того как увидит новые файлы в вашем мод-паке.

### Зачем карте runtime-плагин

`AssetRegistry` в cooked-игре статичен. Игра не видит новые пакеты в вашем паке, пока вы их не зарегистрируете. Редактировать `AssetRegistry.bin` рискованно: это большой общий файл базовой игры. Используйте runtime-метод: `DBDAssetRegistry.asi` читает `AssetRegistryAddons.txt`, сканирует указанные файлы и папки в живой реестр и исправляет два кэша:

- **Кэш списка карт (`ContentScheduleManager`):** игра один раз при запуске сопоставляет темы с картами. Если ваша карта просканирована позже, её нет в этом кэше. Если в конфиге есть путь `TiledMaps/Completed`, плагин вызывает штатную функцию обновления игры после сканирования.
- **Кэш тайлов (`UObjectLibrary`):** у cooked-записей реестра для новых Blueprint-тайлов нет тега `ParentClass`, поэтому игра их отфильтровывает и загружает только `00-Common`. Плагин кэширует настоящие записи `FAssetData` для каждой указанной папки `Blueprints/Tiles/` и внедряет их в библиотеку тайлов.

### Настройте `AssetRegistryAddons.txt`

Путь к конфигу: `<gameRoot>\DeadByDaylight\Content\AssetRegistryAddons.txt`.

Пример конфига для Umbra (6.7.2):

```text
# Umbra map/theme
/Game/Data/Dlc/Umbra/LevelGen_ThemePropertiesDB.uasset
/Game/Data/Dlc/Umbra/ProceduralMaps.uasset
/Game/ProceduralLevelGeneration/TiledMaps/Completed/21-Umbra
/Game/Blueprints/Tiles/21-Umbra
/Game/Blueprints/Props/21-Umbra
```

- Одна запись на строку. Пустые строки и строки, начинающиеся с `#`, `;` или `//`, игнорируются.
- Принимаются пути `/Game/...` и пути FModel (`DeadByDaylight/Content/...`).
- Записи папок сканируют больше файлов, чем записи файлов. По возможности используйте файлы.
- Запись `TiledMaps/Completed` запускает обновление кэша списка карт.
- Запись `Blueprints/Tiles/<theme>` заполняет кэш тайлов.

### Проверьте результат

Ожидаемые строки лога:

```text
[DBDAssetRegistry] Scanning folder "/Game/ProceduralLevelGeneration/TiledMaps/Completed" ... 52 asset(s)
[DBDAssetRegistry] Scanning folder "/Game/Blueprints/Tiles/21-Umbra" ... 32 asset(s)
[DBDAssetRegistry] Tile asset cache: 32 package(s) in 1 folder(s)
[DBDAssetRegistry] Refreshed ContentScheduleManager theme record map from AssetRegistry (..., result true)
```

Карта появляется в списке Custom Game с иконкой, и её можно выбрать.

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

Не кладите `manifest.txt` и другие файлы в корень стейджинга.

### Соберите пак

Пример для всей папки стейджинга. Замените пути на свои:

```powershell
$unrealPak = "<UE4.27>\Engine\Binaries\Win64\UnrealPak.exe"
$stage     = "<staging>"
$list      = "<temp>\pak_list.txt"
$outPak    = "<6.7.2 Paks>\pakchunkXXXX(ModName)-WindowsNoEditor.pak"

"`"$stage\*.*`" `"../../../*.*`"" | Set-Content -Encoding ASCII $list

& $unrealPak $outPak -create="$list" -compress
```

Если сборке нужен Oodle, используйте обёртку Eefernal или передайте такие аргументы:

```text
-compress -asynccompression -compressionformat=Oodle -compressmethod=Leviathan -compresslevel=6 -compressionblocksize=256KB -multiprocess
```

### Имя пака и порядок загрузки

- Используйте формат имени: `pakchunkXXXX(ModName)-WindowsNoEditor.pak`.
- Диапазоны чанков: `3XXX` ядро Horologium, `4XXX` геймплей, `5XXX–6XXX` косметика, `7XXX` визуальные моды, карты и лобби, `8XXX` звук и локализация, `9XXX` прочее.
- Номер чанка должен быть выше базовых паков (базовые паки 6.7.2 доходят примерно до 348). Он также должен быть выше других модов, которые перезаписывают те же базовые ассеты. Бэкпорт Umbra патчит `LightData`, `ProceduralGenerationData` и `BP_UBA_Escape01`. Поэтому используйте номер чанка выше других модов, которые перезаписывают те же ассеты.
- Файл `.sig` не нужен, если исполняемый файл пропатчен для отключения проверки подписи. Не копируйте `.sig` из другого пака.

### Запустите игру для теста

Запустите 6.7.2 с логированием. Пример:

```text
DeadByDaylight-Win64-Shipping.exe -eac-nop-loaded -SaveToUserDir -UserDir="User Data" -stdout -FullStdOutLogOutput -StreamingLobby=LobbyCustom -useMonitorRefreshRate
```

Подождите около 25 секунд. Закройте игру. Прочитайте `DeadByDaylight.log`. Убедитесь, что процесс игры не запущен, прежде чем менять пак или конфиг.

### Проверьте лог

Хорошие признаки в логе:

- `LogPakFile` монтирует пак. В логе нет `Pak was not signed!` или `Invalid format!`.
- `[DBDAssetRegistry]` показывает сканирование, кэш тайлов и обновление.
- `Tiles to load before sort` содержит `/Game/Blueprints/Tiles/21-Umbra/...`.
- В логе есть `LoadingStatus -> WaitingForLevelToBeBuilt Uba_Level_01`.
- В логе есть `Completed loading 56/56 tiles`, `Spawned : 43/43` и `BuildingDone`.
- В логе есть `Lighting : BP_Umbra_Lighting_C_... generated for theme: Umbra, world: ProceduralLevel`.
- Эти счётчики должны быть равны 0: uncooked shader map ID, `Can't compile ... with cooked content`, `Failed to compile Material Instance`, `LogMaterial: Error`, отсутствующий `bUsedWithSkeletalMesh=True`, `Could not find SuperStruct`, `Couldn't find file for package /Script/...`, `EscapeDoor actor not found`, `DoorPanel ... is not static`, больше одного спавнера подвала, отсутствующий тип 15 и ожидание спавна генератора.

Известные некритичные строки: 9 строк `Missing shader resource for hash ...` (старые записи библиотеки шейдеров) и устаревшие мягкие ссылки `BP_Umbra_MazeWall1/2`.

### Финальный результат

![Финальный результат в игре](guide_assets/ru/09_gallery.png)

![Проверенный результат](guide_assets/ru/10_final_result.png)

### Очистка

Удалите временные диагностические ASI-плагины из `ASI Mods` и восстановите каждое временное изменение конфигурации. Закройте игру. Сохраните бэкапы и предыдущие паки.

---

## 9. Чек-листы и поиск проблем

### Перед запуском игры

- [ ] В стейджинге есть `Uba_Level_01`, все тайлы `21-Umbra`, `LevelGen_ThemePropertiesDB`, DLC-таблица `ProceduralMaps` и иконка карты.
- [ ] Ни один пакет в стейджинге не существует в 6.7.2, кроме документированных минимальных патчей старых базовых пакетов: `LightData`, `ProceduralGenerationData` и `BP_UBA_Escape01`.
- [ ] Каждая ссылка указывает на стейджинг, на старые паки 6.7.2 или на существующий модуль `/Script` или движка.
- [ ] Ни одна ссылка не указывает на удалённый новый мастер: `M_Umbra_Screen`, `M_Umbra_Hologram`, `M_Umbra_Hologram_PRay` или `M_Umbra_Hologram_ProjectionRay`.
- [ ] Файлы Wwise `.bnk` и `.xml` лежат в `DeadByDaylight/Content/WwiseAudio/Windows/`.
- [ ] Пак лежит в папке `Paks` игры 6.7.2 с высоким номером чанка.
- [ ] `DBDAssetRegistry.asi` лежит в `ASI Mods`. В `AssetRegistryAddons.txt` есть записи темы, `ProceduralMaps`, шаблона, тайлов и пропов.
- [ ] Игра запускается. Карта загружается. Генераторы и выходы работают. Карта появляется в списке Custom Game с иконкой.
- [ ] Вы удалили временные диагностические файлы. Игра закрыта. Конфигурация восстановлена.

### Поиск проблем

| Симптом | Причина | Исправление |
|---|---|---|
| Карты нет в списке Custom Game. | Кэш списка карт построен до сканирования. | Убедитесь, что `DBDAssetRegistry.asi` загружен, а `AssetRegistryAddons.txt` содержит `TiledMaps/Completed`. Проверьте в логе `Refreshed ... result true`. |
| Тайлов нет в `Tiles to load before sort`. Загружается только `00-Common`. | У новых записей тайлов нет тега `ParentClass`, поэтому игра их отфильтровывает. | Добавьте папку `Blueprints/Tiles/<theme>` в конфиг. Проверьте строки кэша тайлов в логе. |
| У плитки карты нет иконки. | Чистка удалила иконку как UI-мусор. | Восстановите `iconMap_Uba_Level01.uasset` и `.uexp` из бэкапа. |
| `Pak was not signed!` или `Invalid format!` | Файл — переименованный zip, или включена проверка подписи. | Соберите пак через UnrealPak. Используйте пропатченный exe. Не используйте чужой `.sig`. |
| Карта пустая или ячейки остаются пустыми. | Нет подходящих тайлов или пул темы не загрузился. | Проверьте `TilePath`, все `Blueprints/Tiles/<theme>/*`, `00-Common` и `LevelGen_ThemePropertiesDB`. Проверьте карту в планировщике. |
| Отсутствуют `AB_Escape_Umbra`, `BP_AlienBird01` или похожие файлы. | Экспорт с глубиной 1 пропустил транзитивные зависимости. | Извлеките файлы из паков 7.0.0. |
| Отсутствуют `MI_Umbra_LogoScreen_2/3` или `NS_Umbra_DustDebris_Small_2`. | ASCII-сканирование пропустило номера FName или ссылки UTF-16. | Проверьте через UAssetAPI, `FName.ToString()` и UTF-16. Восстановите пакеты. |
| У Umbra нет звука. | Файлов `.bnk` и `.xml` нет в паке. | Извлеките `WwiseAudio/Windows/{AMB_21,Alien*_T21}.{bnk,xml}`. |
| Крэш: `Could not find SuperStruct GetStaticMesh`, `/Script/TheK32`. | `K32KillerPodRestrictedZoneBox` наследует отсутствующий класс. | Смените родителя на `Actor`, используйте CDO `Default__Actor`, сделайте `GetStaticMesh` отдельной функцией, замените вызов родителя на `Actor.K2_GetActorLocation`. |
| Крэш: `Could not find SuperStruct AnyPlayerInRangeAnimInstance`. | AnimBP наследуют отсутствующий класс `/Script/DBDAnimation`. | Смените родителя на `AnimInstance`, добавьте свойства и обновите владельцев путей полей. |
| Ошибки `BlockFeedbackComponent` или `WindowLowerSideOffset`. | Новый `WindowStandard_C` импортирует отсутствующий компонент. | Перенаправьте импорт на `Default__WindowStandard_C` и удалите зависимость CDO `-3`. |
| Зависание на 95%: `Spawn waiting on interactable [GeneratorStandard_C] 0/4`. | У новых тайлов нет `ObjectSpawnModifier` на точке генератора. | Добавьте `GeneratorStandard_C` (или `GeneratorNoPole_C`) на `TileSpawnPoint#23` в 24 тайлах. Обновите импорты и зависимости. |
| `EscapeDoor actor not found`. | `BP_UBA_Escape01_C` нет в старом `EscapeTypeActors`. | Добавьте класс в старый `ProceduralGenerationData` `EscapeDoor` (13 → 14). Восстановите `BP_TL_Bd_Escape201`. Удалите Static mobility у DoorPanelB..J. |
| Больше 1 спавнера подвала или отсутствует тип 15. | У `BP_TL_St_Shack` `ActorSpawner_141` тип `MeatLocker_Big`. | Измените тип на `Basement_Attachments` (15). |
| Материалы используют материал по умолчанию. В логе `uncooked shader map ID` или `Can't compile`. | Новые cooked-данные `Extras` не подходят к шейдерам 6.7.2. | Адаптируйте каждый MI под старые донорские `Extras`, `StaticParameters` и базовые свойства. Удалите новые мастера. Перенаправьте импорты. Задайте `bHasStaticPermutationResource=True`. |
| Визуальные проблемы: неоновые цвета, пропавшие слои, свечение или WorldGrid у цветка. | Значения по умолчанию, имена параметров или шкалы старого мастера не совпадают. Не хватает флага skeletal. | Скопируйте недостающие векторы. Замените отладочные текстуры. Создайте алиасы или переименуйте параметры. Используйте значения старых доноров. Смените родителя LandmarkPlant на мастер с поддержкой skeletal. |
| На кубах или blend-материалах появляется отладочная текстура со словом **BLEND**. | В MI включён `Use Tint Opacity Map` (или другой переключатель `Use ... Map`), но параметр текстуры пуст, поэтому старый мастер использует `T_RgbMaskWithAlpha_Default`. | Задайте параметру реальную текстуру. Для `MI_UBA_AlienTech_Cubes_01` и `MI_UBA_AlienTech_Cubes_Moss` задайте `\|     Tint Opacity Map` = `Black` (`/Game/Textures/Environment/Tiles/Black`). Проверьте префикс `\|     `. |
| Монитор показывает сетку кадров анимации, крошечный логотип, дрожащий логотип, или экран перекрывает оверлей Skull Merchant. | Экранный MI всё ещё использует старые параметры 7.0.0; `SubUV_Scale` неверный; `OverlayVisibility` по умолчанию равен `1` с `T_Ind_Camp_VideoUI_WIP`; кадры удержания `T_Umbra_Camp_Logo_Anim6` (15×15) дрожат. | Пересоберите MI из старого `MI_Ind_Camp_Screen_Logo` или `MI_Ind_Camp_Screen_ScrollCode`. Используйте `T_Umbra_Camp_Logo_Anim` (8×8), `SubUVImages_X/Y=8`, `SubUV_Scale=1.0` (`видимый UV = 1 / (SubUV_Scale * SubUVImages)`), `SubUV_Playrate=0.26`/`0.21`, `ScreenEmissiveIntensity=0.35`. Обнулите `GlitchDistortion`, `GlitchDistortion_PanSpeed_X/Y`, `GlitchDistortion_Offset_X/Y` и задайте `GlitchDistortion_Tiling_X/Y=1`. Для финального синего вида с радарной сеткой задайте `SubUV_Tint=(0.55,0.8,1.0,1)`, `Overlay=T_UBA_ScreenDisplay03_02_BC`, `OverlayColor=(0.006,0.016,0.06,1)`, `OverlayVisibility=1`, `OverlayPulse_Max/Min=1`, `OverlayPulse_Speed=0`, `Overlay_Tiling_X/Y=1`. |
| Радарный экран уезжает вверх. | Из донора ScrollCode скопированы `BaseTexture_PanSpeed_Y=0.03` и `SteppedPanSpeed=5`. | Задайте `BaseTexture_PanSpeed_Y=0` и `SteppedPanSpeed=1` у `MI_Umbra_Screen3` (и `Screen2`). |
| Синий экран с логотипом пересвечен, логотип не виден. | Аддитивный синий оверлей слишком яркий (`OverlayColor` около `(0.12,0.32,1.0)`) или слишком высокая эмиссивная яркость экрана. | Используйте тёмно-синий `OverlayColor=(0.006,0.016,0.06,1)`, оставьте `SubUV_Tint=(0.55,0.8,1.0,1)`, задайте `ScreenEmissiveIntensity=0.35`, а также `OverlayPulse_Max/Min=1`, `OverlayPulse_Speed=0`. |
| Фон экрана с логотипом выглядит как шумный туман и не подходит монитору. | В оверлее используется `T_Perlin_Noise_M` (облачный шум) вместо текстуры экрана. | Задайте `Overlay=T_UBA_ScreenDisplay03_02_BC` (`/Game/Textures/Environment/Umbra/Props/T_UBA_ScreenDisplay03_02_BC`), `OverlayColor=(0.006,0.016,0.06,1)`, `OverlayVisibility=1`, `Overlay_Tiling_X/Y=1`. Это даёт статичный тёмно-синий фон с радарной сеткой. |
| На забрале шлема трупа светится надпись BLEND. | `MI_UBA_CorpseS37_Helmet_01` использует перестановку `Extras` от старого донора с `Use Emissive Map ....=True`; старый шейдер сэмплирует унаследованную `Emissive Map ....` = `T_RgbMaskWithAlpha_Default`. | Скопируйте `Extras` и `StaticParameters` из старого `MI_ECL_LightFixture_Off_02` (`Use Emissive=False`) в `MI_UBA_CorpseS37_Helmet_01`. Это отключает эмиссию шлема и даёт тёмное забрало. |
| Неправильное освещение. | В старом `LightData` нет строки Umbra. | Добавьте скопированное описание Umbra (→ `BP_Umbra_Lighting_C`). Добавьте Blueprint освещения и текстуры неба. Оставьте старый `BP_Sky_Post`. |
| `TileSets` или `NumberedTile` отличаются. | Новый `NumberedTile` — 10×30 и использует `NumberedTile02`. | Не перезаписывайте эти файлы в игровом паке. Восстанавливайте их только для планировщика при необходимости. |
| Конфликт с другим модом. | Оба мода используют одни пути, или у другого мода выше номер чанка. | Используйте более высокий номер чанка. |
| Конфликт со старой `Data/Dlc/Umbra`. | В 6.7.2 Umbra — это End Transmission. | Добавляйте только таблицы конкретной карты. Не перезаписывайте `DlcDB` и другие DB-файлы. |
| `Missing shader resource for hash ...` | Несвязанные старые записи библиотеки шейдеров. | Игнорируйте эти строки. |

---

## 10. Приложение: термины и бэкапы

### Термины

- **Тема или realm:** строка в `LevelGen_ThemePropertiesDB` (`Name`, `TilePath`, `MapPath`, `ThemeNumber`).
- **Шаблон:** ассет `PaperTileMap` для карты.
- **Тайл:** Blueprint в `Blueprints/Tiles/<Theme>/`.
- **Пакет:** путь без расширения. На диске пакет состоит из файлов `.uasset` и `.uexp`, иногда ещё `.ubulk`.
- **Донор:** существующий пакет старой игры, который даёт совместимые cooked-данные. Обычно донор — это экземпляр материала.
- **Стейнджинг:** папка с файлами для мод-пака `.pak`.
- **Кукинг (cooking):** преобразование ассетов редактора в игровой формат. Cooked-карты шейдеров привязаны к сборке игры.

### Бэкапы

Сохраняйте бэкапы:

- папки стейджинга до чистки и до адаптации материалов;
- оригиналов пакетов, которые патчите (`LightData`, `ProceduralGenerationData`, `BP_UBA_Escape01`, Blueprint-ы и экземпляры материалов);
- `AssetRegistryAddons.txt`, ASI-файлов и предыдущих мод-паков.

Держите предыдущий рабочий пак, пока новый не пройдёт проверку в игре.

---

*Руководство основано на реальном бэкпорте Umbra `Uba_Level_01` из 7.0.0 в 6.7.2. В файле `HowToBackportAMap_ForAIAgents.md` те же данные собраны в структурированный факт-лист для ИИ-агентов.*
