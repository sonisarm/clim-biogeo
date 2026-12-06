# Shared ancestry does not necessarily imply ecological similarity in an endemic oceanic island genus
This study investigates ecological differentiation within the Canary Island endemic genus *Bethencourtia* (Asteraceae), comparing the sister species *B. hermosae* and *B. rupicola* on La Gomera and populations of *B. palmensis* on La Palma and Tenerife. The study integrates environmental characterisation, present-day and historical species distribution modelling (SDMs), demographic inference and landscape genetics to assess whether shared evolutionary ancestry is accompanied by similar environmental and landscape-genetic associations. It also explores how historical habitat dynamics relate to demographic differentiation and how habitat suitability and predicted landscape conductance can inform conservation planning for narrowly distributed island endemics. This study is part of the fourth chapter of Sonia Sarmiento's PhD.

### Analytical workflow
The study aims to:
- Characterise environmental differentiation among species and island populations using environmental PCA.
- Calibrate present-day SDMs using BIOMOD2 and high-resolution CanaryClim environmental predictors.
- Reconstruct potential habitat suitability from the Last Glacial Maximum to the present by integrating CHELSA-TraCE21k palaeoclimatic anomalies with the CanaryClim baseline.
- Evaluate alternative demographic histories and estimate divergence times and effective population sizes using DIYABC-RF.
- Compare species-specific landscape resistance models using ResistanceGA and identify areas of high predicted landscape conductance.

### Repository structure and analytical modules

#### Present-day species distribution modelling
**`01_sdm_present.Rmd`**
Occurrence preparation, processing of spatially uncertain BIOTA records, environmental predictor exploration and selection, pseudoabsence sampling, spatial cross-validation, model calibration and evaluation, ensemble modelling and mapping of contemporary habitat suitability.

#### Palaeoclimatic reconstruction and historical species distribution modelling
**`02_sdm_past.Rmd`**
Reconstruction of historical environmental predictors through a delta-change approach integrating CHELSA-TraCE21k and CanaryClim. The workflow retains the fine-scale spatial heterogeneity of the 100-m CanaryClim grid while incorporating historical climatic anomalies.
Previously calibrated species distribution models are projected onto reconstructed environmental conditions without refitting. The workflow also includes:
- Environmental extrapolation assessment.
- Historical habitat suitability mapping.
- Quantification of suitable habitat area through time.
- Elevational shifts in predicted suitable habitat.
- Historical habitat persistence.
- Within- and between-species spatial overlap of predicted habitat suitability using Schoener's D, Warren's I and the Jaccard index.
- Sensitivity analysis of habitat suitability thresholds.

### Related analytical code
The environmental PCA (ePCA) and resistance surface modelling workflows used in this study were adapted from the previous multi-species landscape genetics study and are available in the [landgen-multisp repository](https://github.com/sonisarm/landgen-multisp), within the following analytical modules:
- **`environmental PCA/`** — Environmental characterisation and ordination.
- **`resistance surface modeling/`** — Optimisation of landscape resistance surfaces, model comparison and landscape conductance mapping.
Demographic inference was performed using DIYABC-RF.

### Citation
When using this repository in academic work, please cite:
Sarmiento Cabello, S., Rico, Y., Sosa, P. A., & Rodríguez-Rodríguez, P. (manuscript). *Shared ancestry does not necessarily imply ecological similarity in an endemic oceanic island genus*.
