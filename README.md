
<!-- README.md is generated from README.Rmd. Please edit that file -->

# SampleSizeCalc <img src="man/figures/logo.png" align="right" width="120" alt="SampleSizeCalc hexagonal package logo" />

<p align="center">

<img src="man/figures/hero.svg" width="100%" alt="SampleSizeCalc: sample size and power for clinical research. One unified R call covers 46 study designs; a real console session shows calculate() returning 37 patients per group with the formula printed in plain text.">
</p>

<div data-align="center">

[![CRAN
status](https://www.r-pkg.org/badges/version/SampleSizeCalc)](https://CRAN.R-project.org/package=SampleSizeCalc)
[![CRAN
checks](https://badges.cranchecks.info/worst/SampleSizeCalc.svg)](https://cran.r-project.org/web/checks/check_results_SampleSizeCalc.html)
[![CRAN
downloads](https://cranlogs.r-pkg.org/badges/grand-total/SampleSizeCalc)](https://CRAN.R-project.org/package=SampleSizeCalc)
[![R-CMD-check](https://github.com/portos-wang/Sample_Size_Calc/actions/workflows/R-CMD-check.yml/badge.svg)](https://github.com/portos-wang/Sample_Size_Calc/actions/workflows/R-CMD-check.yml)
[![pkgdown](https://github.com/portos-wang/Sample_Size_Calc/actions/workflows/pkgdown.yaml/badge.svg)](https://github.com/portos-wang/Sample_Size_Calc/actions/workflows/pkgdown.yaml)
[![License:
MIT](https://img.shields.io/badge/license-MIT-blue.svg)](https://cran.r-project.org/web/licenses/MIT)

[**Documentation**](https://softs.portos.wang/sample_size_calc/) \|
[**Get
started**](https://softs.portos.wang/sample_size_calc/articles/sampleSizeCalc.html)
\|
[**中文指南**](https://softs.portos.wang/sample_size_calc/articles/clinical-guide-zh.html)
\| [**English
guide**](https://softs.portos.wang/sample_size_calc/articles/clinical-guide-en.html)
\|
[**Reference**](https://softs.portos.wang/sample_size_calc/reference/)

</div>

------------------------------------------------------------------------

Planning a clinical study and need a defensible sample size?
**SampleSizeCalc** covers **46 legal design × task × outcome
combinations** — superiority, non-inferiority, and equivalence trials;
cohort, case-control, and cross-sectional studies; diagnostic accuracy
and AUC studies; plus cluster RCTs, Simon two-stage designs,
bioequivalence, prediction models, and interrupted time series — all
through one unified R call.

Every result reports the formula in plain text and LaTeX, the
step-by-step calculation, and the primary literature reference, so the
number you take to a protocol or ethics submission comes with its own
audit trail. Parameter roles and methodological hints appear where they
matter.

## What a result looks like

A blinded antihypertensive RCT: placebo reduces mean systolic BP by 10
mmHg, the study treatment by 12 mmHg, change-score SD 3 mmHg, two-sided
alpha 0.05, power 80%.

``` r
trial_mean <- calculate("rct", "test", "mean", mean1 = 10, mean2 = 12, sd = 3)
trial_mean
#> ────────────────────────────────────────────────────────────────────────────────
#> ✔ Sample Size Calculation Results
#> • Design type: "Two independent samples, mean comparison"
#> • Sample size per group: 37
#> • Total sample size: 74
#> Formula (plain text):
#> `n = 2 * ((Z_alpha/2 + Z_beta) * sd / (mean1 - mean2))^2`
#> Formula (LaTeX):
#> $$n = 2\left(\frac{Z_{\alpha/2} + Z_{\beta}}{\delta}\right)^2 = 2\left(\frac{(Z_{\alpha/2} + Z_{\beta}) \cdot \sigma}{\mu_1 - \mu_2}\right)^2$$
#> Calculation process:
#>
#> • Step 1: State hypotheses: H0: mu1 = mu2 vs H1: mu1 != mu2 (two-sided alpha =
#> 0.05, power = 0.80).
#> • Step 2: Calculate mean difference delta = |mu1 - mu2| = |10 - 12| = 2; common
#> SD sigma = 3.
#> • Step 3: Determine critical values: Z_(alpha/2) = 1.96 (for two-sided alpha =
#> 0.05), Z_beta = 0.8416 (for power = 0.80).
#> • Step 4: Compute initial sample size via normal approximation: n0 = 2 *
#> ((Z_(alpha/2) + Z_beta) * sigma / delta)^2 = 2 * ((1.96 + 0.8416) * 3 / 2)^2 =
#> 35.32.
#> • Step 5: Refine via exact two-sample Student's t-test power iteration
#> (accounting for degrees of freedom df = 2n - 2).
#> • Step 6: Round up to integer: n = 37 per group, total sample size N = 74.
#> Reference:
#> Chow, S. C., Shao, J., Wang, H., & Lokhnygina, Y. (2017). Sample Size Calculations in Clinical Research (3rd ed.). CRC Press. Chapter 3 (Comparing Means), Section 3.2.1 two-sample parallel design, Eq 3.11 (p. 48; the Student t refinement is Table 3.2, p. 49).
#>
#>  Also: Machin et al. (2018) Eq 5.4, p. 69 (same formula with the Student t correction term).
#> ────────────────────────────────────────────────────────────────────────────────
#>
```

37 complete patients per arm are required. If 10% are expected to lack
the primary endpoint, plan 42 recruits per arm (84 total); this
operational allowance is reported but never silently mixed into the
displayed result.

The same call pattern covers every design. A bioequivalence crossover
with within-subject CV 25%:

``` r
be_trial <- calculate("bioequivalence", "equivalence", "mean", cv = 0.25)
be_trial
#> ────────────────────────────────────────────────────────────────────────────────
#> ✔ Sample Size Calculation Results
#> • Design type: "Bioequivalence (2x2 crossover, exact TOST integration)"
#> • Required sample size: 12
#> • Total sample size: 24
#> • Power achieved: 0.8372
#> Parameter roles
#>
#> • cv = intra-subject coefficient of variation (log scale implied)
#> • theta0 = anticipated geometric mean ratio (true ratio, default 1.0)
#> • margin = [0.80, 1.25] average BE criteria
#> • n is per sequence; total subjects = 2n
#> Formula (plain text):
#> `power = E[max(0, Phi((U-mu)/SE-t*sqrt(V/df))-Phi((L-mu)/SE+t*sqrt(V/df)))], V
#> ~ chi-square(df), df=N-2`
#> Formula (LaTeX):
#> $$\mathrm{Power}=E\!\left[\max\!\left\{0,\Phi\!\left(\frac{U-\mu}{SE}-t\sqrt{V/\nu}\right)-\Phi\!\left(\frac{L-\mu}{SE}+t\sqrt{V/\nu}\right)\right\}\right],\quad V\sim\chi^2_\nu,\ \nu=N-2$$
#> Calculation process:
#>
#> • Step 1: Log-scale within-subject SD = sqrt(log(1+CV^2)) = 0.246221;
#> anticipated log ratio = 0.000000.
#> • Step 2: TOST log limits are [-0.223144, 0.223144], each with one-sided alpha
#> 0.0500.
#> • Step 3: Integrate the conditional normal acceptance probability over the
#> chi-square variance estimate (df = N-2); negative-width acceptance intervals
#> contribute zero.
#> • Step 4: Search balanced even totals for the smallest N meeting the target
#> power.
#> • Step 5: n = 12 per sequence, total N = 24, achieved power = 0.837226 (target
#> 0.8000).
#> Reference:
#> Primary: Phillips, K. F. (1990). Power of the two one-sided tests procedure in bioequivalence. Journal of Pharmacokinetics and Biopharmaceutics, 18(2), 137-144.
#>
#>  Also: Julious, S. A. (2004). Tutorial in biostatistics: sample sizes for clinical trials with normal data. Statistics in Medicine, 23(12), 1921-1986 (Section 6.3 'Cross-over trials', Eq 6.1-6.9; the non-central t power expression is Eq 6.8).
#>  Schuirmann, D. J. (1987). J Pharmacokinet Biopharm, 15(6), 657-680;
#>  Chow & Liu (2009). Design and Analysis of Bioavailability and Bioequivalence Studies.
#> ────────────────────────────────────────────────────────────────────────────────
#>
```

12 completers per sequence, 24 total — again with formula, steps, and
references attached.

Each result is a `sample_size_result` object: `formula`,
`formula_latex`, `calculation_steps`, and `reference` fields extract
cleanly for protocols and manuscripts; `summary()` adds all input
parameters and recorded adjustments; `plot()` provides visual
diagnostics; `print()` reproduces the console report above. See the
[reporting
guide](https://softs.portos.wang/sample_size_calc/articles/result-reporting.html)
for worked examples.

## Installation

Install the released version from
[CRAN](https://CRAN.R-project.org/package=SampleSizeCalc):

``` r
install.packages("SampleSizeCalc")
```

To install the development version from GitHub:

``` r
# install.packages("remotes")
remotes::install_github("portos-wang/Sample_Size_Calc")
```

## Design coverage

| Family | Designs |
|----|----|
| Trials | `rct` (test/NI/superiority/equivalence × mean/proportion/survival), `paired` (mean/proportion), `rctSingleArm`, `crossover`, `bioequivalence`, `singleArmPhaseII` (Simon optimal/minimax, A’Hern) |
| Observational | `cohort` (proportion/rate), `caseControl`, `caseControlMatched`, `crosstab` |
| Diagnostic | `diagAccuracy` (estimate/test/dual-endpoint), `diagAccuracyCompare` (test/NI/equivalence), `diagAUC`, `diagAUCCompare` (test/NI/equivalence), `diagLR` |
| Estimation | `singleProportion`, `singleMean`, `singleCorrelation` |
| Complex | `clusterRCT`, `steppedWedge`, `kappa`, `twoOrdinal`, `predictiveModel`, `its` (experimental) |

Illegal combinations stop with an informative error listing the legal
alternatives, so typos never silently compute the wrong study.

The [English
guide](https://softs.portos.wang/sample_size_calc/articles/sampleSizeCalc-guide-en.html)
and [Chinese
guide](https://softs.portos.wang/sample_size_calc/articles/clinical-guide-zh.html)
expand 52 scenarios into population, endpoint, parameter, design, and
recruitment decisions, including the antihypertensive RCT and
bioequivalence crossover protocols shown above, plus *H. pylori*
eradication, diagnostic sensitivity, prevalence survey, and biomarker
AUC protocols. The [regression
tests](https://github.com/portos-wang/Sample_Size_Calc/tree/master/tests/testthat)
check sample sizes against published worked examples.

## Backwards compatibility

All 17 pre-3.0 keywords of the legacy entry point keep working with
identical results:

``` r
sample_size_calculator("twoMeans", mean1 = 10, mean2 = 12, sd = 3)
sample_size_calculator("survival", hr = 0.7)
```

## Literature

Methods are anchored to primary sources, with worked examples from the
reference literature used as automated numeric test benchmarks:

- Zhou, Obuchowski & McClish (2011). *Statistical Methods in Diagnostic
  Medicine* (2nd ed.), Wiley — diagnostic module.
- Machin, Campbell, Tan & Tan (2018). *Sample Sizes for Clinical,
  Laboratory and Epidemiology Studies* (4th ed.), Wiley — trial/complex
  designs.
- Hajian-Tilaki (2014). *J Biomed Informatics* 48:193–204 — diagnostic
  formulas.
- Akoglu (2022). *Turkish J Emergency Medicine* 22(4):177–185 —
  diagnostic comparisons and dual-endpoint strategy.
- Bhardwaj et al. (2024). *J Family Med Prim Care* 13(7):2555–2561 —
  prevalence studies and dropout adjustment.
- Plus the original methods: Schoenfeld (1983), Fleiss et al. (1980),
  Casagrande et al. (1978), Schlesselman (1982), Dupont (1988), Connor
  (1987), Hanley & McNeil (1982/1983), Buderer (1996), Simon (1989),
  A’Hern (2001), Whitehead (1993), Peduzzi et al. (1996), Schuirmann
  (1987).

## Citation

If you use the package in research, please cite the original methodology
papers for each design (listed in every result’s `reference` field)
along with the package:

``` bibtex
@Manual{SampleSizeCalc,
  title = {SampleSizeCalc: Sample Size Calculator for Clinical Research},
  author = {Portos (Yishan) Wang and Bingxin Cai},
  organization = {Gansu Provincial Maternity and Child-care Hospital (Gansu Provincial Central Hospital)},
  year = {2026},
  note = {R package version 3.1.3},
  url = {https://CRAN.R-project.org/package=SampleSizeCalc},
  doi = {10.32614/CRAN.package.SampleSizeCalc}
}
```

## License

MIT (see
[LICENSE](https://github.com/portos-wang/Sample_Size_Calc/blob/master/LICENSE)).

------------------------------------------------------------------------

<div data-align="center">

<sub><b>SampleSizeCalc</b> · Rigorous sample size planning for clinical
research<br> 📄
<a href="https://softs.portos.wang/sample_size_calc/">Documentation</a>
· 🐛
<a href="https://github.com/portos-wang/Sample_Size_Calc/issues">Report
an issue</a> · 📖
<a href="https://softs.portos.wang/sample_size_calc/articles/clinical-guide-zh.html">中文完全使用指南</a></sub>

</div>
