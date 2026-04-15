# Superchunks Summary for h5/ DMRPP Files

Superchunk definition: consecutive chunks in XML document order are merged into one superchunk when `offset[i] == offset[i-1] + nBytes[i-1]`. Chunks are evaluated in document order (not sorted by offset), matching the algorithm in `merra_superchunks_analysis_unsorted.py`.

| File | Vars w/ chunks | Total superchunks |
|---|---:|---:|
| 1B.GPM.GMI.TB2021.20160105-S230545-E003816.010538.V07A.HDF5.dmrpp | 164 | 15252 |
| 1C.F19.SSMIS.XCAL2021-V.20160105-S214106-E232259.009078.V07A.HDF5.dmrpp | 88 | 8888 |
| 20020602090000-JPL-L4_GHRSST-SSTfnd-MUR-GLOB-v02.0-fv04.1.h5.dmrpp | 7 | 25 |
| 3A-MO.GPM.GMI.GRID2021R1.20140701-S000000-E235959.07.V07A.HDF5.dmrpp | 27 | 320 |
| AMSR_U2_L3_DailySnow_B02_20160831.he5.dmrpp | 10 | 10 |
| AMSR_U2_L3_SeaIce25km_B01_20181008.he5.h5.dmrpp | 88 | 88 |
| AQUA_MODIS.20221001_20221031.L3m.MO.RRS.Rrs_412.4km.nc.h5.dmrpp | 4 | 457 |
| BUV-Nimbus04_L3zm_v01-02-2013m0422t101810.h5.dmrpp | 32 | 32 |
| DeepBlue-SeaWiFS-1.0_L3_20100101_v004-20130604T131317Z.h5.dmrpp | 52 | 81 |
| DeepBlue-SeaWiFS_L2_20101210T135954Z_v004-20130525T172725Z.h5.dmrpp | 47 | 538 |
| GSSTF.3.2008.12.31.he5.dmrpp | 9 | 9 |
| HIRDLS-Aura_L3ZFCNO2_v07-00-20-c01_2005d022-2008d077.he5.dmrpp | 24 | 7813 |
| HIRDLS2_v02-04-19-01-c01_2007d003.he5.dmrpp | 92 | 243 |
| MLS-Aura_L2GP-O3_v05-00-c01_2006d001.he5.dmrpp | 44 | 65 |
| MOP03T-20131129-L3V5.9.1.he5.dmrpp | 88 | 116 |
| NISE_SSMISF17_20110424.HDF.dmrpp | 4 | 4 |
| OMI-Aura_L2-OMCLDO2_2009m1001t0941-o27729_v003-2009m1001t155925.he5.dmrpp | 50 | 127 |
| OMI-Aura_L2-OMIAuraAER_2006m0815t130241-o11086_v01-00-2018m0529t115547.h5.dmrpp | 58 | 58 |
| OMI-Aura_L3-OMTO3e_2017m0105_v003-2017m0203t091906.he5.dmrpp | 5 | 5 |
| OMI-Aura_L3-OMTO3e_2017m0105_v003-2017m0203t091906.he5.h5.dmrpp | 5 | 5 |
| OMPS-NPP_NMTO3-L3-DAILY_v2.1_2018m0102_2018m0104t012837.h5.dmrpp | 10 | 10 |
| Q2012034.L3m_DAY_SCID_V5.0_SSS_1deg.h5.dmrpp | 2 | 2 |
| S5P_RPRO_L2__SO2____20210411T171849_20210411T190019_18108_03_020401_20230209T033102.nc.h5.dmrpp | 170 | 296 |
| SBUV2-NOAA17_L2-SBUV2N17L2_2011m1231_v01-02-2013m0828t143157.h5.dmrpp | 70 | 70 |
| SMAP_L3_SM_P_20150424_R12170_001.h5.dmrpp | 31 | 230 |
| SMAP_L3_SM_P_E_20211030_R18240_001.h5.dmrpp | 204 | 6632 |
| SMAP_L4_SM_aup_20150331T030000_Vb1010_001.h5.dmrpp | 36 | 36 |
| TES-Aura_L3-CH4_r0000033028_C01_F01_12.he5.dmrpp | 9 | 9 |
| TOMS-N7_L2-TOMSN7AER_1993m0506t200107-o73387_v02-00-2018m0904t134611.h5.dmrpp | 28 | 28 |
| VNP09A1.A2015257.h29v11.001.2016221164845.h5.dmrpp | 16 | 23 |
