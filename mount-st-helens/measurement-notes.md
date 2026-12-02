# Mount St. Helens: measurement

Made by `tools/spl_measure.py` on 2026-11-29 from the frames `tools/spl_pull.py` saved (landsat). Index: NDVI (vegetation), threshold 0.3.

## Results

| Frame | Image date | Area km² | Range km² | Cloud in area | Flags |
|---|---|---|---|---|---|
| 1984 | 1984-07-19 | **50.1** | 27 to 90 | 3.99% | cloud over the area; 5% of the lake from other dates |
| 1985 | 1985-08-16 | **44.5** | 22 to 82 | 8.16% | cloud over the area; 100% of the lake from other dates |
| 1986 | 1986-08-26 | **65.2** | 34 to 106 | 0.42% | - |
| 1987 | 1987-08-29 | **77.6** | 42 to 122 | 0.88% | - |
| 1988 | 1988-08-31 | **89.9** | 56 to 128 | 2.09% | cloud over the area |
| 1989 | 1989-09-03 | **115.6** | 84 to 151 | 0.36% | - |
| 1990 | 1990-07-20 | **105.0** | 72 to 139 | 1.21% | - |
| 1991 | 1991-09-09 | **121.1** | 85 to 159 | 1.31% | - |
| 1992 | 1992-08-10 | **125.0** | 81 to 169 | 1.18% | - |
| 1993 | 1993-08-29 | **143.3** | 107 to 182 | 2.47% | cloud over the area |
| 1994 | 1994-07-31 | **140.9** | 106 to 179 | 1.36% | - |
| 1995 | 1995-09-13 | **147.3** | 109 to 189 | 2.82% | cloud over the area; 82% of the lake from other dates |
| 1996 | 1996-08-21 | **167.7** | 132 to 205 | 2.7% | cloud over the area |
| 1997 | 1997-07-23 | **156.8** | 125 to 187 | 4.14% | cloud over the area |
| 1998 | 1998-08-27 | **163.0** | 126 to 200 | 1.51% | - |
| 1999 | 1999-08-22 | **169.8** | 139 to 198 | 3.87% | cloud over the area |
| 2000 | 2000-08-16 | **168.4** | 134 to 202 | 2.21% | cloud over the area |
| 2001 | 2001-08-12 | **183.5** | 153 to 212 | 1.16% | 100% of the lake from other dates |
| 2002 | 2002-08-14 | **180.5** | 150 to 208 | 3.0% | cloud over the area |
| 2003 | 2003-08-25 | **174.2** | 138 to 209 | 2.8% | cloud over the area |
| 2004 | 2004-08-11 | **188.3** | 153 to 222 | 2.37% | cloud over the area |
| 2005 | 2005-08-14 | **197.3** | 166 to 223 | 2.87% | cloud over the area |
| 2006 | 2006-07-16 | **199.3** | 171 to 225 | 2.89% | cloud over the area |
| 2007 | 2007-08-13 | **198.0** | 169 to 228 | 1.33% | 100% of the lake from other dates |
| 2008 | 2008-09-07 | **203.1** | 175 to 230 | 0.17% | - |
| 2009 | 2009-08-18 | **208.2** | 182 to 238 | 2.84% | cloud over the area; 100% of the lake from other dates |
| 2010 | 2010-08-12 | **198.1** | 169 to 227 | 3.43% | cloud over the area |
| 2011 | 2011-08-24 | **192.2** | 165 to 216 | 10.01% | cloud over the area; 100% of the lake from other dates |
| 2012 | 2012-08-25 | **200.2** | 174 to 226 | 2.95% | cloud over the area; gaps in the data |
| 2013 | 2013-08-20 | **206.2** | 183 to 234 | 2.68% | cloud over the area |
| 2014 | 2014-07-15 | **214.9** | 193 to 239 | 4.38% | cloud over the area; 100% of the lake from other dates |
| 2015 | 2015-08-26 | **208.4** | 179 to 236 | 2.47% | cloud over the area |
| 2016 | 2016-08-12 | **221.2** | 199 to 245 | 2.7% | cloud over the area |
| 2017 | 2017-08-08 | **216.9** | 197 to 240 | 2.87% | cloud over the area; 100% of the lake from other dates |
| 2018 | 2018-08-18 | **212.5** | 188 to 240 | 1.23% | - |
| 2019 | 2019-08-05 | **227.2** | 205 to 251 | 2.21% | cloud over the area |
| 2020 | 2020-08-23 | **225.5** | 204 to 248 | 1.87% | - |
| 2021 | 2021-07-25 | **219.4** | 198 to 242 | 2.69% | cloud over the area |
| 2022 | 2022-08-29 | **227.6** | 205 to 249 | 2.21% | cloud over the area |
| 2023 | 2023-08-16 | **223.0** | 200 to 246 | 0.57% | - |
| 2024 | 2024-09-04 | **223.5** | 200 to 240 | 10.04% | cloud over the area; 100% of the lake from other dates |
| 2025 | 2025-08-21 | **231.6** | 213 to 251 | 2.92% | cloud over the area |
| 2026 | 2026-08-08 | **230.0** | 210 to 250 | 1.17% | - |

