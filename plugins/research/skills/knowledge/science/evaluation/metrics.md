# Metrics

**Last checked: 2026-12-01** · 8 sources

## In short

A metric condenses the match between a model field $m$ and a reference $o$ (observations, an analysis or a hindcast)
into one number, and each number sees only one aspect: the mean offset, the amplitude, the phase, or the skill relative
to a simple forecast [1, 2]. No single score is enough, so report several together [4, 7]. Most of them are tied by one
identity: the mean square error is the squared bias plus the centred (unbiased) error, and the centred error depends
only on the two standard deviations and the correlation [2, 3]. The number to remember is the zero of the skill scores:
an MSE skill score against climatology, or a Nash–Sutcliffe efficiency, of 0 means "no better than the mean of the
observations" [1, 4]. Notation: $N$ pairs $(m_i, o_i)$, weights $w_i$, means $\bar m, \bar o$, standard deviations
$\sigma_m, \sigma_o$, correlation $r$, climatology $c_i$.

---

## 1. Errors

**Bias (mean error)** — $B = \frac{1}{N}\sum_i (m_i - o_i) = \bar m - \bar o$ [1, 3, 4]. *What it shows*: the systematic
offset, in the units of the variable; $B > 0$ means the model is too high. *Pitfalls*: positive and negative errors
cancel, so $B = 0$ is possible for a bad model [1, 4]; map $B$, or use the root of the mean squared local bias (RMSB) to
stop the cancellation across space [6].

**MSE and RMSE** — $\mathrm{MSE} = \frac{1}{N}\sum_i (m_i - o_i)^2$, $\mathrm{RMSE} = \sqrt{\mathrm{MSE}}$ [1]. *What it
shows*: the typical size of the error, with large errors weighted most. *How to read it*: compare it with $\sigma_o$,
the RMSE that the observed mean alone achieves [3]. *Pitfalls*: squaring favours smooth, conservative forecasts: a
blurred field or an ensemble mean often has a lower RMSE than a realistic one [1, 6]; it is sensitive to outliers and
suits Gaussian errors, which ocean-colour match-ups do not have [7].

**Centred (unbiased) RMSE and the bias–variance decomposition** — the RMSE of the anomalies about each field's mean
[2, 3]:

$$E'^2 = \frac{1}{N}\sum_i \big[(m_i - \bar m) - (o_i - \bar o)\big]^2 = \sigma_m^2 + \sigma_o^2 - 2\sigma_m\sigma_o r,
\qquad \mathrm{RMSE}^2 = B^2 + E'^2 .$$

Substituting one into the other (written for this file from [2]) splits the MSE into three causes:

$$\mathrm{MSE} = \underbrace{B^2}_{\text{mean offset}} + \underbrace{(\sigma_m - \sigma_o)^2}_{\text{amplitude}} + \underbrace{2\sigma_m\sigma_o(1-r)}_{\text{phase}} .$$

*What it shows*: the pattern mismatch once the means are removed, mixing amplitude and phase [3]. *How to read it*: if
$E' \approx \mathrm{RMSE}$ the bias is negligible; if $B^2$ dominates, a constant offset correction would fix most of
the error. *Pitfalls*: $E'$ alone cannot say whether the error is in amplitude or in phase [2]; look at
$\sigma_m/\sigma_o$ and $r$ too.

**MAE** — $\mathrm{MAE} = \frac{1}{N}\sum_i \lvert m_i - o_i\rvert$ [1]. *What it shows*: the average error
magnitude, without extra weight on large errors. *How to read it*: always $\mathrm{MAE} \le \mathrm{RMSE}$; the gap
grows with the spread of the error magnitudes and with outliers [7]. *Pitfalls*: preferred for long-tailed errors
[7], but mean-square decompositions and Taylor diagrams do not apply to it.

---

## 2. Amplitude

