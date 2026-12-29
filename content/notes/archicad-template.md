---
title: ArchiCAD template
---

- [ ] Архикад, что не так погуглить, обновить заметку. составить план ⏳ 2026-12-24
- [ ] скачать шаблон шагоне, томик посмотреть и другие погуглить ⏳ 2026-12-24
- [ ] на рабочем пк в общем прибраться  ⏳ 2026-12-24
	- [x] Переустановить Архикад и плагины⏳ 2026-12-24 ✅ 2026-12-24
	- [ ] в заметке отразить эту инфу о версии и всем что установлено к
- [x] Настроить/сохранить рабочее окружение текущее ⏳ 2026-12-15 ✅ 2026-12-15

---
---
# ArchiCAD version SetUp
---
current status as of 2026-12-24

`ArchiCAD 30 build 3001 INT` downloaded from [rutraker](https://rutracker.org/forum/viewtopic.php?t=6921056)

### Archicad MCP через Codex
- официальный mcp не работает без подписки (или мне не удалось запустить)
- для Клода установка аналогичная
- Установлен [ArchiBridge MCP](https://github.com/ayoubmep/archibridge-mcp), вместе с Tapir 1.7.3 для Archicad 29/30. Для установки использованы `uv` и отдельный Python; при ошибке поиска Python указали полный путь к его исполняемому файлу.
	- использованный промпт для установки в чате:
	- `Install ArchiBridge to connect Codex to my Archicad:  https://github.com/ayoubmep/archibridge-mcp  Follow INSTALL.md step by step, then tell me what to do next`
### Addons/plugins/libs
- ProKit - addon [download from graphisoft website](https://www.graphisoft.com/en-us/downloads/add-ons/prokit/)
- [Monolith Migration Library](https://www.graphisoft.com/en-de/downloads/?section=monolith-template-and-library&localization=RUS&product=monolith-migration-library&platform=windows)
- Goodies_Suite-30-INT-3000-1.0 - from the same archicad download

# Template
---
### Work Environment SetUp
`ArchiCAD30_EnvProfile_2026-12-24` - smth wrong with env import (workspace shifting a bit)
#### custom hotkeys

| place external drawing | ctrl + shift + /       |
| ---------------------- | ---------------------- |
| zoom to selection      | F                      |
| multiple copy          | ctrl + shift + alt + D |


# Sources
---
### About template
- [Shoegnome Open Template](https://shoegnome.com/template/)
- [David Tomic template](https://www.patreon.com/david_tomic/posts/december-edition-173856781?utm_campaign=free_member_digest&utm_source=post_link&post_id=173856781&utm_id=eccec160-4542-4c2c-8a49-43a1131acdc9&utm_medium=email) - not open but could be useful to go thought
- Шаблон в ARCHICAD: от А до Я - д
- [Article how to work with interior projects](https://archuser.ru/add/articles/cm_91_17.html)

### Articles
- [Паттерны Архитектурного проектирования](https://habr.com/ru/articles/536998/) - gay describing how to link project parts
- [Softculture - some archicad drawings examples](https://softculture.cc/blog/entries/articles/archicad-primery-rabochih-albomov)
- Softculture - 


Пару хороших статей на хабре по запросу в поиске архикад: 
https://habr.com/ru/search/?q=archicad&target_type=posts&order=relevance


### ArchiCAD tools
- [Sunreel gsm for sun study](https://www.dutch.architectural.studio/sunreel2.html)








# OLD
---
---
[неопубликованная заметка]

## ArchiCAD template components list
what should be set in ArchiCAD template

1. Master layouts (general sizes with & without frame)
	1. full frame
	2. simple technical frame (just date, name, maybe some exort info)

## Some new ideas for work in ArchiCAD from 2026 12 +
Получил пример проекта от Дмитрия и попросил у Виктора
- [ ] напомнить еще раз Виктору про файл с рабочкой в архикаде

- Teamwork изучить и настроить нормально, протестировать как работает ([F1](https://help.graphisoft.com/AC/18/RUS/AC18Help/05_Collaboration/05_Collaboration-3.htm), [tutorial by graphisoft](https://www.youtube.com/playlist?list=PLnXY6vLUwlWXCCr9EWFA3TG2IHZWCLaV0))
- Переделать рабочие окружение для последней версии (выписать все нужно и переделать с нуля, горячие клавиши создать дополнительные для модулей и тд) // из-за некорректной работы окружения из предыдущей версии
- использовать префикс MOD_ для слоев с модулями и других упоминаниях модулей в проекте

### techniques
- Terrain by servey's data [tuturial](https://www.youtube.com/watch?v=YbGwulsYO7M)


### Покрытия для мастерпланов (Surfaces)

22.12.2026 в проекте `1490_Masterplan.pln` сформирован набор из **48 покрытий** для схематичных 3D-видов и аксонометрий. В атрибутах Surfaces создана папка `мастерплан`, в которую перенесён весь набор. Источник цветов — [неопубликованная заметка].

#### Основная палитра и нейтральные покрытия

| Покрытие                  | HEX     | Применение                                      |
| ------------------------- | ------- | ----------------------------------------------- |
| `Paint_KZ_P01_Terracotta` | #C86446 | Терракотовые акценты                            |
| `Paint_KZ_P02_Coral`      | #F4B8B0 | Общественные пространства, площадки             |
| `Paint_KZ_P03_Sand`       | #D9C3B0 | Пешеходные связи и покрытия                     |
| `Paint_KZ_P04_Cream`      | #F5EFE6 | Жилые участки, крупные фоновые поля             |
| `Paint_KZ_P05_Sage`       | #E4EDE0 | Основной рельеф, озеленение                     |
| `Paint_KZ_P06_Mint`       | #B8E2D8 | Парки, скверы, рекреационное ядро               |
| `Paint_KZ_P07_Teal`       | #8BB8B2 | Вода, зелёные коридоры, акценты озеленения      |
| `Paint_KZ_P08_Grey`       | #DCDCDC | Дороги, парковки, проезды                       |
| `Paint_KZ_P09_Lavender`   | #C7CBE3 | Дополнительные функции, группы зданий           |
| `Paint_KZ_P10_Graphite`   | #232323 | Контуры и мелкие детали                         |
| `Paint_KZ_Z01_Gold`       | #CDA174 | Золотистые акценты                              |
| `Paint_KZ_Z02_OffWhite`   | #F5F5F5 | Светлое нейтральное окружение                   |
| `Paint_KZ_Z03_MidGrey`    | #B5B5B5 | Существующая застройка, второстепенные элементы |
| `Paint_KZ_Z04_DarkGrey`   | #595959 | Тёмные детали                                   |
| `Paint_KZ_Z05_NearBlack`  | #1B1B1B | Контрастные акценты                             |
| `Paint_KZ_White`          | #FFFFFF | Белые объёмы зданий                             |

#### Дополнительные цвета для тематических схем

| Покрытие | HEX |
| --- | --- |
| `Paint_KZ_E01_Red` | #D94F5C |
| `Paint_KZ_E02_Orange` | #E57B32 |
| `Paint_KZ_E03_Ochre` | #D8AC2F |
| `Paint_KZ_E04_YellowGreen` | #A6BB3E |
| `Paint_KZ_E05_Green` | #57A45D |
| `Paint_KZ_E06_DarkTeal` | #268F82 |
| `Paint_KZ_E07_Cyan` | #38A8C5 |
| `Paint_KZ_E08_Blue` | #417DC1 |
| `Paint_KZ_E09_Indigo` | #6557B2 |
| `Paint_KZ_E10_Purple` | #9954AC |
| `Paint_KZ_E11_Magenta` | #C65996 |
| `Paint_KZ_E12_Brown` | #957252 |

Дополнительные цвета используются для различения категорий в тематических 3D-схемах. Назначение каждой категории задаётся в легенде.

#### Обновлённые серии Paint

20 ранее существовавших покрытий приведены в соответствие с проектной палитрой. Их имена и идентификаторы сохранены. Нумерация каждой серии идёт от светлого к более насыщенному или тёмному оттенку.

| № | `Paint_mono_*` | `Paint_Green_*` | `Paint_Red_*` | `Paint_Blue_*` |
| --- | --- | --- | --- | --- |
| 1 | #FFFFFF | #E4EDE0 | #F9DCD8 | #E3E5F1 |
| 2 | #F5F5F5 | #B8E2D8 | #F4B8B0 | #C7CBE3 |
| 3 | #EAEAEA | #8BB8B2 | #DE8E7B | #84A4D2 |
| 4 | #DCDCDC | #268F82 | #C86446 | #417DC1 |
| 5 | #B5B5B5 | — | — | — |
| 6 | #878787 | — | — | — |
| 7 | #595959 | — | — | — |
| 8 | #232323 | — | — | — |

#### Общие параметры покрытий

- Тип материала General.
- Ambient Reflection 93%, Diffuse Reflection 41%, Specular Reflection 10%.
- Shine 72 (значение ArchiBridge API).
- Transparency 0%.
- Цвет задаётся по HEX исходной палитры или по промежуточному оттенку соответствующего семейства.

Все покрытия используют одинаковые параметры отражения, чтобы сохранить согласованный вид в 3D. Для основной аксонометрии предусмотрены шалфейный рельеф, белые здания, светло-серые дороги и песочные пешеходные связи. Более насыщенные цвета используются локально. Набор предназначен для дальнейшего включения в шаблон мастерплана.

### quick notes
- archicad layer should be empty
- path should be relative
- should create mtl set for 3d (paints, textures for pavement and so on, also transparent mtls of different colors for everything)
- единицы измерения настроить, чтобы были метры для мастерпланов
- схемы в нормальном масштабе продумать как делать чтобы играться с толщиной линий и выводить сразу (с минимальным постом в индизайне)

---


## Some rules how to work with
1. File name (ProjectName_ProjectPart_Status)
2. General
	1. Fill in project info
	2. Fill in info about the architect/company
	3. Set project preview (regulary)
3. Model
	1. Storeys - do not name it  

## Layers
It is better not to store content in an Archicad file, keep it as small as possible, and use auto update for imported dwg/pdf/images - relative paths 
1. Folders
	1. Documentation
	2. SA
		1. MEP
	3. SI
	4. SP
2. Indexes in layer names
	1. TEMP_ / WIP_ / TECH_             //objects are not needed at the moment, working on etc
	2. TEST_               // used for testing: insolation, sizes, volume, etc
	3. DWG_              // for import
	4. IMG_               // for import
	5. MOD_             // for linked modules & projects
	6. MARKER_
	7. SHEME_         // graphics for scheme
	8. Layers for site plan
		1. Site_       // relief, ground ets
		2. Land_     // greenery, site objects
		3. Env_        // environmental objects out of project zone
	9. SA_
	10. SI_
3. Layers extensions
4. 2D
5. OBJ
6. DIM

## Layer combination
1. 0                                               // use during modeling
	1. 0 | Drafting
	2. 0 | Model - 3D
	3. 0 | Model - Zones
2. 1 ----- ----- ----- -----             // Plans
	1. 1 | Floor Plan
	2. 1 | Site Plan
3. 2 ----- ----- ----- -----             // Elevations, Sections
	1. 2 | Elevation
	2. 2 | Section
4. 3 ----- ----- ----- -----              // Additional plans
	1. 3 | Demolition Plan
	2. 3 | Site Plan - Drainage
5. 4 ----- ----- ----- -----             // Structural
	1. 4 | IFC Export
	2. 4 | Mechanical Plan
	3. 4 | Structural Plan
6. 5 ----- ----- ----- -----             // visualization
	1. 5 | Exterior Rendering
7. 6 ----- ----- ----- -----             // tests, forces 
	1. 6 | 

## Pen sets
use as little as possible (for line thickness only, same colors)
## Graffic override
use to set graphics
## 3d stiles
## Structure of view map
- F_Folder
- W_Worksheet
- 3D_

use the “clone folder” function

1. (F) Project Management
	1. W_Project Task & Notes
	2. W_Standart Notes                  // elements to use in drawings, just in one place
	3. W_Title Blocks                       //elements to use in master layouts
	4. Project notes                         //quick notes just  to avoid paper pieces
2. (F) Architectural
	1. 3D_Arch                                 // for work during modeling/ can be several different
	2. Plans/Sections/Fasades
	3. F_Site Plan
		1. 3D_SitePlan                    // for work during modeling/ can be several different
		2. Plans etc
	4. F_Additional Plans
		1. existing/demolition/ceiling etc
	5. F_Details & Interior Elevations
3. (F) Structural+
	1. 3D_IFC_Export                        // to export to IFC from this view
4. (F) Visualization
	1. 3D_Project Preview                // for file preview
	2. Schemes
	3. Schematic plans and sections
	4. Detailed colored elevation
	5. 3D views, cameras, etc
5. (F) Schedules and Indexes