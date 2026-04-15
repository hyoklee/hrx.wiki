# Superchunks Summary for h4/ DMRPP Files

Superchunk definition: consecutive chunks in XML document order are merged into one superchunk when `offset[i] == offset[i-1] + nBytes[i-1]`. Chunks are evaluated in document order (not sorted by offset), matching the algorithm in `merra_superchunks_analysis_unsorted.py`.

| File | Vars w/ chunks | Total superchunks |
|---|---:|---:|
| 1B21.19971208.00170.7.HDF.dmrpp | 20 | 20 |
| 3A26.20140101.7.HDF.dmrpp | 15 | 15 |
| 3B43.20130901.7.HDF.dmrpp | 3 | 3 |
| AIRS.2002.12.31.001.L2.CC_IR.v7.0.1.0.G20143235523.hdf.dmrpp | 61 | 193 |
| AIRS.2024.01.19.L3.RetStd_IR001.v7.0.7.0.G24022205217.hdf.dmrpp | 61 | 61 |
| AMSR_E_L2A_BrightnessTemperatures_V12_201110032238_D.hdf.dmrpp | 100 | 100 |
| AMSR_E_L2_Ocean_V06_200206190029_D.hdf.dmrpp | 13 | 13 |
| AMSR_E_L3_SeaIce12km_V15_20020603.hdf.dmrpp | 66 | 66 |
| CER_BDS_NPP-FM5_Edition2_200211.20220201.hdf.dmrpp | 47 | 47 |
| CER_ISCCP-D2like-Day_Aqua-FM3-MODIS_Edition3A_300300.201612.hdf.dmrpp | 13 | 13 |
| CER_ISCCP-D2like-GEO_DAY_Edition3A_300300.201612.hdf.dmrpp | 222 | 222 |
| CER_SYN1deg-1Hour_Terra-Aqua-MODIS_Edition4A_407406.20180601.hdf.dmrpp | 7 | 7 |
| MISR_AM1_AGP_P001_F01_24.hdf.dmrpp | 11 | 1980 |
| MISR_AM1_CGAL_2005_F06_0012.hdf.dmrpp | 57 | 297 |
| MISR_AM1_GRP_ELLIPSOID_GM_P117_O058421_BA_F03_0024.hdf.dmrpp | 10 | 1440 |
| MOD07_L2.A2009346.2355.061.2017307225415.hdf.dmrpp | 32 | 32 |
| MOD08_D3.A2010001.061.2017308151839.hdf.dmrpp | 975 | 975 |
| MOD08_M3.A2005213.061.2017293045950.hdf.dmrpp | 1144 | 1144 |
| MOD10A1.A2000065.h00v08.061.2020037215022.hdf.dmrpp | 0 | 0 |
| MOD10C1.A2023333.061.2023335034633.hdf.dmrpp | 0 | 0 |
| MOD10_L2.A2000065.0040.061.2020037155035.hdf.dmrpp | 6 | 814 |
| MOD11C2.A2007073.061.2021063045158.hdf.dmrpp | 17 | 61200 |
| MOD11_L2.A2007278.0350.061.2021077201942.hdf.dmrpp | 9 | 9 |
| MOD13A1.A2007257.h09v05.061.2021074200033.hdf.dmrpp | 12 | 28800 |
| MOD13C2.A2007001.061.2021056025227.hdf.dmrpp | 13 | 46800 |
| MOD16A3GF.A2016001.h10v04.061.2022012171143.hdf.dmrpp | 5 | 12000 |
| MOD17A2H.A2021001.h12v12.061.2021069214616.hdf.dmrpp | 3 | 224 |
| MYD02HKM.A2015125.0115.061.2018049115304.hdf.dmrpp | 17 | 6101 |
| MYD03.A2015125.0115.061.2018048152729.hdf.dmrpp | 46 | 2066 |
| MYD09A1.A2007273.h03v07.061.2021075205010.hdf.dmrpp | 13 | 975 |
| MYD11C2.A2006337.061.2020290035026.hdf.dmrpp | 17 | 61200 |
| MYD11_L2.A2007093.0735.061.2021063211012.hdf.dmrpp | 9 | 9 |
| MYD13A1.A2006313.h10v05.061.2020277174626.hdf.dmrpp | 12 | 28800 |
| MYD16A3GF.A2016001.h10v04.061.2022012173708.hdf.dmrpp | 5 | 12000 |
| MYD17A2H.A2022001.h09v08.061.2022012000702.hdf.dmrpp | 3 | 74 |
| NISE_SSMISF17_20110424.HDFEOS.dmrpp | 4 | 4 |
| TOMS-EP_L3-TOMSEPL3_2000m0101_v8.HDF.dmrpp | 5 | 5 |
| VNP09.A2024191.2224.002.2024192151102.hdf.dmrpp | 20 | 5887 |
