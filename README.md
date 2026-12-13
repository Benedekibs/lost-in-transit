# Lost in Transit: Mapping the Bottlenecks Behind Delivery Delays

MSc in IT for Business Data Analytics, capstone project (CAPB352), International Business School, Budapest.
Author: Benedek Pap

## About the project

The project looks at late deliveries at DataCo, an international retailer with four shipping services (Same Day, First Class, Second Class and Standard Class). It asks two questions:

1. Where are late deliveries concentrated, and which combinations of geography, shipping service and order characteristics are linked to them?
2. Can late orders be identified when the order is placed, and does machine learning do better than simple business rules?

The work combines descriptive and statistical analysis with classification models (logistic regression, random forest and gradient boosting). The models are compared with simple rules and tested on a later, unseen time period. The results are then turned into management priorities. All results are associations in historical data, not causal effects.

## Main results

- 57.3% of the 62,897 non-cancelled orders were shipped later than promised.
- Lateness depends on the shipping service, not on geography. After controlling for the service, no market, region or country is significantly different.
- Most lateness comes from the delivery promises. First Class always takes 2 days but promises 1, so every First Class order is late. Second Class promises 2 days but ships as slowly as Standard Class (2-6 days, 4 on average). Same Day orders placed after 12:00 always ship the next day.
- A simple rule based on the shipping service and the Same Day noon cut-off predicts lateness as well as the machine learning models (test ROC-AUC 0.775 for the rule vs 0.777-0.780 for the models; the differences are not significant).
- Illustrative scenario: a 2-day First Class promise plus a communicated Same Day cut-off would lower the recorded late rate from 57% to 39%, without any operational change.

| Shipping services: volume, late rate and total delay | Promised vs actual shipping days |
|---|---|
| ![Service priority map](figures/06_business/fig16_service_priority_map.png) | ![Promise vs actual](figures/03_eda/fig06_promise_vs_actual.png) |

| Test performance of rules and models | Late rate under illustrative scenarios |
|---|---|
| ![Test ROC-AUC](figures/05_evaluation/fig12_test_auc_with_ci.png) | ![Scenarios](figures/06_business/fig18_scenarios.png) |

## Data

DataCo SMART Supply Chain for Big Data Analysis
Constante, F., Silva, F. and Pereira, A. (2019). Mendeley Data, V5. https://doi.org/10.17632/8gx2fvg2k6.5
Also on Kaggle: https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis

Only `DataCoSupplyChainDataset.csv` (180,519 order items, 53 columns) is used. The file is about 96 MB and is not included in this repository. See [`data/README.md`](data/README.md).

## Repository structure

```
├── README.md
├── requirements.txt
├── data/
│   └── README.md                  How to get the dataset (CSV not included)
├── notebooks/
│   ├── 01_Data_Inspection.ipynb
│   ├── 02_Data_Preparation.ipynb
│   ├── 03_Exploratory_Data_Analysis.ipynb
│   ├── 04_Predictive_Modelling.ipynb
│   ├── 05_Evaluation_and_Explainability.ipynb
│   └── 06_Business_Analysis.ipynb
├── figures/                       Figures saved by the notebooks (one folder per notebook)
└── results/                       Result tables saved by the notebooks (one folder per notebook)
```

| Notebook | Content | Saves to |
|---|---|---|
| 01 Data Inspection | Data structure and quality, unit of analysis, target definition, time coverage, variable register (leakage control) | `figures/01_inspection`, `results/01_inspection` |
| 02 Data Preparation | Order-level dataset, outlier check, calendar features, chronological train/validation/test split, grouped random split | `figures/02_preparation`, `results/02_preparation`, `prepared_data/` |
| 03 Exploratory Data Analysis | Performance by service, promise vs actual time, Same Day cut-off, geography (crude and service-mix-adjusted), within-service tests | `figures/03_eda`, `results/03_eda` |
| 04 Predictive Modelling | Rule baselines, logistic regression, random forest, gradient boosting, time-series cross-validation, feature iterations, ablation | `figures/04_modelling`, `results/04_modelling`, `models/` |
| 05 Evaluation and Explainability | Test results with bootstrap intervals, calibration, thresholds and review workloads, subgroups, permutation importance, robustness check | `figures/05_evaluation`, `results/05_evaluation` |
| 06 Business Analysis | Priorities by objective, realistic promises, scenarios, Same Day cut-off, alert policy, management decision table | `figures/06_business`, `results/06_business` |

The `prepared_data/` and `models/` folders are created when the notebooks run. They are not stored here because they can be rebuilt from the raw data.

## How to run

The notebooks are written for Google Colab with the dataset in Google Drive.

1. Download `DataCoSupplyChainDataset.csv` (see `data/README.md`).
2. Create the folder `MyDrive/lost in transit/` in Google Drive and put the CSV in it.
3. Open the notebooks in Colab and run them in order, 01 to 06. Each notebook mounts Google Drive, reads the outputs of the previous notebooks and saves its own outputs in the project folder. Notebook 04 takes about 5-10 minutes; the others take less than a minute.

To use another folder, change `PROJECT_DIR` in the setup cell of each notebook. Outside Colab, set the environment variable `LOST_IN_TRANSIT_DIR` to the folder that contains the CSV, and install the packages in `requirements.txt`.

## Use of AI tools

AI tools were used to support the development of the code, in line with the module's AI-use policy. First versions of the notebooks were generated with ChatGPT (OpenAI); they were then reviewed, corrected and rewritten with Claude (Anthropic). Each notebook starts with a short disclosure note, and AI use is documented in the appendix of the written report.

## Licence and data use

The code was written for academic assessment. The dataset remains subject to the terms of its original publishers.
