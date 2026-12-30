R code and figures for an analysis of the French open register of declared environmental costs for clothing (data.gouv.fr, "Affichage environnemental des vêtements", version of 1 December 2026).

## Contents

- `R code`: full analysis code (R script)
- `figures/`: Figures 1–3 (PNG, TIFF and PDF)

## How to run

1. Set `base_candidates` at the top of the code to your own folder.
2. Run the code. step00 downloads the register (about 600 MB) from data.gouv.fr; the register itself is not included here.
3. Steps whose outputs already exist are skipped.

Packages: data.table, jsonlite, curl, ggplot2, lme4 (optional: fixest, pcaPP). The register is updated regularly, so a later version gives slightly different numbers.

## Code flow

| Step | What it does |
|---|---|
| step00 | Download and read the register |
| step01 | Score formula check, coefficient distribution, product models |
| step02 | Variance decomposition, rank changes |
| step03 | Coefficient range sensitivity, cluster bootstrap |
| step04 | Bootstrap for rank measures |
| step05 | Tables |
| step06 | Rescaling scenarios, robustness |
| step07 | Use-stage scaling test |
| step08 | Full analysis with the scaled use stage |
| step09 | Bundles excluded, brand spellings merged, checks |
| step10 | Jackknife, benchmarks, pair measures |
| step11 | Wild cluster bootstrap, further pair measures |
