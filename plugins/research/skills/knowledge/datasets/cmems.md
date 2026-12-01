# Copernicus Marine (CMEMS) datasets

**Last checked: 2026-12-01** · 8 sources

## In short

The Copernicus Marine Service distributes ocean model outputs (analysis-forecast and multi-year reanalyses), satellite
observations (L3 swaths or tracks, L4 gap-free maps), in situ observations and multi-observation products. They are all
served from one catalogue that you query with the `copernicusmarine` toolbox [1, 2]. Each **product** (e.g.
`BLKSEA_ANALYSISFORECAST_BGC_007_010`) holds several **datasets** (e.g. `cmems_mod_blk_bgc-pp-o2_anfc_2.5km_P1D-m`).
Each dataset has a version (e.g. `202611`, year and month of release), and new versions keep coming out. For the Black
Sea, the models run at 1/40° (≈ 2.5 km): 121 levels for physics, 59 for biogeochemistry [1, 6]. Every identifier below
was checked with `copernicusmarine describe` (toolbox 2.5.1) on the date above.

> **Keep this file up to date.** If the date above is more than six months old, launch an agent to check every product
> identifier and link against the Copernicus Marine catalogue, and propose the changes through a pull request.

Links follow `https://data.marine.copernicus.eu/product/<PRODUCT_ID>/description`. In the tables, "→" means that
the product is still updated. "+10 d" means that a 10-day forecast follows the last analysis. Analysis-forecast
archives are sliding windows of a few years, not long time series [1].

## 1. Model products

### Black Sea (BLK MFC)

