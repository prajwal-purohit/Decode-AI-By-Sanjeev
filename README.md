# Decode AI by Sanjeev — AI & Machine Learning Learning Portfolio

**Python · NumPy · pandas · Exploratory Data Analysis · Feature Engineering**

A structured collection of my hands-on notes, Jupyter notebooks, exercises, and datasets from the *Decode AI by Sanjeev* learning program. This repository documents how I study and implement data science fundamentals—from writing Python programs and manipulating arrays to investigating datasets and preparing features for machine learning.

> **Scope:** This is a personal coursework and practice repository, not an official course distribution or a production ML application. The material currently covers Python, NumPy, pandas, EDA and feature engineering. Additional machine-learning topics should be documented here only once they are added to the repository.

## Explore the coursework

| Module | What you'll learn | Explore |
| --- | --- | --- |
| **0 · Introduction** | Course introduction, learning resources and interview-pattern references | [Open](0.%20Introduction/) |
| **1 · Python** | Fundamentals, data types, control flow, collections, functions, OOP, exceptions, scope, file handling, database programming, modules and multithreading | [Open](1.%20Python/) |
| **2 · NumPy** | Array creation, indexing, slicing, mathematical operations, statistics and linear algebra | [Open](2.%20Numpy/) |
| **3 · pandas** | DataFrames, data manipulation, dates, multi-indexing, pivot tables, visualization and SQL on DataFrames | [Open](3.%20Pandas/) |
| **4 · EDA & Feature Engineering** | Seaborn-based analysis, missing data, outliers, categorical encoding, feature creation, scaling and data leakage | [Open](4.%20EDA%20and%20Feature%20Engineering/) |

## Selected hands-on notebooks

The following examples are available in the repository and provide a quick starting point for technical reviewers.

| Focus | Notebook |
| --- | --- |
| Python functions | [Functions in Python](1.%20Python/1.09%20Functions%20in%20Python/1.9_notes_Functions_in_Python.ipynb) |
| Python exception handling | [Exception Handling](1.%20Python/1.11%20Exception%20Handling%20in%20Python/1.11_code_Exception_Handling_in_Python.ipynb) |
| NumPy array operations | [Indexing, Slicing & Subsetting](2.%20Numpy/4.07_Code_Indexing_Slicing_Subsetting.ipynb) |
| NumPy statistics | [Statistics and Linear Algebra](2.%20Numpy/4.09_Code_Statistics_and_Linear_Algebra.ipynb) |
| pandas transformations | [Advanced DataFrame Operations](3.%20Pandas/5.04%20Key%20DataFrame%20Opearations/5.04_Code_DataFrame_Advanced_Operations.ipynb) |
| pandas reshaping | [MultiIndexing and Pivot Tables](3.%20Pandas/5.06%20MultiIndexing%20%26%20Pivot%20Table/5.06_Code_MultiIndexing_and_Pivot_Tables.ipynb) |
| Data visualization | [pandas Data Visualization](3.%20Pandas/5.07%20Data%20Visualization%20in%20Pandas/5.07_Code_Data_Visualization.ipynb) |
| Practical EDA | [Housing Dataset Analysis](4.%20EDA%20and%20Feature%20Engineering/6.02%20EDA%20in%20Seaborn/6.02_Code_EDA_Housing_Dataset.ipynb) |
| Missing-data treatment | [Handling Null Values](4.%20EDA%20and%20Feature%20Engineering/6.04%20Handling%20Missing%20Values/6.04_Code_Handling_Null_Values.ipynb) |
| Feature processing | [Categorical Encoding](4.%20EDA%20and%20Feature%20Engineering/6.05%20Categorical%20Data%20Encoding/6.05_Code_Handling_Categorical_data.ipynb) |
| Feature normalization | [Feature Scaling](4.%20EDA%20and%20Feature%20Engineering/6.07%20Feature%20Scaling/6.07_Code_Feature_Scaling.ipynb) |
| ML methodology | [Data Leakage](4.%20EDA%20and%20Feature%20Engineering/6.08%20Data%20Leakage/6.08_Data_Leakage.ipynb) |

## How I approach data science

I use the coursework to build practical competency in a progressive sequence:

**Python programming → numerical computing → tabular data analysis → visualization and EDA → feature preparation → machine-learning readiness**

In particular, the exploratory analysis and feature-engineering modules cover key preparation concepts such as handling missing values, detecting outliers, encoding categories, feature scaling, and recognizing data leakage.

## Repository structure

The folders below reflect the **existing repository layout**, which has been left unchanged:

```text
Decode-AI-By-Sanjeev/
├── 0. Introduction/
├── 1. Python/
│   ├── 1.01 Installation and Hello World/
│   ├── 1.02 Introduction to Jupyter Notebook/
│   ├── ...
│   ├── 1.17 Multithreading in Python/
│   └── Python-Notes/
├── 2. Numpy/
│   └── Numpy-Notes/
├── 3. Pandas/
│   ├── 5.01 Introduction to Pandas/
│   ├── ...
│   ├── 5.08 SQL for Pandas DataFrame/
│   └── Pandas-Notes/
├── 4. EDA and Feature Engineering/
│   ├── 6.01 Introduction to EDA & Feature Engineering/
│   ├── ...
│   ├── 6.08 Data Leakage/
│   └── EDA and Feature Engineering Notes/
├── .gitattributes
└── README.md
```

Each learning module contains topic-specific notebooks, notes, illustrations, or example datasets as applicable. Some subfolders include their own detailed README files.

## Getting started

You can browse any notebook directly on GitHub or run it locally.

**1. Clone the repository**

```bash
git clone https://github.com/prajwal-purohit/Decode-AI-By-Sanjeev.git
cd Decode-AI-By-Sanjeev
```

**2. Create a Python environment**

```bash
python -m venv .venv
```

Activate it:

- Windows PowerShell: `.venv\Scripts\Activate.ps1`
- Windows Command Prompt: `.venv\Scripts\activate.bat`
- macOS / Linux: `source .venv/bin/activate`

**3. Install common notebook tools**

```bash
python -m pip install jupyterlab numpy pandas matplotlib seaborn scipy openpyxl duckdb
jupyter lab
```

This is a practical starter set, **not a tested or pinned dependency manifest**. Check the imports in each notebook for any additional requirements. Database examples may use SQLite and local files. Open notebooks from their original folders so relative paths to images and datasets work as expected.

## Skills demonstrated

- **Python:** control flow, collections, functions, object-oriented programming, error handling, files, modules and concurrency concepts.
- **Numerical computing:** NumPy arrays, mathematical operations and descriptive statistics.
- **Data manipulation:** pandas DataFrames, filtering, aggregation, joins, indexing, reshaping and time-series-oriented operations.
- **Visualization:** tabular and statistical plotting with pandas, Matplotlib and Seaborn.
- **EDA and feature engineering:** investigating data quality, handling nulls/outliers, transforming categorical features and scaling numerical values.

## Notes on reproducibility and attribution

This is an evolving learning archive. Individual notebooks may contain saved outputs or depend on specific versions and local data paths; reproducibility has not been independently verified for every file. Some PDF notes and illustrations may be course-provided or third-party materials: their original ownership and reuse terms apply.

The course name identifies the source of the learning journey. This is **my independent practice repository**, not an official repository or endorsement by the course creator.

## Author

**Prajwal Purohit**  
Building practical foundations in Python, data analysis, EDA, and machine learning.

[GitHub Profile](https://github.com/prajwal-purohit)
