# Statistical Computing and Reporting Assignment

## Group Members
- Clifford Musyoka – BSCCS/2023/67094  
- Vanessa Wanjiru – BSCCS/2023/59358 – 0769505377  
- Joy Watiri – BSCCS/2023/62077 – 0113358526  

---

## Overview
This repository presents practical examples and exercises in **Julia**, **Python**, and **R**, demonstrating common techniques in statistical computing. It includes foundational data manipulation and analysis, along with more advanced work with arrays and data frames.

The structure of the repository:

- `BasicsOfData/` – introductory operations and computations  
- `Arrays and DataFrames/` – deeper exploration of arrays and data frames  
- `plots/` – all generated visualizations  

Each language contains equivalent scripts so you can replicate analyses across Julia, Python, and R.

---

## What You'll Learn
### R
- Working with arrays and matrices  
- Creating and manipulating lists  
- Data frame handling and summary statistics  
- Basic modeling and visualization  
- Linear regression and eigenvalue decomposition  

### Python
- Python equivalents of the R lessons, producing identical outputs  
- Generating plots for visual analysis  

### Julia
- Execute computations with Julia syntax  
- Handle arrays, matrices, and broadcasting  
- Avoid naming conflicts with built-in functions  

---

## Prerequisites
Make sure your system has:

- A Linux environment with bash (or Windows WSL)  
- Julia (`julia --version`)  
- Python 3.11 or newer  
- R (required for running R scripts only)  

---

## Running the Examples
### Python
1. Set up a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

Run the basic computation:

./.venv/bin/python BasicsOfData/math_operations.py


Run the arrays and data frames lesson:

./.venv/bin/python "Arrays and DataFrames/arrays_and_data_frames.py"


Plots will be generated in the plots/ folder:

allegheny_actual_vs_predicted.png

illiteracy_vs_frost.png

Note: The Allegheny plot requires downloading external data. If the download fails, the script continues normally.

Julia

Execute the scripts with:

julia BasicsOfData/math.operations.jl


Reminder: Julia requires explicit broadcasting for array operations; arrays won’t auto-recycle like in R.

R

Basic operations:

Rscript BasicsOfData/math_operations.R


Arrays and Data Frames lesson:

Rscript "Arrays and DataFrames/Arrays and Data Frames.r"


This lesson covers:

Creating and indexing arrays/matrices

Matrix operations (transpose, determinant, inverse, solving systems)

Lists and named elements

Data frame manipulation and summary statistics

Linear regression

Eigenvalue decomposition

Generating visualizations

Plots are saved to the plots/ folder.

Troubleshooting

Missing numpy:

source .venv/bin/activate
pip install -r requirements.txt


Julia not installed? Download from the official Julia website
 or use your system’s package manager.
