# Indian Ocean Dipole

**Last checked: 2026-12-02** · 7 sources

## In short

The Indian Ocean Dipole (IOD) is the coupled ocean–atmosphere mode of the tropical Indian Ocean in which the sea surface
temperature (SST) off Java and Sumatra and the SST of the western basin move in opposite directions [1, 2]. It grows
through a Bjerknes feedback between equatorial winds, the thermocline and coastal upwelling, starts in June–August,
peaks in September–November and collapses in December–February [2]. It is measured by the Dipole Mode Index (DMI), the
SST anomaly of a western box minus that of a south-eastern box [2, 6]. A positive event brings floods to East Africa and
dry, warm conditions to Indonesia and Australia, as in 2019 [3]. The number to remember: the DMI correlates at 0.85 with
the equatorial zonal wind in autumn, but only at 0.45 with [ENSO](el-nino.md) [1].

---

## 1. Mechanism

**A positive event is a cold east and a warm west.** In a positive IOD (pIOD), the sea off Java and Sumatra is
anomalously cool and the tropical western Indian Ocean anomalously warm; a negative IOD (nIOD) is the reverse [2]. Sea
level falls in the east and rises in the central and western basin, and the thermocline moves the opposite way to sea
level [1] (see [variability](../ocean/physics/variability.md), [circulation](../ocean/physics/circulation.md)).

**The Bjerknes feedback amplifies a small perturbation.** The SST dipole changes the zonal sea-level pressure gradient
and drives south-easterly to easterly winds along the equator and the Sumatra–Java coast; there they push water offshore
(Ekman), so cold water upwells, and they raise evaporation [3]. Along the equator, the easterlies carry warm-pool water
westward, and upwelling Kelvin and downwelling Rossby waves sharpen the dipole [3]. Upwelling and entrainment dominate
the heat budget in the east, horizontal advection in the west [1].

**The season locks the IOD to boreal summer and autumn.** The prevailing westerlies keep the eastern thermocline deeper
than the western one, so the air–sea coupling is weak [5]. From late boreal spring, anomalous equatorial winds shoal the
eastern thermocline and the feedback can grow [5]. Events start in June–August, peak in September–November (SON) and
decay quickly in December–February when the monsoon winds reverse [2, 5]. In the PSL HadISST index, the monthly standard
deviation of the DMI rises from 0.26–0.27 °C in January–April to 0.48 °C in October (1950–2025, computed for this file
[6]).

**Positive events are stronger than negative ones.** The DMI is positively skewed [2]. A pIOD lifts the eastern
thermocline, which strengthens the thermocline–SST feedback, whereas an nIOD deepens it and weakens the feedback
[4]. In the PSL series, the skewness of the SON-mean DMI is 0.66 over 1950–2025 (computed for this file [6]).

**ENSO often triggers the IOD, but does not explain all of it.** Through the Walker circulation, El Niño often comes
with a pIOD and La Niña with an nIOD; the opposite pairings are rare [2, 4]. Yet since 1950 "pure" IOD events
slightly outnumber those co-occurring with ENSO (15 against 13 per century) [2], ENSO explains only 20–25 % of the
DMI variance, and the two modes have different spectra [1]. The IOD is a mix of internal dynamics and ENSO forcing
[2]: the 1997 pIOD co-occurred with El Niño, the 2019 pIOD did not [2].

**Extreme events need help from other time scales.** The 2019 pIOD was triggered in May by easterly wind bursts of the
boreal summer intraseasonal oscillation, then pushed to an extreme in SON by warm central-western Pacific SST, itself
strengthened by two Madden–Julian oscillation events [3]. Its monthly DMI rose from 0.7 °C in July to about 2.2 °C in
October in OISSTv2, the largest since the early 1980s; the earlier extremes (1994, 1997, 2006) all came with El Niño
[3].

**Warming makes the mean state look like a positive IOD.** A weaker Walker circulation makes the eastern Indian Ocean
warm less and its thermocline shoal [4]. Most models show no significant change of IOD amplitude, but under RCP8.5
extreme pIODs (defined by rainfall) become almost 3 times more frequent and the asymmetry decreases [4]. The observed
rise of pIOD occurrences over 150 years stabilises once the long-term trend is removed [4].

---

## 2. How it is measured

**The DMI is a west-minus-east SST difference.** It is the SST anomaly averaged over the western tropical Indian Ocean
(WTIO, 50–70°E, 10°S–10°N) minus the one over the south-eastern tropical Indian Ocean (SETIO, 90–110°E, 10°S–0°) [2, 6],
as defined by Saji et al. (1999) [1, 3]. The eastern box lies along the Sumatra–Java upwelling.

$$\mathrm{DMI}(t) = \overline{\mathrm{SST}'}^{\,50\text{–}70^\circ\mathrm{E},\,10^\circ\mathrm{S}\text{–}10^\circ\mathrm{N}}(t) - \overline{\mathrm{SST}'}^{\,90\text{–}110^\circ\mathrm{E},\,10^\circ\mathrm{S}\text{–}0^\circ}(t)$$