| Product | Content (main datasets · variables) | Resolution | Period | Link |
| ------- | ----------------------------------- | ---------- | ------ | ---- |
| `BLKSEA_ANALYSISFORECAST_PHY_007_001` | CMCC, whole basin with the Azov Sea and the Bosporus. `cmems_mod_blk_phy-{temp,sal,cur,ssh,mld,ice}_anfc_2.5km_{PT1H,P1D,P1M}-m` (`ice` daily only) · `thetao`, `bottomT`, `so`, `uo`, `vo`, `wo`, `zos`, `mlotst`, `siconc`; 15-min `zos`/`uo`/`vo`; detided daily fields; `_static` (bathymetry, mask, MDT) | 0.025°, 121 levels; nested `mrm-500m` datasets at 0.00625° (≈ 500 m), 93 levels | Nov 2024 → +10 d | [page](https://data.marine.copernicus.eu/product/BLKSEA_ANALYSISFORECAST_PHY_007_001/description) |
| `BLKSEA_ANALYSISFORECAST_BGC_007_010` | NEMO 5.0.1-BAMHBI (MARINES, Belgium), assimilates L3 chlorophyll and BGC-Argo oxygen [6]. `bgc-nut` (`no3`, `po4`, `odu`), `bgc-pft` (`chl`, `phyc`, `zooc`), `bgc-pp-o2` (`nppv`, `o2`, `o2b` bottom O₂), `bgc-car` (`dissic`, `ph`, `talk`), `bgc-co2` (`spco2`, `fpco2`), `bgc-optics` (`kd`, `lght`) | 0.025°, 59 levels; P1D, P1M (PT1H for CO₂) | Nov 2024 → +10 d | [page](https://data.marine.copernicus.eu/product/BLKSEA_ANALYSISFORECAST_BGC_007_010/description) |
| `BLKSEA_ANALYSISFORECAST_WAV_007_003` | WAM Cycle 6 (HEREON). `cmems_mod_blk_wav_anfc_2.5km_PT1H-i` · `VHM0`, `VTPK`, `VMDR`, swell/wind-sea parts, Stokes drift | 0.025°, hourly | Aug 2024 → +10 d | [page](https://data.marine.copernicus.eu/product/BLKSEA_ANALYSISFORECAST_WAV_007_003/description) |
| `BLKSEA_MULTIYEAR_PHY_007_004` | NEMO 4.0 reanalysis (CMCC), ERA5 forcing ([ECMWF](ecmwf.md)). `cmems_mod_blk_phy-{temp,sal,cur,ssh,mld}_my_2.5km_{P1D,P1M,P1Y}-m`, heat/water/momentum fluxes (`hflux`, `wflux`, `mflux`), monthly climatology (`_mean`, `_std`) | 0.025°, 121 levels | 1993 → Jul 2025 daily; monthly interim → M−1 | [page](https://data.marine.copernicus.eu/product/BLKSEA_MULTIYEAR_PHY_007_004/description) |
| `BLKSEA_MULTIYEAR_BGC_007_005` | Reanalysis (ULiège), NEMO 4.2-BAMHBI [6, 7]. `bgc-bio` (`o2`, `o2b`, `nppv`), `bgc-nut` (`no3`, `po4`), `bgc-plankton` (`chl`, `phyc`), `bgc-car`, `bgc-co2`; P1D, P1M, P1Y, monthly climatology | 0.025°, 59 levels | 1992 → Dec 2025 daily; monthly interim → M−1 | [page](https://data.marine.copernicus.eu/product/BLKSEA_MULTIYEAR_BGC_007_005/description) |
| `BLKSEA_MULTIYEAR_WAV_007_006` | Wave reanalysis. `cmems_mod_blk_wav_my_2.5km_PT1H-i` (same variables as the forecast), air-sea fluxes `wav-aflux`, climatologies 1991–2020 and 2005–2024 | 0.025°, hourly | 1950 → Oct 2026 | [page](https://data.marine.copernicus.eu/product/BLKSEA_MULTIYEAR_WAV_007_006/description) |

### Global ocean (Mercator Ocean, CMCC)

| Product | Content (main datasets · variables) | Resolution | Period | Link |
| ------- | ----------------------------------- | ---------- | ------ | ---- |
| `GLOBAL_ANALYSISFORECAST_PHY_001_024` | Mercator 1/12° system. `cmems_mod_glo_phy-{thetao,so,cur,wcur}_anfc_0.083deg_{PT6H-i,P1D-m,P1M-m}` (`wcur` no `PT6H-i`); 2D `cmems_mod_glo_phy_anfc_0.083deg_P1D-m` (`zos`, `mlotst`, `tob`, `sob`, sea ice); hourly surface `PT1H-m`; SST anomaly | 1/12°, 50 levels | Jun 2022 → +10 d (sliding window of at least 2 years) | [page](https://data.marine.copernicus.eu/product/GLOBAL_ANALYSISFORECAST_PHY_001_024/description) |
| `GLOBAL_ANALYSISFORECAST_BGC_001_028` | Mercator 1/4° system. `cmems_mod_glo_bgc-{bio,nut,pft,car,co2,optics,plankton}_anfc_0.25deg_{P1D,P1M}-m` · `o2`, `nppv`, `no3`, `po4`, `si`, `fe`, `chl`, `phyc`, `zooc`, `dissic`, `ph`, `talk`, `spco2`, `kd` | 0.25°, 50 levels | Nov 2021 → +10 d | [page](https://data.marine.copernicus.eu/product/GLOBAL_ANALYSISFORECAST_BGC_001_028/description) |
| `GLOBAL_ANALYSISFORECAST_WAV_001_027` | MFWAM (Météo-France). `cmems_mod_glo_wav_anfc_0.083deg_PT3H-i` · `VHM0`, `VTPK`, `VMDR`, ... | 1/12°, 3-hourly | Nov 2022 → +10 d | [page](https://data.marine.copernicus.eu/product/GLOBAL_ANALYSISFORECAST_WAV_001_027/description) |
| `GLOBAL_MULTIYEAR_PHY_001_030` | **GLORYS12V1** reanalysis (NEMO). `cmems_mod_glo_phy_my_0.083deg_{P1D,P1M}-m` · `thetao`, `so`, `uo`, `vo`, `zos`, `mlotst`, `bottomT`, sea ice; monthly climatology; `_static` | 1/12°, 50 levels | 1993 → Oct 2026 daily (interim included) | [page](https://data.marine.copernicus.eu/product/GLOBAL_MULTIYEAR_PHY_001_030/description) |
| `GLOBAL_MULTIYEAR_PHY_ENS_001_031` | Ensemble of 3 reanalyses (C-GLORS, GLORYS2, ORAS5). `cmems_mod_glo_phy-all_my_0.25deg_*` (`thetao_glor`, `thetao_oras`, ...), `phy-mnstd` (ensemble mean and spread) | 0.25°, 75 levels, P1D/P1M | 1993 → 2025 | [page](https://data.marine.copernicus.eu/product/GLOBAL_MULTIYEAR_PHY_ENS_001_031/description) |
| `GLOBAL_MULTIYEAR_BGC_001_029` | PISCES hindcast, no data assimilation. `cmems_mod_glo_bgc_my_0.25deg_{P1D,P1M}-m` · daily `chl`, `no3`, `po4`, `si`, `o2`, `nppv`; monthly adds `fe`, `ph`, `phyc`, `spco2` | 0.25°, 75 levels | 1993 → Sep 2026 | [page](https://data.marine.copernicus.eu/product/GLOBAL_MULTIYEAR_BGC_001_029/description) |
| `GLOBAL_MULTIYEAR_WAV_001_032` | Wave reanalysis. `cmems_mod_glo_wav_my_0.2deg_PT3H-i` | 0.2°, 3-hourly | 1980 → Sep 2026 | [page](https://data.marine.copernicus.eu/product/GLOBAL_MULTIYEAR_WAV_001_032/description) |

**Mediterranean, in one line**: physics `MEDSEA_ANALYSISFORECAST_PHY_006_013` (Nov 2024 → +10 d) and
`MEDSEA_MULTIYEAR_PHY_006_004` (1987 →), biogeochemistry `MEDSEA_MULTIYEAR_BGC_006_008` (1999 →), all at 1/24°
(≈ 4.2 km, 141 physics and 125 BGC levels) [1].

## 2. Satellite products

### Sea surface temperature

| Product | Content (main datasets · variables) | Resolution | Period | Link |
| ------- | ----------------------------------- | ---------- | ------ | ---- |
| `SST_BLK_PHY_L3S_NRT_010_013` | Black Sea L3S, merged sensors (CNR). `cmems_obs-sst_blk_phy_nrt_l3s-0.063deg_P1D-m` (HR), `..._l3s-0.01deg_P1D-m` (UHR) · `adjusted_sea_surface_temperature`, `quality_level`, `l2p_flags`. Replaces `SST_BS_SST_L3S_NRT_OBSERVATIONS_010_013` (retired 2027-01-12) | 0.0625° / 0.0083°, daily | 2008 → | [page](https://data.marine.copernicus.eu/product/SST_BLK_PHY_L3S_NRT_010_013/description) |
| `SST_BS_PHY_L3S_MY_010_041` | Black Sea L3S reprocessed. `cmems_obs-sst_bs_phy_my_l3s_P1D-m` | 0.05°, daily | 1982 → | [page](https://data.marine.copernicus.eu/product/SST_BS_PHY_L3S_MY_010_041/description) |
| `SST_BLK_PHY_L4_NRT_010_006` | Black Sea L4 gap-free. `cmems_obs-sst_blk_phy_nrt_l4-0.063deg_P1D-m` (HR), `..._l4-0.01deg_P1D-m` (UHR) · `analysed_sst`, `analysis_error`; anomalies `..._l4-0.063deg-anomaly_P1D-m` / `-0.01deg-anomaly`. Replaces `SST_BS_SST_L4_NRT_OBSERVATIONS_010_006` (retired 2027-01-12) | 0.0625° / 0.0083°, daily | 2008 → | [page](https://data.marine.copernicus.eu/product/SST_BLK_PHY_L4_NRT_010_006/description) |
| `SST_BS_SST_L4_REP_OBSERVATIONS_010_022` | Black Sea L4 reprocessed. `cmems_SST_BS_SST_L4_REP_OBSERVATIONS_010_022` | 0.05°, daily | 1982 → | [page](https://data.marine.copernicus.eu/product/SST_BS_SST_L4_REP_OBSERVATIONS_010_022/description) |
| `SST_GLO_SST_L3S_NRT_OBSERVATIONS_010_010` | ODYSSEA global L3S (Ifremer). `IFREMER-GLOB-SST-L3-NRT-OBS_FULL_TIME_SERIE`; infrared `l3s_gir` (0.05°) and `l3s_pir`, microwave `l3s_pmw` (0.25°) | 0.1°, daily | 2021 → | [page](https://data.marine.copernicus.eu/product/SST_GLO_SST_L3S_NRT_OBSERVATIONS_010_010/description) |
| `SST_GLO_PHY_L3S_MY_010_039` | ODYSSEA global L3S reprocessed. `cmems_obs-sst_glo_phy_my_l3s_P1D-m` | 0.1°, daily | 1982 → Sep 2026 | [page](https://data.marine.copernicus.eu/product/SST_GLO_PHY_L3S_MY_010_039/description) |
| `SST_GLO_SST_L4_NRT_OBSERVATIONS_010_001` | **OSTIA** (Met Office) foundation SST and sea ice. `METOFFICE-GLO-SST-L4-NRT-OBS-SST-V2` | 0.05°, daily | Jan 2024 → (catalogue) | [page](https://data.marine.copernicus.eu/product/SST_GLO_SST_L4_NRT_OBSERVATIONS_010_001/description) |
| `SST_GLO_SST_L4_REP_OBSERVATIONS_010_011` | OSTIA reprocessed. `METOFFICE-GLO-SST-L4-REP-OBS-SST` | 0.05°, daily | Oct 1981 → Jun 2026 | [page](https://data.marine.copernicus.eu/product/SST_GLO_SST_L4_REP_OBSERVATIONS_010_011/description) |
| `SST_GLO_SST_L4_REP_OBSERVATIONS_010_024` | ESA SST CCI and C3S climate analyses. `ESACCI-GLO-SST-L4-REP-OBS-SST`, `C3S-GLO-SST-L4-REP-OBS-SST` | 0.05°, daily | 1980 → Nov 2026 (CCI), 1982 → 2024 (C3S) | [page](https://data.marine.copernicus.eu/product/SST_GLO_SST_L4_REP_OBSERVATIONS_010_024/description) |

### Sea level (DUACS, CLS)

There is no Black Sea sea-level anomaly product (only a static mean dynamic topography,
`SEALEVEL_BLK_PHY_MDT_L4_STATIC_008_067`): use the **European seas** products, whose domain (30° W–42° E, 20–66° N)
contains the Black Sea [1].

| Product | Content (main datasets · variables) | Resolution | Period | Link |
| ------- | ----------------------------------- | ---------- | ------ | ---- |
| `SEALEVEL_GLO_PHY_L3_NRT_008_044` | Along-track SLA, one dataset per mission (`..._nrt_s3a-l3-duacs_PT1S`, `s6a-hr`, `swon`, ...) · `sla_filtered`, `sla_unfiltered`, `mdt`, corrections | 1 Hz (`PT1S`) and 5 Hz (`PT0.2S`) along track | last ~2 years | [page](https://data.marine.copernicus.eu/product/SEALEVEL_GLO_PHY_L3_NRT_008_044/description) |
| `SEALEVEL_GLO_PHY_L3_MY_008_062` | Along-track reprocessed, 29 datasets (one per mission or mission phase) from TOPEX/Poseidon (`tp`) to Sentinel-6 and SWOT nadir | 1 Hz | 1992 → May 2026 | [page](https://data.marine.copernicus.eu/product/SEALEVEL_GLO_PHY_L3_MY_008_062/description) |
| `SEALEVEL_GLO_PHY_L4_NRT_008_046` | Gridded all-satellite maps. `cmems_obs-sl_glo_phy-ssh_nrt_allsat-l4-duacs-0.125deg_P1D` · `sla`, `adt`, `ugos`, `vgos`, `ugosa`, `vgosa`, errors | 0.125°, daily | Jul 2024 → | [page](https://data.marine.copernicus.eu/product/SEALEVEL_GLO_PHY_L4_NRT_008_046/description) |
| `SEALEVEL_GLO_PHY_L4_MY_008_047` | Gridded reprocessed. `cmems_obs-sl_glo_phy-ssh_my_allsat-l4-duacs-0.125deg_P1D` (+ `_P1M-m`) | 0.125°, daily | 1993 → May 2026 | [page](https://data.marine.copernicus.eu/product/SEALEVEL_GLO_PHY_L4_MY_008_047/description) |
| `SEALEVEL_EUR_PHY_L3_NRT_008_059` | European along-track SLA, per mission | 1 Hz and 5 Hz | last ~2 years | [page](https://data.marine.copernicus.eu/product/SEALEVEL_EUR_PHY_L3_NRT_008_059/description) |
| `SEALEVEL_EUR_PHY_L3_MY_008_061` | European along-track reprocessed, per mission | 1 Hz | 1992 → May 2026 | [page](https://data.marine.copernicus.eu/product/SEALEVEL_EUR_PHY_L3_MY_008_061/description) |
| `SEALEVEL_EUR_PHY_L4_NRT_008_060` | European maps. `cmems_obs-sl_eur_phy-ssh_nrt_allsat-l4-duacs-0.0625deg_P1D` | 0.0625°, daily | Jul 2024 → | [page](https://data.marine.copernicus.eu/product/SEALEVEL_EUR_PHY_L4_NRT_008_060/description) |
| `SEALEVEL_EUR_PHY_L4_MY_008_068` | European maps reprocessed. `cmems_obs-sl_eur_phy-ssh_my_allsat-l4-duacs-0.0625deg_P1D` | 0.0625°, daily | 1993 → May 2026 | [page](https://data.marine.copernicus.eu/product/SEALEVEL_EUR_PHY_L4_MY_008_068/description) |

### Ocean colour and chlorophyll

| Product | Content (main datasets · variables) | Resolution | Period | Link |
| ------- | ----------------------------------- | ---------- | ------ | ---- |
| `OCEANCOLOUR_BLK_BGC_L3_NRT_009_151` | Black Sea L3 daily (CNR). `cmems_obs-oc_blk_bgc-plankton_nrt_l3-multi-1km_P1D` (`CHL`, `MICRO`, `NANO`, `PICO`, `QI_CHL`), `-olci-300m`, reflectance, `KD490`, `POC`/`DOC` | 1 km (multi-sensor), 300 m (OLCI) | rolling recent weeks | [page](https://data.marine.copernicus.eu/product/OCEANCOLOUR_BLK_BGC_L3_NRT_009_151/description) |
| `OCEANCOLOUR_BLK_BGC_L3_MY_009_153` | Black Sea L3 reprocessed. `cmems_obs-oc_blk_bgc-plankton_my_l3-multi-1km_P1D` and the same families | 1 km / 300 m (OLCI, from 2016) | Sep 1997 → | [page](https://data.marine.copernicus.eu/product/OCEANCOLOUR_BLK_BGC_L3_MY_009_153/description) |
| `OCEANCOLOUR_BLK_BGC_L4_NRT_009_152` | Black Sea L4 gap-free daily and monthly. `..._nrt_l4-gapfree-multi-1km_P1D`, `..._nrt_l4-multi-1km_P1M`, primary production `pp_nrt_l4-multi-4km` | 1 km (PP 4 km) | rolling recent months | [page](https://data.marine.copernicus.eu/product/OCEANCOLOUR_BLK_BGC_L4_NRT_009_152/description) |
| `OCEANCOLOUR_BLK_BGC_L4_MY_009_154` | Black Sea L4 reprocessed. `cmems_obs-oc_blk_bgc-plankton_my_l4-gapfree-multi-1km_P1D`, `..._l4-multi-1km_P1M`, daily climatology, `PP` | 1 km (PP 4 km) | Sep 1997 → | [page](https://data.marine.copernicus.eu/product/OCEANCOLOUR_BLK_BGC_L4_MY_009_154/description) |
| `OCEANCOLOUR_BLK_BGC_HR_L3_NRT_009_206` / `_HR_L4_NRT_009_212` | Coastal high resolution (BC, Germany): `CHL`, `SPM`, `TUR`, reflectances | ≈ 100 m | 2020 → | [L3](https://data.marine.copernicus.eu/product/OCEANCOLOUR_BLK_BGC_HR_L3_NRT_009_206/description) · [L4](https://data.marine.copernicus.eu/product/OCEANCOLOUR_BLK_BGC_HR_L4_NRT_009_212/description) |
| `OCEANCOLOUR_GLO_BGC_L3_NRT_009_101` | GlobColour L3 daily (ACRI). `cmems_obs-oc_glo_bgc-plankton_nrt_l3-multi-4km_P1D` (`CHL`, PFTs), `-olci-300m`, `-olci-4km`, reflectance, transparency, POC/DOC | 4 km / 300 m | rolling recent weeks | [page](https://data.marine.copernicus.eu/product/OCEANCOLOUR_GLO_BGC_L3_NRT_009_101/description) |
| `OCEANCOLOUR_GLO_BGC_L3_MY_009_103` | GlobColour L3 reprocessed. `cmems_obs-oc_glo_bgc-plankton_my_l3-multi-4km_P1D` and the same families | 4 km / 300 m | Sep 1997 → | [page](https://data.marine.copernicus.eu/product/OCEANCOLOUR_GLO_BGC_L3_MY_009_103/description) |
| `OCEANCOLOUR_GLO_BGC_L4_NRT_009_102` | GlobColour L4. `..._nrt_l4-gapfree-multi-4km_P1D` (`CHL`), `..._nrt_l4-multi-4km_P1M`, `PP` | 4 km | rolling recent months | [page](https://data.marine.copernicus.eu/product/OCEANCOLOUR_GLO_BGC_L4_NRT_009_102/description) |
| `OCEANCOLOUR_GLO_BGC_L4_MY_009_104` | GlobColour L4 reprocessed. `cmems_obs-oc_glo_bgc-plankton_my_l4-gapfree-multi-4km_P1D`, `..._l4-multi-4km_P1M`, daily climatology, `PP` | 4 km | Sep 1997 → | [page](https://data.marine.copernicus.eu/product/OCEANCOLOUR_GLO_BGC_L4_MY_009_104/description) |

### Sea surface salinity and currents

| Product | Content (main datasets · variables) | Resolution | Period | Link |
| ------- | ----------------------------------- | ---------- | ------ | ---- |
| `MULTIOBS_GLO_PHY_SSS_L3_MYNRT_015_014` | SMOS L3 (CATDS), ascending and descending passes. `cmems_obs-mob_glo_phy-sss_mynrt_smos-{asc,des}_P1D` · `Sea_Surface_Salinity`, `_Error`, `_QC`, rain-corrected SSS | 0.2°, daily | Jan 2010 → | [page](https://data.marine.copernicus.eu/product/MULTIOBS_GLO_PHY_SSS_L3_MYNRT_015_014/description) |
| `MULTIOBS_GLO_PHY_SSS_L4_MY_015_015` | SMOS + SMAP L4 optimal interpolation (LOPS). `cmems_obs-mob_glo_phy-sal_my_multi-oi_P7D-c` · `sss`, `sst`, `SA`, `CT`, `rho`, `spiciness0` | 0.2° lat × 0.26° lon, weekly | Jun 2010 → Jun 2026 | [page](https://data.marine.copernicus.eu/product/MULTIOBS_GLO_PHY_SSS_L4_MY_015_015/description) |
| `MULTIOBS_GLO_PHY_S_SURFACE_MYNRT_015_013` | Multi-observation L4 SSS and density (CNR), satellite + in situ. `cmems_obs-mob_glo_phy-sss_{my,nrt}_multi_{P1D,P1M}-m` · `sos`, `dos`, errors | 0.125°, daily/monthly | 1993 → | [page](https://data.marine.copernicus.eu/product/MULTIOBS_GLO_PHY_S_SURFACE_MYNRT_015_013/description) |
| `MULTIOBS_GLO_PHY_UV_3D_MYNRT_015_003` | GlobCurrent total surface and 15 m currents: geostrophic (`ugos`) + Ekman (`ue`) + tide (`utide`) = `uo`. `cmems_obs-mob_glo_phy-cur_{my,nrt}_0.125deg_{PT1H-i,P1D-m,P1M-m}` | 0.125°, hourly | 1993 → | [page](https://data.marine.copernicus.eu/product/MULTIOBS_GLO_PHY_UV_3D_MYNRT_015_003/description) |
| `MULTIOBS_GLO_PHY_MYNRT_015_003` | Same title as above, older 0.25° NRT version (`cmems_obs-mob_glo_phy-cur_nrt_0.25deg_*`), retired 2027-01-12; use `_UV_3D_` | 0.25°, hourly | May 2022 → | [page](https://data.marine.copernicus.eu/product/MULTIOBS_GLO_PHY_MYNRT_015_003/description) |

## 3. In situ products

| Product | Content (main datasets · variables) | Resolution | Period | Link |
| ------- | ----------------------------------- | ---------- | ------ | ---- |
| `INSITU_BLK_PHYBGCWAV_DISCRETE_MYNRT_013_034` | Black Sea in situ (IO-BAS), one dataset `cmems_obs-ins_blk_phybgcwav_mynrt_na_irr`, parts `latest`, `monthly`, `history` · `TEMP`, `PSAL`, oxygen (`DOX1`, `DOXY`, `DOX2`), nutrients (`PHOS`, `NTRA`, `SLCA`), `PHPH`, `CPHL`, currents, waves, sea level, each with `_QC` (and `_ADJUSTED` for floats) | irregular, per platform | 1990 → | [page](https://data.marine.copernicus.eu/product/INSITU_BLK_PHYBGCWAV_DISCRETE_MYNRT_013_034/description) |
| `INSITU_GLO_PHYBGCWAV_DISCRETE_MYNRT_013_030` | Global in situ (Ifremer), `cmems_obs-ins_glo_phybgcwav_mynrt_na_irr`, same parts + HF radar parts (`latest-radar-total--<site>`) | irregular | 1990 → | [page](https://data.marine.copernicus.eu/product/INSITU_GLO_PHYBGCWAV_DISCRETE_MYNRT_013_030/description) |
| `INSITU_GLO_PHY_TS_DISCRETE_MY_013_001` | **CORA**: delayed-mode T and S profiles. `cmems_obs-ins_glo_phy-temp-sal_my_cora_irr`; **Easy CORA** `..._easycora_irr` keeps only QC 1–2 and adjusted values | irregular | multi-year, updated twice a year | [page](https://data.marine.copernicus.eu/product/INSITU_GLO_PHY_TS_DISCRETE_MY_013_001/description) |
| `INSITU_GLO_BGC_DISCRETE_MY_013_046` | Delayed-mode BGC: `cmems_obs-ins_glo_bgc-{ox,chl,nut,car}_my_na_irr`, `..._my_easybgc_irr` | irregular | multi-year | [page](https://data.marine.copernicus.eu/product/INSITU_GLO_BGC_DISCRETE_MY_013_046/description) |
| `INSITU_GLO_PHY_TS_OA_NRT_013_002` | ISAS objective analysis of T and S from 013_030 profiles. `cmems_obs-ins_glo_phy-temp-sal_nrt_oa_P1M` | 0.5° at the equator, 187 levels, monthly | Jun 2024 → | [page](https://data.marine.copernicus.eu/product/INSITU_GLO_PHY_TS_OA_NRT_013_002/description) |
| `INSITU_GLO_PHY_TS_OA_MY_013_052` | ISAS analysis of CORA. `cmems_obs-ins_glo_phy-temp-sal_my_cora-oa_P1M` | 0.5°, 187 levels, monthly | 1960 → 2025 | [page](https://data.marine.copernicus.eu/product/INSITU_GLO_PHY_TS_OA_MY_013_052/description) |

**The three parts of a MYNRT product** [3]. `latest` holds daily files of the last 31 days, one folder per day
(`latest/YYYYMMDD/BS_TS_MO_15360_20261120.nc`). `monthly` holds monthly files of the five previous years plus the
current year, one folder per data type and month (`monthly/PF/202610/GL_PR_PF_3902006_202610.nc`). `history`
holds one file per platform with its whole record up to the end of the last month
(`history/PF/GL_PR_PF_3902006.nc`); prefer it when a platform is in both `monthly` and `history`. The files
`index_latest.txt`, `index_monthly.txt`, `index_history.txt` and `index_platform.txt` describe all files without
downloading them.

**File names** read `RR_XX_YY_CODE[_date].nc` [3, 4]: `RR` region (`BS` Black Sea, `GL` global, `MO` Mediterranean),
`XX` geometry (`PR` profiles, `TS` time series), `YY` **data type**: `PF` profiling floats (Argo), `MO` moorings and
fixed buoys, `TS` ship underway and thermosalinographs, `CT` ship CTDs, `BO` bottle samples, `GL` gliders, `DB`
drifting buoys, `XB` XBT/XCTD, `FB` ferryboxes, `TG` tide gauges, `RF` river flows, `HF` HF radars, `AD` ADCP,
`TX` thermistor chains, `XX` not yet identified.

**Argo oxygen and quality flags** (general rules in
[observations](../scientific-knowledge/ocean/evaluation/observations.md)). Oxygen is `DOX2` in µmol/kg (`DOX1` is mL/L,
`DOXY` mmol/m³) [5]. The Black Sea `history` part holds all three variables [1], so check the unit before merging
sources. Use `DOX2_ADJUSTED` (or `DOXY_ADJUSTED`) whenever it exists: compared with Winkler data, unadjusted Argo oxygen
has a median bias of 10–12 µmol/kg, adjusted oxygen 1–2 µmol/kg [8]. `<PARAM>_DM` tells the data mode (`R` real time,
`A` adjusted in real time, `D` delayed mode) [4]. Keep QC flags **1 (good) and 2 (probably good)**; 3 and 4 are bad, 8
interpolated, 9 missing, 7 a nominal value such as a sensor target depth [4]. Profiling floats are delivered as
synthetic profiles; `PRES_CORE = 1` marks the core T/S levels [3].

## 4. Multi-observation references

| Product | Content (main datasets · variables) | Resolution | Period | Link |
| ------- | ----------------------------------- | ---------- | ------ | ---- |
| `MULTIOBS_GLO_PHY_TSUV_3D_MYNRT_015_012` | **ARMOR3D**: T, S, height, geostrophic currents and MLD from satellites + in situ. `cmems_obs-mob_glo_phy_{my,nrt}_0.125deg_{P1D,P1M}-m` · `to`, `so`, `zo`, `ugo`, `vgo`, `mlotst` | 0.125°, 50 levels | 1993 → | [page](https://data.marine.copernicus.eu/product/MULTIOBS_GLO_PHY_TSUV_3D_MYNRT_015_012/description) |
| `MULTIOBS_GLO_PHY_UVW_3D_MYNRT_015_007` | **OMEGA3D** quasi-geostrophic 3D currents including `wo`. `cmems_obs-mob_glo_phy-uvw_{my,nrt}_0.25deg_P7D-i` | 0.25°, 75 levels, weekly | 1993 → | [page](https://data.marine.copernicus.eu/product/MULTIOBS_GLO_PHY_UVW_3D_MYNRT_015_007/description) |
| `MULTIOBS_GLO_BGC_3D_MY_015_010` | 3D chlorophyll, POC, `bbp`, PAR from satellite + BGC-Argo (LOV). `cmems_obs-mob_glo_bgc-chl-poc_my_0.25deg_P7D-m` | 0.25°, 36 levels, weekly | 1998 → 2024 | [page](https://data.marine.copernicus.eu/product/MULTIOBS_GLO_BGC_3D_MY_015_010/description) |
| `MULTIOBS_GLO_BGC_NUTRIENTS_CARBON_PROFILES_MYNRT_015_009` | CANYON neural-network nutrients and carbonate profiles at each Argo float with oxygen. `cmems_obs-mob_glo_bgc-nut-car_mynrt_irr_i` | per profile | multi-year → | [page](https://data.marine.copernicus.eu/product/MULTIOBS_GLO_BGC_NUTRIENTS_CARBON_PROFILES_MYNRT_015_009/description) |
| `MULTIOBS_GLO_BGC_CARBON_SURFACE_MYNRT_015_008` | Surface carbon (LSCE): `spco2`, `fgco2`, `ph`, `talk`, `tco2`, `omega_ar`, with uncertainties | 0.25°, monthly | 1985 → | [page](https://data.marine.copernicus.eu/product/MULTIOBS_GLO_BGC_CARBON_SURFACE_MYNRT_015_008/description) |

## Good to know

**Find before you download.** `copernicusmarine describe --product-id <ID>` (or `--dataset-id`, or
`--contains <text>`) needs no login and lists the datasets, versions, parts, variables, units and coordinates; the
full catalogue (≈ 180 MB of JSON, about 25 s) comes from `describe` without options [1, 2]. The name of a dataset
encodes its content: `cmems_<mod|obs>_<region>_<theme>_<anfc|my|nrt>_<resolution>_<step>-<m|i>`, where the step
is an ISO 8601 duration (`PT1H`, `P1D`, `P1M`, `P1Y`), `-m` a mean and `-i` an instantaneous field [1].

**Two ways to download** [2]. `copernicusmarine subset -i <dataset> -v <var> -x -X -y -Y -z -Z -t -T` cuts a
region, a depth range and a time window from the cloud (ARCO) copy and writes one NetCDF or Zarr file.
`copernicusmarine get -i <dataset>` downloads the original files; filter them with `--filter "*2021*"` (glob) or
`--regex ".*_2021(0[1-6]).*\.nc"`, and use `--dry-run` or `--create-file-list` to see the selection first. For in
situ products, add `--dataset-part latest|monthly|history`, and `--index-parts` to fetch only the index files.
`subset` also works on in situ data with `--platform-id <code>___<type>` (e.g. `___PF`), and returns a table (CSV,
Parquet) or one NetCDF per platform, with a `_QC` variable next to each measured one [2].

**Versions change.** The toolbox picks the default version of a dataset and logs it ("Selected dataset version"); pin it
with `--dataset-version 202611` for a reproducible pipeline, and write the version next to every result [2]. The
analysis-forecast archives are sliding windows (the Black Sea one starts in Nov 2024 today), and the multi-year products
end with monthly **interim** data that extend the reanalysis to the previous month [7]. Older scripts that used separate
`..._myint_...` dataset identifiers for GLORYS no longer match the catalogue: the interim period is inside
`cmems_mod_glo_phy_my_0.083deg_P1D-m` [1].

**Pitfalls.**

- **Oxygen units differ**: models give `o2` in mmol/m³, Argo `DOX2` in µmol/kg [1, 5]. Convert with the in situ density
  computed from T and S (see [seawater](../scientific-knowledge/ocean/physics/seawater.md)), never by assuming 1000
  kg/m³.
- **SST in kelvin**: `analysed_sst` and `adjusted_sea_surface_temperature` are in K; model `thetao` in °C [1].
  OSTIA and the Black Sea NRT L4 give the **foundation** temperature (`sea_surface_foundation_temperature`) [1].
- **L3 vs L4**: L3 has gaps (clouds, swaths, tracks) and must be compared on its own pixels; L4 is interpolated, so
  its small scales and its values far from observations come from the method, not from data. Use `analysis_error`,
  `CHL_uncertainty` or `L3L4MASK` to see which L4 pixels were observed.
- **Satellite quality flags**: L3 SST files carry `quality_level` and `l2p_flags`, ocean-colour files `flags`,
  `QI_*` or `SENSORMASK` [1]; read the product manual for the threshold before averaging.
- **Sea level**: `sla` is relative to the 1993–2012 mean, `adt = sla + mdt` [1]; compare model `zos` with `adt`
  after removing the spatial mean of both, since the reference surfaces differ.
- **Chlorophyll from floats**: in the Black Sea, high CDOM and anoxia bias BGC-Argo fluorescence; the BLK MFC
  corrects it (Ricour et al. 2021, as cited in [6]) before validation.
- **Model `o2b`** (Black Sea) is bottom oxygen on the north-western shelf, a 2D field [6].
- **In situ depth**: in `subset` outputs of sparse data, depth may come from pressure with 1 dbar = 1 m
  (`is_depth_from_producer`) [2].

## Sources

[1] Copernicus Marine Service. (2026). Copernicus Marine catalogue, read with `copernicusmarine describe` (toolbox
2.5.1), and product pages. https://data.marine.copernicus.eu/products (accessed 2026-12-01)

[2] Copernicus Marine Service. (2026). Copernicus Marine Toolbox documentation: `get` and `subset` usage, quick
overview. https://toolbox-docs.marine.copernicus.eu/en/stable/ (accessed 2026-12-01)

[3] Copernicus Marine In Situ TAC. (2026). Product User Manual for INSITU_..._PHYBGCWAV_DISCRETE_MYNRT_013_030 to
013_036 (CMEMS-INS-PUM-013-030-036, issue 2.4). https://documentation.marine.copernicus.eu/PUM/CMEMS-INS-PUM-013-030-036.pdf
(accessed 2026-12-01)

[4] Copernicus Marine In Situ TAC. (2025). Copernicus Marine In Situ NetCDF Format Manual, version 2.1.0.
https://doi.org/10.13155/59938 (accessed 2026-12-01)

[5] Copernicus Marine In Situ TAC. (2024). Copernicus Marine In Situ TAC – physical parameters list, version 3.3.0.
https://doi.org/10.13155/53381 (accessed 2026-12-01)

[6] Vandenbulcke, L., Grégoire, M., Peneva, E., et al. (2026). Quality Information Document for
BLKSEA_ANALYSISFORECAST_BGC_007_010 (CMEMS-BLK-QUID-007-010, issue 6.1). Copernicus Marine Service.
https://documentation.marine.copernicus.eu/QUID/CMEMS-BLK-QUID-007-010.pdf (accessed 2026-12-01)

[7] Vandenbulcke, L., Mouchet, A., & Grégoire, M. (2023). Quality Information Document for
BLKSEA_MULTIYEAR_BGC_007_005 (CMEMS-BLK-QUID-007-005, issue 1.0). Copernicus Marine Service.
https://documentation.marine.copernicus.eu/QUID/CMEMS-BLK-QUID-007-005.pdf (accessed 2026-12-01)

[8] Gouretski, V., Cheng, L., Du, J., et al. (2024). A consistent ocean oxygen profile dataset with new quality control
and bias assessment. Earth System Science Data, 16, 5503–5530. https://doi.org/10.5194/essd-16-5503-2024
