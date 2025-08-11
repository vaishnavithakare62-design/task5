# Task 5: Exploratory Data Analysis (EDA)
#  Objective:
- Extract insights using visual and statistical exploration.

#Dataset
- Test.csv

# Files :
- test.csv — Original Titanic dataset (raw data).
- test_cleaned.csv — Cleaned and feature-engineered dataset.
- test.py — Python script used for EDA & data cleaning.

#Steps Performed
1. Data Loading & Inspection
- Loaded CSV file using pandas.read_csv().
- Displayed dataset shape, first few rows, column info, summary statistics, and missing values count.

2. Data Cleaning
- Removed duplicates to avoid redundant data.
- *Converted Pclass to categorical* type for better representation.
- Imputed missing values:
  - Embarked → filled with mode (most frequent value).
  - Fare → filled with median if missing.
  - Age → filled with median per passenger title.
- Dropped Cabin details, replaced with a binary flag (HasCabin).

3. Feature Engineering
- Extracted passenger Title from the Name column.
- Grouped rare titles under the label "Rare".
- Standardized similar titles (Mlle → Miss, Mme → Mrs, etc.).
- Created FamilySize = SibSp + Parch + 1.
- Created IsAlone flag for passengers traveling alone.
- Created AgeBin to categorize passengers into:
  - Child, Teen, YoungAdult, Adult, Senior.
- Created FareBin (quartile-based bins).

4. Saving Results
- Cleaned dataset saved as test_cleaned.csv.
