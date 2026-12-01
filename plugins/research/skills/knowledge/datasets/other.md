# Other open ocean datasets

**Last checked: 2026-12-02** · 27 sources

## In short

Beyond Copernicus Marine ([cmems.md](cmems.md)) and ECMWF ([ecmwf.md](ecmwf.md)), an ocean modeller relies on a few
open references: Argo floats and the World Ocean Database for profiles, the World Ocean Atlas and EN4 for gridded
temperature and salinity, GLODAP for carbon and nutrients from bottles, NASA and ESA for satellite records, ECCO,
ORAS5 and SODA for ocean reanalyses, GEBCO and EMODnet for bathymetry, GRDC for rivers and CMIP6 for climate models.
Each table gives the current version, what it holds and what it is good for. The one number to remember: after
delayed-mode adjustment, Argo is accurate to 0.002 °C in temperature and 0.01 in salinity [1], so a model error
smaller than that cannot be measured with floats.

> **Keep this file up to date.** If the date above is more than six months old, launch an agent to check every
> version and link against the official pages, and propose the changes through a pull request.

In the tables, "→" means that the dataset is still updated. Read
[observations](../scientific-knowledge/ocean/evaluation/observations.md) for quality flags, adjusted variables and
observation errors in general.

## 1. In situ profiles and climatologies

