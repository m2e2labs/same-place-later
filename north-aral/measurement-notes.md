# North Aral Sea: measurement

Made by `tools/spl_measure.py` on 2026-11-28 from the frames `tools/spl_pull.py` saved (landsat). Index: MNDWI (water), threshold 0.

## Results

| Frame | Image date | Area km² | Range km² | Cloud in area | Flags |
|---|---|---|---|---|---|
| 2000 | 2000-09-07 | **2,814.8** | 2,810 to 2,871 | 0.0% | - |
| 2001 | 2001-08-26 | **2,836.6** | 2,808 to 3,007 | 0.09% | 31% of the lake from other dates |
| 2002 | 2002-08-13 | **2,905.2** | 2,893 to 3,053 | 0.04% | 29% of the lake from other dates |
| 2003 | 2003-09-01 | **2,953.6** | 2,909 to 3,077 | 5.79% | cloud over the area; gaps in the data; 34 km² of data gaps inside the lake counted as water; 60% of the lake from other dates |
| 2004 | 2004-08-25 | **2,925.7** | 2,862 to 3,031 | 0.1% | 23% of the lake from other dates |
| 2005 | 2005-08-12 | **2,899.3** | 2,863 to 2,995 | 0.06% | 23% of the lake from other dates |
| 2006 | 2006-08-23 | **3,258.4** | 3,238 to 3,311 | 0.16% | - |
| 2007 | 2007-08-26 | **3,283.5** | 3,265 to 3,347 | 0.43% | - |
| 2008 | 2008-07-27 | **3,288.2** | 3,273 to 3,339 | 0.08% | - |
| 2009 | 2009-09-16 | **3,249.2** | 3,237 to 3,287 | 0.34% | - |
| 2010 | 2010-08-27 | **3,350.5** | 3,334 to 3,385 | 0.12% | 25% of the lake from other dates |
| 2011 | 2011-08-13 | **3,263.4** | 3,253 to 3,303 | 0.42% | 21% of the lake from other dates |
| 2012 | 2012-08-15 | **3,324.7** | 3,312 to 3,367 | 0.19% | 21% of the lake from other dates |
| 2013 | 2013-09-27 | **3,296.3** | 3,284 to 3,325 | 0.41% | - |
| 2014 | 2014-08-22 | **3,357.9** | 3,342 to 3,400 | 0.0% | 28% of the lake from other dates |
| 2015 | 2015-08-16 | **3,296.2** | 3,277 to 3,334 | 0.26% | - |
| 2016 | 2016-08-18 | **3,273.8** | 3,262 to 3,312 | 0.23% | 8% of the lake from other dates |
| 2017 | 2017-08-30 | **3,305.0** | 3,293 to 3,325 | 0.16% | 29% of the lake from other dates |
| 2018 | 2018-08-24 | **3,246.7** | 3,239 to 3,283 | 0.19% | - |
| 2019 | 2019-08-20 | **3,277.5** | 3,269 to 3,299 | 0.29% | 29% of the lake from other dates |
| 2020 | 2020-08-29 | **3,258.1** | 3,251 to 3,276 | 0.01% | - |
| 2021 | 2021-08-25 | **3,202.9** | 3,172 to 3,252 | 0.2% | 29% of the lake from other dates |
| 2022 | 2022-08-27 | **3,033.9** | 2,954 to 3,136 | 0.41% | - |
| 2023 | 2023-08-22 | **3,049.8** | 3,025 to 3,093 | 0.0% | - |
| 2024 | 2024-08-25 | **3,104.8** | 3,097 to 3,122 | 0.1% | 29% of the lake from other dates |
| 2025 | 2025-08-20 | **3,131.4** | 3,123 to 3,170 | 0.07% | 29% of the lake from other dates |
| 2026 | 2026-08-22 | **3,006.1** | 2,958 to 3,093 | 0.1% | - |

**Change 2000 to 2026:** +191 km² (+7%).

## Compared with published figures

