# Atlantic Meridional Overturning Circulation (AMOC)

**Last checked: 2026-12-01** · 10 sources

## In short

The AMOC is the zonally integrated circulation of the Atlantic: warm upper water flows north, loses heat at high
latitudes, becomes dense and returns south at depth as North Atlantic Deep Water (NADW) [1, 2]. It carries heat
northward at every latitude of the Atlantic, even in the South Atlantic, which no other basin does [1, 2]. It is
measured continuously at 26.5°N since 2004 (RAPID), where it averages 17.1 ± 3.2 Sv (mean ± SD of monthly values,
2004–2024) and carries about 1.25 PW [1, 3, 9]. Climate models project a decline over the 21st century in every scenario
(very likely), but with low confidence in its size and timing [7]. The number to remember is **17 Sv at 26.5°N**: the
first check of any model.

---

## 1. Mechanism

**Two limbs joined by water-mass transformation.** The Gulf Stream and North Atlantic Current carry warm, salty water
north; buoyancy loss and mixing in the subpolar seas make it sink [1]. At 26.5°N the northward flow is mostly in the
Florida Straits, NADW flows south between about 1,000 and 5,000 m, and Antarctic Bottom Water (1–3 Sv) flows north below
[2]. NADW groups Labrador Sea Water and the denser Overflow Waters from the Nordic Seas, which spill over the
Greenland–Iceland–Scotland Ridge [1]. Convection is in [mixing](../ocean/physics/mixing.md), the global two-cell picture
in [global ocean](../ocean/regions/global-ocean.md).

**The overturning happens mostly east of Greenland, not in the Labrador Sea.** The first 21 months of OSNAP (2014–2016)
gave 15.6 ± 0.8 Sv of overturning across OSNAP East (Greenland–Scotland) against 2.1 ± 0.3 Sv across OSNAP West
(Labrador Sea), about 7 times less, and OSNAP East explains 88 % of the variance [4]. Labrador Sea mixed layers reached
1,500–2,000 m in those winters, yet little overturning occurred there, supporting a disconnect between local formation
and export [4]; IPCC AR6 sees this as questioning the convection–AMOC link many models and proxies assume [7].

**Closed through the Southern Ocean.** Deep water returns to the surface mainly along isopycnals pulled up by the
westerlies around Antarctica, and the Atlantic convects because it is saltier than the Pacific [1].

**The overturning streamfunction.** At a given latitude, the AMOC is described by the meridional transport integrated
across the basin and accumulated from the surface, in Sverdrups (1 Sv = 10⁶ m³/s) [2]:

