# CDISC Pilot Study in R: from raw data to FDA safety tables

**Read the book:** https://tharun-kota.github.io/cdiscpilot-r/

An end-to-end clinical trial safety analysis in R and Quarto, from raw CRF
data through SDTM and ADaM to tables and figures based on the FDA *Standard
Safety Tables and Figures: Integrated Guide*.

## Study and question

CDISCPILOT01: a 26-week, double-blind, phase 2 trial of a Xanomeline skin
patch in mild to moderate Alzheimer's disease (254 randomised subjects;
placebo, low dose, high dose).

**Question:** do dermatologic adverse events occur more often, and sooner, on
Xanomeline than on placebo?

## Main findings

- Half of each Xanomeline arm had a first dermatologic event within about a
  month; the placebo median was not reached.
- Hazard ratio vs placebo: **4.3** (low dose) and **5.3** (high dose), robust
  to adjustment for age and sex and to a broader event definition.
- Little difference between the two doses.

## What's in the pipeline

| Stage | Outputs |
|---|---|
| Plan | Statistical analysis plan, FDA-based mock shells |
| SDTM | DM and AE built from raw data (`sdtm.oak`) |
| Data review | `sdtmchecks` plus study-specific checks; query log |
| ADaM | ADSL, ADAE, ADTTE (`admiral`) |
| QC | Independent double programming; comparison with pharmaverse reference data (`diffdf`) |
| Submission | XPT version 5 files (`xportr`) |
| TLFs | FDA Tables 2, 7 and 14; Kaplan-Meier Figure 4; Cox model table (RTF and PNG) |

## Repository structure

```
├── _quarto.yml          Book configuration
├── index.qmd            Introduction
├── 01-sap.qmd … 12-conclusions.qmd   Chapters
├── A-reproduce.qmd, B-mock-shells.qmd  Appendices
├── specs/               Controlled terminology and XPT spec
├── data/sdtm, data/adam Derived datasets (.rds)
├── output/tlf           Tables and figures (RTF, PNG)
├── output/xpt           Transport files
├── output/logs          Query log and QC log
└── renv.lock            Package versions
```

## Reproduce

```r
# in R, from the project folder
renv::restore()
```

```bash
quarto render
```

Chapters run in order; each reads the datasets saved by earlier chapters.

## Data

Public CDISC pilot data from the
[pharmaverseraw](https://github.com/pharmaverse/pharmaverseraw),
[pharmaversesdtm](https://github.com/pharmaverse/pharmaversesdtm) and
[pharmaverseadam](https://github.com/pharmaverse/pharmaverseadam) packages.
No real patient data are used.

## Author

Tharun Kota · [GitHub](https://github.com/tharun-kota)