**Change 1984 to 2026:** +180 km² (+359%).

## Method

Green vegetation is found with the Normalised Difference Vegetation Index (NDVI),
computed from each frame's surface-reflectance bands: NDVI = (NIR - red) / (NIR + red). Green
plants reflect strongly in near-infrared and absorb red light. A pixel counts as green when
NDVI > 0.3. The mean NDVI over the measuring area is also given.

Only pixels inside the measuring area count; cloud, shadow and cirrus pixels are left out.
Area = number of green pixels x pixel area (30 m pixels, 0.0009 km² each), UTM grid EPSG:32610.

**Sensitivity:** the same measurement at thresholds 0.4 and 0.2 gives the range shown.

**Caution:** greenness changes with rainfall in the weeks before each image. Compare frames from
the same season, and check rainfall before reading a change as planting or loss.

## Sources

- **1984** (1984-07-19): LT05_L2SP_046028_19840719_02_T1 LT05_L2SP_046028_19840804_02_T1 LT05_L2SP_045028_19840728_02_T1. Measured pixels from: 1984-07-19 landsat-5 94.8%; 1984-08-04 landsat-5 5.2%. Credit: Landsat imagery courtesy of NASA/USGS.
- **1985** (1985-08-16): LT05_L2SP_045028_19850816_02_T1 LT05_L2SP_046028_19850722_02_T1 LT05_L2SP_045028_19850715_02_T1. Measured pixels from: 1985-07-22 landsat-5 100.0%. Credit: Landsat imagery courtesy of NASA/USGS.
- **1986** (1986-08-26): LT05_L2SP_046028_19860826_02_T1 LT05_L2SP_045028_19860819_02_T1 LT05_L2SP_045028_19860718_02_T1 LT05_L2SP_046028_19860911_02_T1. Measured pixels from: 1986-08-26 landsat-5 99.4%; 1986-09-11 landsat-5 0.6%. Credit: Landsat imagery courtesy of NASA/USGS.
- **1987** (1987-08-29): LT05_L2SP_046028_19870829_02_T1. Measured pixels from: 1987-08-29 landsat-5 100.0%. Credit: Landsat imagery courtesy of NASA/USGS.
- **1988** (1988-08-31): LT05_L2SP_046028_19880831_02_T1. Measured pixels from: 1988-08-31 landsat-5 100.0%. Credit: Landsat imagery courtesy of NASA/USGS.
- **1989** (1989-09-03): LT05_L2SP_046028_19890903_02_T1. Measured pixels from: 1989-09-03 landsat-5 100.0%. Credit: Landsat imagery courtesy of NASA/USGS.
- **1990** (1990-07-20): LT05_L2SP_046028_19900720_02_T1 LT05_L2SP_045028_19900729_02_T1 LT05_L2SP_045028_19900814_02_T1 LT05_L2SP_046028_19900805_02_T1. Measured pixels from: 1990-07-20 landsat-5 97.0%; 1990-08-05 landsat-5 3.0%. Credit: Landsat imagery courtesy of NASA/USGS.
- **1991** (1991-09-09): LT05_L2SP_046028_19910909_02_T1. Measured pixels from: 1991-09-09 landsat-5 100.0%. Credit: Landsat imagery courtesy of NASA/USGS.
- **1992** (1992-08-10): LT05_L2SP_046028_19920810_02_T1. Measured pixels from: 1992-08-10 landsat-5 100.0%. Credit: Landsat imagery courtesy of NASA/USGS.
- **1993** (1993-08-29): LT05_L2SP_046028_19930829_02_T1. Measured pixels from: 1993-08-29 landsat-5 100.0%. Credit: Landsat imagery courtesy of NASA/USGS.
- **1994** (1994-07-31): LT05_L2SP_046028_19940731_02_T1. Measured pixels from: 1994-07-31 landsat-5 100.0%. Credit: Landsat imagery courtesy of NASA/USGS.
- **1995** (1995-09-13): LT05_L2SP_045028_19950913_02_T1 LT05_L2SP_046028_19950718_02_T1 LT05_L2SP_045028_19950727_02_T1 LT05_L2SP_046028_19950819_02_T1 LT05_L2SP_046028_19950803_02_T1. Measured pixels from: 1995-09-13 landsat-5 18.3%; 1995-07-18 landsat-5 70.7%; 1995-08-19 landsat-5 10.6%; 1995-08-03 landsat-5 0.5%. Credit: Landsat imagery courtesy of NASA/USGS.
- **1996** (1996-08-21): LT05_L2SP_046028_19960821_02_T1. Measured pixels from: 1996-08-21 landsat-5 100.0%. Credit: Landsat imagery courtesy of NASA/USGS.
- **1997** (1997-07-23): LT05_L2SP_046028_19970723_02_T1 LT05_L2SP_045028_19970801_02_T1 LT05_L2SP_045028_19970716_02_T1 LT05_L2SP_045028_19970817_02_T1 LT05_L2SP_046028_19970808_02_T1. Measured pixels from: 1997-07-23 landsat-5 95.9%; 1997-08-08 landsat-5 4.1%. Credit: Landsat imagery courtesy of NASA/USGS.
- **1998** (1998-08-27): LT05_L2SP_046028_19980827_02_T1. Measured pixels from: 1998-08-27 landsat-5 100.0%. Credit: Landsat imagery courtesy of NASA/USGS.
- **1999** (1999-08-22): LE07_L2SP_046028_19990822_02_T1 LT05_L2SP_045028_19990908_02_T1 LT05_L2SP_045028_19990722_02_T1 LE07_L2SP_046028_19990907_02_T1 LT05_L2SP_045028_19990823_02_T1. Measured pixels from: 1999-08-22 landsat-7 96.5%; 1999-09-07 landsat-7 3.5%. Credit: Landsat imagery courtesy of NASA/USGS.
- **2000** (2000-08-16): LT05_L2SP_046028_20000816_02_T1. Measured pixels from: 2000-08-16 landsat-5 100.0%. Credit: Landsat imagery courtesy of NASA/USGS.
- **2001** (2001-08-12): LT05_L2SP_045028_20010812_02_T1 LE07_L2SP_046028_20010811_02_T1. Measured pixels from: 2001-08-11 landsat-7 100.0%. Credit: Landsat imagery courtesy of NASA/USGS.
- **2002** (2002-08-14): LE07_L2SP_046028_20020814_02_T1 LT05_L2SP_045028_20020831_02_T1 LT05_L2SP_046028_20020721_02_T1. Measured pixels from: 2002-08-14 landsat-7 99.8%; 2002-07-21 landsat-5 0.2%. Credit: Landsat imagery courtesy of NASA/USGS.
- **2003** (2003-08-25): LT05_L2SP_046028_20030825_02_T1. Measured pixels from: 2003-08-25 landsat-5 100.0%. Credit: Landsat imagery courtesy of NASA/USGS.
- **2004** (2004-08-11): LT05_L2SP_046028_20040811_02_T1 LT05_L2SP_045028_20040905_02_T1 LT05_L2SP_045028_20040820_02_T1 LT05_L2SP_045028_20040804_02_T1 LT05_L2SP_046028_20040726_02_T1. Measured pixels from: 2004-08-11 landsat-5 99.9%; 2004-07-26 landsat-5 0.1%. Credit: Landsat imagery courtesy of NASA/USGS.
- **2005** (2005-08-14): LT05_L2SP_046028_20050814_02_T1. Measured pixels from: 2005-08-14 landsat-5 100.0%. Credit: Landsat imagery courtesy of NASA/USGS.
- **2006** (2006-07-16): LT05_L2SP_046028_20060716_02_T1 LT05_L2SP_047028_20060723_02_T1 LT05_L2SP_047027_20060723_02_T1 LT05_L2SP_045028_20060725_02_T1 LT05_L2SP_045028_20060826_02_T1 LT05_L2SP_046028_20060902_02_T1. Measured pixels from: 2006-07-16 landsat-5 97.7%; 2006-09-02 landsat-5 2.3%. Credit: Landsat imagery courtesy of NASA/USGS.
- **2007** (2007-08-13): LT05_L2SP_045028_20070813_02_T1 LT05_L2SP_047028_20070827_02_T1 LT05_L2SP_047027_20070827_02_T1 LT05_L2SP_045028_20070914_02_T1 LT05_L2SP_046028_20070905_02_T1 LT05_L2SP_045028_20070829_02_T1 LT05_L2SP_045028_20070728_02_T1 LT05_L2SP_046028_20070804_02_T1. Measured pixels from: 2007-09-05 landsat-5 99.4%; 2007-08-04 landsat-5 0.6%. Credit: Landsat imagery courtesy of NASA/USGS.
- **2008** (2008-09-07): LT05_L2SP_046028_20080907_02_T1 LT05_L2SP_045028_20080815_02_T1 LT05_L2SP_046028_20080822_02_T1. Measured pixels from: 2008-09-07 landsat-5 98.8%; 2008-08-22 landsat-5 1.2%. Credit: Landsat imagery courtesy of NASA/USGS.
- **2009** (2009-08-18): LT05_L2SP_045028_20090818_02_T1 LT05_L2SP_046028_20090910_02_T1. Measured pixels from: 2009-09-10 landsat-5 100.0%. Credit: Landsat imagery courtesy of NASA/USGS.
- **2010** (2010-08-12): LT05_L2SP_046028_20100812_02_T1 LT05_L2SP_045028_20100805_02_T1 LT05_L2SP_045028_20100720_02_T1 LT05_L2SP_046028_20100828_02_T1 LT05_L2SP_046028_20100727_02_T1. Measured pixels from: 2010-08-12 landsat-5 99.9%; 2010-08-28 landsat-5 0.1%; 2010-07-27 landsat-5 0.1%. Credit: Landsat imagery courtesy of NASA/USGS.
- **2011** (2011-08-24): LT05_L2SP_045028_20110824_02_T1 LT05_L2SP_046028_20110730_02_T1 LT05_L2SP_045028_20110909_02_T1 LT05_L2SP_045028_20110723_02_T1 LT05_L2SP_045028_20110808_02_T1 LT05_L2SP_046028_20110815_02_T1. Measured pixels from: 2011-07-30 landsat-5 97.9%; 2011-08-15 landsat-5 2.1%. Credit: Landsat imagery courtesy of NASA/USGS.
- **2012** (2012-08-25): LE07_L2SP_046028_20120825_02_T1 LE07_L2SP_045028_20120903_02_T1 LE07_L2SP_046028_20120724_02_T1 LE07_L2SP_047028_20120901_02_T1 LE07_L2SP_047027_20120901_02_T1 LE07_L2SP_045028_20120802_02_T1. Measured pixels from: 2012-08-25 landsat-7 99.7%; 2012-07-24 landsat-7 0.3%. Credit: Landsat imagery courtesy of NASA/USGS.
- **2013** (2013-08-20): LC08_L2SP_046028_20130820_02_T1 LC08_L2SP_045028_20130813_02_T1 LC08_L2SP_046028_20130804_02_T1. Measured pixels from: 2013-08-20 landsat-8 99.8%; 2013-08-04 landsat-8 0.2%. Credit: Landsat imagery courtesy of NASA/USGS.
- **2014** (2014-07-15): LC08_L2SP_045028_20140715_02_T1 LC08_L2SP_046028_20140807_02_T1 LC08_L2SP_045028_20140816_02_T1 LC08_L2SP_045028_20140901_02_T1 LC08_L2SP_046028_20140823_02_T1 LC08_L2SP_045028_20140731_02_T1. Measured pixels from: 2014-08-07 landsat-8 92.4%; 2014-08-23 landsat-8 7.6%. Credit: Landsat imagery courtesy of NASA/USGS.
- **2015** (2015-08-26): LC08_L2SP_046028_20150826_02_T1 LC08_L2SP_045028_20150819_02_T1 LC08_L2SP_045028_20150718_02_T1 LC08_L2SP_046028_20150911_02_T1. Measured pixels from: 2015-08-26 landsat-8 97.8%; 2015-09-11 landsat-8 2.2%. Credit: Landsat imagery courtesy of NASA/USGS.
- **2016** (2016-08-12): LC08_L2SP_046028_20160812_02_T1 LC08_L2SP_045028_20160805_02_T1 LC08_L2SP_045028_20160821_02_T1 LC08_L2SP_046028_20160913_02_T1. Measured pixels from: 2016-08-12 landsat-8 99.8%; 2016-09-13 landsat-8 0.2%. Credit: Landsat imagery courtesy of NASA/USGS.
- **2017** (2017-08-08): LC08_L2SP_045028_20170808_02_T1 LC08_L2SP_046028_20170730_02_T1 LC08_L2SP_045028_20170723_02_T1 LC08_L2SP_045028_20170824_02_T1 LC08_L2SP_046028_20170831_02_T1. Measured pixels from: 2017-07-30 landsat-8 99.0%; 2017-08-31 landsat-8 1.0%. Credit: Landsat imagery courtesy of NASA/USGS.
- **2018** (2018-08-18): LC08_L2SP_046028_20180818_02_T1. Measured pixels from: 2018-08-18 landsat-8 100.0%. Credit: Landsat imagery courtesy of NASA/USGS.
- **2019** (2019-08-05): LC08_L2SP_046028_20190805_02_T1. Measured pixels from: 2019-08-05 landsat-8 100.0%. Credit: Landsat imagery courtesy of NASA/USGS.
- **2020** (2020-08-23): LC08_L2SP_046028_20200823_02_T1. Measured pixels from: 2020-08-23 landsat-8 100.0%. Credit: Landsat imagery courtesy of NASA/USGS.
- **2021** (2021-07-25): LC08_L2SP_046028_20210725_02_T1. Measured pixels from: 2021-07-25 landsat-8 100.0%. Credit: Landsat imagery courtesy of NASA/USGS.
- **2022** (2022-08-29): LC08_L2SP_046028_20220829_02_T1. Measured pixels from: 2022-08-29 landsat-8 100.0%. Credit: Landsat imagery courtesy of NASA/USGS.
- **2023** (2023-08-16): LC08_L2SP_046028_20230816_02_T1. Measured pixels from: 2023-08-16 landsat-8 100.0%. Credit: Landsat imagery courtesy of NASA/USGS.
- **2024** (2024-09-04): LC09_L2SP_045028_20240904_02_T1 LC08_L2SP_045028_20240726_02_T1 LC09_L2SP_045028_20240718_02_T1 LC09_L2SP_046028_20240810_02_T1 LC08_L2SP_045028_20240811_02_T1 LC08_L2SP_046028_20240818_02_T1 LC08_L2SP_046028_20240802_02_T1 LC08_L2SP_045028_20240912_02_T1. Measured pixels from: 2024-08-10 landsat-9 99.9%; 2024-08-18 landsat-8 0.1%. Credit: Landsat imagery courtesy of NASA/USGS.
- **2025** (2025-08-21): LC08_L2SP_046028_20250821_02_T1. Measured pixels from: 2025-08-21 landsat-8 100.0%. Credit: Landsat imagery courtesy of NASA/USGS.
- **2026** (2026-08-08): LC08_L2SP_046028_20260808_02_T1 LC09_L2SP_045028_20260809_02_T1 LC09_L2SP_046028_20260731_02_T1. Measured pixels from: 2026-08-08 landsat-8 98.4%; 2026-07-31 landsat-9 1.6%. Credit: Landsat imagery courtesy of NASA/USGS.