$$\Psi(z) = \int_z^0 \int_{x_w}^{x_e} v(x, z')\, dx\, dz', \qquad \mathrm{MOC}_z = \max_z \Psi(z)$$

In the subpolar gyre, warm northward and cold southward flows sit at the same depth on opposite sides of the basin, so
the transport is accumulated by density instead, $\Psi(\sigma)$, and $\mathrm{MOC}_\sigma = \max_\sigma \Psi(\sigma)$
[2, 4]. Across OSNAP the overturning is 14.9 Sv in density space but only 8.0 ± 0.7 Sv in depth space [2]. In the
subtropics, isopycnals are nearly flat and the two definitions almost agree [4]. Density coordinates are explained in
[isopycnals](../ocean/physics/isopycnals.md).

**Wind drives the fast variability, density the slow one.** Within a year, variability mostly responds to the wind
(Ekman); on interannual to decadal scales it is geostrophic, set by density on the western boundary [1] (both balances:
[circulation](../ocean/physics/circulation.md)).

**Heat transport.** Atlantic ocean heat transport is northward everywhere, about 0.5 PW across the equator and about 1
PW near 20°N [1]. At 26.5°N it is 1.25 ± 0.11 PW (2004–2014, error of the mean), with a standard deviation of 0.36 PW
for 10-day values [1, 3]. Across OSNAP it is 0.45 ± 0.02 PW, 73 % of it by the overturning [4].

---

## 2. How it is measured

**Moored arrays measure the transport directly.** The standard method combines full-depth density moorings on both sides
of the basin (thermal wind), current meters at the boundaries, Ekman transport from winds and, at 26.5°N, the Florida
Current from a submarine cable [2, 3]. Each array has its own definition:

| Array            | Since    | Index and definition                                                                  | Mean ± SD (monthly)              |
| ---------------- | -------- | ------------------------------------------------------------------------------------- | -------------------------------- |
| OSNAP (53–60°N)  | Aug 2014 | MOC_σ, maximum of Ψ(σ) across Labrador–Greenland–Scotland; limbs split near σθ = 27.66 kg/m³ | 14.9 ± 4.1 Sv (Sep 2014–May 2016) [2, 4] |
| RAPID 26.5°N     | Apr 2004 | MOC_z = Florida Straits + Ekman + upper mid-ocean, integrated to the depth of max Ψ (≈ 1,100 m) | 17.1 ± 3.2 Sv (2004–2024) [9]    |
| MOVE 16°N        | Feb 2000 | Southward deep transport 1,200–4,950 dbar between 60.5° and 51.5°W; designed for variability, not the mean | 18.0 ± 4.7 Sv (Feb 2000–Jun 2018) [2] |
| SAMBA 34.5°S     | Mar 2009 | Boundary PIES/CPIES; time-mean reference velocity from a model, so the mean depends on it | 14.6 ± 5.4 Sv (Mar 2009–Apr 2017) [2] |

The RAPID components (2004–2024) are Florida Straits 31.7 ± 2.2 Sv, Ekman 3.5 ± 2.0 Sv and upper mid-ocean −17.9 ± 2.8
Sv; the lower limb splits into upper NADW (1,100–3,000 m, −12.0 Sv) and lower NADW (3,000–5,000 m, −5.9 Sv) [9]. The
accuracy is 1.5 Sv for 10-day values and 0.9 Sv for annual values [3].

**What RAPID showed.** The seasonal cycle has a peak-to-peak amplitude of 4.3 Sv, with a maximum in October [2]. The
AMOC dropped by about 30 % in 2009/10 [2], and shifted from 18.8 Sv (2004–2008) to 16.1 Sv after 2008; the decrease was
almost entirely in the lower NADW (3,000–5,000 m) [7]. Over 20 years the trend is about −1 Sv per decade, only just
statistically significant and small compared with the shorter-term variability [8]. Five ship sections had suggested a
near-monotonic decline since 1957, but they had sampled a seasonal peak (1957) and trough (2004); once corrected, only
about 3 Sv of apparent change remains [2].

**Where to get the data.** RAPID: `RAPID_transports_v2024-2.nc` and `RAPID_gridded_v2024-2.nc` after a short form at
[rapid.ac.uk](https://rapid.ac.uk/data/data-download) [9]. OSNAP: monthly MOC, heat and freshwater transports
(2014–2022) at [o-snap.org](https://www.o-snap.org/data-access/) (accessed 2026-12-01).

**Fingerprints and proxies extend the record, with caveats.** Before 2004, the AMOC is inferred from its imprint on SST,
sea level or deep density, and the relation may not be stationary [2]. Caesar et al. use the subpolar "cold blob" SST
minus the global-mean SST, November–May only, as the summer mixed layer caps the signal [5]. Calibrated with 3.8 Sv/K
from CMIP5 models, HadISST gives a weakening of about 3 ± 1 Sv (≈ 15 %) since the mid-20th century [5]. IPCC AR6 lowered
its confidence in such a weakening to low: SST proxies also respond to aerosols, the atmosphere and wind-driven subpolar
gyre changes, and a reconstruction of the Atlantic inflow to the Nordic Seas shows no slowdown over 70–100 years [7].
Trends: [variability](../ocean/physics/variability.md).

---

## 3. Impacts and teleconnections

**Interhemispheric climate.** By carrying about 0.5 PW across the equator, the AMOC keeps the Northern Hemisphere about
2°C warmer than the Southern one and holds the Intertropical Convergence Zone north of the equator [1]. A weaker AMOC
shifts tropical rainfall south and warms the Southern Hemisphere relative to the Northern, the "see-saw" [5, 8].

**Europe.** The AMOC is credited with making northwestern European coasts about 3°C warmer than comparable maritime
climates of western North America (Rhines et al. 2008, as cited in [3]). A weakening AMOC leaves a "cold spot" in the
subpolar Atlantic that makes parts of Europe warm more slowly; models also show less mid-latitude precipitation and
stronger storms in the North Atlantic storm track [7] ([weather systems](../atmosphere/physics/weather-systems.md)). For
a collapse (hosing experiments), northwest European waters cool by several degrees; a gradual weakening may matter less
[8]. See [NAO](north-atlantic-oscillation.md).

**Sea level on the US east coast.** Through the Earth's rotation, a slower AMOC contribution to the Gulf Stream raises
sea level along North America [7]. Tide gauges correlate with the AMOC and the Florida Current, but along-shore winds,
air pressure and river runoff blur the link on interannual and longer scales [2]. In the UK, AMOC weakening could raise
the annual maximum storm surge by up to 25 %, most at some west-coast sites [8].

**Carbon, heat and marine ecosystems.** The AMOC drives the sequestration of carbon and heat in the subsurface ocean
[6]. In the northeast Atlantic, shifts of subpolar waters linked to subpolar gyre dynamics (not the AMOC alone) have
been tied to shifts of plankton, fish, seabirds and tuna, and to cod productivity in the Barents Sea [8].

---

## 4. Does a model reproduce it?

**What CMIP6 gets right and wrong.** The ensemble mean at 26.5°N is 17.7 ± 0.8 Sv, within the RAPID error, but
individual models range from 9.6 to 23 Sv, plus a data-assimilated outlier at +3σ (NorCPM1) [6]; IPCC AR6 quotes
10–31 Sv [7], the upper end matching that outlier (our reasoning). The overturning is too shallow: the ensemble-mean
depth of the maximum is 0.84 km against 1.03 km observed, and the NADW cell ends at 3.12 km against 4.40 km [6]. In
CMIP5, deep convection was too deep, too extensive, too far south and too frequent; these errors remain large in
CMIP6, and many models cannot overflow Nordic Seas water across the ridge, compensating with too much convection in
the Labrador and Irminger Seas [7]. Models underestimate interannual to decadal variability and miss the 2008 shift
[7]. Forced ocean–sea-ice models (OMIP) are weaker than RAPID [10]. Scores: [metrics](../evaluation/metrics.md);
figures: [diagnostics](../ocean/evaluation/diagnostics.md).

| Diagnostic | What a good model shows | How to read it | Example online |
| --- | --- | --- | --- |
| **Mean Ψ(z) profile at 26.5°N** | Maximum ≈ 17 Sv near 1,000–1,100 m; zero crossing near 4,400 m; weak AABW cell (≈ −1 Sv) [6, 9] | Compare strength, depth of the maximum and depth of the zero crossing; a shallow NADW cell is the classic bias [6, 7] | [Weijer et al. 2020, Fig. 1](https://repository.library.noaa.gov/view/noaa/30634/noaa_30634_DS1.pdf): Ψ(z) at 26°N and 34°S for 27 CMIP6 models against RAPID and SAMBA |
| **Component transports at 26.5°N** | Florida Straits ≈ 32 Sv, Ekman ≈ 3.5 Sv, upper mid-ocean ≈ −18 Sv [9] | Sample the model the RAPID way (same components and depths) before comparing; errors can cancel in the total | [RAPID integrated transports, Fig. 1–3](https://rapid.ac.uk/data/integrated-transports): monthly components, layer transports and Ψ(z) for 2004–2024 |
| **Time series, seasonal cycle, variance** | Monthly SD ≈ 3 Sv, seasonal range ≈ 4 Sv peaking in autumn, events like 2009/10 in a hindcast [2, 9] | Correlate a hindcast with RAPID; in a free coupled run compare only statistics (SD, spectrum, seasonal cycle) | [Frajka-Williams et al. 2019, Fig. 4](https://www.frontiersin.org/articles/10.3389/fmars.2019.00260/full): monthly MOC at OSNAP, 26.5°N, 16°N and 34.5°S |
| **Subpolar overturning, east vs west** | MOC_σ ≈ 15 Sv, most across OSNAP East, ≈ 2 Sv in the Labrador Sea [4] | Compute Ψ(σ) on the OSNAP sections; ocean models span ~5–25 Sv there [4] | [Lozier et al. 2019, Fig. 3](https://par.nsf.gov/servlets/purl/10088280): 30-day MOC across the full section, OSNAP West and OSNAP East |
| **Winter mixed-layer depth at formation sites** | Deep mixing confined to the Labrador, Irminger and Nordic Seas, not spread south [7] | Map the winter (DJF) MLD bias against an Argo climatology; too deep or too wide convection often hides a missing overflow [7] | [IPCC AR6 Ch. 9, Fig. 9.5](https://www.ipcc.ch/report/ar6/wg1/downloads/report/IPCC_AR6_WGI_Chapter09.pdf): CMIP6 winter MLD bias against Argo (2000–2019) |
| **Drift in long runs** | AMOC at 26.5°N stable across spin-up cycles of a control or forced run [10] | Plot the annual AMOC maximum against time before using a run; a decline in the first cycle is drift, not a signal [10] | [Tsujino et al. 2020, Fig. 5 and 19](https://gmd.copernicus.org/articles/13/3643/2020/): AMOC at 26.5°N across OMIP spin-up cycles, and the last cycle against RAPID |
| **SST fingerprint** | Subpolar cold patch and Gulf Stream warm patch when the AMOC weakens [5] | Regress SST on the model AMOC; check that the fingerprint is stationary before using it as a proxy [2] | [Caesar et al. 2018, Fig. 2–3](https://mural.maynoothuniversity.ie/13174/1/CL-geography_observed.pdf): SST trends in a 10 km model and in HadISST, and the model's subpolar SST against its AMOC |
| **Projected change** | Decline in all scenarios; −24 % (SSP1-2.6) to −39 % (SSP5-8.5) by 2100 in the CMIP6 mean [7] | Express change relative to the model's own baseline; stronger present-day AMOC usually means a larger decline [6] | [IPCC AR6 Ch. 9, Fig. 9.10](https://www.ipcc.ch/report/ar6/wg1/downloads/report/IPCC_AR6_WGI_Chapter09.pdf): CMIP5 and CMIP6 AMOC time series and the response to freshwater hosing |

**Minimum record length.** Our reasoning: with a monthly SD of 3.2 Sv [9], 12 independent months give a standard error
near 0.9 Sv, correlated months need longer, and the annual measurement error alone is 0.9 Sv [3]. A trend needs decades:
20 years of RAPID give a −1 Sv/decade trend only just significant [8], and IPCC judges the post-2004 record too short to
separate a trend from decadal variability [7]. Compare over the same years (Weijer et al.: 2005–2014) [6].

**Projections and the tipping-point debate.** Using RAPID to constrain an emergent relation between present-day strength
and future decline, most CMIP6 models give a 34–45 % (6–8 Sv) decline by 2100; a smaller group gives at most about 30 %
[6]. IPCC AR6: decline very likely in all SSPs; medium confidence of no abrupt collapse before 2100; low confidence in
the 20th-century change, reconstructed or modelled [7]. Models may be too stable because of tuning and biases, and CMIP6
runs neglect Greenland meltwater [7]. Studies of critical slowing down claim an approaching tipping point, but their
metrics and data are disputed; the RAPID trend (≈ −1 Sv/decade) matches the projected weakening, not the ≈ −4 Sv/decade
a mid-20th-century collapse would require [8].

---

## 5. Pitfalls

- **Units**: CMIP stores the streamfunction (`msftmz`, `msftyz`) in kg/s; 10⁹ kg/s ≈ 1 Sv [6, 7, 10].
- **Depth or density**: at OSNAP, MOC_z gives 8 Sv against 15 Sv for MOC_σ [2]. State which one you compute.
- **Latitude matters**: models often take the maximum near 29°N, RAPID measures at 26.5°N [3]; 26°N and 16°N trended in
  opposite directions in 2004–2017, partly from how each array sets its reference velocity [2].
- **Same definition, same sampling**: RAPID integrates to the depth of the maximum (≈ 1,100 m, or 700 m when no
  intermediate water flows north) [3]; use the same rule and components.
- **Boundary arrays are not the AMOC**: deep western boundary current strength is a poor proxy for the basin-wide
  transport, at 26.5°N and in the Labrador Sea [2].
- **Right total, wrong physics**: a correct 17 Sv can hide too much Labrador and Irminger convection replacing missing
  Nordic overflows [7]; check where the sinking happens.

---

## 6. Sources

[1] Buckley, M. W., & Marshall, J. (2016). Observations, inferences, and mechanisms of the Atlantic Meridional
Overturning Circulation: A review. Reviews of Geophysics, 54(1), 5–63. https://doi.org/10.1002/2015RG000493

[2] Frajka-Williams, E., Ansorge, I. J., Baehr, J., et al. (2019). Atlantic Meridional Overturning Circulation:
Observed transport and variability. Frontiers in Marine Science, 6, 260. https://doi.org/10.3389/fmars.2019.00260

[3] McCarthy, G. D., Smeed, D. A., Johns, W. E., et al. (2015). Measuring the Atlantic Meridional Overturning
Circulation at 26°N. Progress in Oceanography, 130, 91–111. https://doi.org/10.1016/j.pocean.2014.10.006

[4] Lozier, M. S., Li, F., Bacon, S., et al. (2019). A sea change in our view of overturning in the subpolar North
Atlantic. Science, 363(6426), 516–521. https://doi.org/10.1126/science.aau6592

[5] Caesar, L., Rahmstorf, S., Robinson, A., et al. (2018). Observed fingerprint of a weakening Atlantic Ocean
overturning circulation. Nature, 556(7700), 191–196. https://doi.org/10.1038/s41586-018-0006-5

[6] Weijer, W., Cheng, W., Garuba, O. A., et al. (2020). CMIP6 models predict significant 21st century decline of
the Atlantic Meridional Overturning Circulation. Geophysical Research Letters, 47(12), e2019GL086075.
https://doi.org/10.1029/2019GL086075

[7] Fox-Kemper, B., Hewitt, H. T., Xiao, C., et al. (2021). Ocean, cryosphere and sea level change. In Climate
Change 2021: The Physical Science Basis. Contribution of Working Group I to the Sixth Assessment Report of the IPCC
(pp. 1211–1362). Cambridge University Press. https://doi.org/10.1017/9781009157896.011

[8] McCarthy, G. D., Graham, J. A., Hermanson, L., et al. (2025). Climate change impacts on ocean circulation
relevant to the UK and Ireland. MCCIP Science Review 2025. https://doi.org/10.14465/2025.reu05.cir

[9] National Oceanography Centre. RAPID AMOC: Integrated transports and overturning streamfunction, v2024-2.
https://rapid.ac.uk/data/integrated-transports (accessed 2026-12-01)

[10] Tsujino, H., Urakawa, L. S., Griffies, S. M., et al. (2020). Evaluation of global ocean–sea-ice model
simulations based on the experimental protocols of the Ocean Model Intercomparison Project phase 2 (OMIP-2).
Geoscientific Model Development, 13(8), 3643–3708. https://doi.org/10.5194/gmd-13-3643-2020
