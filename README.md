# 🎵 Music Tours Dataset – Data Cleaning & Preprocessing

## 📌 Project Overview

This project focuses on cleaning and preprocessing a dataset containing information about the highest-grossing music tours by female artists.

The main objective is to transform raw and inconsistent data into a clean, structured, and analysis-ready dataset using Python and Pandas.

This project demonstrates practical data cleaning techniques, including handling missing values, removing unwanted characters, standardizing column names, converting data types, and validating data quality.

## 🎯 Project Objectives

- 🧹 Clean and preprocess raw music tour data.
- 🔍 Identify and inspect missing values.
- 🔢 Convert ranking and financial columns into appropriate numeric formats.
- ✨ Remove unwanted characters and citation markers.
- 📊 Perform data quality checks and validation.
- 📁 Export the cleaned dataset for further analysis.

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| 🐍 Python | Programming and data processing |
| 🐼 Pandas | Data cleaning and manipulation |
| 🔢 NumPy | Numerical operations |
| ☁️ Google Colab | Development environment |
| 🐙 GitHub | Project hosting and documentation |

## 📂 Dataset Information

The dataset contains information about the highest-grossing music tours by female artists.

**Dataset Details:**

- Total Records: 20
- Total Columns: 11
- File Format: CSV
- Data Category: Music and Financial Performance

**Key Features:**

| Column | Description |
|---|---|
| rank | Overall tour ranking |
| peak | Peak ranking |
| all_time_peak | All-time peak ranking |
| actualgross | Actual tour revenue |
| adjustedgross_in_2022_dollars | Inflation-adjusted revenue |
| artist | Artist name |
| tour_title | Music tour name |
| years | Tour duration |
| shows | Number of shows |
| average_gross | Average gross revenue |
| ref | Reference information |

## 🧹 Data Cleaning & Preprocessing

The following operations were performed:

1. **Data Inspection:** Examined dataset structure, dimensions, columns, and data types.
2. **Missing Value Analysis:** Identified missing values and inspected affected records.
3. **Column Standardization:** Converted column names into lowercase and consistent naming conventions.
4. **Ranking Cleanup:** Removed citation markers from ranking values and converted them into nullable integer types.
5. **Currency Cleaning:** Removed dollar signs and commas from financial columns and converted them into numeric formats.
6. **Text Cleaning:** Removed unnecessary leading and trailing whitespace from text columns.
7. **Data Type Conversion:** Converted numerical fields into appropriate data types.
8. **Duplicate Detection:** Checked for duplicate records.
9. **Data Validation:** Verified missing values, data types, and statistical summaries.
10. **CSV Export:** Exported the cleaned dataset for further analysis.

## 📊 Final Data Quality Report

| Metric | Result |
|---|---:|
| Total Records | 20 |
| Total Columns | 11 |
| Original Missing Values | 25 |
| Missing Values After Cleaning | 27 |
| Duplicate Rows | 0 |
| Valid Actual Gross Values | 18 |
| Valid Adjusted Gross Values | 20 |
| Valid Average Gross Values | 20 |

**Data Quality Note:** Two missing values were identified in the `actualgross` column during numeric conversion. Missing values in the ranking and financial columns were preserved rather than replaced with zero or estimated values.

## 📸 Project Screenshots

### 1️⃣ Dataset Preview

Initial dataset inspection showing the dataset dimensions, column names, and first ten records.

<img width="1502" height="577" alt="dataset_preview png" src="https://github.com/user-attachments/assets/5fbca5db-bdbe-4664-ae55-88502b2d3eb2" />


### 2️⃣ Data Cleaning Process

Demonstrates missing-value inspection, ranking cleanup, currency conversion, and updated data types.

<img width="633" height="645" alt="data_cleaning png (2)" src="https://github.com/user-attachments/assets/6a25161b-c3c5-4e88-9efc-00c060d8b820" />
<img width="683" height="577" alt="data_cleaning png" src="https://github.com/user-attachments/assets/c758d4f4-797c-495d-a7b0-61dc07b58281" />


### 3️⃣ Final Data Quality Report

Displays the final dataset dimensions, missing-value summary, duplicate check, data types, and statistical summary.

<img width="666" height="556" alt="data_quality_report png" src="https://github.com/user-attachments/assets/4ab487b2-85e5-4c02-ae69-0a59d31311c9" />
<img width="1242" height="702" alt="data_quality_report png (2)" src="https://github.com/user-attachments/assets/276bb832-8dda-4e24-93bc-ef5b5a974e24" />


## 🚀 How to Run the Project

1. Clone or download this repository.
2. Open the Jupyter Notebook using Google Colab or Jupyter Notebook.
3. Upload the original music tours CSV dataset.
4. Execute the notebook cells sequentially.
5. Review the data cleaning and preprocessing operations.
6. Explore the cleaned CSV output.

## 💡 Key Learnings

- Practical data cleaning using **Python** and **Pandas**.
- Identifying and handling missing data.
- Working with numeric and string data types.
- Cleaning currency and ranking columns.
- Performing data quality validation.
- Preparing datasets for exploratory data analysis.

## 🔮 Future Improvements

- Perform Exploratory Data Analysis (EDA).
- Compare music tour revenues across artists.
- Analyze tour performance across different years.
- Build interactive dashboards using **Power BI**.
- Visualize revenue trends and artist performance.

---

⭐ If you find this project useful, feel free to explore the repository and share your feedback!

**Built with Python, Pandas, and a passion for Data Analytics!** 🚀