**There is no single official threshold.** Research papers usually call an event when the SON-mean DMI exceeds one
standard deviation [2], and an extreme pIOD when the monthly DMI in SON exceeds two standard deviations, about 1 °C in
[3]. The SON DMI σ is 0.42 °C in the PSL series (1950–2025, computed for this file [6]). Operational thresholds (e.g.
Bureau of Meteorology) were not checked.

| Product | SST and anomaly | Time step | Where |
| ------- | --------------- | --------- | ----- |
| NOAA PSL DMI | HadISST1.1, 1870–present, marked "preliminary"; base period not stated (the anomalies average to zero over 1991–2020, checked for this file) | monthly | [PSL DMI page](https://psl.noaa.gov/data/timeseries/month/DMI), [text file](https://psl.noaa.gov/data/timeseries/month/data/dmi.had.long.data), also the east box alone [6] |
| NOAA OSMC "State of the Ocean" DMI | Reynolds OISSTv2, anomalies relative to a 1991–2020 monthly climatology interpolated to weeks; uncertainty 0.19 °C | weekly | [OSMC DMI page](https://stateoftheocean.osmc.noaa.gov/sur/ind/dmi.php), NetCDF series and error [7] |

---

## 3. Impacts and teleconnections

**The IOD moves rain from one side of the basin to the other.** During a pIOD, land temperature and rain are high west
of the Indian Ocean and low to its east, including Indonesia [1]. East Africa's October–December "short rains" follow
the IOD whether or not ENSO is present, while ENSO events without an IOD have little effect there [1]. In 2019, rain at
the Horn of Africa reached up to 300 % above average in October–November, and the floods affected more than 2.8 million
people [3]. A pIOD also tends to enhance the Indian summer monsoon rains [2]. In the ocean, the IOD shifts upwelling and
primary production off Sumatra and Africa, and sea level in the Bay of Bengal [1].

**Australia dries out during a pIOD.** The IOD affects rain and temperature over central to southern Australia; some of
south-eastern Australia's worst droughts are linked to a long lack of nIOD events, and some pIODs contributed to
bushfires [2]. The 2019–2020 bushfires burned under the warm, dry conditions typical of a pIOD [3].

**Remote teleconnections are weaker and less certain.** With ENSO removed by partial correlation, pIODs come with
warm, dry land over Europe, north-east Asia, the Americas and South Africa, through a Walker cell anomaly, a Hadley
cell anomaly over the Bay of Bengal and a southern Rossby wave train [1]; these are correlations over 1958–1999
[1]. No IOD signal on the [Black Sea](../ocean/regions/black-sea.md) is documented in these sources; the closest is
+0.45 with summer land temperature in a box labelled "SE Europe" (0–15°E, 30–40°N, in fact the central
Mediterranean and North Africa) [1].

---

## 4. Does a model reproduce it?

**The IOD in CMIP models is too strong.** Only 4 of 32 CMIP5 and 2 of 34 CMIP6 models have a weaker IOD than
observed [2]. The cause is the mean state: too-strong easterlies in the east make the thermocline too shallow, which
strengthens the Bjerknes feedback [2]. Compare with several SST products (HadISST and ERSSTv5 in [2]); scores are in
[metrics](../evaluation/metrics.md), figure types in [diagnostics](../ocean/evaluation/diagnostics.md).

**Use at least 50 years, better a century.** About 28 events occur per century (15 pure, 13 with ENSO) [2], so a 30-year
record holds fewer than 10. McKenna et al. use 1950–2018 for observations and 1850–2005 for models, after removing a
20-year running mean [2].

| Diagnostic | What a good model shows | How to read it | Example |
| ---------- | ----------------------- | -------------- | ------- |
| **Monthly σ(DMI)** (phase locking) | Low in January–June, peak in SON | σ(DMI) per calendar month against HadISST and ERSSTv5; a peak outside SON means wrong seasonality [2] | [McKenna et al. 2020, Fig. 1](https://www.nature.com/articles/s41598-020-68268-9/figures/1): every CMIP5 and CMIP6 model, sorted by IOD strength, observations in bold |
| **Amplitude and peak month** | SON σ(DMI) close to observed | Multimodel mean and interquartile range of σ(DMI) per month; histogram of peak months [2] | [Fig. 2](https://www.nature.com/articles/s41598-020-68268-9/figures/2): peak shifting from November (CMIP5) toward September (CMIP6) |
| **Power spectrum** | Peak at 3–5 years [2] | Normalised Welch spectrum; a peak at 5–10 years means a too slow IOD [2] | [Fig. 3](https://www.nature.com/articles/s41598-020-68268-9/figures/3): 27 of 32 CMIP5 models peak at longer periods |
| **Skewness** (asymmetry) | Positive [2] | Skewness of the DMI; a negative value contradicts the thermocline nonlinearity [2, 4] | [Fig. 4](https://www.nature.com/articles/s41598-020-68268-9/figures/4): nearly half of CMIP6 models are negative |
| **Pure and co-occurring events** | About 15 pure and 13 co-occurring per century [2] | Count SON DMI > 1σ, split by Niño 3.4 > 1σ; normalise per century [2] | [Fig. 5](https://www.nature.com/articles/s41598-020-68268-9/figures/5): 30 of 34 CMIP6 models have too many pure IODs |
| **Mean-state bias vs strength** | Small SST bias in the eastern Indian Ocean | Inter-model correlation of SON mean SST with σ(SON DMI); a negative patch in the east says that a cold bias feeds a strong IOD [2] | [Fig. 7](https://www.nature.com/articles/s41598-020-68268-9/figures/7): correlation maps and SST biases against HadISST |
| **Spatial pattern** | Opposite SST anomalies east and west, equatorial easterlies | Regress SST and winds on the SON DMI, or composite strong events | [Zhang et al. 2021, Fig. 1](https://repository.library.noaa.gov/view/noaa/55186): SON anomalies of the 1994, 1997, 2006 and 2019 pIODs, DMI in three SST products |
| **Prediction skill of the SON DMI** | Correlation above 0.5 for several months of lead | Correlation and RMSE of the predicted SON DMI against lead time [5] | [Ling et al. 2022, Fig. 2](https://www.nature.com/articles/s41467-022-35412-0/figures/2): 14 dynamical systems (SINTEX-F, NMME, operational) and a deep-learning model |

**Seasonal prediction skill is short.** Many systems predict the IOD only about three months ahead (up to 18 for ENSO),
because intraseasonal oscillations dominate the basin [5]; CFSv2 missed the 2019 event until initialised in August [3].
A single deep-learning study kept a correlation close to 0.4 for the SON DMI up to 15 months ahead [5].

---

## 5. Pitfalls

- **The index depends on the SST product**: the 2019 monthly DMI peaked near 2.2 °C in OISSTv2 [3] but at 0.96 °C in the
  PSL HadISST series (October 2019, read from the file [6]); the sources read do not explain the gap. Compare a model
  with the same product, boxes and base period, and with several products.
- **The base period and the trend matter**: OSMC uses 1991–2020, PSL does not state its period [6, 7]. The east warms
  less than the west under global warming [4], so an undetrended DMI drifts positive: detrend, or remove a long running
  mean as in [2], before counting events.
- **Box definitions vary**: Saji and Yamagata (2003) print the western box as 60–80°E [1], while PSL, McKenna et al. and
  Zhang et al. use 50–70°E [2, 3, 6]. Check the boxes before comparing numbers.
- **ENSO contaminates IOD composites**: use partial correlation, or separate pure and co-occurring events [1, 2].
- **Values outside SON mean little**: the variance is small in January–April [6]; early-onset events exist [2].
- **A too-strong IOD can look skilful**: check the mean state (SST bias, thermocline depth, winds) first [2].

---

## 6. Sources

[1] Saji, N. H., & Yamagata, T. (2003). Possible impacts of Indian Ocean Dipole mode events on global climate.
Climate Research, 25(2), 151–169. https://doi.org/10.3354/cr025151

[2] McKenna, S., Santoso, A., Sen Gupta, A., et al. (2020). Indian Ocean Dipole in CMIP5 and CMIP6:
characteristics, biases, and links to ENSO. Scientific Reports, 10, 11500. https://doi.org/10.1038/s41598-020-68268-9

[3] Zhang, L., Han, W., & Hu, Z.-Z. (2021). Interbasin and multiple-time-scale interactions in generating the 2019
extreme Indian Ocean Dipole. Journal of Climate, 34(11), 4553–4566. https://doi.org/10.1175/JCLI-D-20-0760.1

[4] Zheng, X.-T. (2019). Indo-Pacific climate modes in warming climate: Consensus and uncertainty across model
projections. Current Climate Change Reports, 5, 308–321. https://doi.org/10.1007/s40641-019-00152-9

[5] Ling, F., Luo, J.-J., Li, Y., et al. (2022). Multi-task machine learning improves multi-seasonal prediction of
the Indian Ocean Dipole. Nature Communications, 13, 7681. https://doi.org/10.1038/s41467-022-35412-0

[6] NOAA Physical Sciences Laboratory. Dipole Mode Index (DMI) monthly time-series (HadISST1.1).
https://psl.noaa.gov/data/timeseries/month/DMI (accessed 2026-12-01)

[7] NOAA Observing System Monitoring Center. State of the Ocean: Dipole Mode Index.
https://stateoftheocean.osmc.noaa.gov/sur/ind/dmi.php (accessed 2026-12-01)
