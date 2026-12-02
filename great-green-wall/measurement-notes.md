# Great Green Wall, Ferlo, Senegal: parcel versus surroundings (landsat)

**Method.** Greenness is NDVI = (NIR - red) / (NIR + red) from each frame's surface-reflectance bands. The parcel is the measuring outline (6.81 km²); the ring is the land from 150 m to 1000 m outside its edge (12.6 km²), in the same frame on the same day, so rain and season affect both alike. gap % = (parcel mean - ring mean) / ring mean x 100. Only clear pixels count; a year is left out when under 80% of the parcel or the ring is clear. A gap near zero means the parcel can't be told apart from its surroundings at 30 m.

| Year | Date | Satellite | NDVI parcel | NDVI ring | Gap % | Clear % (parcel / ring) | Note |
|---|---|---|---|---|---|---|---|
| 2000 | 2000-09-12 | landsat-7 | 0.204 | 0.206 | -0.7 | 100.0 / 100.0 |  |
| 2001 | 2001-10-01 | landsat-7 | 0.235 | 0.233 | 0.9 | 88.3 / 99.9 |  |
| 2002 | 2002-10-04 | landsat-7 | 0.322 | 0.29 | 11.1 | 100.0 / 100.0 |  |
| 2003 | 2003-10-14 | landsat-7 |  |  |  | 62.3 / 73.9 | too cloudy |
| 2005 | 2005-10-03 | landsat-7 |  |  |  | 68.2 / 58.0 | too cloudy |
| 2006 | 2006-10-06 | landsat-7 | 0.35 | 0.312 | 12.1 | 99.1 / 99.4 |  |
| 2007 | 2007-09-15 | landsat-5 |  |  |  | 0.0 / 0.0 | too cloudy |
| 2008 | 2008-10-11 | landsat-7 |  |  |  | 61.5 / 64.0 | too cloudy |
| 2009 | 2009-09-29 | landsat-5 | 0.393 | 0.353 | 11.6 | 100.0 / 100.0 |  |
| 2011 | 2011-10-12 | landsat-5 | 0.432 | 0.509 | -15.1 | 88.1 / 100.0 |  |
| 2012 | 2012-09-13 | landsat-7 |  |  |  | 78.2 / 75.3 | too cloudy |
| 2013 | 2013-10-10 | landsat-8 | 0.242 | 0.239 | 1.4 | 100.0 / 100.0 |  |
| 2014 | 2014-09-11 | landsat-8 | 0.242 | 0.223 | 8.6 | 100.0 / 100.0 |  |
| 2015 | 2015-10-16 | landsat-8 | 0.351 | 0.35 | 0.1 | 100.0 / 100.0 |  |
| 2016 | 2016-10-02 | landsat-8 | 0.337 | 0.32 | 5.1 | 100.0 / 100.0 |  |
| 2017 | 2017-09-19 | landsat-8 | 0.404 | 0.375 | 7.8 | 100.0 / 100.0 |  |
| 2018 | 2018-10-15 | landsat-8 | 0.402 | 0.374 | 7.5 | 100.0 / 100.0 |  |
| 2019 | 2019-10-18 | landsat-8 | 0.371 | 0.357 | 4.0 | 100.0 / 100.0 |  |
| 2020 | 2020-10-04 | landsat-8 | 0.642 | 0.622 | 3.2 | 100.0 / 98.5 |  |
| 2021 | 2021-09-30 | landsat-8 | 0.423 | 0.427 | -1.0 | 100.0 / 100.0 |  |
| 2022 | 2022-10-19 | landsat-8 | 0.415 | 0.394 | 5.2 | 100.0 / 100.0 |  |
| 2023 | 2023-09-20 | landsat-8 | 0.372 | 0.397 | -6.3 | 100.0 / 100.0 |  |
| 2024 | 2024-10-08 | landsat-8 | 0.361 | 0.366 | -1.4 | 100.0 / 100.0 |  |
| 2025 | 2025-09-17 | landsat-9 | 0.614 | 0.6 | 2.3 | 100.0 / 100.0 |  |
| 2026 | 2026-09-12 | landsat-8 | 0.433 | 0.433 | 0.1 | 100.0 / 100.0 |  |

Landsat imagery courtesy of NASA/USGS. Scenes and passes per frame: see sources.csv in the data folder.
