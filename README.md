# Laptop Data Immersion & Wrangling

This project focuses on the initial steps of data understanding, cleaning, and transformation for a dataset containing laptop specifications and prices. The goal is to prepare the data for further analysis, potentially leading to a laptop price prediction model.

## Dataset
The dataset used is `laptop_scrap_data.csv`, which contains various attributes of laptops including brand, type, screen specifications, CPU, GPU, RAM, storage, weight, operating system, and price.

## Notebook Overview

This notebook covers the following key stages of data immersion and wrangling:

### 1. Data Access & Familiarization
- Loaded the `laptop_scrap_data.csv` into a pandas DataFrame.
- Displayed the first few rows (`df.head()`) to get an initial look at the data structure.
- Examined basic information about the DataFrame (`df.info()`) to understand data types and non-null counts.

### 2. Data Dictionary
- Created a preliminary data dictionary outlining column names, their data types, and initial descriptions. This serves as a foundational reference that can be refined as understanding deepens.

### 3. Data Quality Assessment
- **Missing Values:** Identified columns with missing values and calculated their percentage. Noted that 3 rows had missing values across all columns.
- **Duplicate Rows:** Checked for and identified duplicate entries in the dataset. Found 2 duplicate rows, which were also part of the missing value entries.
- **Inconsistent Formatting and Outliers (Initial Look):** Inspected unique values for categorical columns (`Company`, `TypeName`, `ScreenResolution`, `Cpu`, `Gpu`, `OpSys`, `Storage_Type`, `Storage_Category`) and descriptive statistics for numerical columns to spot initial inconsistencies or potential outliers.

### 4. Data Cleaning & Transformation
- **Handling Missing Values and Duplicate Rows:** Dropped the 3 rows with missing values, which also resolved the duplicate row issue, as they represented a small fraction of the data.
- **Standardizing 'ScreenResolution' Column:** Corrected inconsistencies in the `ScreenResolution` column (e.g., `'2560 x 1600)'` was standardized to `'2560 x 1600'`).
- **Reviewing Data Types and Values:** Re-examined the DataFrame information and descriptive statistics to confirm the cleaning steps were effective.

### 5. Outlier Detection (Numerical Columns)
- Used the Interquartile Range (IQR) method to detect potential outliers in numerical columns such as `Inches`, `Ram_GB`, `Weight_kg`, `SSD`, `HHD`, `Total_Storage_GB`, and `Price`.
- Visualized outlier distributions using box plots to understand their presence, noting that no action was taken on outliers at this stage, but their presence is documented.

### 6. Further Categorical Data Cleaning and Consolidation
- Inspected value counts for highly cardinal categorical columns like `Company`, `Cpu`, `Gpu`, and `TypeName` to identify opportunities for further consolidation or feature extraction.
- Noted that `Cpu` and `Gpu` have high cardinality, suggesting potential for more advanced text processing and feature engineering in later stages.

### 7. Feature Engineering
- **CPU Brand Extraction:** Created a new categorical feature `Cpu_Brand` by extracting the brand (Intel, AMD, Apple, Other) from the `Cpu` column.
- **Screen Resolution Categorization:** Created a new categorical feature `Resolution_Category` by grouping `ScreenResolution` into simplified categories (`HD`, `FHD`, `QHD`, `UHD`, `Other`).

### 8. Final Review and Output
- Reviewed the final `df_cleaned` DataFrame's information and head to ensure all transformations were applied correctly.
- The `df_cleaned` DataFrame is now prepared for further exploratory data analysis, visualization, and potentially model building.

## Tools and Libraries
- **pandas:** For data manipulation and analysis.
- **numpy:** For numerical operations.
- **matplotlib.pyplot:** For basic plotting and visualization.
- **seaborn:** For advanced statistical data visualization.
