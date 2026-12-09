---
title: Библиотека установщиков программ
---

# Библиотека установщиков программ

Предложение для общей папки ZROBIM. Цель — быстро находить программу, нужную версию и совместимые дополнения.

## Структура папок

Список дополнен по видимым позициям из общей папки установщиков на сервере.

Пути во втором столбце указаны относительно папки в первом. Например, `1_Archicad/30 build 3001` — установочный комплект, а `1_Archicad/Plugins` — папка с отдельными пакетами дополнений.

| Папка | Как устроена внутри |
| --- | --- |
| `1_Archicad` | **Установочные комплекты** — `30 build 3001`, `29 build 3100 RUS`, `26 build 5002 RUS`. **Папки с дополнениями** — `Plugins`, `Scripts`, `Libraries` (внутри `Archicad 26` и `GDL`) |
| `1_AutoCAD` | `2026`, `2024`, `2023`, `Architecture 2021`, `Blocks`, `Plugins/CSoft SPDS GraphiCS` |
| `1_Revit` | Установщики по версиям. В `Plugins` — `DiRoots One`, `Earthwork Plan Production`, `ModPlus`, `pyRevit` и `ТЕХНОНИКОЛЬ` |
| `1_3ds Max` | `2024`, `2023`, `2017`, `Plugins`, `Scripts`, `Renderers/Corona`, `Renderers/V-Ray` (по версиям Max). В `Plugins` — `Forest Pack`, `MultiScatter`, `FloorGenerator and MultiTexture`, `Prune Scene`, `Relink Bitmaps` |
| `1_Adobe` | **Папки продуктов** — `Photoshop`, `Illustrator`, `InDesign`, `After Effects`, `Acrobat`, `Premiere Pro`, `InCopy`. Внутри продукта лежат установочные комплекты по версиям, например `Acrobat/2025`. Для Photoshop — `Photoshop/Plugins/Nik Collection` |
| `1_Rhino` | Папки по версиям и сборкам, `Plugins/Ladybug Tools`, `Plugins/SolarAnalysis` |
| `1_SketchUp` | Установщики по версиям и совместимые расширения |
| `1_BIM Collaboration` | `BIMcloud`, `BIMx`, `Navisworks Manage` |
| `1_Engineering` | `Tekla Structures`, `SCAD`, `LIRA-SAPR`, `Monomakh-SAPR`, `Kan SET`, `Techsoft mb AEC` |
| `1_Visualization` | `Enscape`, `D5 Render`, `Lumion`, `Twinmotion`. Пакеты V-Ray с указанной совместимостью с 3ds Max — в `1_3ds Max/Renderers/V-Ray` |
| `1_Graphics and Video` | `CorelDRAW Graphics Suite`, `DaVinci Resolve`, `PixPlant`, `Topaz Gigapixel AI`, `Topaz Video Enhance AI`, `Movavi Video Converter`, `Red Giant PluralEyes` |
| `2_Microsoft Office` | Установщики по версиям |
| `2_Utilities` | Вспомогательные программы, например архиваторы и утилиты для работы с файлами. Также `AIDA64`, `FastStone Capture`, `EitherMouse`, `Victoria`, `Dropbox`, `Notion` |
| `2_Windows` | `Windows 10`, `Windows 11`. Сборку или дату образа указывать в имени |
| `2_macOS` | Установщики для macOS по продуктам и версиям |
| `2_Drivers and Equipment` | Драйверы и ПО по типу оборудования и модели, например `Printers/Epson L14150`, `Printers/HP OfficeJet Pro 7730`, `Network/UniFi`, `Storage/WD My Cloud` |

**Уточнить по содержимому.** Для `!plugins` и `Vray` проверить, к каким программам относятся пакеты. Для `Base_Foundament_Plate`, `inv`, `L382-386-486`, `BlocksBIM`, `Copitor` и `RSN.ini` уточнить назначение перед выбором папки. Внутри `Autodesk` сверить продукты и разнести их по соответствующим папкам.

## Как поддерживать порядок

- Префикс `1_` поднимает рабочие программы вверх в Проводнике. Префикс `2_` объединяет офисные и системные программы, утилиты и оборудование.
