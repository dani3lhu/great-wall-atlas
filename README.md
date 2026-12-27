# Great Wall Atlas · 长城图志

Great Wall Atlas maps the routes, passes, and fortifications of the Great Wall of China. The atlas contains 270 hand-drawn route features and 499 named locations across eight regions.

《长城图志》收录了手工标绘的 270 条长城线路和 499 处关口、城堡等地点。可下载完整的 GeoJSON 数据，也可按地区选取。

## GeoJSON data

| Layer | Geometry | Properties |
| --- | --- | --- |
| [Wall routes · 长城线路](direction/fulldirection.geojson) | `LineString`, `MultiLineString` | `name` identifies the route. Branches and loops can share one feature. |
| [Passes and fortifications · 关口与城堡](passes/fullpasses.geojson) | `Point` | `name` gives the romanized or English name and `名称` gives the Chinese name, e.g. `Zhangzuoguan` and `彰作关`. |

Coordinates are ordered as longitude, latitude. Each combined file already includes all eight regional files. Load either the combined file or the regional files to avoid counting features twice.

[Download routes](https://raw.githubusercontent.com/dani3lhu/great-wall-atlas/main/direction/fulldirection.geojson) · [Download locations](https://raw.githubusercontent.com/dani3lhu/great-wall-atlas/main/passes/fullpasses.geojson)

## Regional files

The Ming-era names below are a guide to the file groupings. Historical boundaries differ from modern administrative boundaries.

| Ming-era region | Modern region | Routes | Locations |
| --- | --- | ---: | ---: |
| Liaodong | Liaoning 辽宁 | [2](direction/liaodong.geojson) | [5](passes/liaodongpasses.geojson) |
| North Zhili | Hebei 河北 | [66](direction/hebei.geojson) | [153](passes/hebeipasses.geojson) |
| North Zhili | Tianjin 天津 | [2](direction/tianjin.geojson) | [4](passes/tianjinpasses.geojson) |
| North Zhili | Beijing 北京 | [43](direction/beijing.geojson) | [98](passes/beijingpasses.geojson) |
| Shanxi | Shanxi 山西 | [49](direction/shanxi.geojson) | [118](passes/shanxipasses.geojson) |
| Shaanxi | Shaanxi 陕西 | [33](direction/shaanxi.geojson) | [36](passes/shaanxipasses.geojson) |
| Shaanxi | Ningxia 宁夏 | [39](direction/ningxia.geojson) | [41](passes/ningxiapasses.geojson) |
| Shaanxi | Gansu 甘肃 | [36](direction/gansu.geojson) | [44](passes/gansupasses.geojson) |

## Reading place names

| Chinese | Meaning | Example |
| --- | --- | --- |
| 关 / 關 (guān), 口 (kǒu) | Pass | 山海关 Shanhaiguan, “Mountain and Sea Pass” |
| 峪 (yù), 谷 (gǔ) | Valley | 慕田峪 Mutianyu |
| 岭 (lǐng) | Ridge | 八达岭 Badaling |
| 城 (chéng) | Walled settlement | 宁海城 Ninghaicheng |
| 堡 (bǎo / pù) | Fort or fortified settlement | 安定堡 Andingbao |

## Mapping notes

The route through Liaodong is approximate. Damage after the Battle of Sarhu and the fall of the Ming dynasty makes parts of the wall difficult to trace. Some sections of the Inner Wall are also uncertain, especially along the Hebei–Shanxi border.

[MIT License](LICENSE)
