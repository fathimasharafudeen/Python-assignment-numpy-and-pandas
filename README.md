# Python DA Assignment 1: Data Analysis using NumPy and Pandas

## Overview
This assignment is an introduction to data analysis in Python using **NumPy** and **Pandas**. It has three parts:

1. **NumPy Array Operations**: analysing two weeks of daily temperature data.
2. **Pandas Series**: working with a student marks Series.
3. **Pandas DataFrame**: exploring and manipulating a sales transactions dataset.

## Requirements
- Python 3.8 or higher
- NumPy
- Pandas
- Jupyter Notebook / JupyterLab / Google Colab

Install the libraries with:

```bash
pip install numpy pandas
```

## How to Run
1. Download or clone this repository.
2. Open the notebook file (`.ipynb`) in Jupyter Notebook or Google Colab.
3. Run all cells from top to bottom (`Kernel > Restart & Run All`).

## Contents

### Part 1: NumPy Array Operations
| Task | What it does |
|------|--------------|
| 1D array | Creates `temperatures_w1` with Week 1 temperatures |
| Inspection | Prints the shape, data type and number of elements |
| Operations | Converts Celsius to Fahrenheit, finds max, min and mean |
| Slicing | Extracts the first 3 days, the weekend and the middle 3 days |
| 2D array | Creates `temperatures` (Week 1 and Week 2) |
| 2D slicing | Extracts each week and the weekend of both weeks |

### Part 2: Pandas Series
| Task | What it does |
|------|--------------|
| Create Series | Builds `marks` with custom indices `Rank1` to `Rank5` |
| Indexing | Uses integer position, `loc`, `iloc` and a boolean mask |
| Manipulation | Updates the Rank1 mark to 100, removes the last rank, computes CGPA (marks / 10) |

### Part 3: Pandas DataFrame
| Task | What it does |
|------|--------------|
| Create DataFrame | Builds `transactions` with 10 records |
| Exploration | `head`, `tail`, `shape`, `columns`, `dtypes`, column selection, `iloc`, filtering, `value_counts`, `unique`, `groupby` |
| Manipulation | Updates the amount for transaction 102, adds and then deletes the `Discount` column, removes the row for transaction 109 |

## Key Concepts Used
- `np.array()`, `.shape`, `.dtype`, `.size`
- Array arithmetic and aggregate functions (`max`, `min`, `mean`)
- Slicing with `[start:stop]` and 2D slicing with `[rows, columns]`
- `pd.Series()` and `pd.DataFrame()`
- `loc` (label based) and `iloc` (position based) accessors
- Boolean masking and filtering with `&`
- `value_counts()`, `unique()`, `groupby()`
- `drop()` for removing rows, columns and Series entries

## Sample Results
- Week 1 mean temperature: about 23.54 °C
- Product category counts: Electronics 4, Clothing 3, Furniture 3
- Mean amount by region: East 375.0, North 287.5, South 250.0, West 190.0

## Project Structure
```
.
├── README.md
├── Python_DA_Assignment_1.ipynb
└── Python_DA_Assignment_1_-_Data_Analysis_using_NumPy_and_Pandas.pdf
```

## Author
Fathima Sharafudeen
