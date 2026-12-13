# Space Debris Collision Prediction

A research project on predicting space debris collisions and planning avoidance maneuvers. It plans to combine classical orbit propagation (SGP4/SDP4) with machine learning (LSTM and Graph Neural Networks).

> **Project status: early stage.** This repository currently holds the datasets, exploratory data analysis and a first data-cleaning model. The orbit propagation, collision prediction and avoidance components described below are **planned and not yet implemented** here. MATLAB/Simulink work is being added separately.

---

## Motivation

The growing amount of debris in Earth orbit threatens crewed and uncrewed missions. Traditional tracking and avoidance methods often rely on simplified models that miss the complex dynamics of space objects. This project explores whether precise orbital mechanics combined with modern ML can give earlier and more reliable collision warnings, and inform efficient avoidance maneuvers.

## Planned approach

These parts come from the project's design documents (`Abstract explanation.docx`, `Detailed Methodology for Space Debris Prediction Model.docx`). None of them are implemented yet.

1. **Baseline orbital mechanics:** propagate debris and satellite trajectories from Two-Line Element (TLE) data using SGP4/SDP4.
2. **Temporal modeling (LSTM):** learn from sequences of position and velocity to forecast future positions.
3. **Spatial interaction modeling (GNN):** represent objects as a graph to capture interactions and find likely conjunctions.
4. **Risk analysis:** estimate collision probabilities from predicted trajectories and rank risk levels.
5. **Avoidance maneuvers:** suggest optimal maneuvers for predicted conjunctions and check them in simulation.
6. **Validation:** cross-validate during training, then compare against historical conjunction or collision events and real-time tracking.
7. **Tooling:** MATLAB and Simulink for simulation, GMAT for trajectory analysis, AWS for large-scale runs, Python for data and ML.

**Target (not yet demonstrated):** find collision threats up to 7 days in advance.

## What is implemented

| Component | Status | Where |
|---|---|---|
| Satellite catalog datasets (raw) | Done | `*.xlsx` |
| Exploratory data analysis | Done | `EDA.ipynb` |
| Imputing missing radar size (`RCS_SIZE`) with Random Forest | Prototype, has known bugs | `DEBRIS EXTRACTION.ipynb`, `Debris Data Extraction.ipynb` |
| Parsing GMAT orbit reports into SQLite | Prototype, currently fails | `Data_extractor.ipynb`, `Test 1_orbit.txt` |
| SGP4/SDP4 propagation | Planned | |
| LSTM / GNN models | Planned | |
| Collision probability and avoidance maneuvers | Planned | |
| MATLAB / Simulink models | In progress, not yet committed | |

## Repository contents

### Documents
- `Abstract explanation.docx`: research abstract (motivation, methods, intended outcomes).
- `Detailed Methodology for Space Debris Prediction Model.docx`: step-by-step plan covering data, models, validation, risk analysis, deployment and scalability.
- `Documenting progress`: project overview and progress log.

### Data
All files are raw and uncleaned. The columns match a public satellite catalog such as Space-Track's SATCAT.

| File | Rows | Contents |
|---|---|---|
| `Total_objects_dataset(Uncleaned).xlsx` | ~28,700 | Objects currently on orbit: `OBJECT_ID`, `OBJECT_NAME`, `NORAD_CAT_ID`, `COUNTRY`, `PERIOD`, `INCLINATION`, `APOGEE`, `PERIGEE`, `RCS_SIZE`, `RCSVALUE`, `LAUNCH`, `COMMENT` |
| `Decayed_objects_dataset (Uncleaned).xlsx` | ~30,800 | Objects that have re-entered (same columns plus `DECAY`) |
| `Country_wise_data(Uncleaned).xlsx` | 119 | On-orbit and decayed counts of payloads, rocket bodies and debris for each country |
| `Test 1_orbit.txt` | n/a | Sample GMAT propagation report (Keplerian elements for one spacecraft) |

### Notebooks
- **`EDA.ipynb`**: data types, missing values, summary statistics, histograms, box plots for outliers, and a correlation heatmap.
- **`DEBRIS EXTRACTION.ipynb`**: a scikit-learn pipeline (KNN imputation, scaling, one-hot encoding) with a `RandomForestRegressor` that predicts the radar size class `RCS_SIZE` (SMALL / MEDIUM / LARGE) from orbital parameters.
- **`Debris Data Extraction.ipynb`**: an earlier version of the same imputation using a `RandomForestClassifier`.
- **`Data_extractor.ipynb`**: reads SMA, ECC, INC, RAAN, AOP and MA from a GMAT report and stores them in `orbital_parameters.db` (SQLite).

## Getting started

```bash
pip install pandas numpy scikit-learn seaborn matplotlib openpyxl joblib jupyter
jupyter notebook
```

The notebooks currently load data from absolute Windows paths (`C:\Users\...\Dataset\CSV FILE\Total_objects_dataset_Uncleaned_.csv`) and from a `preprocessed_data.pkl` that isn't in the repo. To run them, export the `.xlsx` files to CSV, or switch the loader to `pd.read_excel(...)` with a relative path.

## Known issues

- **`RCS_SIZE` cleaning drops every LARGE object.** The "fill zeros with group median" step groups by columns that include `NORAD_CAT_ID`. That column is unique, so each group has one row. LARGE is label-encoded as `0`, so it becomes NaN and is then dropped. That removes about 11.9k of 28.7k rows, so the reported MSE (0.13) isn't meaningful.
- Missing `RCS_SIZE` values are encoded as their own class (`"nan"`) instead of being imputed.
- A regressor is used for a categorical target. A classifier with accuracy, F1 and a confusion matrix would fit better.
- `OBJECT_NAME` and `NORAD_CAT_ID` are used as model features. These are identifiers, so the model memorizes them instead of generalizing.
- `Data_extractor.ipynb` raises `KeyError: 'SMA'` because the parser doesn't match the GMAT report's line format.
- Data paths are hardcoded, and there is no `requirements.txt`.

## Roadmap

- [ ] Fix the `RCS_SIZE` imputation bugs listed above
- [ ] Use relative paths and add `requirements.txt`
- [ ] Commit the MATLAB / Simulink models
- [ ] Add SGP4 propagation from current TLEs (for example the Python `sgp4` package)
- [ ] Add conjunction screening (closest approach between object pairs)
- [ ] Estimate collision probability for flagged conjunctions
- [ ] Add LSTM trajectory forecasting and compare it to the SGP4 baseline
- [ ] Add GNN-based interaction modeling
- [ ] Plan and simulate avoidance maneuvers
- [ ] Validate against historical conjunction or collision events

## Contributors

- Anurag Gupta ([@Anuraggupta07](https://github.com/Anuraggupta07))
- Anshul Sajit ([@LawsGuard](https://github.com/LawsGuard)

## License

No license has been chosen yet. Until one is added, all rights are reserved by the authors.
