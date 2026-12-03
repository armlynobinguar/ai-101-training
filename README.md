# Artificial Intelligence 101 Training

Lesson notebooks and my first graded assignment from an *Artificial Intelligence 101* training, covering the Python, NumPy and pandas groundwork for data science.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)

## About

These notebooks follow the lessons of an introductory AI training: Python fundamentals first, then NumPy and pandas, ending in a data-handling assignment. The assignment notebook names the instructor as Jefferson Costales.

## Repository at a glance

| | |
|---|---|
| Created | December 5, 2021 |
| Last commit | December 5, 2021 |
| Commits | 5 |
| Main language | Jupyter Notebook (Python) |
| License | MIT |
| Status | Archived learning project, no longer maintained |

## What's inside

| File | What it covers |
|---|---|
| `Lesson1.ipynb` | Lesson 1: fundamental Python data types: numbers, strings and formatting, lists and indexing |
| `Lesson2.ipynb` | Lesson 2: comparison operators and control flow (`if`, `for`, `while`, `range`, list comprehensions); Lesson 3: functions, default parameters, lambda expressions with `map`, and string methods |
| `Lesson3.ipynb` | NumPy: data types, eight ways to create arrays, operations, `numpy.where`, indexing and selection, broadcasting; then an introduction to pandas Series |
| `Lesson 4.ipynb` | More pandas: DataFrames, creating columns, and reading CSV and Excel files |
| `Artificial Intelligence 101.ipynb` | **Assignment 1.** Question 1 builds a DataFrame with mixed column types from a NumPy array. Question 2 masks sensitive columns (tweet ID, timestamp, username) in a tweets sample. Question 3 cleans the first 200 rows of an online-retail dataset and answers a series of analysis tasks with pandas. |
| `Exer1_OBINGUAR_Armielyn - Jupyter Notebook.pdf` | PDF export of the Exercise 1 Jupyter notebook |
| `assignment-data.xlsx` | Assignment workbook (about 20 MB) with the `tweets` and `online-retail` sheets used in the assignment |
| `Assignments` | Empty placeholder file |
| `LICENSE` | MIT License |

**Note:** Lesson 4 and the assignment read data files (`demodatasetCSV.csv`, `demodatasetExcel.xlsx`, `Tweets.csv`, `Online Retail_200.csv`) that are not in the repository. The assignment questions say their data comes from the sheets in `assignment-data.xlsx`.

## Topics covered

- Core Python: data types, string formatting, lists, control flow, comprehensions, functions and lambdas
- NumPy arrays: creation (`array`, `arange`, `zeros`, `ones`, `linspace`, `logspace`, `eye`, random), operations, boolean selection and broadcasting
- pandas: Series, DataFrames, reading CSV/Excel, data cleaning and data masking

## Getting started

```bash
pip install numpy pandas openpyxl jupyter
jupyter notebook
```

Open the lessons in order (`Lesson1` to `Lesson 4`), then the assignment notebook.

## Commit history

- **Dec 5, 2021:** Everything was uploaded on one day: the repository, the exercise PDF, the assignment notebook, the four lesson notebooks and the assignment workbook.

## Author

Armielyn Obinguar ([@armlynobinguar](https://github.com/armlynobinguar))