| Year | Published km² | Source | Ours km² (range) |
|---|---|---|---|
| 2003 | 2,550 | [Wikipedia, North Aral Sea (from Kazakh/World Bank reporting)](https://en.wikipedia.org/wiki/North_Aral_Sea) | 2,954 (2,909 to 3,077) |
| 2003 | 3,200 | [JAXA satellite estimate, as cited by Wikipedia](https://en.wikipedia.org/wiki/North_Aral_Sea) | 2,954 (2,909 to 3,077) |
| 2008 | 3,300 | [Wikipedia, North Aral Sea](https://en.wikipedia.org/wiki/North_Aral_Sea) | 3,288 (3,273 to 3,339) |
| 2008 | 3,600 | [JAXA satellite estimate, as cited by Wikipedia](https://en.wikipedia.org/wiki/North_Aral_Sea) | 3,288 (3,273 to 3,339) |

## Method

Water is found with the Modified Normalised Difference Water Index (MNDWI; Xu 2006),
computed from each frame's surface-reflectance bands: MNDWI = (green - SWIR1) / (green + SWIR1).
Open water reflects green light but almost no short-wave infrared, so it scores above 0; dry land,
salt flats and vegetation score below. A pixel counts as water when MNDWI > 0.0.

Only water inside the measuring area (the dashed line on the check images) counts, and only water
bodies connected to the seed point(s) 46.45°N 61.00°E: this keeps the measured lake and drops separate
ponds and lakes nearby. Pixels flagged as cloud, cloud shadow or cirrus by the data provider's
quality band are left out, and the area of cloud touching the measured water is reported, because
it could hide part of the lake.

Area = number of water pixels x pixel area (30 m pixels, so 0.0009 km² each), on a UTM grid
(EPSG:32641), where pixel areas are true to within about 0.1%.

**Sensitivity:** the same measurement at thresholds 0.1 and -0.1 gives the range shown. A
narrow range means the shoreline is sharp; a wide one means shallow water, wet mud or salt crust
blur it, and the number should be quoted with its range.

## Sources

- **2000** (2000-09-07): LT05_L2SP_161028_20000907_02_T1 LT05_L2SP_160028_20000916_02_T2 LT05_L2SP_161028_20000806_02_T1 LT05_L2SP_161028_20000721_02_T1 LE07_L2SP_161028_20000729_02_T1 LE07_L2SP_160028_20000722_02_T1 LE07_L2SP_160027_20000722_02_T1. Measured pixels from: 2000-09-07 landsat-5 97.5%; 2000-09-16 landsat-5 2.2%; 2000-08-06 landsat-5 0.2%. Credit: Landsat imagery courtesy of NASA/USGS.
- **2001** (2001-08-26): LE07_L2SP_160028_20010826_02_T1 LE07_L2SP_160027_20010826_02_T1 LT05_L2SP_161028_20010809_02_T2 LT05_L2SP_161028_20010926_02_T1 LT05_L2SP_161028_20010724_02_T1 LE07_L2SP_161028_20010817_02_T1 LT05_L2SP_160028_20010903_02_T2. Measured pixels from: 2001-08-26 landsat-7 68.7%; 2001-08-09 landsat-5 30.4%; 2001-09-26 landsat-5 0.7%; 2001-08-17 landsat-7 0.1%; 2001-09-03 landsat-5 0.1%. Credit: Landsat imagery courtesy of NASA/USGS.
- **2002** (2002-08-13): LE07_L2SP_160028_20020813_02_T1 LE07_L2SP_160027_20020813_02_T1 LT05_L2SP_160028_20020720_02_T1 LT05_L2SP_161028_20020812_02_T1 LE07_L2SP_161028_20020804_02_T1 LE07_L2SP_161027_20020804_02_T1. Measured pixels from: 2002-08-13 landsat-7 70.9%; 2002-07-20 landsat-5 5.7%; 2002-08-12 landsat-5 23.3%. Credit: Landsat imagery courtesy of NASA/USGS.
- **2003** (2003-09-01): LE07_L2SP_160028_20030901_02_T1 LE07_L2SP_161028_20030807_02_T1 LE07_L2SP_161027_20030807_02_T1 LE07_L2SP_160028_20030715_02_T1 LE07_L2SP_160027_20030715_02_T1. Measured pixels from: 2003-09-01 landsat-7 40.3%; 2003-08-07 landsat-7 53.0%; 2003-07-15 landsat-7 5.5%. Credit: Landsat imagery courtesy of NASA/USGS.
- **2004** (2004-08-25): LE07_L2SP_161028_20040825_02_T1 LE07_L2SP_161027_20040825_02_T1 LE07_L2SP_160028_20040818_02_T1 LE07_L2SP_160027_20040818_02_T1 LE07_L2SP_160028_20040717_02_T1 LE07_L2SP_161028_20040809_02_T1 LE07_L2SP_161027_20040809_02_T1 LE07_L2SP_160028_20040903_02_T1 LE07_L2SP_160027_20040903_02_T1. Measured pixels from: 2004-08-25 landsat-7 77.3%; 2004-08-18 landsat-7 16.3%; 2004-07-17 landsat-7 0.8%; 2004-08-09 landsat-7 5.5%; 2004-09-03 landsat-7 0.1%. Credit: Landsat imagery courtesy of NASA/USGS.
- **2005** (2005-08-12): LE07_L2SP_161028_20050812_02_T1 LE07_L2SP_161027_20050812_02_T1 LE07_L2SP_160028_20050805_02_T1 LE07_L2SP_160027_20050805_02_T1 LE07_L2SP_160027_20050922_02_T1 LE07_L2SP_161028_20050828_02_T1 LE07_L2SP_161028_20050929_02_T1 LE07_L2SP_161027_20050929_02_T1 LE07_L2SP_160028_20050906_02_T1 LE07_L2SP_160027_20050906_02_T1. Measured pixels from: 2005-08-12 landsat-7 77.1%; 2005-08-05 landsat-7 15.7%; 2005-08-28 landsat-7 6.4%; 2005-09-29 landsat-7 0.6%; 2005-09-06 landsat-7 0.2%. Credit: Landsat imagery courtesy of NASA/USGS.
- **2006** (2006-08-23): LT05_L2SP_161028_20060823_02_T1 LT05_L2SP_161027_20060823_02_T1 LT05_L2SP_160028_20060901_02_T1 LT05_L2SP_160027_20060901_02_T1. Measured pixels from: 2006-08-23 landsat-5 99.7%; 2006-09-01 landsat-5 0.3%. Credit: Landsat imagery courtesy of NASA/USGS.
- **2007** (2007-08-26): LT05_L2SP_161028_20070826_02_T1 LT05_L2SP_161027_20070826_02_T1 LT05_L2SP_160028_20070904_02_T1 LT05_L2SP_160027_20070904_02_T1 LT05_L2SP_161028_20070911_02_T1 LT05_L2SP_161027_20070911_02_T1. Measured pixels from: 2007-08-26 landsat-5 99.3%; 2007-09-04 landsat-5 0.3%; 2007-09-11 landsat-5 0.4%. Credit: Landsat imagery courtesy of NASA/USGS.
- **2008** (2008-07-27): LT05_L2SP_161028_20080727_02_T1 LT05_L2SP_161027_20080727_02_T1 LT05_L2SP_160028_20080720_02_T1 LT05_L2SP_160027_20080720_02_T1. Measured pixels from: 2008-07-27 landsat-5 96.8%; 2008-07-20 landsat-5 3.2%. Credit: Landsat imagery courtesy of NASA/USGS.
- **2009** (2009-09-16): LT05_L2SP_161028_20090916_02_T1 LT05_L2SP_161027_20090916_02_T1 LT05_L2SP_160028_20090909_02_T1 LT05_L2SP_160027_20090909_02_T1 LT05_L2SP_160028_20090723_02_T1 LT05_L2SP_160027_20090723_02_T1 LT05_L2SP_160028_20090925_02_T1 LT05_L2SP_160027_20090925_02_T1. Measured pixels from: 2009-09-16 landsat-5 99.3%; 2009-09-09 landsat-5 0.1%; 2009-07-23 landsat-5 0.5%; 2009-09-25 landsat-5 0.2%. Credit: Landsat imagery courtesy of NASA/USGS.
- **2010** (2010-08-27): LT05_L2SP_160028_20100827_02_T1 LT05_L2SP_160027_20100827_02_T1 LT05_L2SP_161028_20100903_02_T1 LT05_L2SP_161027_20100903_02_T1. Measured pixels from: 2010-08-27 landsat-5 75.2%; 2010-09-03 landsat-5 24.8%. Credit: Landsat imagery courtesy of NASA/USGS.
- **2011** (2011-08-13): LE07_L2SP_161028_20110813_02_T1 LE07_L2SP_161027_20110813_02_T1 LT05_L2SP_160028_20110915_02_T1 LT05_L2SP_160027_20110915_02_T1 LE07_L2SP_160028_20110806_02_T1 LE07_L2SP_160027_20110806_02_T1 LE07_L2SP_161028_20110728_02_T1 LE07_L2SP_161027_20110728_02_T1 LE07_L2SP_160028_20110923_02_T1 LE07_L2SP_160027_20110923_02_T1 LE07_L2SP_160028_20110721_02_T1 LE07_L2SP_160027_20110721_02_T1. Measured pixels from: 2011-08-13 landsat-7 79.0%; 2011-09-15 landsat-5 19.6%; 2011-08-06 landsat-7 0.6%; 2011-07-28 landsat-7 0.4%; 2011-09-23 landsat-7 0.2%. Credit: Landsat imagery courtesy of NASA/USGS.
- **2012** (2012-08-15): LE07_L2SP_161028_20120815_02_T1 LE07_L2SP_161027_20120815_02_T1 LE07_L2SP_160028_20120723_02_T1 LE07_L2SP_160027_20120723_02_T1 LE07_L2SP_161028_20120831_02_T1 LE07_L2SP_161027_20120831_02_T1 LE07_L2SP_160028_20120925_02_T1. Measured pixels from: 2012-08-15 landsat-7 79.4%; 2012-07-23 landsat-7 16.2%; 2012-08-31 landsat-7 2.5%; 2012-09-25 landsat-7 1.9%. Credit: Landsat imagery courtesy of NASA/USGS.
- **2013** (2013-09-27): LC08_L2SP_161028_20130927_02_T1 LC08_L2SP_161027_20130927_02_T1 LC08_L2SP_160028_20130819_02_T1 LC08_L2SP_160027_20130819_02_T1 LC08_L2SP_160028_20130803_02_T1 LC08_L2SP_160027_20130803_02_T1. Measured pixels from: 2013-09-27 landsat-8 96.6%; 2013-08-19 landsat-8 2.3%; 2013-08-03 landsat-8 1.1%. Credit: Landsat imagery courtesy of NASA/USGS.
- **2014** (2014-08-22): LC08_L2SP_160028_20140822_02_T1 LC08_L2SP_160027_20140822_02_T1 LC08_L2SP_161028_20140829_02_T1 LC08_L2SP_161027_20140829_02_T1. Measured pixels from: 2014-08-22 landsat-8 72.4%; 2014-08-29 landsat-8 27.6%. Credit: Landsat imagery courtesy of NASA/USGS.
- **2015** (2015-08-16): LC08_L2SP_161028_20150816_02_T1 LC08_L2SP_161027_20150816_02_T1 LC08_L2SP_160028_20150910_02_T1 LC08_L2SP_160027_20150910_02_T1. Measured pixels from: 2015-08-16 landsat-8 99.0%; 2015-09-10 landsat-8 1.0%. Credit: Landsat imagery courtesy of NASA/USGS.
- **2016** (2016-08-18): LC08_L2SP_161028_20160818_02_T1 LC08_L2SP_161027_20160818_02_T1 LC08_L2SP_160028_20160811_02_T1 LC08_L2SP_160027_20160811_02_T1 LC08_L2SP_161028_20160802_02_T1 LC08_L2SP_161027_20160802_02_T1. Measured pixels from: 2016-08-18 landsat-8 92.2%; 2016-08-11 landsat-8 3.8%; 2016-08-02 landsat-8 4.0%. Credit: Landsat imagery courtesy of NASA/USGS.
- **2017** (2017-08-30): LC08_L2SP_160028_20170830_02_T1 LC08_L2SP_160027_20170830_02_T1 LC08_L2SP_161028_20170906_02_T1 LC08_L2SP_161027_20170906_02_T1. Measured pixels from: 2017-08-30 landsat-8 70.9%; 2017-09-06 landsat-8 29.1%. Credit: Landsat imagery courtesy of NASA/USGS.
- **2018** (2018-08-24): LC08_L2SP_161028_20180824_02_T1 LC08_L2SP_161027_20180824_02_T1 LC08_L2SP_160028_20180817_02_T1 LC08_L2SP_160027_20180817_02_T1. Measured pixels from: 2018-08-24 landsat-8 97.4%; 2018-08-17 landsat-8 2.6%. Credit: Landsat imagery courtesy of NASA/USGS.
- **2019** (2019-08-20): LC08_L2SP_160028_20190820_02_T1 LC08_L2SP_160027_20190820_02_T1 LC08_L2SP_161028_20190827_02_T1 LC08_L2SP_161027_20190827_02_T1. Measured pixels from: 2019-08-20 landsat-8 70.8%; 2019-08-27 landsat-8 29.2%. Credit: Landsat imagery courtesy of NASA/USGS.
- **2020** (2020-08-29): LC08_L2SP_161028_20200829_02_T1 LC08_L2SP_161027_20200829_02_T1 LC08_L2SP_160028_20200806_02_T1 LC08_L2SP_160027_20200806_02_T1. Measured pixels from: 2020-08-29 landsat-8 98.8%; 2020-08-06 landsat-8 1.2%. Credit: Landsat imagery courtesy of NASA/USGS.
- **2021** (2021-08-25): LC08_L2SP_160028_20210825_02_T1 LC08_L2SP_160027_20210825_02_T1 LC08_L2SP_161028_20210901_02_T1 LC08_L2SP_161027_20210901_02_T1. Measured pixels from: 2021-08-25 landsat-8 71.1%; 2021-09-01 landsat-8 28.9%. Credit: Landsat imagery courtesy of NASA/USGS.
- **2022** (2022-08-27): LC09_L2SP_161028_20220827_02_T1 LC08_L2SP_160028_20220828_02_T1 LC08_L2SP_160027_20220828_02_T1 LC08_L2SP_161027_20220904_02_T1. Measured pixels from: 2022-08-27 landsat-9 99.4%; 2022-08-28 landsat-8 0.3%; 2022-09-04 landsat-8 0.4%. Credit: Landsat imagery courtesy of NASA/USGS.
- **2023** (2023-08-22): LC08_L2SP_161028_20230822_02_T1 LC08_L2SP_161027_20230822_02_T1 LC09_L2SP_160028_20230823_02_T1 LC09_L2SP_160027_20230823_02_T1 LC09_L2SP_161028_20230814_02_T1 LC09_L2SP_161027_20230814_02_T1 LC09_L2SP_161028_20230915_02_T1 LC09_L2SP_161027_20230915_02_T1 LC09_L2SP_161028_20230729_02_T1 LC09_L2SP_161027_20230729_02_T1 LC08_L2SP_160028_20230916_02_T1 LC08_L2SP_160027_20230916_02_T1. Measured pixels from: 2023-08-22 landsat-8 99.7%; 2023-08-23 landsat-9 0.3%. Credit: Landsat imagery courtesy of NASA/USGS.
- **2024** (2024-08-25): LC09_L2SP_160028_20240825_02_T1 LC09_L2SP_160027_20240825_02_T1 LC08_L2SP_161028_20240909_02_T1 LC08_L2SP_161027_20240909_02_T1 LC08_L2SP_160028_20240902_02_T1 LC08_L2SP_160027_20240902_02_T1 LC09_L2SP_160028_20240910_02_T1 LC09_L2SP_160027_20240910_02_T1 LC09_L2SP_161028_20240731_02_T1 LC09_L2SP_161027_20240731_02_T1. Measured pixels from: 2024-08-25 landsat-9 70.7%; 2024-09-09 landsat-8 27.6%; 2024-09-02 landsat-8 0.1%; 2024-07-31 landsat-9 1.6%. Credit: Landsat imagery courtesy of NASA/USGS.
- **2025** (2025-08-20): LC08_L2SP_160028_20250820_02_T1 LC08_L2SP_160027_20250820_02_T1 LC09_L2SP_161028_20250819_02_T1 LC09_L2SP_161027_20250819_02_T1. Measured pixels from: 2025-08-20 landsat-8 70.6%; 2025-08-19 landsat-9 29.4%. Credit: Landsat imagery courtesy of NASA/USGS.
- **2026** (2026-08-22): LC09_L2SP_161028_20260822_02_T1 LC09_L2SP_161027_20260822_02_T1 LC09_L2SP_160028_20260831_02_T1 LC09_L2SP_160027_20260831_02_T1. Measured pixels from: 2026-08-22 landsat-9 99.9%; 2026-08-31 landsat-9 0.1%. Credit: Landsat imagery courtesy of NASA/USGS.

## Checks before this goes on screen

- [ ] Look at every check image: the orange outline should follow the shoreline, with no cloud, shadow or salt flat counted as water.
- [ ] Compare with a published figure for the same years (cite it here), and explain any gap.
- [ ] Quote flagged frames only with their range, or leave them out.

## Notes from the place file

The Kok-Aral dam was finished in August 2005. Late-summer frames only, so seasons match. Excluded LE07_L2SP_161027_20000729: a coloured streak across the scene that its quality flags miss (found 28 Nov 2026). Short angle (chosen 28 Nov 2026): 'Rise and slide back', before the dam / peak / now = 2002, 2014, 2026. 2002 stands in for 2005 (2,905 vs 2,899 km2) because the 2003-2005 frames are Landsat 7 SLC-off and the stripes show on the water. AOI widened at the north-east corner to 61.60E on 28 Nov 2026: the old edge (61.44E) cut off the tip of Saryshyganak bay, 43 km2 of connected water in 2014 (reaching 61.54E).
