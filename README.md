# Mozambique — OpenStreetMap places and cities

The named places and the cities of **Mozambique** (MZ), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 31,173 places in 3 part(s) of this repository
- 2,644 cities, towns, villages and hamlets in 1 file(s) under `cities/`
- 4,698 transport stops and 349 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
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
| Chibuto | town | -24.6886 | 33.5313 |
| Chiconono | town | -12.9407 | 35.7404 |
| Chicoque | town | -23.8216 | 35.3470 |
| Chicorôa | town | -24.5098 | 34.9690 |
| Chicualacuala | town | -22.0796 | 31.6798 |
| Chicumbane | town | -24.9810 | 33.5494 |
| Chicó | town | -19.0142 | 32.9683 |
| Chidenguele | town | -24.9087 | 34.1902 |
| Chidona | town | -25.1263 | 32.8028 |
| Chifunde | town | -14.7720 | 32.8345 |
| Chigubo | town | -22.8333 | 33.5162 |
| Chimbonila | town | -13.3325 | 35.4212 |
| Chimuara | town | -17.7826 | 35.4031 |
| Chinde | town | -18.5831 | 36.4616 |
| Chiponde | town | -12.0901 | 34.7424 |
| Chipyela | town | -12.0684 | 34.7358 |
| Chirara | town | -19.0122 | 32.8678 |
| Chire | town | -16.6853 | 35.3442 |
| Chissamuine | town | -24.9502 | 33.9129 |
| Chissibuca | town | -24.7221 | 34.4468 |
| Chissiduana | town | -20.4789 | 33.9017 |
| Chitima | town | -15.7411 | 32.7673 |
| Chitundo | town | -18.8446 | 33.2707 |
| Chongoene | town | -25.0336 | 33.7662 |
| Chotombo | town | -14.7992 | 31.7512 |
| Chókwè | town | -24.5249 | 33.0037 |
| Corrane | town | -15.4734 | 39.6155 |
| Cuamba | town | -14.7980 | 36.5399 |
| Cumbana | town | -24.1335 | 35.2423 |
| Cunzulene | town | -24.9977 | 33.8132 |
| Dacata | town | -20.2542 | 32.9039 |
| Dachudua | town | -16.1681 | 35.4546 |
| Diaca | town | -11.5367 | 39.9339 |
| Divinhe | town | -20.7012 | 34.7953 |
| Doa | town | -16.6442 | 34.6857 |
| Domasse | town | -22.4885 | 32.6127 |
| Dombé | town | -19.9748 | 33.3946 |
| Domue | town | -14.5285 | 34.0854 |
| Dondo | town | -19.6165 | 34.7435 |
| Elija | town | -25.0331 | 33.7281 |
| Errego (Ile) | town | -16.0362 | 37.1705 |
| Espungabera | town | -20.4482 | 32.7744 |
| Farraça | town | -21.9836 | 35.0562 |
| Fingoé | town | -15.1611 | 31.8856 |
| Funhalouro | town | -23.0904 | 34.3860 |
| Furancungo | town | -14.9048 | 33.6127 |
| Garuso | town | -18.9764 | 33.1725 |
| Gilé | town | -16.1461 | 38.3701 |
| Goba | town | -26.1982 | 32.1374 |
| Gogoi | town | -20.3187 | 32.9969 |
| Gondola | town | -19.0805 | 33.6397 |
| Gorongosa | town | -18.6792 | 34.0728 |
| Guara-Guara | town | -19.8640 | 34.4667 |
| Guiducua | town | -23.4191 | 35.4414 |
| Guijá | town | -24.1130 | 32.5573 |
| Guludo | town | -12.1292 | 40.4781 |
| Guro | town | -17.4212 | 33.3526 |
| Gurúè | town | -15.4651 | 36.9875 |
| Gêba | town | -14.3243 | 40.6223 |
| Homoíne | town | -23.8817 | 35.1516 |
| Hucula | town | -13.8315 | 39.1263 |
| Iapala | town | -15.0269 | 38.0455 |
| Iapala | town | -15.0233 | 38.0475 |
| Ibo | town | -12.3416 | 40.5864 |
| Ilha de Mocambique | town | -15.0394 | 40.7317 |
| Imala | town | -14.5777 | 39.5753 |
| Impire | town | -13.1472 | 40.2328 |
| Inchúri | town | -13.0458 | 38.8279 |
| Incoluane | town | -25.0639 | 32.9209 |
| Ingoane | town | -11.9215 | 40.4811 |
| Inhaminga | town | -18.4152 | 35.0236 |
| Inhamizua | town | -19.7259 | 34.8183 |
| Inhanombe | town | -24.4390 | 35.0751 |
| Inharrime | town | -24.4729 | 35.0218 |
| Inhassoro | town | -21.5353 | 35.2042 |
| Insaca (Mecanhelas) | town | -15.1869 | 35.8779 |
| Jamo | town | -22.1835 | 35.0560 |
| Kambulatsisi | town | -15.9780 | 34.1930 |
| Katapua | town | -13.3970 | 39.4324 |
| Lalaua | town | -14.3910 | 38.2679 |
| Licuare | town | -17.5779 | 36.7072 |
| Lindela | town | -24.0909 | 35.2687 |
| Lioma | town | -15.1716 | 36.8049 |
| Litingina | town | -11.2290 | 39.6326 |
| Litunde | town | -13.3109 | 35.7475 |
| Liupo | town | -15.6061 | 39.9432 |
| Liupo | town | -15.6035 | 39.9431 |
| Lomahasha | town | -25.9901 | 31.9965 |
| Lugela | town | -16.4258 | 36.7522 |
| Lumbo | town | -15.0193 | 40.6676 |
| Lumbo | town | -15.0183 | 40.6654 |
| Lurio | town | -14.7921 | 36.8488 |
| Mabalane | town | -23.8463 | 32.6232 |
| Mabore | town | -17.6710 | 35.7167 |
| Mabote | town | -22.0406 | 34.1309 |
| Macauzo | town | -22.0619 | 35.1497 |
| Machacane | town | -23.1285 | 35.2251 |
| Machanga | town | -20.9742 | 35.0047 |
| Machipanda | town | -18.9921 | 32.7325 |
| Machoca (Tepere) | town | -13.9592 | 38.8079 |
| Machomane | town | -13.3022 | 35.5437 |
| Macia | town | -25.0298 | 33.0942 |
| Macombi | town | -22.7787 | 35.2073 |
| Macossa | town | -17.8985 | 33.9365 |
| Maculuge | town | -21.0801 | 34.4519 |
| Macuse | town | -17.7097 | 37.1912 |
| Mafambisse | town | -19.5460 | 34.6326 |
| Magagade | town | -17.6240 | 35.1249 |
| Magude | town | -25.0308 | 32.6505 |
| Magul | town | -25.0569 | 33.0143 |
| Mahongage | town | -23.9575 | 35.2907 |
| Malanga (Majune) | town | -13.4710 | 36.1355 |
| Malema | town | -14.9501 | 37.4155 |
| Malongane | town | -26.7911 | 32.8854 |
| malongane | town | -26.7911 | 32.8854 |
| Maluera | town | -14.5747 | 31.7402 |
| Malulu | town | -12.9454 | 35.4253 |
| Mamude | town | -12.3696 | 40.1592 |
| Mandimba | town | -14.3548 | 35.6515 |
| Mandié | town | -16.4508 | 33.5255 |
| Manga | town | -19.7689 | 34.8782 |
| Maniamba | town | -12.7582 | 34.9806 |
| Manilha | town | -11.4124 | 40.2005 |
| Manjacaze | town | -24.7091 | 33.8839 |
| Manje | town | -15.3827 | 33.2075 |
| Mapai | town | -22.7328 | 32.0586 |
| Mapelane | town | -25.5486 | 32.6850 |
| Mapulanguene | town | -24.4917 | 32.0836 |
| Maputumane | town | -24.2965 | 35.1781 |
| Mareria | town | -12.4426 | 40.0093 |
| Maringué | town | -17.9575 | 34.3900 |
| Marracuene | town | -25.7400 | 32.6763 |
| Marromeu | town | -18.2917 | 35.9402 |
| Marrupa | town | -13.1941 | 37.4999 |
| Masamba | town | -15.3980 | 33.6329 |
| Massambala | town | -13.0508 | 35.2859 |
| Massangulo | town | -13.9224 | 35.4252 |
| Massinga | town | -23.3297 | 35.3805 |
| Massingir | town | -23.9214 | 32.1610 |
| Massitele | town | -22.0261 | 35.0037 |
| Matola-Rio | town | -25.9589 | 32.4145 |
| Mavago | town | -12.5662 | 36.2636 |
| Mavodze | town | -23.8080 | 32.0408 |
| Mavululane | town | -24.7870 | 34.3234 |
| Mazungo | town | -20.5762 | 34.0230 |
| Mbau | town | -11.6270 | 40.1773 |
| Meconta | town | -14.9743 | 38.8231 |
| Mecubúri | town | -14.6564 | 38.8874 |
| Mecula | town | -12.1167 | 37.6675 |
| Mecúfi | town | -13.2895 | 40.5553 |
| Meloco | town | -13.4745 | 39.1730 |
| Meluco | town | -12.5436 | 39.6421 |
| Memba | town | -14.1870 | 40.5310 |
| Mesa | town | -14.6845 | 40.6535 |
| Messica | town | -18.9915 | 33.0819 |
| Metangula | town | -12.6961 | 34.8183 |
| Metarica | town | -14.3281 | 36.7955 |
| Metico | town | -14.9374 | 31.4836 |
| Metochéria | town | -14.8945 | 40.1269 |
| Metoro | town | -13.1042 | 39.8726 |
| Metuchira | town | -19.1747 | 34.2090 |
| Metuge | town | -12.9707 | 40.3877 |
| Miangalewa | town | -11.8321 | 40.0929 |
| Mienguleia | town | -11.8328 | 40.0970 |
| Mieze | town | -13.1060 | 40.4544 |
| Miguel | town | -19.6003 | 33.9534 |
| Milange | town | -16.0972 | 35.7710 |
| Moamba | town | -25.6012 | 32.2449 |
| Moatize | town | -16.1178 | 33.7288 |
| Mocuba | town | -16.8392 | 36.9856 |
| Mocubela | town | -16.9003 | 37.8386 |
| Mogincual | town | -15.5659 | 40.4134 |
| Molumbo | town | -15.4877 | 36.2711 |
| Moma | town | -16.7628 | 39.2217 |
| Monapo | town | -14.9155 | 40.2972 |
| Mopeia | town | -17.9768 | 35.7126 |
| Morire | town | -16.7638 | 35.4539 |
| Morrumbala | town | -17.3286 | 35.5844 |
| Morrumbene | town | -23.6583 | 35.3432 |
| Mpeme | town | -11.5969 | 39.6778 |
| Muaguide | town | -12.4579 | 40.0287 |
| Mualadzi | town | -14.1640 | 32.9850 |
| Muane | town | -24.5909 | 34.9249 |
| Muanza | town | -18.9069 | 34.7889 |
| Muaria | town | -13.2879 | 40.5397 |
| Muatide | town | -11.7607 | 39.8045 |
| Muatua | town | -15.7245 | 39.6944 |
| Muave | town | -20.9115 | 34.4229 |
| Mucojo | town | -12.0685 | 40.4774 |
| Mucumbura | town | -16.1869 | 31.7011 |
| Muecate | town | -14.8983 | 39.6315 |
| Mueda | town | -11.6634 | 39.5563 |
| Muembe | town | -13.0904 | 35.6411 |
| Muende | town | -14.4019 | 32.9929 |
| Muepane | town | -13.0706 | 40.4110 |
| Mugeba | town | -16.5444 | 37.1745 |
| Muiane | town | -15.7296 | 38.2711 |
| Mulevala | town | -16.4349 | 37.5825 |
| Mulomba | town | -14.8925 | 34.3186 |
| Mungari | town | -17.1682 | 33.5502 |
| Murraca | town | -17.7104 | 35.2414 |
| Murrebe | town | -13.1415 | 40.5521 |
| Murrupula | town | -15.4682 | 38.6821 |
| Mutarara | town | -17.4540 | 35.0792 |
| Mute | town | -10.9649 | 40.3555 |
| Mutua | town | -19.4992 | 34.5965 |
| Mutuali | town | -14.8400 | 37.0042 |
| Muxungue | town | -20.3887 | 33.9386 |
| Muze | town | -15.0083 | 31.2396 |
| Màgoé | town | -15.8081 | 31.7500 |
| Máua | town | -13.8713 | 37.1595 |
| N'gapa | town | -11.3063 | 39.3097 |
| Nacala-a-Velha | town | -14.5481 | 40.6255 |
| Nacarôa | town | -14.3771 | 39.9059 |
| Nagulué | town | -11.9835 | 40.4469 |
| Namacande | town | -11.7758 | 39.8952 |
| Namacurra | town | -17.4964 | 37.0278 |
| Namahaca | town | -13.0607 | 39.1964 |
| Namaita | town | -15.2875 | 39.0121 |
| Namapa | town | -13.7174 | 39.8185 |
| Namaponda | town | -15.8994 | 39.8656 |
| Namarrói | town | -15.9558 | 36.8667 |
| Namaua | town | -11.5762 | 39.7242 |
| Namecuna | town | -14.9302 | 37.6451 |
| Namerrogolo | town | -16.7313 | 37.0531 |
| Nametil | town | -15.7198 | 39.3444 |
| Namialo | town | -14.9231 | 39.9881 |
| Namina | town | -14.9397 | 38.6932 |
| Nampuecha | town | -14.0168 | 40.3465 |
| Namuno | town | -13.6203 | 38.8136 |
| Nangade | town | -11.0638 | 39.6709 |
| Nanili | town | -11.5703 | 39.8398 |
| Napuda | town | -12.7507 | 40.4011 |
| Natuco | town | -13.4182 | 40.5230 |
| Negururo | town | -15.0443 | 38.3340 |
| Nguia | town | -12.4821 | 40.0757 |
| Nguida | town | -12.1428 | 39.9731 |
| Nhabuto | town | -20.5762 | 34.0225 |
| Nhacoongo | town | -24.6793 | 34.5785 |
| Nhamassonge | town | -16.7915 | 33.5420 |
| Nhamatanda | town | -19.2703 | 34.2083 |
| Nhamedula | town | -17.0494 | 34.8192 |
| Nhanguile | town | -23.9799 | 35.2845 |
| Nharugue | town | -17.6746 | 35.1841 |
| Nicoadala | town | -17.5974 | 36.8147 |
| Nido | town | -11.5699 | 39.8370 |
| Nkatha | town | -14.0909 | 33.0930 |
| Nova Mambone | town | -20.9870 | 35.0209 |
| Nova Vanduzi | town | -18.9564 | 33.2641 |
| Ntamba | town | -11.4281 | 39.7339 |
| Ntengo-Wa-Mbalane | town | -14.8506 | 34.5261 |
| Nyamapanda | town | -16.9644 | 32.8528 |
| Olumbe | town | -10.9902 | 40.4776 |
| Palma Sede | town | -10.7742 | 40.4624 |
| Palmeira | town | -25.2615 | 32.8698 |
| Pande | town | -21.3697 | 34.8642 |
| Pangane | town | -12.0000 | 40.5363 |
| Pebane | town | -17.2656 | 38.1419 |
| Pessene | town | -14.9578 | 39.7949 |
| Pomene | town | -22.9268 | 35.5952 |
| Ponta do Ouro | town | -26.8405 | 32.8830 |
| Pundanhar | town | -10.8940 | 40.0579 |
| Quatine | town | -20.9465 | 34.4794 |
| Quinga | town | -15.8264 | 40.2251 |
| Quissanga | town | -12.4342 | 40.4837 |
| Quissico | town | -24.7171 | 34.7423 |
| Quixaxe | town | -15.2878 | 40.1151 |
| Quixaxe | town | -15.2874 | 40.1157 |
| Rapale | town | -15.0148 | 39.1339 |
| Ressano Garcia | town | -25.4420 | 31.9913 |
| Riane | town | -15.0039 | 37.7625 |
| Ribáuè | town | -14.9428 | 38.3226 |
| Rope | town | -15.0862 | 39.4641 |
| Ruace | town | -15.1963 | 36.7011 |
| Rôgia | town | -14.8824 | 40.3268 |
| Sabie | town | -25.3218 | 32.2536 |
| Sanfar | town | -14.7179 | 40.5366 |
| Semouque | town | -16.7029 | 37.0636 |
| Sena | town | -17.4454 | 35.0292 |
| Sicura | town | -13.1205 | 40.5438 |
| Siluvo | town | -19.2438 | 34.0291 |
| Simbe | town | -16.2594 | 35.7242 |
| Simôgo | town | -17.5330 | 36.3718 |
| Sitila | town | -23.1656 | 35.0585 |
| Songo | town | -15.5951 | 32.7750 |
| Sunate | town | -13.1026 | 39.9770 |
| Sussundenga | town | -19.4132 | 33.2929 |
| Tacuane | town | -16.3663 | 36.5193 |
| Tambara | town | -16.7212 | 34.2540 |
| Taninga | town | -25.1701 | 32.8452 |
| Tica | town | -19.4026 | 34.4350 |
| Tsangano | town | -15.1425 | 34.5631 |
| Tsangano | town | -14.7752 | 34.5680 |
| Uachave | town | -17.8467 | 36.9194 |
| Ulongué | town | -14.7093 | 34.3619 |
| Vila Franca do Save | town | -21.1430 | 34.5672 |
| Vilanculos | town | -21.9990 | 35.3205 |
| Vilankulo | town | -21.9978 | 35.3169 |
| Vuende | town | -15.0308 | 33.3950 |
| Vulalo | town | -16.2203 | 35.6228 |
| Xai-Xai | town | -25.0658 | 33.6893 |
| Ximana | town | -19.3584 | 33.9500 |
| Xinavane | town | -25.0537 | 32.7885 |
| Zambué | town | -15.1210 | 30.8005 |
| Zandamela | town | -24.7468 | 34.6161 |
| Ziamechia | town | -20.5757 | 34.0228 |
| Zinvari | town | -19.2586 | 33.7675 |
| Zitundo | town | -26.7513 | 32.8243 |
| Zumbo | town | -15.6161 | 30.4450 |
| Zóbue | town | -15.5897 | 34.4393 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
