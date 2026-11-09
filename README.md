# Plant presence prediction from environmental data (GeoLifeCLEF 2025)

Course project, Statistical Learning (OsloMet). The analysis is in [`geolifeclef_sdm.ipynb`](geolifeclef_sdm.ipynb).

## Research question

For one European plant species, **how much does adding environmental data improve a model of where the species is recorded, compared with using location alone?**

The comparison is made with two models of different complexity (logistic regression and random forest), under two validation schemes (random and spatial cross-validation).

## Data

GeoLifeCLEF 2025 / GeoPlant ([Kaggle competition data](https://www.kaggle.com/competitions/geolifeclef-2025/data)). The data is not stored in this repository (`GeoPlantData/` is git-ignored). Download it and place it under `GeoPlantData/` with this layout:

```
GeoPlantData/
├── PresenceAbsenceSurveys/PA_metadata_train.csv
└── EnvironmentalValues/
    ├── Climate/PA-train-bioclimatic.csv
    ├── Elevation/PA-train-elevation.csv
    ├── HumanFootprint/v2/PA-train-human_footprint.csv
    ├── LandCover/PA-train-landcover.csv
    └── SoilGrids/v2/PA-train-soilgrids.csv
```

- **Presence-absence (PA) surveys:** `PA_metadata_train.csv` has 1,483,637 rows (one per survey and species pair), covering 88,987 surveys and 5,016 species. A survey is one row per recorded species, so a species is treated as **absent** when it is not on the survey's species list.
- **Environmental values:** already extracted at each survey location, one row per survey, and joined on `surveyId`. Groups are climate (19 bioclimatic variables), elevation, human footprint, land cover and soil.
- **Not used:** the presence-only (PO) observations, because they contain no absences, and the `PA_metadata_test_*` files, because they carry no species labels.
- **Season is not available:** the PA metadata has `year` but no date, so season cannot be used as a predictor.

## Method

1. **Survey table.** One row per survey (`surveyId`) with coordinates, country and region.
2. **Target.** For the chosen species, `y = 1` if it was recorded in the survey, otherwise `0`. Prevalence is low (about 10% at most), so the classes are imbalanced.
3. **Species selection.** A few candidate species with a wide range and enough presences are mapped, and one is chosen.
4. **Feature sets.**

   | Feature set | Inputs | Purpose |
   |---|---|---|
   | Baseline | `lon`, `lat` | How well does location alone predict presence? |
   | Coordinates + environment | `lon`, `lat`, plus a selected subset of environmental variables | Main model |
   | Environment only | environmental variables, no coordinates | Does the model learn environmental relationships rather than location? |

   About 6 to 10 environmental variables are used, for example mean temperature, annual precipitation, temperature and precipitation seasonality, elevation, soil pH, soil sand content and human footprint. Strongly correlated variables are dropped. Land cover is added once its 13 columns are documented.

5. **Models.** Both are scikit-learn pipelines with median imputation, and the class weights are balanced.
   - **Logistic regression** (with standardisation): interpretable, linear.
   - **Random forest:** flexible, non-linear.
6. **Validation.** 5-fold cross-validation, run two ways on the same models and features:
   - **Random CV**, stratified. Neighbouring surveys can fall in both train and test, so this rewards memorising locations.
   - **Spatial CV.** Surveys are grouped into 2° x 2° latitude/longitude blocks and whole blocks are held out (`GroupKFold`). This is the stricter and more honest estimate for new areas.
7. **Metrics.** PR-AUC (compared with the prevalence, which is the score of a model with no skill), ROC-AUC, precision and recall at a 0.5 threshold.
8. **Interpretation.** Permutation importance and partial dependence (response curves) for the random forest, and standardised coefficients for logistic regression. These show associations, not ecological causation.
9. **Maps.** Presence and absence locations, and out-of-fold predicted probabilities at the survey locations.

## Status

Work in progress. No results have been recorded yet.

## Limitations

- **Absences are not observed.** They mean "not on the survey's species list", so some absences are false.
- **Uneven sampling.** About 55% of surveys are in Denmark, 17% in the Netherlands and 15% in France. Plot size also varies, and some surveys have no recorded area.
- **Imbalanced classes.** Metrics such as PR-AUC depend on prevalence, so scores are comparable only within one species.
- **Resolution.** Climate and soil are coarse (about 1 km or more), so they describe the surroundings rather than the exact plot.
- **No prediction surface.** Only extracted values at survey points are available, so maps show predictions at the survey locations.
- **Association only.** Variable importance does not imply ecological causation.
- **Possible extension.** The final model can be repeated on a second and third species.

## Setup

Python 3.11 with `numpy`, `pandas`, `matplotlib`, `scikit-learn` (1.6 or newer, for `GroupKFold(shuffle=True)`), `jupyterlab`. Open the notebook from this folder so that the relative `GeoPlantData/` path resolves.