**Standard-deviation ratio** — $\sigma^* = \sigma_m / \sigma_o$, with the same weights for both [2, 3]. *What it shows*:
whether the model varies as much as the reference. *How to read it*: 1 is ideal, $< 1$ too smooth, $> 1$ too active.
*Pitfalls*: at low correlation, a model with too little variance can have a lower RMSE than one with the right variance,
so a falling RMSE is not always an improvement [2]; an ensemble mean is smooth [6].

**Multiplicative bias and percent bias** — $\bar m / \bar o$ [1]; percent bias $= 100\,(\bar m/\bar o - 1)$. For
log-normal variables use the geometric form $10^{\frac{1}{N}\sum_i(\log_{10} m_i - \log_{10} o_i)}$ [7]. *How to read
it*: 1.2 means the model is 20 % too high on average [7]. *Pitfalls*: suited to quantities bounded by zero
(concentrations, rainfall) [1]; meaningless for anomalies or temperatures in °C, where $\bar o$ can be near 0.

---

## 3. Pattern

**Pearson correlation** —
$r = \dfrac{\sum_i (m_i - \bar m)(o_i - \bar o)}{\sqrt{\sum_i (m_i - \bar m)^2}\sqrt{\sum_i (o_i - \bar o)^2}}$
[1, 4], over time at one place, or over the grid points of one map with area weights $w_i$ (spatial or pattern
correlation, the one shown on a Taylor diagram) [2]. *What it shows*: the phase agreement, the linear association.
*How to read it*: $r = 1$ whenever $m_i - \bar m = \alpha (o_i - \bar o)$ for any $\alpha > 0$, so it ignores both
the bias and the amplitude [2]. *Pitfalls*: a model with large errors can have a high $r$ [1]; a few extreme values
can dominate it [1, 4]; a signal shared by both fields (a seasonal cycle, a trend, a coast-to-open-sea gradient)
raises $r$ for almost any model (our reasoning), so use the anomaly correlation for the anomalies.

**Anomaly correlation coefficient (ACC)** — the correlation of anomalies relative to a climatology $c$ [1, 6]:

$$\mathrm{ACC}_{\text{uncentred}} = \frac{\sum_i w_i (m_i - c_i)(o_i - c_i)}{\sqrt{\sum_i w_i (m_i - c_i)^2}
\sqrt{\sum_i w_i (o_i - c_i)^2}}, \qquad \mathrm{ACC}_{\text{centred}}:\ \text{same, after removing the mean
anomaly of each field}.$$

*What it shows*: whether the departures from the normal state have the right place and sign. *How to read it*: a
climatological forecast scores 0 [6]; ECMWF considers synoptic features useless for forecasting below 0.6 [6]. Both
forms are in use [1]; WeatherBench 2 uses the uncentred one per time step, then averages over time [6]. The
climatology defines the signal: take it from a long period that resolves the seasonal cycle (WeatherBench 2:
1990–2019, per day of year, smoothed over 61 days) [6]. A seasonal cycle or trend left in the anomalies is shared by
both fields and inflates the ACC (our reasoning, by analogy with the trend that inflates the MSE skill score [5]).
*Pitfalls*: insensitive to bias, so a high ACC does not mean an accurate forecast [1]. See
[variability](../ocean/physics/variability.md).

---

## 4. Skill relative to a reference