## Checks before this goes on screen

- [ ] Look at every check image: the orange outline should follow the shoreline, with no cloud, shadow or salt flat counted as water.
- [ ] Compare with a published figure for the same years (cite it here), and explain any gap.
- [ ] Quote flagged frames only with their range, or leave them out.

## Notes from the place file

Measurement: green vegetation area (km2, NDVI > 0.3, Landsat surface reflectance) inside the aoi, one late-summer frame per year. Season 15 July to 15 September: seasonal snow off the pumice plain and ridges is lowest and leaves are fully out; after mid-September autumn colour and early snow start, before mid-July snow lingers on the higher ridges. Crater Glacier and crater-wall snow stay all year and simply read as not green. Watch for wildfire smoke in late summer and drop smoky frames. Series starts 1984: a --list on 29 Nov 2026 found no surface-reflectance pass in the 1982 or 1983 windows; 1984 has three Landsat 5 passes (best 1984-07-19, 0% scene cloud). Every year 1984 to 2026 has at least two candidate passes; 1985 only has 19.5% scene cloud ones. Landsat MSS (1979 pre-eruption, 1980 to 1983) has no surface reflectance in our tools, so a 1979 frame can only be a picture, never a measured number. 2012 may have no usable frame (Landsat 5 ended, Landsat 7 is SLC-off, Landsat 8 starts 2013). references is empty on purpose: no published source gives green area in km2 for this aoi, and the blast-zone figure (about 600 km2) is a different quantity, so it must not be compared in the measurement table. NDVI > 0.3 counts any green cover (lupine meadow, alder, shrubs, planted conifers), not only forest. A second place file for replanted commercial forest (slug mount-st-helens-planted) is proposed in research.md, not made yet.
