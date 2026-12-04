## 🚀 Featured Data Science Work


### 🏡 [Waterfront on a Budget: King County Housing EDA](https://github.com/ArielRRodrig/ds-eda-kingcounty) *(solo project)*

Exploratory analysis of about 21,600 home sales in the Seattle area to find waterfront homes for a buyer who wants a place that is affordable, isolated and still central. I engineered a centrality feature from **drive distances along the OpenStreetMap road network**, because lakes and inlets make straight-line distances misleading. The three best offers cost **\$380k–\$960k**, far below the waterfront median of \$1.51M.

- **My Contributions:**
  * **Data extraction:** Joined two PostgreSQL tables with SQL and loaded the result into pandas.
  * **Feature engineering:** Calculated shortest drive distances to downtown Seattle and Bellevue with `OSMnx` and `NetworkX`.
  * **Analysis:** Compared waterfront and inland prices, mapped prices geographically, and used PCA and correlations to identify trade-offs between price, isolation and centrality.
  * **Recommendations:** Turned the client's wishes into explicit filters and delivered a ranked shortlist with stated limitations.
- **Tech Stack:** `Python` • `SQL` • `pandas` • `GeoPandas` • `OSMnx` • `NetworkX` • `scikit-learn` • `seaborn` • `uv`
- **Direct Links:** [Repository](https://github.com/ArielRRodrig/ds-eda-kingcounty) | [Notebook](https://github.com/ArielRRodrig/ds-eda-kingcounty/blob/main/eda_project_RODRIGUEZ_OK.ipynb)

### ✈️ [TunisAir Flight Delay Prediction](https://github.com/moagomezco/ds-ml-project-flight_delay_prediction) *(3-Person Team Project)*
Built an end-to-end machine learning pipeline on 2016–2018 historical flight records to forecast departure delays that might cause high-risk operational bottlenecks, achieving **71.50 min RMSE** (**3.82 SD**) with a tuned Histogram Gradient Boosting Regressor.

- **My Contributions:**
  - **Data Cleaning & Feature Engineering:** Collaborated in building the preprocessing pipeline (`01_data_cleaning.ipynb`) and engineered temporal spacing (`Interval`), route, and schedule features.
  - **EDA & Visual Storytelling:** Investigated right-skewed delay patterns and airport congestion bottlenecks (`02_EDA.ipynb`, `assets/`).
  - **Model Experimentation:** Trained, tuned, and benchmarked Ridge, Spline, and HGBRT models (`03_model_development.ipynb`).
  - **Model Deployment:** Preprocessing of test data using the same cleaning and feature-engineering logic as 01_data_cleaning.ipynb and use the best model to predict the delays in the test dataset.
- **Tech Stack:** `Python` • `Pandas` • `Scikit-Learn` • `Matplotlib / Seaborn` • `uv`
- **Direct Links:** [ETL & Features](https://github.com/moagomezco/ds-ml-project-flight_delay_prediction/tree/main/01_data_cleaning.ipynb) | [EDA & Charts](https://github.com/moagomezco/ds-ml-project-flight_delay_prediction/tree/main/02_EDA.ipynb) | [Model Training](https://github.com/moagomezco/ds-ml-project-flight_delay_prediction/tree/main/03_model_development.ipynb) | [Model Testing](https://github.com/moagomezco/ds-ml-project-flight_delay_prediction/blob/main/04_prediction_test.ipynb)

### 🔎 [Which COVID-19 Tweets Need Fact-Checking?](https://github.com/ArielRRodrig/ds-capstone_checkthat) *(3-Person Team Capstone, my contribution)*

NLP classifier that flags tweets containing claims **worth fact-checking** (CLEF-2022 CheckThat! Lab, Task 1A, about 3,000 English tweets, 21% positive). In my part of the project, a logistic regression on frozen `twitter-roberta` sentence embeddings reached **F1 = 0.618 on the gold test set**, about 2.4× the random baseline and comparable to about 4th of 14 entries on the official 2022 English leaderboard. Neural networks, CNNs, data augmentation and few-shot fine-tuning did not beat it beyond noise.

*This repository contains my own contribution, published independently. It does not include my teammates' work.*

- **My Contributions:**
  * **Modeling:** Built and compared linear, MLP, CNN and SetFit-style approaches against the official baselines.
  * **Evaluation:** Kept the gold test set out of all model choices, and reported seed variation or bootstrap confidence intervals.
  * **Findings:** Showed that the text representation, not the classifier, limited performance, and that translated or back-translated data did not help a frozen encoder.
  * **Engineering:** Packaged the final model into training and prediction scripts, with MLflow experiment tracking and `pytest` tests.
- **Operating Point:** Recall ≈ 0.97 at precision ≈ 0.45, a triage setting that misses very few check-worthy tweets.
- **Tech Stack:** `Python` • `scikit-learn` • `PyTorch` • `sentence-transformers` • `TensorFlow/Keras` • `SetFit-style fine-tuning` • `MLflow` • `pytest`
- **Direct Links:** [Repository](https://github.com/ArielRRodrig/ds-capstone_checkthat) | [Results Summary](https://github.com/ArielRRodrig/ds-capstone_checkthat/blob/main/notebooks/01_SUMMARY_task1A_all_approaches.ipynb) | [Final Model](https://github.com/ArielRRodrig/ds-capstone_checkthat/blob/main/notebooks/03_LogReg_embeddings_FINAL.ipynb)
