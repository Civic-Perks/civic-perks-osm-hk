# Hong Kong — OpenStreetMap places and cities

The named places and the cities of **Hong Kong** (HK), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 119,075 places in 12 part(s) of this repository
- 2,755 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- 20,460 transport stops and 2,168 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **1 city**, **20 towns** and 2,734 smaller settlements, 2,755 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| 香港 Hong Kong | city | 22.2818 | 114.1583 |
| 上水 Sheung Shui | town | 22.5014 | 114.1287 |
| 元朗 Yuen Long | town | 22.4445 | 114.0260 |
| 大埔 Tai Po | town | 22.4494 | 114.1711 |
| 大澳 Tai O | town | 22.2541 | 113.8636 |
| 天水圍 Tin Shui Wai | town | 22.4599 | 114.0021 |
| 將軍澳 Tseung Kwan O | town | 22.3088 | 114.2596 |
| 屯門 Tuen Mun | town | 22.3908 | 113.9770 |
| 愉景灣 Discovery Bay | town | 22.2994 | 114.0146 |
| 昂坪 Ngong Ping | town | 22.2558 | 113.9042 |
| 東涌 Tung Chung | town | 22.2872 | 113.9404 |
| 梅窩 Mui Wo | town | 22.2645 | 114.0013 |
| 沙田 Sha Tin | town | 22.3816 | 114.1905 |
| 沙頭角 Sha Tau Kok | town | 22.5455 | 114.2216 |
| 粉嶺 Fanling | town | 22.4946 | 114.1383 |
| 荃灣 Tsuen Wan | town | 22.3717 | 114.1135 |
| 葵涌 Kwai Chung | town | 22.3610 | 114.1290 |
| 西貢 Sai Kung | town | 22.3822 | 114.2728 |
| 青衣 Tsing Yi | town | 22.3485 | 114.0972 |
| 馬灣 Ma Wan | town | 22.3521 | 114.0596 |
| 馬鞍山 Ma On Shan | town | 22.4228 | 114.2302 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
