# 11501 Final Project: July 2021 flood (Maastricht) with Sentinel-1 PolSAR + InSAR

## Data
- GRD (GEE COPERNICUS/S1_GRD_FLOAT): S1A_IW_GRDH_1SDV_20210703T055026_20210703T055051_038609_048E45_DD91, S1A_IW_GRDH_1SDV_20210703T055051_20210703T055116_038609_048E45_3ADC | S1A_IW_GRDH_1SDV_20210715T055027_20210715T055052_038784_049389_5004, S1A_IW_GRDH_1SDV_20210715T055052_20210715T055117_038784_049389_2074
- SLC (ASF): S1A_IW_SLC__1SDV_20210621T055049_20210621T055116_038434_048908_7E17 | S1A_IW_SLC__1SDV_20210703T055050_20210703T055117_038609_048E45_35F7 | S1A_IW_SLC__1SDV_20210715T055051_20210715T055118_038784_049389_89EF
- Relative orbit 37, descending; study area 5.6006-5.8553 E, 50.745-50.9231 N
- Ancillary: JRC GSW 1.4, SRTM, ESA WorldCover v200, Sentinel-2 SR

## GEE assets
- `projects/remote-sensing-sar-processing/assets/s1_limburg_phase_co`
- `projects/remote-sensing-sar-processing/assets/s1_limburg_coh_co`
- `projects/remote-sensing-sar-processing/assets/s1_limburg_coh_pre`

## Reproduce
1. Upload `Final_Project_Flood_Limburg.ipynb` to Google Colab (CPU runtime).
2. Run Cells 01-19 (SNAP 12 is installed automatically; NASA Earthdata account needed).
3. Upload the three GeoTIFFs as GEE assets (names above, NoData = -9999).
4. Run Cells 20-28. Figures are written to `remote_sensing_final/figures`.

SNAP graphs are in `snap_graphs/`. No passwords, tokens or raw data are included.
