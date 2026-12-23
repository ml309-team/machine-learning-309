# Customer Segmentation — Online Retail dataset

**Machine Learning course project (309).** Registered project idea: **Customer Grouping**, that is, customer segmentation.

We segment the customers of a UK-based online gift retailer by their purchasing behaviour, using the public **Online Retail** dataset from the UCI Machine Learning Repository (dataset 352: 541,909 transaction lines from 1 December 2010 to 9 December 2011, 8 columns). The study window is the first 270,254 lines, ending 19 July 2011; the notebook downloads the public file and reproduces that window, so the work can be re-run by anyone.

> **Status: team scaffold, parts still being filled.** The two notebooks below are written and run end to end. The written report that goes with them is being filled in part by part by the six team members, one folder each under `docs/`. This repository is work in progress, not a finished submission.

## Deliverables

| # | Deliverable | File | Status |
|---|-------------|------|--------|
| 1 | Segments the retailer's customers into two groups by RFM and compares five clustering algorithms | `notebooks/01_customer_segmentation.ipynb` | Notebook done; write-up in `docs/part-1` to `docs/part-6` still being filled |
| 2 | Predicts whether a customer makes a repeat purchase and compares seven classifiers | `notebooks/02_repeat_purchase_classification.ipynb` | Notebook done; write-up in `docs/part-1` to `docs/part-6` still being filled |

Both notebooks run end to end on Google Colab with nothing installed, and locally after `pip install pandas numpy scikit-learn matplotlib seaborn ipywidgets joblib openpyxl`.

## Team and parts

| # | Member | Part | Folder | Write-up |
|---|--------|------|--------|----------|
| 1 | Basant Saleh | Dataset & EDA + K-Means | [`docs/part-1/`](docs/part-1/) | not started |
| 2 | Abdullah Hamada | Data Cleaning + Agglomerative | [`docs/part-2/`](docs/part-2/) | not started |
| 3 | Mariam Mohamed | Feature Engineering + DBSCAN | [`docs/part-3/`](docs/part-3/) | not started |
| 4 | Mohamed Essam | Preprocessing & Scaling + GMM | [`docs/part-4/`](docs/part-4/) | not started |
| 5 | Abdelaziz Ahmed | Hyperparameter Tuning + Birch | [`docs/part-5/`](docs/part-5/) | not started |
| 6 | Mohamed Hussein | Model Evaluation & GUI + MiniBatch K-Means | [`docs/part-6/`](docs/part-6/) | not started |

## Working on the project

Every member has their own folder under `docs/`, named after their part, with a `README.md` inside saying exactly what that part has to contain. Nobody edits anyone else's folder.

[CONTRIBUTING.md](CONTRIBUTING.md) is the step-by-step, in Arabic, for someone who has never used git: accept the invitation, open your folder, upload your files, commit to a branch named after your part, open a pull request, and what to do if you get stuck.

The dataset and the fitted artifacts are not committed. Both notebooks load the dataset themselves, and `.gitignore` keeps `online_retail.csv`, `*.xlsx`, `*.joblib` and `*.pkl` out of the repository.
