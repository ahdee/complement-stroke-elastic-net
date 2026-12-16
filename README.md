# Elastic net analysis of complement and stroke outcome

R code for the elastic net analysis of pre thrombectomy plasma complement and stroke outcome (n = 66).

all in one, `complement_elastic_net.Rmd`, inputs raw data and will output every table and figure panel from this analysis: Fig. 7B, Fig. 7C, fig. S16A to C, Table S2, and the nested cross validated AUC. Note fig # may change during publication. 

## Inputs

Place both files in `data/`. Patient data are not included in this repository. please request from author. 

| File | Content |
|---|---|
| `data/clinical_main.xlsx`, sheet `main` | Clinical variables and both outcomes, one row per patient |
| `data/complements.xlsx` | Plasma complement measurements, one row per patient |

## Run

```r
rmarkdown::render("complement_elastic_net.Rmd")
```

The first run takes about 10 minutes because of the nested cross validation. Later runs reuse `out/nested_cv_auc.rds`. Set `redo_nested = 1` in the settings to rerun it.

## Outputs

| File | Content |
|---|---|
| `out/elastic_net_results.xlsx` | Every table. The `Index` sheet maps each sheet to the manuscript |
| `out/elastic_net_panels.pdf` | All panels in one file |
| `out/panels/` | The same panels, one PDF each |

The outputs of the final run are included: `out/` and the knitted report `complement_elastic_net.html`.

## Method

Each model predicts a good outcome (mRS at discharge of 3 or less, or post ASPECTS above 5) from the clinical covariates. The baseline model has no complement. Each of the other nine adds one complement protein. For each alpha from 0 to 1, lambda is chosen by five fold cross validation, and the alpha with the highest AUC is kept. Reported accuracy, AUC, sensitivity, and specificity are apparent values. Nested cross validation (five folds, 20 repeats) gives the corrected AUC.

## Software

R 4.5.1 with glmnet 5.0, pROC 1.19.0.1, openxlsx 4.2.8.1, dplyr 1.1.4, tidyr 1.3.2, ggplot2 4.0.2, ggsci 4.2.0, patchwork 1.3.2, and rmarkdown 2.30.

## Citation

Lee AG, Chen H. Elastic net analysis of complement and stroke outcome (v1.0). Zenodo. 2026. https://doi.org/10.5281/zenodo.25265365

## License

MIT
