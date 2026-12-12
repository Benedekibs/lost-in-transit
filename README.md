# Lost in Transit: Mapping the Bottlenecks Behind Delivery Delays

MSc in IT for Business Data Analytics capstone project (CAPB352), International Business School, Budapest.
Author: **Benedek Pap**

## Project overview

This project uses historical order and shipping records from an international retailer to identify where recorded delivery performance is weakest, which shipping services, destinations and order characteristics are associated with late shipments, and whether late orders can be identified at the time of order placement.

**Research question.** Where are the potential bottlenecks in the international distribution network, and which combinations of geography, shipping service and order characteristics are most strongly associated with late deliveries?

The analysis combines descriptive and statistical comparisons with binary classification models (logistic regression, random forest and gradient boosting). The models are compared against simple business baselines and evaluated on a held-out, chronologically later test period. The findings are translated into management priorities. All results describe associations in observational data and are not causal estimates.

## Data

**DataCo SMART Supply Chain for Big Data Analysis**
Constante, F., Silva, F. and Pereira, A. (2019). Mendeley Data, V5. https://doi.org/10.17632/8gx2fvg2k6.5
Also available on Kaggle: https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis

Only `DataCoSupplyChainDataset.csv` (180,519 order-item records, 53 columns) is used. The file is about 96 MB and is **not included in this repository**. See [`data/README.md`](data/README.md) for download instructions.

## Repository structure

```
├── README.md              Project description and instructions
├── requirements.txt       Python dependencies
├── data/
│   └── README.md          How to obtain the dataset (CSV not included)
└── notebooks/
    ├── 01_Data_Inspection.ipynb
    ├── 02_Data_Preparation.ipynb
    ├── 03_Exploratory_Data_Analysis.ipynb
    ├── 04_Predictive_Modelling.ipynb
    ├── 05_Evaluation_and_Explainability.ipynb
    └── 06_Business_Analysis.ipynb
```

| Notebook | Purpose |
|---|---|
| 01 Data Inspection | Structure, data quality, unit of analysis, target definition, time coverage and a leakage-controlled variable register |
| 02 Data Preparation | Order-level aggregation, feature construction and the chronological train/validation/test split |
| 03 Exploratory Data Analysis | Delivery performance by service, destination, time and order characteristics, with statistical tests |
| 04 Predictive Modelling | Baselines, logistic regression, random forest and gradient boosting with time-aware hyperparameter tuning |
| 05 Evaluation and Explainability | Test-set performance, calibration, decision thresholds and model interpretation |
| 06 Business Analysis | Management priorities, scenarios and recommendations |

## How to run

The notebooks are designed for **Google Colab** with the dataset stored in Google Drive.

1. Download `DataCoSupplyChainDataset.csv` (see `data/README.md`).
2. Create a folder named `lost in transit` in the root of your Google Drive (`MyDrive/lost in transit/`) and place the CSV in it.
3. Open the notebooks in Colab and run them **in order (01 → 06)**. Each notebook mounts Google Drive and saves its outputs (prepared data, tables, figures, models) to subfolders of the project folder, which later notebooks read.

To use a different folder, change `PROJECT_DIR` in the setup cell of each notebook. Outside Colab, set the environment variable `LOST_IN_TRANSIT_DIR` to the folder containing the CSV and install the packages in `requirements.txt`.

## Results

*To be completed when the analysis is finished.*

## Use of AI tools

AI tools were used to support the development of the code in this repository, in line with the module's AI-use policy. Initial versions of the notebooks were generated with ChatGPT (OpenAI); they were then reviewed, corrected and rewritten with Claude (Anthropic). Each notebook begins with a disclosure note, and the use of AI is documented in the appendix of the written report.

## Licence and data use

The code in this repository was written for academic assessment. The dataset remains subject to the terms of its original publishers.
