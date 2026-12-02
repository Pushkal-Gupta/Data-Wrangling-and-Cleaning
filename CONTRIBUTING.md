# Contributing to Data Wrangling and Cleaning

This repository is a learning log of data wrangling, cleaning and exploratory analysis on real-world datasets, using pandas, NumPy, Matplotlib and Seaborn. Modeling is explicitly out of scope.

## What contributions are welcome

- Fixes to cleaning steps that are wrong (bad type conversions, dropped rows that should be kept, mishandled missing values).
- Reproducibility fixes, such as replacing hard-coded absolute paths with paths relative to the repository.
- Clearer markdown explanations, typo fixes and better validation plots in existing notebooks.
- New cleaning or EDA notebooks on small, openly licensed datasets (open an issue first, see below).

Open an issue first for:

- A new notebook or a new dataset.
- Changes to the files in `Datasets/`.
- Anything that changes the conclusions an existing notebook reaches.

Not accepted: machine learning models, deep learning, model evaluation or deployment. The README lists these as out of scope; they belong in separate repositories.

## Setup

There is no requirements file. The notebooks import pandas, numpy, matplotlib, seaborn and (in `Covid-EDA.ipynb`) tabulate:

```bash
git clone https://github.com/Pushkal-Gupta/Data-Wrangling-and-Cleaning.git
cd Data-Wrangling-and-Cleaning
pip install pandas numpy matplotlib seaborn tabulate jupyter
```

## Checking a change

There are no automated tests. Check a change by re-running the notebook you touched top to bottom with a fresh kernel ("Restart & Run All") and confirming every cell runs and the outputs make sense.

Be aware that the notebooks do not all load data the same way yet:

- `EDA using Python.ipynb` and `EDA2 using Python.ipynb` read from absolute paths on the owner's machine. Point them at `Datasets/` locally to run them.
- `Covid-EDA.ipynb` reads `dataCovid.csv` and `popCovid.csv` by bare file name.
- `Credit_Card_Fraud_Detection.ipynb` reads `/content/creditcard.csv` (a Colab path); that dataset is not in the repository.

Fixing these to use relative paths into `Datasets/` is a welcome change. Do not commit a path edit that only works on your machine.

## Making a change

1. Fork the repository and create a branch from `main`.
2. Keep the pull request small and focused on one notebook or one fix.
3. In the description, say what changed, how you checked it, and whether any results or plots changed. Link the issue if there is one.

Repository rules:

- Datasets go in `Datasets/`, notebooks in `EDA/`. Keep datasets small, and state the source and license of any new one in the pull request.
- Do not commit large raw data files. Link to them instead.
- Notebooks are committed with their outputs. Re-run before committing so the outputs match the code.
- Do not edit a CSV in `Datasets/` to "clean" it. The cleaning belongs in the notebook, where it can be seen.

## Reporting bugs

Open an issue with the notebook name, the cell that fails, your OS and Python version, the pandas version, and the full traceback or the output you did not expect.

## License

By contributing, you agree that your contributions will be licensed under the same license as
this project (see [LICENSE](LICENSE)).
