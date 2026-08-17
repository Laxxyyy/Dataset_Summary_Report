# Dataset Summary Report

## Problem Statement

Create a Dataset Summary Report using Python and Pandas. Load the CSV dataset into a Pandas DataFrame and explore its basic structure and characteristics. Your notebook should demonstrate how to inspect the first and last few rows, view random samples, check the dataset's shape, columns, index, and data types, and generate descriptive statistics using functions such as `info()` and `describe()`. Also include basic observations about the dataset, such as the number of rows and columns, available features, data types, and any noticeable missing values. Present the analysis clearly in a well-organized Colab Notebook.

---

## Objective

The objective of this assignment is to demonstrate foundational data exploration techniques using the Pandas library. By systematically inspecting the structure and statistical properties of a real student dataset, the notebook establishes the analytical foundation needed before any data cleaning, feature engineering, or modelling work begins.

---

## Approach

The notebook follows a top-down exploration strategy:

1. **Load** the CSV into a Pandas DataFrame.
2. **Preview** rows from the beginning, end, and a random sample to quickly understand the data's content.
3. **Inspect structure** — shape, columns, index, and data types — to understand what is available and how it is stored.
4. **Generate statistics** using `info()` and `describe()` to surface non-null counts, numeric distributions, and categorical summaries.
5. **Quantify missing values** at both the count and percentage level to judge data completeness.
6. **Explore categorical features** to understand the distinct courses and cities represented.
7. **Consolidate observations** into a readable printed summary and a final Markdown table.

This approach is appropriate because it follows the standard Exploratory Data Analysis (EDA) workflow recommended for any tabular dataset before further processing.

---

## Algorithm

1. Import the `pandas` library.
2. Load `Day7_Student_Dataset.csv` into a DataFrame using `pd.read_csv()`.
3. Display the first 5 rows using `head()`.
4. Display the last 5 rows using `tail()`.
5. Display 5 random rows using `sample(5, random_state=42)`.
6. Retrieve and print the dataset's shape, column names, index, and data types.
7. Call `info()` to display column-level non-null counts and memory usage.
8. Call `describe()` on numeric columns and then with `include='all'` for all columns.
9. Compute `isnull().sum()` to count missing values per column and calculate the percentage.
10. Extract unique values and counts for the `Course` and `City` categorical columns.
11. Print a consolidated summary block of key observations.
12. Present a final Markdown summary table with key dataset properties.

---

## Implementation

**File:** `Dataset_report.ipynb`

The notebook is structured across 14 numbered sections, each with a Markdown heading explaining its purpose and one or more code cells implementing it.

### Key components

| Section | Pandas Function / Property | Purpose |
|---|---|---|
| 3 | `df.head()` | First 5 rows |
| 4 | `df.tail()` | Last 5 rows |
| 5 | `df.sample(5, random_state=42)` | Random 5 rows |
| 6 | `df.shape` | Row and column count |
| 7 | `df.columns` | Column names |
| 8 | `df.index` | DataFrame index |
| 9 | `df.dtypes` | Column data types |
| 10 | `df.info()` | Non-null counts, types, memory |
| 11 | `df.describe()` / `df.describe(include='all')` | Descriptive statistics |
| 12 | `df.isnull().sum()` | Missing value counts and percentages |
| 13 | `df['Course'].value_counts()` | Categorical distribution |
| 14 | Printed summary block | Consolidated key observations |

`random_state=42` is used in `sample()` to ensure reproducibility.

---

## Input Format

A local CSV file named `Day7_Student_Dataset.csv` with the following structure:

| Column | Type | Description |
|---|---|---|
| `Student_ID` | int | Unique identifier for each student |
| `Name` | str | Full name of the student |
| `Age` | int | Age of the student (years) |
| `Course` | str | Enrolled course (Data Science / AI / Computer Science) |
| `Marks` | float | Marks obtained (out of 100) |
| `Attendance_Percentage` | float | Attendance percentage |
| `City` | str | City of the student |

---

## Output Format

The notebook produces inline cell outputs in the following sequence:

- **DataFrame previews** — tabular display of rows
- **Printed text** — shape, column list, index, dtype table
- **`info()` output** — column summary with non-null counts
- **`describe()` tables** — numeric and full statistical summaries
- **Missing value report** — per-column counts and percentages
- **Categorical summaries** — unique values and frequency counts
- **Observation block** — formatted console-style summary
- **Markdown table** — final dataset property summary

