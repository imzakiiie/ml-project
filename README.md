# Network Traffic Analytics & Threat Prediction

Classifies CICIDS2017 Friday flow records into `BENIGN`, `PortScan`, `DDoS`, and `Bot`, wrapped in a FastAPI backend and Streamlit UI.

## What I Actually Built & Changed
- Merged the 3 Friday CICIDS2017 CSVs (703,245 rows → 702,718 after dropping 527 NaN/Inf rows), checked schema/SHA-256 checksums, and pruned 78 features to 46 using Pearson correlation (`|r| > 0.90`).
- Hit a class-imbalance wall on `Bot` (1,966 rows, 0.28%): an untuned Random Forest got 99.72% accuracy but only **0.5471** recall on `Bot`.
- Compared 6 tree models (Decision Tree, Extra Trees, XGBoost, LightGBM, CatBoost, Random Forest), then used train-only random oversampling + balanced class weights + `RandomizedSearchCV` on Random Forest (500 trees, `max_depth=30`, `min_samples_split=5`, `sqrt`).
- Built `POST /predict` in FastAPI (Pydantic validation, async MongoDB Atlas logging) and a Streamlit form pre-filled with training medians.
- Wired MLflow (DagsHub) tracking, S3 storage for `best_model.pkl` (~287 MB), Docker, and GitHub Actions → ECR → EC2.

## Test Results (140,648 rows)
| Model | Accuracy | Macro F1 | Bot Recall |
| :--- | :---: | :---: | :---: |
| Random Forest (baseline, no oversampling) | 99.72% | 0.9361 | 0.5471 |
| XGBoost | 99.73% | 0.9849 | 0.9338 |
| LightGBM | 99.71% | 0.9836 | 0.9262 |
| Extra Trees | 99.68% | 0.9812 | 0.9160 |
| CatBoost | 99.69% | 0.9801 | 0.9109 |
| Decision Tree | 99.41% | 0.9728 | 0.8804 |
| Random Forest (tuned + oversampled) | 99.70% | 0.9873 (CV) | 0.9541 |

Note on numbers: the report's per-class table recalculates to `0.9776` macro-F1 (and `Bot` precision is `0.8844`, so oversampling adds false alerts—Benign-as-Bot went from 6 to 41).

## Honest Caveats
- Offline CSV flows only (Friday capture); no live packet capture or Kafka stream yet.
- Oversampling duplicates existing `Bot` rows on the train split, so CV scores are optimistic and unseen botnet patterns aren't tested.
- `best_model.pkl` is ~287 MB and runs on one EC2 box; training peak RAM passed 6 GB.
- I haven't reconciled the slight metric mismatches between the report and notebook logs yet.

## Run Locally
```bash
git clone [https://github.com/imzakiiie/ml-project.git](https://github.com/imzakiiie/ml-project.git)
cd ml-project
pip install -r requirements.txt
# set AWS, MongoDB, and MLflow/DagsHub env vars first
uvicorn <api_module>:app --reload --port 8000
streamlit run <ui_module>.py

