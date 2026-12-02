# AGENTS.md

## Project

Jupyter notebooks for data wrangling, cleaning, preprocessing and exploratory checks on real-world datasets. Focus is making messy data usable. Machine learning, deep learning and model evaluation are explicitly out of scope (README, "Out of Scope").

## Setup

No requirements file. Notebook metadata records Python 3.13 where present.

```bash
pip install pandas numpy matplotlib seaborn tabulate jupyter
```

## Commands

No scripts, tests, linter or build. The only check is re-running a notebook top to bottom with a fresh kernel ("Restart & Run All").

## Layout

- `Datasets/`: input CSVs (`StudentsPerformance.csv`, `world_population.csv`, `dataCovid.csv`, `popCovid.csv`).
- `EDA/EDA using Python.ipynb`: StudentsPerformance EDA. Reads `../Datasets/StudentsPerformance.csv`.
- `EDA/EDA2 using Python.ipynb`: world population EDA. Reads `../Datasets/world_population.csv`.
- `EDA/Covid-EDA.ipynb`: COVID data cleaning and EDA; reads `dataCovid.csv`/`popCovid.csv` by bare name; uses `tabulate`.
- `EDA/Credit_Card_Fraud_Detection.ipynb`: reads `../Datasets/creditcard.csv`, which is not committed (Kaggle download, gitignored); includes a scikit-learn logistic regression.

## Conventions

- pandas for wrangling, Matplotlib/Seaborn for validation plots, NumPy as needed.
- Explanations live in markdown cells next to the code.
- Notebooks are committed with outputs.
- File names in `EDA/` contain spaces; quote them in shell commands.

## Rules / don't

- Do not add modeling (scikit-learn estimators, deep learning, model evaluation) to any notebook. The existing logistic regression in `Credit_Card_Fraud_Detection.ipynb` predates this rule; do not extend it.
- Do not hand-edit CSVs in `Datasets/`; cleaning happens in notebooks.
- Do not commit large raw datasets (e.g. `creditcard.csv`).
- Do not commit a data path that only resolves on your machine. If fixing paths, make them relative to the notebook (`../Datasets/<file>.csv`).
- Keep notebook outputs, and make sure they come from a clean run.
- New notebooks or datasets need an issue first.

## Before you finish

Restart the kernel and run all cells of every notebook you changed. Confirm no cell errors, that shapes, missing-value counts and plots still make sense, and that only the intended files changed (`git status`).
