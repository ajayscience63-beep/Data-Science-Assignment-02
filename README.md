# Data-Science-Assignment-02
# Data Analysis: Titanic & AdventureWorks Customers

## Overview
This project analyses two datasets using Python:
- **Titanic** (891 rows, 12 columns): passenger details and survival outcome.
- **AdventureWorks Customers** (18,361 rows, 24 columns): customer demographics, occupation and income.

## Tasks Covered
1. Basic operations using NumPy and Pandas
2. Data loading and manipulation using Pandas
3. Exploratory Data Analysis (EDA)
4. Data preprocessing (missing values, duplicates, outliers, encoding, scaling)
5. Data visualization using Matplotlib and Seaborn

## Files
| File | Description |
|---|---|
| `Data_Analysis_Titanic_AWCustomers.ipynb` | Main notebook with code, outputs and explanations |
| `titanic.csv` | Titanic dataset |
| `AWCustomers.csv` | AdventureWorks customers dataset |

## Tools Used
Python, NumPy, Pandas, Matplotlib, Seaborn, Jupyter Notebook

## Preprocessing Highlights
- **Titanic:** filled missing age (median by title and class), fare (median by class) and embarked (mode); converted `cabin` into a `has_cabin` flag; capped fare outliers using the IQR method.
- **AdventureWorks:** dropped near-empty columns (`Title`, `Suffix`, `AddressLine2`); filled `MiddleName`; removed 6 duplicate CustomerIDs; capped income outliers using the IQR method.

## Key Findings
- **Titanic:** Only 38% survived. Women survived far more than men (74% vs 19%), and survival dropped with passenger class (63% in 1st class vs 24% in 3rd).
- **AdventureWorks:** Income is right-skewed. Professionals and Managers earn the most, and income rises with education level and number of cars owned.

## How to Run
1. Clone the repository.
2. Install the libraries: `pip install numpy pandas matplotlib seaborn jupyter`
3. Open the notebook: `jupyter notebook Data_Analysis_Titanic_AWCustomers.ipynb`
4. Keep both CSV files in the same folder as the notebook.
