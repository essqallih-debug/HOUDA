# Institutional Trust and Electoral Participation in the Arab World

Does trust in national institutions make people more likely to vote, or less?
The literature points both ways: trust can signal legitimacy and mobilise, or it
can signal satisfaction and demobilise. This repository holds the analysis behind
a two-part empirical test of that question using the Arab Barometer.

**Preprint.** The results are written up in a sole-authored paper:
Es-sqalli, H. (2026). *Knowing or believing? Political interest, institutional
trust and turnout in the Arab world* [Preprint]. SocArXiv.
<https://doi.org/10.31235/osf.io/nwcju_v1>

**Data.** Arab Barometer, Wave VII (2021–2022), which surveyed twelve countries
by stratified probability design. Nine of them have valid data on all the items
used here: Iraq, Jordan, Lebanon, Libya, Mauritania, Morocco, Palestine, Sudan
and Tunisia (Algeria, Egypt and Kuwait drop out). Analytic sample **N = 20,034**
after excluding "Don't know" and "Refused" responses (N = 19,525 in Report 2,
which also requires valid political interest and age).

**Outcome.** Self-reported turnout in the most recent parliamentary election
(`Q301A`, binary).

**Main predictor.** Trust in the national government (`Q201A_1`), four-point
ordinal scale, reversed so higher values mean greater trust.

---

## Contents

| File | What it is |
| --- | --- |
| `01-trust-turnout.qmd` / `01-trust-turnout.html` | **Report 1** - main specification: linear probability and logistic models, country fixed effects, HC1 robust standard errors, average marginal effects |
| `02-political-interest.qmd` / `02-political-interest.html` | **Report 2** - extends the analysis to political interest and cross-country interaction models |

---

## Methods

- **Linear probability models** as the main specification, so coefficients read
  directly as percentage-point changes in the probability of voting. Logistic
  models reported alongside, with average marginal effects for comparability.
- **Country fixed effects** and **heteroskedasticity-robust (HC1) standard
  errors** throughout.
- **Missing data** handled by multiple imputation by chained equations (`mice`),
  with complete-case results reported for comparison.
- **Robustness** assessed by **specification-curve analysis** (`specr`) across
  the space of defensible control sets and codings, rather than a single
  preferred model.

---

## Reproducing the analysis

Arab Barometer microdata are free to use but require registration, and their
terms do not allow redistribution — so the data file is not in this repository.

1. Download the Wave VII English release from
   <https://www.arabbarometer.org/survey-data/data-downloads/>
2. Place `AB7_ENG_Release_Version6.csv` in `data/raw/`
3. Render either report:

```r
quarto::quarto_render("01-trust-turnout.qmd")
quarto::quarto_render("02-political-interest.qmd")
```

Packages used: `dplyr`, `ggplot2`, `knitr`, `kableExtra`, `broom`, `lmtest`,
`sandwich`, `mice`, `specr`, `here`. Paths are resolved with `here()` from the
project root, so the analysis runs on any machine without editing the code.

---

## Limitations

**Note on Report 1.** In Report 1, age refusals (code 99999) were not recoded
as missing. Report 2 corrects this, so its estimates should be taken as the
reference results.

Turnout is self-reported, and over-reporting is well documented in survey
research. The design is cross-sectional, so all estimates are associational, not
causal. Country fixed effects absorb time-invariant national differences but do
not address individual-level confounding.

---

## Author

**Houda Es-sqalli** - MSc student, Behavioral and Social Sciences for Public
Policy, Mohammed VI Polytechnic University (FGSES), Rabat.

## License

Code released under the MIT License. Arab Barometer data remain subject to the
Arab Barometer's own terms of use.
