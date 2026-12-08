# Mozambique — OpenStreetMap places and cities

The named places and the cities of **Mozambique** (MZ), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 31,164 places in 3 part(s) of this repository
- 2,644 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **23 cities**, **347 towns** and 2,274 smaller settlements, 2,644 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Beira | city | -19.8341 | 34.8358 |
| Chimoio | city | -19.1438 | 33.4780 |
| Chiúre | city | -13.3827 | 39.7885 |
| Inchope | city | -19.2073 | 33.9329 |
| Inhambane | city | -23.8660 | 35.3844 |
| Jangamo | city | -24.1142 | 35.3158 |
| Lichinga | city | -13.2999 | 35.2459 |
| Macomia | city | -12.2295 | 40.1452 |
| Manica | city | -18.9367 | 32.8760 |
| Maputo | city | -25.9662 | 32.5675 |
| Matola | city | -25.9669 | 32.4670 |
| Maxixe | city | -23.8616 | 35.3489 |
| Mocímboa da Praia | city | -11.3439 | 40.3577 |
| Montepuez | city | -13.1253 | 39.0017 |
| Nacala | city | -14.5583 | 40.6864 |
| Nampula | city | -15.1194 | 39.2616 |
| Nipepe | city | -14.0301 | 37.8547 |
| Palma | city | -10.7758 | 40.4673 |
| Pemba | city | -12.9736 | 40.5215 |
| Praia de Bilene | city | -25.2796 | 33.2458 |
| Quelimane | city | -17.8775 | 36.8902 |
| Tete | city | -16.1604 | 33.5872 |
| Xai-Xai | city | -25.0445 | 33.6407 |
| Ajabo | town | -13.3500 | 35.8948 |
| Aldeia Chuchamano | town | -16.9651 | 32.8691 |
| Alto Ligonha | town | -15.5112 | 38.2585 |
| Alto Molócue | town | -15.6325 | 37.6846 |
| Alua | town | -13.9213 | 39.9117 |
| Amatongas | town | -19.1007 | 33.7721 |
| Ambanhe | town | -20.3603 | 34.6334 |
| Ancuabe | town | -12.9631 | 39.8609 |
| Angoche | town | -16.2293 | 39.9081 |
| Bachite | town | -25.5961 | 32.6105 |
| Balama | town | -13.3475 | 38.5747 |
| Bela Vista | town | -26.3447 | 32.6714 |
| Belém | town | -14.1284 | 35.9433 |
| Bene | town | -15.0903 | 32.9242 |
| Bilibiza | town | -12.5648 | 40.2792 |
| Bivar | town | -17.6450 | 35.7736 |
| Boane | town | -26.0435 | 32.3274 |
| Búzi | town | -19.8839 | 34.5969 |
| Cabo Primeiro | town | -23.5567 | 35.3324 |
| Cafumpe | town | -19.1051 | 33.5684 |
| Caia | town | -17.8277 | 35.3406 |
| Camacho | town | -22.0541 | 35.2114 |
| Camele | town | -23.3258 | 35.3298 |
| Campapa | town | -15.0404 | 31.8056 |
| Canhaúfe | town | -19.0808 | 33.1994 |
| Carapira | town | -14.9136 | 40.2227 |
| Carinde | town | -15.6180 | 30.5772 |
| Cassacatiza | town | -14.3833 | 32.3676 |
| Catandica | town | -18.0527 | 33.1760 |
| Cataxa | town | -15.9686 | 33.1325 |
| Cateme | town | -16.0899 | 33.9731 |
| Cava | town | -14.1748 | 40.2680 |
| Cazuzu | town | -15.3401 | 38.8974 |
| Changara | town | -16.8251 | 33.2738 |
| Chemba | town | -17.1613 | 34.8901 |
| Chessungalane | town | -20.9724 | 34.5474 |
| Chibabava | town | -20.2930 | 33.6517 |

The other 310 towns are in the same files, in name order within their part.

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
