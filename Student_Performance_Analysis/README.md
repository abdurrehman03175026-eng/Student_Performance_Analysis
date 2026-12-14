# Student Performance Analysis and ML Data Preparation System
# i make change in readme file this time
## Purpose
This project analyzes university student academic records, visualizes performance trends using Matplotlib, and prepares the dataset for machine learning (without training a model) by creating a binary `Pass` target and splitting the data into training and testing sets.

## Tools & Libraries
- Python 3
- Pandas
- Matplotlib
- Scikit-learn

## Features
- **Part 1:** Creates a 15-student Pandas DataFrame and computes summary statistics, shape, data types, and missing-value checks.
- **Part 2:** Generates 5 customized visualizations (line chart, vertical bar chart, horizontal bar chart, scatter plot, and histogram).
- **Part 3:** Prints evidence-based observations (top/bottom performers, attendance below 75%, study-hours correlation, and score distribution).
- **Part 4:** Engineers the `Pass` target column (`Final_Marks >= 60`) and separates features (`X`) and target (`y`).
- **Part 5:** Splits the dataset into `X_train`, `X_test`, `y_train`, and `y_test` (`test_size=0.25`, `random_state=42`) and verifies alignment.

## How to Run
1. Install the required libraries (if not already installed):
   ```bash
   pip install pandas matplotlib scikit-learn
   ```
2. Open `student_performance_analysis.ipynb` in VS Code or Jupyter Notebook and run all cells.