| Dataset | Content | Resolution | Period | Link |
| ------- | ------- | ---------- | ------ | ---- |
| **Argo GDAC** (Coriolis and US GODAE) | Every Argo file: profiles, trajectories, metadata, technical data, NetCDF. Core floats sample T and S from 0 to 2000 dbar every 10 days; Deep Argo to 6000 dbar; BGC-Argo adds oxygen, nitrate, pH, chlorophyll fluorescence, backscatter and irradiance [1]. Folders `dac/` (per float), `geo/` (per basin and day), `latest_data/`, `aux/`, plus index files and a greylist [2] | one profile per cycle, ≈ 10 days | 1999 → | [Coriolis](https://data-argo.ifremer.fr) · [US GODAE](https://nrlgodae1.nrlmry.navy.mil/pub/outgoing/argo) · [access](https://www.argodatamgt.org/DataAccess.html) |
| Argo synthetic (S) profiles | Built by the GDACs from the core file (CTD) and the BGC file: all BGC parameters interpolated on one vertical axis with T and S [1] | per profile | BGC floats | [user manual](https://dx.doi.org/10.13155/29825) |
| **World Ocean Database** WOD23 (NCEI) | Largest uniformly formatted, quality-controlled collection of profiles: T, S, O₂, nutrients, tracers, plankton, chlorophyll; observed and standard levels, with QC flags. 18.6 million casts, 3.13 billion measurements; quarterly updates between major releases [3] | per cast | 1772 → | [page](https://www.ncei.noaa.gov/products/world-ocean-database) · [WODselect](https://www.ncei.noaa.gov/access/world-ocean-database-select/dbsearch.html) |
| **World Ocean Atlas** WOA23 | Objectively analysed climatologies of T, S, O₂ (with AOU and saturation), nitrate, phosphate, silicate, from WOD23; annual, seasonal and monthly, with standard deviation and number of observations [4] | T, S: 0.25° and 1°, 102 levels to 5500 m (monthly: 57 levels to 1500 m); O₂ and nutrients: 1° only | T, S: 7 decades 1955–2022 and normals 1971–2000, 1981–2010, 1991–2020; O₂, nutrients: 1965–2022 | [page](https://www.ncei.noaa.gov/products/world-ocean-atlas) |
| WOA18 (previous) | Same fields from WOD18; T and S from 6 decades 1955–2017 [5] | 0.25°, 1° | 1955–2017 | [page](https://www.ncei.noaa.gov/products/world-ocean-atlas) |
| **GLODAPv3** (2026) | Bottle data, surface to bottom, 1181 cruises (57 new since v2.2023). 13 core variables (T, S, O₂, nitrate, silicate, phosphate, DIC, alkalinity, CFC-11, CFC-12, CFC-113, CCl₄, SF₆) quality-controlled for systematic offsets between cruises; consistent to 0.0013 in S, 0.7 % in O₂, 0.4–0.5 % in nutrients, 1.2 and 1.4 µmol/kg in DIC and alkalinity; pH and fCO₂ included but not adjusted; per-cruise uncertainties [6, 7] | per bottle | 1972–2023 | [page](https://glodap.info/index.php/merged-and-adjusted-data-product-v3/) |
| GLODAPv2.2023 | Previous product: > 1.4 million samples, 1108 cruises, 13 core variables; consistent to 0.005 in S, 1 % in O₂, 2 % in nutrients, 4 µmol/kg in DIC and alkalinity, 0.01–0.02 in pH [8] | per bottle | 1972–2021 | [page](https://glodap.info/index.php/merged-and-adjusted-data-product-v2-2023/) |
| GLODAPv2.2016b mapped | Gap-filled climatology (DIVA) with error fields [7] | 1°, 33 depth surfaces | climatology | [page](https://glodap.info/index.php/mapped-data-product/) |
| **EN4** EN.4.2.2 (Met Office) | Quality-controlled T and S profiles (Argo, ASBO, GTSPP, WOD18) and monthly objective analyses; four ensemble members, one per set of XBT/MBT bias corrections [9] | analyses 1°, 42 levels, monthly | 1900 → (≈ 1 month lag) | [page](https://www.metoffice.gov.uk/hadobs/en4/) |
| **OceanSITES** | Long-term deep-water reference stations (moorings and ship time series), from the air–sea interface down to 5000 m; the undated About page counts about 30 surface and 30 subsurface arrays [10] | time series per site | 1999 → | [data](https://ocean-ops.org/oceansites/data/index.html) · [NDBC THREDDS](https://dods.ndbc.noaa.gov/thredds/catalog/oceansites/catalog.html) |
| **SeaDataNet** | European in situ data from more than 110 data centres in 35 countries (CDI catalogue); T and S aggregated collections and climatologies (DIVA, DIVAnd) for the Arctic, Baltic, Black Sea, Mediterranean, North Sea, North Atlantic and the global ocean, last release SeaDataCloud V1 (2019) [11] | regional grids | multi-decadal | [search](https://cdi.seadatanet.org/search) · [climatologies](https://www.seadatanet.org/Products/Climatologies) |
| **EMODnet Chemistry** | Validated collections v2026 for eutrophication and acidity, contaminants and litter, per region including the Black Sea; DIVAnd climatologies of DIN, phosphate, silicate, chlorophyll a and oxygen [12] | Europe: 0.25°, 102 levels, monthly; per region: ≈ 0.1°, seasonal, 6-year running means (Black Sea 0–200 m) | Europe 1960–2020; regions from the 1960s or 1990s to 2021 | [page](https://emodnet.ec.europa.eu/en/chemistry) · [ERDDAP](https://erddap.emodnet-chemistry.eu/) |

**What each is good for.** Use **Argo** to validate T, S (and O₂ or nitrate with BGC-Argo) in the open ocean after 2005,
prefer **WOD** when you need ship CTDs, bottles and the pre-Argo period, and **WOA** as a climatology for initial and
boundary conditions and to check the mean state of a simulation [4]. **EN4** gives a monthly gridded field since 1900
for long-term T and S, with known bias corrections [9]. **GLODAP** is the reference for the carbonate system and
interior nutrients, since its cruises are cross-calibrated [6, 8]. **OceanSITES** gives the high-frequency time series
at fixed points that floats cannot. **SeaDataNet** and **EMODnet Chemistry** carry the European coastal and shelf data
that global products miss, including the Danube delta and the Black Sea [11, 12].

## 2. Satellite products outside CMEMS

| Dataset | Content | Resolution | Period | Link |
| ------- | ------- | ---------- | ------ | ---- |
| **NOAA OISST** v2.1 | Daily optimum interpolation of satellite, ship, buoy and Argo SST, satellites bias-corrected against buoys; SST, anomaly, error, sea ice [13] | 0.25°, daily | Sep 1981 → | [page](https://www.ncei.noaa.gov/products/optimum-interpolation-sst) |
| **GHRSST** | Common format (GDS 2.2) for L2P, L3 and L4 SST from many producers, with skin, subskin and foundation definitions; catalogue of all products [14] | per product | per product | [ghrsst.org](https://www.ghrsst.org/) |
| GHRSST MUR v4.1 (JPL) | L4 foundation SST, wavelet-based optimal interpolation of night-time infrared and microwave SST plus in situ [15] | 0.01°, daily | Jun 2002 → | [CMR record](https://cmr.earthdata.nasa.gov/search/collections.json?short_name=MUR-JPL-L4-GLOB-v4.1) |
| **ESA SST CCI** CDR v3.0 | Climate record from AVHRR, ATSR and SLSTR infrared and AMSR microwave sensors (AMSR at L2P only): L2P, L3U, L3C and a daily gap-free L4 analysis; CDR to 2021, interim extension (ICDR) from 2022 [16]. The L4 is also in CMEMS ([cmems.md](cmems.md)) | 0.05°, daily | 1980 → | [page](https://climate.esa.int/en/projects/sea-surface-temperature/data/) |
| **ESA Ocean Colour CCI** v6.0 | Merged multi-sensor ocean-colour products (chlorophyll a and others) [16, 17] | 4 km; daily, 8-day and monthly composites | Sep 1997 – Dec 2022 | [page](https://climate.esa.int/en/projects/ocean-colour/data/) · [THREDDS](https://rsg.pml.ac.uk/thredds/catalog-cci.html) · [CEDA](https://doi.org/10.5285/5011d22aae5a4671b0cbc7d05c56c4f0) |
| ESA Sea Level CCI | Merged altimetry: monthly sea-level anomaly grids (v2.0, 1/4°, 1993–2015), global and regional mean sea level, coastal virtual stations (v2.2); continued after 2015 by C3S on the CDS; TOPEX-A drift (1993–1998) not corrected in v2.0 [16] | 0.25°, monthly | 1993–2015 (v2.0) | [page](https://climate.esa.int/en/projects/sea-level/data/) |
| ESA Sea Surface Salinity CCI v5.5 | L-band satellite sea surface salinity, weekly and monthly products, also on a polar 25 km EASE-2 grid [16, 17] | 50 km, sampled on a 0.25° grid; weekly (1-day sampling) and monthly (15-day sampling) | 2010–2023 | [Open Data Portal](https://climate.esa.int/en/data/) · [CEDA](https://catalogue.ceda.ac.uk/uuid/7294d93479654c139770f13fae4142d1/) |
| **NASA OceanColor** (OB.DAAC) | L1 to L3 of SeaWiFS, MODIS (Aqua, Terra), VIIRS (SNPP, NOAA-20, NOAA-21), OLCI, MERIS and PACE (OCI, HARP2, SPEXone); Level 3 global mapped composites; SeaDAS for processing [15] | per sensor | per sensor (PACE OCI L3 from Mar 2024) | [data access](https://www.earthdata.nasa.gov/centers/ob-daac/data-access-tools) |
| **PO.DAAC** (NASA JPL) | NASA physical oceanography archive in the cloud (`POCLOUD`): GHRSST products such as MUR, and the ECCO datasets [15, 18] | per product | per product | [Earthdata search](https://search.earthdata.nasa.gov) |

**What each is good for.** **OISST** is the standard daily SST for anomalies, [marine
heatwaves](../scientific-knowledge/phenomena/marine-heatwaves.md) and indices since 1981 [13]; **SST CCI** is the long,
stable record for trends, but its L4 gap filling smooths features to scales typically coarser than 15 km [16]; **MUR**
gives the finest grid for fronts and coastal SST [15]. For chlorophyll, **OC-CCI** is the merged climate record and
**OB.DAAC** gives single sensors, including the hyperspectral PACE.

## 3. Ocean reanalyses and state estimates

| Dataset | Content | Resolution | Period | Link |
| ------- | ------- | ---------- | ------ | ---- |
| **ECCO V4r4** (NASA JPL, MIT) | Adjoint-based state estimate: MITgcm fitted to data by adjusting initial conditions, forcing and mixing parameters, so it has no unidentified sources of heat or salt and its budgets close [18, 19] | 1° LLC90 grid (22–110 km), vertical spacing from 10 m at the surface to 457 m; hourly, daily and monthly on the native grid, monthly on a 0.5° lat–lon grid | 1992–2017 | [page](https://www.ecco-group.org/products-ECCO-V4r4.htm) |
| **ORAS5** (ECMWF OCEAN5) | NEMO 3.4 + LIM2 sea ice, 3D-Var NEMOVAR assimilation of T, S profiles, sea-level anomaly and sea ice; 5 members, one in the CDS; consolidated (ERA-40 to 1978, then ERA-Interim) to 2014, operational from 2015, CC-BY-4.0 [20, 21] | ORCA025 (≈ 0.25°), 75 levels, monthly | CDS: Jan 1958 → (reanalysis proper from 1979, 1958–1978 is a spin-up) | [CDS](https://cds.climate.copernicus.eu/datasets/reanalysis-oras5) · [ECMWF](https://www.ecmwf.int/en/forecasts/dataset/ocean-reanalysis-system-5) |
| **SODA3** 3.15.2 (UMD) | GFDL MOM5/SIS1 with ERA5 forcing, 5-day outputs [22] | 0.25°, 50 levels | 1980–2024 | [page](https://www.soda.umd.edu/) |
| SODA4 4.15.2 | Same system, eddy-resolving, 1 m near-surface levels [22] | 0.1°, 75 levels | 1980–2024 | [page](https://www.soda.umd.edu/) |

**What each is good for.** **ECCO** is the choice for budgets (heat, salt, volume) and adjoint sensitivity, since it
is a free model run fitted to data; use the native grid for closed budgets [18, 19]. **ORAS5** is the operational
reference for climate monitoring and initialising seasonal forecasts [20]; it is also one of the three members of
the CMEMS multi-reanalysis ensemble ([cmems.md](cmems.md)). **SODA4** suits coastal and strait studies at 0.1° [22].

## 4. Bathymetry, rivers and climate models

| Dataset | Content | Resolution | Period | Link |
| ------- | ------- | ---------- | ------ | ---- |
| **GEBCO_2026** | Global ocean and land elevation in metres (SRTM15+ base + Seabed 2030 regional grids), with a Type Identifier (TID) grid of the source of each cell; ice-surface and sub-ice versions; NetCDF, GeoTIFF, OPeNDAP at CEDA; public domain [23] | 15 arc-seconds (43200 × 86400), pixel-centre registered | new grid every year (April 2026) | [page](https://www.gebco.net/data-products/gridded-bathymetry-data) · [area download](https://download.gebco.net) |
| **EMODnet Bathymetry** DTM 2024 | Harmonised digital terrain model of the European seas (including the Black Sea) from surveys and composite DTMs, depths to Lowest Astronomical Tide; source-reference layer; HR-DTMs of selected areas; WMS, WCS [24] | 1/16 arc-minute (≈ 115 m); HR-DTMs 1/32 to 1/512 arc-minute | release 2024 | [page](https://emodnet.ec.europa.eu/en/bathymetry) |
| **GRDC** (WMO, BfG) | In situ river discharge time series, daily and monthly (monthly means of the daily values), from national services; licences set per country [25] | per gauging station | per station | [data portal](https://portal.grdc.bafg.de/) |
| **CMIP6** on ESGF | Coupled model output: DECK and historical runs (1850–2014), ScenarioMIP scenarios and the other endorsed MIPs; outputs follow the central CMIP6 data request [26] | per model | historical 1850–2014; scenarios 2015–2100 | [ESGF Metagrid](https://aims2.llnl.gov) · [ESGF](https://esgf.llnl.gov/) |

**What each is good for.** **GEBCO** is the default global bathymetry for a model grid; check the TID grid to see which
cells come from surveys and which are interpolated [23]. **EMODnet** is better on European shelves, from real surveys
[24]. **GRDC** gives the observed discharge of the major rivers (the Danube for the Black Sea) to force
or check river inputs [25]. **CMIP6** gives the scenarios and the boundary conditions of downscaling studies [26].

## Good to know

**Access tools.** **ERDDAP** subsets tables and grids by URL and returns them in common file formats; Argo
(`erddap.ifremer.fr`), OISST and EMODnet Chemistry have one [2, 12, 13]. **THREDDS** catalogues give OPeNDAP access to
NetCDF without downloading the files (Argo and OceanSITES at Ifremer, OC-CCI at PML) [2, 10, 16]. **argopy** (v1.5.0)
fetches Argo data in Python as xarray from the Ifremer ERDDAP (default), a GDAC (`src='gdac'`) or Argovis (QC 1 only);
`DataFetcher().region(...)`, `.float(...)` or `.profile(...)` [27]. The Argo GDAC can also be mirrored with `rsync
vdmzrs.ifremer.fr::argo/` or `aws s3 sync --no-sign-request s3://argo-gdac-sandbox/pub/dac/...` [2]. GLODAP has a Python
package `glodap` (pip, conda) [7]. ECCO Drive needs a free NASA Earthdata login, and was offline on 2026-12-02 (IT
security issue); daily fields are also on the NAS ECCO Data Portal and PO.DAAC [18].

**Licences and citation.** Argo: cite the monthly GDAC snapshot DOI (`10.17882/42182`) [2]. WOD and WOA: public use
without restriction [3]. EN4: non-commercial government licence [9]. GEBCO: public domain, cite the year's DOI [23].
SST CCI and ORAS5: CC-BY 4.0 [16, 20]. GLODAP: read the data use statement of each version [7]. GRDC: non-commercial
and no redistribution by default, wider rights where a country licence allows them [25]. ECCO asks to cite both the
dataset and the journal reference [18].

**Versions.** Write the version next to every result: WOA23 v1.1 for oxygen (May 2024) differs from v1.0 by a small
change in the float O₂ adjustment [4]; GLODAPv3 (2026, described in a preprint under review) supersedes v2.2023, and
its pH is no longer adjusted [6, 7, 8]; OISST v2.1 replaced v2 in 2020 and changed its inputs from 2016 on, then again
in 2021 (v2.1a) and 2023 (v2.1b) [13]; EN4 gives a preliminary (`.p.`) file the month after, then a final (`.f.`)
file one month later [9]; GEBCO changes every year [23]; NASA announced the end of Terra observations (MODIS-Terra)
on 1 December 2026 [15].

**Pitfalls.**

- **EN4 relaxes to climatology**: where data are missing, the analysis returns to the 1971–2000 climatology; check
  the observation weights before computing a trend [9].
- **WOA mixes temperature scales**: NCEI's WOA FAQ states that WOA18 in situ temperatures stay on their original
  scale (IPTS-48, IPTS-68, ITS-90), differences of about 0.01 °C, and that salinity is on PSS-78 [4]; the WOA23
  documents do not restate it [4, 5]. WOA gives in situ temperature, not potential or Conservative Temperature [5]
  (see [seawater](../scientific-knowledge/ocean/physics/seawater.md)).
- **WOA oxygen and nutrients** exist only on the 1° grid and the 1965–2022 "all" period (O₂ also 1971–2000) [4]; do
  not compare them with a single year.
- **Argo files**: core and BGC parameters sit in separate files with different vertical sampling; use the S-profile
  for co-located O₂, nitrate and T, S [1]. Use adjusted variables and QC 1–2 (see [cmems.md](cmems.md)).
- **Datum**: GEBCO assumes mean sea level (some shallow areas keep another datum) [23]; EMODnet is in Lowest
  Astronomical Tide, with its ESRI ASCII tiles also in mean sea level [24]; the difference matters on tidal shelves.
- **GLODAP mapped product** starts at 20° E to keep its boundary on land [7]; roll the longitude before merging.
- **ORAS5 start**: the CDS serves Jan 1958 → [20], but 1958–1978 is a spin-up and the reanalysis proper starts in
  1979 [21] (the ECMWF dataset page gives "from January 1975", the start of the five-member runs); start trends in 1979.
- **ORAS5 after 2015**: the CDS operational product differs from the CMEMS copy, since the forcing and the
  observations differ [20].
- **ECCO on lat–lon grids** does not close budgets exactly; use the native LLC90 fields for transports [18].
- **WOD downloads** from WODselect stay on the server for 3 days only [3].

## Sources

[1] Wong, A. P. S., Wijffels, S. E., Riser, S. C., et al. (2020). Argo data 1999–2019: Two million temperature-salinity
profiles and subsurface velocity observations from a global array of profiling floats. Frontiers in Marine Science, 7,
700. https://doi.org/10.3389/fmars.2020.00700

[2] Argo Data Management Team. (2026). Data access: GDAC ftp, https and s3, DOI, rsync, ERDDAP and THREDDS. Argo
Program. https://www.argodatamgt.org/DataAccess.html and https://argo.ucsd.edu/data/data-from-gdacs/ (accessed 2026-12-01)

[3] NOAA NCEI. (2026). World Ocean Database. https://www.ncei.noaa.gov/products/world-ocean-database (accessed 2026-12-01)

[4] Reagan, J. R., Garcia, H. E., Boyer, T. P., et al. (2024). World Ocean Atlas 2023: Product Documentation. NOAA
NCEI. https://www.ncei.noaa.gov/data/oceans/woa/WOA23/DOCUMENTATION/WOA23_Product_Documentation.pdf, with the WOA page
and its FAQ https://www.ncei.noaa.gov/products/world-ocean-atlas (accessed 2026-12-02)

[5] Locarnini, R. A., Mishonov, A. V., Baranova, O. K., et al. (2018; 2024). World Ocean Atlas 2018 and World Ocean
Atlas 2023, Volume 1: Temperature. NOAA Atlas NESDIS 81 and 89. https://doi.org/10.25923/e5rn-9711 and
https://doi.org/10.25923/54bh-1613

[6] Lange, N., Lauvset, S. K., Carter, B. R., et al. (2026). The Global Ocean Data Analysis Project version 3
(GLODAPv3) – an internally consistent biogeochemical data product for the world ocean. Earth System Science Data
Discussions (preprint under review). https://doi.org/10.5194/essd-2026-496

[7] GLODAP. (2026). Global Ocean Data Analysis Project: GLODAPv3, v2.2023 and mapped data product pages.
https://glodap.info/ (accessed 2026-12-02)

[8] Lauvset, S. K., Lange, N., Tanhua, T., et al. (2024). The annual update GLODAPv2.2023: the global interior ocean
biogeochemical data product. Earth System Science Data, 16, 2047–2072. https://doi.org/10.5194/essd-16-2047-2024

[9] Killick, R. (2021). EN.4.2.2 Product User Guide, v1.0. Met Office Hadley Centre.
https://www.metoffice.gov.uk/hadobs/en4/EN.4.2.2_Product_User_Guide_v1.0.pdf, with https://www.metoffice.gov.uk/hadobs/en4/
(accessed 2026-12-01)

[10] OceanSITES. (2026). About OceanSITES and OceanSITES data. https://ocean-ops.org/oceansites/about.html and
https://ocean-ops.org/oceansites/data/index.html (accessed 2026-12-02)

[11] SeaDataNet. (2026). SeaDataNet home and Climatologies pages. https://www.seadatanet.org/Products/Climatologies
(accessed 2026-12-01)

[12] EMODnet. (2026). EMODnet Chemistry. https://emodnet.ec.europa.eu/en/chemistry (accessed 2026-12-01)

[13] NOAA NCEI. (2026). Optimum Interpolation Sea Surface Temperature (OISST) v2.1.
https://www.ncei.noaa.gov/products/optimum-interpolation-sst (accessed 2026-12-01)

[14] GHRSST. (2026). Group for High Resolution Sea Surface Temperature, and The Recommended GHRSST Data Specification
(GDS) 2.2r0. https://www.ghrsst.org/ and https://ghrsst.github.io/GDS/ (accessed 2026-12-02)

[15] NASA Earthdata. (2026). OB.DAAC data access tools page, and CMR collection and granule records of
MUR-JPL-L4-GLOB-v4.1 and PACE_OCI_L3M. https://www.earthdata.nasa.gov/centers/ob-daac/data-access-tools and
https://cmr.earthdata.nasa.gov/search/ (accessed 2026-12-02)

[16] ESA Climate Change Initiative. (2026). Data pages of the SST, Ocean Colour, Sea Level and Sea Surface Salinity
projects. https://climate.esa.int/en/projects/ (accessed 2026-12-01)

[17] CEDA. (2026). Catalogue records of Ocean_Colour_cci v6.0 (4 km) and Sea_Surface_Salinity_cci v5.5.
https://doi.org/10.5285/5011d22aae5a4671b0cbc7d05c56c4f0 and https://doi.org/10.5285/7294d93479654c139770f13fae4142d1
(accessed 2026-12-02)

[18] ECCO Consortium. (2026). All ECCO products and ECCO Version 4 Release 4 pages, with Wang, O., Fukumori, I., &
Fenty, I. (2020), ECCO Version 4 Release 4 User Guide. https://www.ecco-group.org/products.htm and
https://www.ecco-group.org/docs/v4r4_user_guide.pdf (accessed 2026-12-02)

[19] Forget, G., Campin, J.-M., Heimbach, P., et al. (2015). ECCO version 4: an integrated framework for non-linear
inverse modeling and global ocean state estimation. Geoscientific Model Development, 8, 3071–3104.
https://doi.org/10.5194/gmd-8-3071-2015

[20] Copernicus Climate Change Service. (2026). ORAS5 global ocean reanalysis monthly data from 1958 to present, CDS
catalogue entry. https://cds.climate.copernicus.eu/datasets/reanalysis-oras5 (accessed 2026-12-01)

[21] Zuo, H., Balmaseda, M. A., Tietsche, S., et al. (2019). The ECMWF operational ensemble reanalysis–analysis system
for ocean and sea ice: a description of the system and assessment. Ocean Science, 15, 779–808.
https://doi.org/10.5194/os-15-779-2019

[22] University of Maryland. (2026). SODA: Simple Ocean Data Assimilation. https://www.soda.umd.edu/ (accessed 2026-12-01)

[23] GEBCO. (2026). Gridded bathymetry data and GEBCO_2026 Grid pages. https://www.gebco.net/data-products/gridded-bathymetry-data
(accessed 2026-12-01)

[24] EMODnet. (2026). EMODnet Bathymetry. https://emodnet.ec.europa.eu/en/bathymetry (accessed 2026-12-01)

[25] Global Runoff Data Centre. (2026). GRDC home, data portal and data policy pages. https://grdc.bafg.de/ (accessed
2026-12-02)

[26] Eyring, V., Bony, S., Meehl, G. A., et al. (2016). Overview of the Coupled Model Intercomparison Project Phase 6
(CMIP6) experimental design and organization. Geoscientific Model Development, 9, 1937–1958.
https://doi.org/10.5194/gmd-9-1937-2016

[27] Argopy Developers. (2026). argopy 1.5.0 documentation: data sources.
https://argopy.readthedocs.io/en/latest/user-guide/fetching-argo-data/data_sources.html (accessed 2026-12-01)