**MSE skill score (MSSS)** — $\mathrm{SS} = 1 - \mathrm{MSE}_{\text{model}} / \mathrm{MSE}_{\text{ref}}$, with
climatology or persistence (the last observed state) as reference [1]. Against the climatology of the same period
($\mathrm{MSE}_{\text{ref}} = \sigma_o^2$) it splits as below (Murphy, 1988, as cited in [5], from
$\mathrm{RMSE}^2 = B^2 + E'^2$ [2]); [5] works on anomalies, so its third term vanishes:

$$\mathrm{MSSS} = r^2 - \Big(r - \frac{\sigma_m}{\sigma_o}\Big)^2 - \Big(\frac{\bar m - \bar o}{\sigma_o}\Big)^2 .$$

*What it shows*: the fraction of the reference's error that the model removes. *How to read it*: 1 is perfect, 0 no
better than the reference, negative worse [1, 5]. $r^2$ is the potential skill; the second term is the conditional bias
(wrong regression slope), the third the mean bias [5]. *Pitfalls*: not symmetric about 0, so −0.5 is not the mirror of
+0.5 [5]; unstable for small samples [1]; with a trend in the data, the climatological MSE grows with the length of the
period and even persistence reaches a high MSSS [5]. Always name the reference.

**Nash–Sutcliffe efficiency (NSE, or modelling efficiency MEF)** —
$\mathrm{NSE} = 1 - \dfrac{\sum_i (m_i - o_i)^2}{\sum_i (o_i - \bar o)^2} = 1 - \mathrm{RMSE}^2/\sigma_o^2$ [1, 4].
*What it shows*: the MSSS with the observed mean as reference. *How to read it*: 0 = the observed mean predicts as
well, < 0 = the mean is better [1, 4]; on a normalised target diagram NSE $= 1 - \mathrm{RMSD}^{*2}$ [3]. *Pitfalls*:
by the decomposition above, $\mathrm{NSE} \le r^2$, with equality only without mean and conditional bias; a fixed
error gives a higher score over a wide data range than a narrow one, as [7] shows for $r^2$.

---

## 5. Summary diagrams

**Taylor and target diagrams** — the figures are described in [diagnostics](../ocean/evaluation/diagnostics.md); what
they mean for the scores is here. On a Taylor diagram (radius $\sigma_m$, angle $\arccos r$), the distance to the
reference is $E'$ by the law of cosines [2]; a skill score drawn on it is a choice, e.g. Taylor's
$S = 4(1+r)/[(\sigma^* + 1/\sigma^*)^2(1+R_0)]$, with $R_0$ the highest attainable correlation, to be reported [2]. On
a normalised target diagram ($x = \mathrm{sign}(\sigma_m - \sigma_o)\,E'/\sigma_o$, $y = B/\sigma_o$), the distance to
the origin is $\mathrm{RMSE}/\sigma_o$: inside the unit circle NSE > 0 and $r > 0$; inside the circle of radius
$\sqrt{1 - R_1^2}$, $r > R_1$ (0.71 for $R_1 = 0.7$) [3].

---

## 6. Events

**Contingency table** — choose a threshold (e.g. O₂ below the [hypoxia](../ocean/biogeochemistry/hypoxia.md) threshold),
then count hits $a$, false alarms $b$, misses $c$ and correct negatives $d$, $n = a+b+c+d$ [1].

| Score | Definition | Range (perfect) | What it answers [1] |
| ----- | ---------- | --------------- | ------------------- |
| Accuracy | $(a+d)/n$ | 0–1 (1) | fraction correct; dominated by the common "no" class |
| Frequency bias | $(a+b)/(a+c)$ | 0–∞ (1) | over- (> 1) or under-forecasting of the event |
| Hit rate, POD | $a/(a+c)$ | 0–1 (1) | fraction of observed events caught; raised by forecasting "yes" more often |
| False-alarm ratio, FAR | $b/(a+b)$ | 0–1 (0) | fraction of forecast events that did not happen; pair it with POD |
| False-alarm rate, POFD | $b/(b+d)$ | 0–1 (0) | fraction of non-events forecast as events; x-axis of the ROC |
| CSI (threat score) | $a/(a+b+c)$ | 0–1 (1) | accuracy without the correct negatives; lower for rarer events |
| ETS (Gilbert) | $(a-a_r)/(a+b+c-a_r)$, $a_r = (a+c)(a+b)/n$ | −1/3–1 (1) | CSI corrected for hits by chance |

*Pitfalls*: for a rare event, a model that never forecasts it has an accuracy close to 1 and a POD of 0; read POD and
FAR together, and use the scores below for rare events [1].

**SEDI (symmetric extremal dependence index)** — with $H$ = POD and $F$ = POFD (Ferro & Stephenson, 2011, as cited in
[1]):

$$\mathrm{SEDI} = \frac{\ln F - \ln H + \ln(1-H) - \ln(1-F)}{\ln F + \ln H + \ln(1-H) + \ln(1-F)} .$$

*How to read it*: from −1 to 1, 0 = no skill; it does not depend on the base rate and reaches 1 only for a perfect
forecast, whereas EDS and EDI can be optimised by a biased forecast [1]. *Pitfalls*: undefined when a cell of the table
is 0 (a logarithm of 0).

**ROC curve and AUC** — POD against POFD as the decision threshold (on a probability or on the model value) varies; AUC
is the area under it [1, 8]. *How to read it*: diagonal, AUC = 0.5: no skill; 1: perfect [1, 8]. It measures
discrimination, not reliability: it ignores the bias, so a biased model can have a good ROC and be fixed by calibration
[1]. *Pitfalls*: the ROC ignores the event frequency: one point (500 hits, POFD 0.16) is 160 false alarms with 1 000
negatives but 1 600 with 10 000, so forecasts of rare events look better than they are [8].

**Precision–recall curve** — precision $= a/(a+b) = 1 - \mathrm{FAR}$ against recall (= POD) [8]. *How to read it*: the
no-skill line is the base rate $P/(P+N)$, 0.5 for balanced classes but 0.09 for a 1:10 ratio, and the area under a
random curve equals it [8]. *Pitfalls*: since the baseline moves with the base rate, compare areas only between data
sets with the same event frequency [8]. Prefer it to the ROC when events are rare [8].

---

## 7. Ensembles in short

**Spread–skill ratio** — $R = \sqrt{\overline{\mathrm{var}_{\text{members}}}}\,/\,\mathrm{RMSE}_{\text{ens. mean}}$
[6]. *How to read it*: 1 = calibrated, < 1 under-dispersive (over-confident), > 1 over-dispersive. *Pitfalls*: only a
first-order check; add a rank histogram [6].

**CRPS** — for a forecast distribution $F$ (members $X, X'$) and an observation $y$ [1, 6]:

$$\mathrm{CRPS}(F, y) = \int \big(F(x) - \mathbf{1}\{y \le x\}\big)^2\,dx = \mathbb{E}\lvert X - y\rvert - \tfrac{1}{2}\mathbb{E}\lvert X - X'\rvert .$$

*How to read it*: in the units of the variable, 0 is perfect; it reduces to the MAE for a single deterministic forecast,
so ensembles and deterministic models share one scale [1, 6]. *Pitfalls*: with $M$ members, use the unbiased estimator,
with $1/(2M(M-1))$ in front of the member-pair term [6].

**Rank histogram** — the rank of the observation among the sorted members, tallied over many cases [1]. *How to read
it*: flat = right spread, U-shaped = too little spread, dome = too much, sloped = bias [1]. *Pitfalls*: a flat histogram
does not mean a good forecast, only a consistent spread [1].

---

## 8. Computing scores well

**Pooled and averaged scores differ.** Over $K$ runs, regions or dates of equal size, the RMSE of the pooled errors,
$\sqrt{\tfrac{1}{K}\sum_k \mathrm{MSE}_k}$, is never smaller than the mean of the per-run RMSE,
$\tfrac{1}{K}\sum_k \mathrm{RMSE}_k$, because the square root is concave; equal only when all runs have the same MSE.
WeatherBench 2 (time mean inside the root, as WMO and ECMWF) found the two within 2 % on average [6]. A pooled
correlation also counts the differences between the run means, so it can far exceed the mean per-run correlation (our
reasoning). Pooling non-homogeneous samples can overestimate skill (Hamill & Juras, 2005, as cited in [1]); stratify
by season or region when regimes differ [1]. State which version was computed, over how many samples.

**Weight by area.** On a latitude–longitude grid, cells shrink towards the poles, so unweighted means over-weight high
latitudes; use weights proportional to the cell area, $\sin\varphi_{\text{up}} - \sin\varphi_{\text{low}}$ [6], and the
same weights for $\sigma$ and $r$ [2], as for pressure thickness or time interval [2] and layer thickness over depth
(our reasoning). Mask land out of both fields.

**Use log10 for chlorophyll-like variables.** When the error grows with the concentration and values span orders of
magnitude (more than four decades for chlorophyll in a global match-up set), compute the scores on $\log_{10}$ values
and back-transform them [7]. The log keeps a few high values from dominating [4]; the reliability index
$\mathrm{RI} = \exp(\mathrm{RMSE}_{\ln})$, with natural logs, is the average factor between model and data (RI = 2:
within a factor of 2) [4]. Log and linear scores differ, so say which was used [3]; zeros need a floor before the log
(our reasoning). See [phytoplankton](../ocean/biogeochemistry/phytoplankton.md).

**Test significance.** Scores from short or autocorrelated records carry large sampling uncertainty, especially for
rare events [1]. A non-parametric bootstrap gives a confidence interval: resample the start dates with replacement
(Goddard et al. draw neighbouring pairs of dates, to keep the autocorrelation of trends) and the members of each date,
recompute the score many times, and take the fraction of negative values as the p-value for "skill > 0" [5]. Compare
score differences with the observational uncertainty too [2, 3] ([observations](../ocean/evaluation/observations.md)).

**Look before scoring.** Scatter plots and residuals show what scores hide [1, 4]; plot them first.

---

## 9. Sources

[1] WWRP/WGNE Joint Working Group on Forecast Verification Research. Forecast verification: Issues, methods and FAQ.
https://jwgfvr.github.io/forecastverification/ (formerly cawcr.gov.au/projects/verification; accessed 2026-12-01)

[2] Taylor, K. E. (2001). Summarizing multiple aspects of model performance in a single diagram. Journal of
Geophysical Research: Atmospheres, 106(D7), 7183–7192. https://doi.org/10.1029/2000JD900719

[3] Jolliff, J. K., Kindle, J. C., Shulman, I., et al. (2009). Summary diagrams for coupled hydrodynamic-ecosystem
model skill assessment. Journal of Marine Systems, 76(1–2), 64–82. https://doi.org/10.1016/j.jmarsys.2008.05.014

[4] Stow, C. A., Jolliff, J., McGillicuddy, D. J., et al. (2009). Skill assessment for coupled biological/physical
models of marine systems. Journal of Marine Systems, 76(1–2), 4–15. https://doi.org/10.1016/j.jmarsys.2008.03.011

[5] Goddard, L., Kumar, A., Solomon, A., et al. (2013). A verification framework for interannual-to-decadal
predictions experiments. Climate Dynamics, 40, 245–272. https://doi.org/10.1007/s00382-012-1481-2

[6] Rasp, S., Hoyer, S., Merose, A., et al. (2024). WeatherBench 2: A benchmark for the next generation of
data-driven global weather models. Journal of Advances in Modeling Earth Systems, 16, e2023MS004019.
https://doi.org/10.1029/2023MS004019 (read as arXiv:2308.15560v2)

[7] Seegers, B. N., Stumpf, R. P., Schaeffer, B. A., et al. (2018). Performance metrics for the assessment of
satellite data products: An ocean color case study. Optics Express, 26(6), 7404–7422.
https://doi.org/10.1364/OE.26.007404

[8] Saito, T., & Rehmsmeier, M. (2015). The precision-recall plot is more informative than the ROC plot when
evaluating binary classifiers on imbalanced datasets. PLoS ONE, 10(3), e0118432.
https://doi.org/10.1371/journal.pone.0118432
