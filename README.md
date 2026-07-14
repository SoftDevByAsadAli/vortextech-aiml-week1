# VortexTech AI/ML Internship – Week 1: Data Cleaning & Exploratory Analysis

## What this is
Week 1 submission for the VortexTech AI & ML Internship Track. The task: take a raw,
messy public dataset and prepare it for analysis using Python and Pandas.

**Dataset used:** [Titanic Passenger Dataset](https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv)
(891 rows, 12 columns) — the classic Kaggle Titanic dataset, mirrored as a public CSV.

## What was done
- Loaded the dataset with Pandas and inspected it with `.head()` / `.info()`
- Identified missing values (`Age`, `Cabin`, `Embarked`), checked for duplicate rows,
  and flagged columns with incorrect data types (`Survived`, `Pclass` stored as plain
  integers instead of categories)
- Cleaned the data:
  - `Age` → filled missing values with the **median** (robust to the right-skewed
    distribution)
  - `Cabin` → **dropped** (77% missing, too sparse to impute reliably)
  - `Embarked` → filled missing values with the **mode** (only 2 rows affected)
  - Converted `Survived`, `Pclass`, `Sex`, `Embarked` to categorical dtype
  - Ran `drop_duplicates()` as a best-practice check (0 duplicates found)
- Produced summary statistics: `df.describe()`, mean vs. median Fare/Age, and
  `value_counts()` for `Pclass` and `Survived`
- Produced two visualizations:
  - Histogram of passenger Age distribution
  - Bar chart of survival rate by passenger class

## Files
- `week1_data_cleaning_eda.ipynb` — the full notebook, with markdown explanations
  and comments at every step
- `titanic.csv` — the raw dataset used
- `README.md` — this file

## How to run it
1. Clone this repo:
   ```bash
   git clone https://github.com/<your-username>/vortextech-aiml-week1.git
   cd vortextech-aiml-week1
   ```
2. Install dependencies:
   ```bash
   pip install pandas matplotlib seaborn jupyter
   ```
3. Launch Jupyter and open the notebook:
   ```bash
   jupyter notebook week1_data_cleaning_eda.ipynb
   ```
4. Run all cells (`Cell → Run All`) to reproduce the cleaning steps, statistics, and charts.

## Author
Asad Ali — VortexTech AI & ML Internship Track, Week 1