---

## Example

### Dataset Preview (first 3 rows)

```text
   Student_ID          Name  Age         Course  Marks  Attendance_Percentage      City
0        1001  Aarav Sharma   19   Data Science   87.0                  91.0  Srinagar
1        1002     Zoya Khan   20             AI   92.0                  95.0     Delhi
2        1003   Rohan Mehta   18  Computer Sci.   76.0                  82.0    Mumbai
```

### Missing Value Output

```text
Missing values per column:
Student_ID               0
Name                     0
Age                      0
Course                   0
Marks                    1
Attendance_Percentage    1
City                     1
dtype: int64

Total missing values: 3
```

### Descriptive Statistics (numeric columns)

```text
       Student_ID    Age      Marks  Attendance_Percentage
count   25.000000  25.00  24.000000              24.000000
mean  1013.000000  20.00  82.250000              87.083333
std      7.359801   1.41   8.689074               7.252686
min   1001.000000  18.00  68.000000              72.000000
25%   1007.000000  19.00  75.500000              82.750000
50%   1013.000000  20.00  82.500000              88.000000
75%   1019.000000  21.00  89.250000              92.250000
max   1025.000000  23.00  96.000000              98.000000
```

---

## Edge Cases

| Scenario | Handling |
|---|---|
| **Missing numeric values** | `Marks` has 1 missing value. `describe()` automatically uses `count=24` instead of 25; `isnull().sum()` explicitly surfaces this. |
| **Missing categorical values** | `City` has 1 missing value. `describe(include='all')` counts 24 non-null entries; `isnull().sum()` reports it. |
| **NaN in float column** | `Attendance_Percentage` has 1 missing value. Percentage mean is computed over 24 non-null values by default. |
| **Reproducible random sample** | `random_state=42` ensures `sample()` returns the same rows on every run. |
| **Trailing empty CSV row** | Pandas' `read_csv()` ignores a trailing newline and loads exactly 25 data rows, as confirmed by `df.shape`. |

---

## Complexity Analysis

This notebook performs purely exploratory, read-only operations.

| Operation | Time Complexity | Space Complexity |
|---|---|---|
| `pd.read_csv()` | O(n × m) | O(n × m) |
| `head()` / `tail()` / `sample()` | O(1) | O(k) where k = rows returned |
| `info()` / `dtypes` / `columns` | O(m) | O(m) |
| `describe()` | O(n × m) | O(m) |
| `isnull().sum()` | O(n × m) | O(m) |
| `value_counts()` | O(n log n) | O(u) where u = unique values |

Where **n** = number of rows (25), **m** = number of columns (7).

For a dataset of this scale, all operations complete in constant human-perceptible time. Complexity analysis is included for correctness and academic completeness.

---

## Technologies Used

| Technology | Version | Purpose |
|---|---|---|
| Python | 3.10+ | Programming language |
| Pandas | 2.x | DataFrame operations and data exploration |
| Jupyter Notebook / Google Colab | — | Interactive notebook execution environment |

No additional third-party libraries are required.

---

## How to Run

### Option 1 — Google Colab (Recommended)

1. Upload `Dataset_report.ipynb` and `Day7_Student_Dataset.csv` to a Colab session.
2. Open `Dataset_report.ipynb`.
3. Run all cells: **Runtime → Run all**.

### Option 2 — Local Jupyter Notebook

Ensure Python and the required packages are installed:

```bash
pip install pandas notebook
```

Launch Jupyter:

```bash
jupyter notebook Dataset_report.ipynb
```

Make sure `Day7_Student_Dataset.csv` is in the same directory as the notebook.

### Option 3 — VS Code

Open `Dataset_report.ipynb` in VS Code with the Jupyter extension installed. Select a Python kernel and run all cells.

---

## Project Structure

```text
ASSIGNMENT 2/
├── Dataset_report.ipynb
├── Day7_Student_Dataset.csv
└── README.md
```

> `Day7_Student_Dataset.csv` must remain in the same directory as the notebook so that `pd.read_csv('Day7_Student_Dataset.csv')` resolves correctly.

---

## Author

Lakshya Chauhan
