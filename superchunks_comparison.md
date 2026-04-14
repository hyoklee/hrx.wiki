# Superchunk Comparison: Original vs. Repacked DMRPP Files

Superchunks are counted per the unsorted algorithm: consecutive chunks in XML document order
are merged into one superchunk when `offset[i] == offset[i-1] + nBytes[i-1]`.
Variables inside `<Group>` elements are included. Rows are sorted by **Difference** (largest first).

| File (A) | Original Superchunks | Repack Superchunks | Difference |
|---|---:|---:|---:|
| MERRA2_400.inst3_3d_aer_Nv.20240901.nc4 | 26778 | 3415 | 23363 |
| TEMPO_RAD_L1_V02_20240513T011457Z_S018G06.nc.h5 | 1812 | 401 | 1411 |
| PACE_OCI.20251111T135258.L1B.V3.nc | 1449 | 70 | 1379 |
| ECOv002_L1B_GEO_29129_001_20230826T033409_0710_01.h5 | 1302 | 302 | 1000 |
| NISAR_L3_PR_SME2_010_164_D_074_2005_QPDH_A_20260120T140451_20260120T140526_X05010_N_F_J_001.h5 | 316 | 284 | 32 |
