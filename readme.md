# Zomato Analysis

This repository contains Jupyter notebooks and data for Zomato data analysis.

Key files:
- Notebooks: [Zomato_analysis.ipynb](Zomato_analysis.ipynb), [newAnalytics.ipynb](newAnalytics.ipynb)
- Cleaned data: [zomato_cleaned_data.csv](zomato_cleaned_data.csv)
- Raw data: [dataset/Zomato-data.csv](dataset/Zomato-data.csv), [dataset/zomato.csv](dataset/zomato.csv)
- Repo ignore rules: [.gitignore](.gitignore)
- Folders: [documents/](documents/), [images/](images/), [.ipynb_checkpoints/](.ipynb_checkpoints/)

## Prerequisites
- Python 3.8+ installed
- git (optional, for cloning)
- dataset at Kaggle: https://www.kaggle.com/datasets/himanshupoddar/zomato-bangalore-restaurants

## Recommended packages
Typical data-science packages used by the notebooks:
- jupyter or jupyterlab
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- plotly
- scipy

## Setup (Windows / macOS / Linux)

1. Open a terminal in the project root (where this README and the notebooks live).

2. Create a virtual environment:
   - Windows (cmd):
     ```
     python -m venv .venv
     .venv\Scripts\activate
     ```
   - Windows (PowerShell):
     ```
     python -m venv .venv
     .venv\Scripts\Activate.ps1
     ```
   - macOS / Linux:
     ```
     python3 -m venv .venv
     source .venv/bin/activate
     ```

3. Upgrade pip:
   ```
   pip install --upgrade pip
   ```

4. Install dependencies:
   - Option A — install common packages directly:
     ```
     pip install jupyterlab jupyter pandas numpy matplotlib seaborn scikit-learn plotly scipy
     ```
   - Option B — if you have a requirements file, install from it:
     ```
     pip install -r requirements.txt
     ```
   - To create a requirements file from the current environment:
     ```
     pip freeze > requirements.txt
     ```

## Running the project

1. Start Jupyter Notebook or JupyterLab:
   ```
   jupyter notebook
   ```
   or
   ```
   jupyter lab
   ```

2. In the Jupyter interface open one of the notebooks:
   - [Zomato_analysis.ipynb](Zomato_analysis.ipynb)
   - [newAnalytics.ipynb](newAnalytics.ipynb)

3. Run the notebook cells. Notebooks expect the data files in the repository root or the `dataset/` folder:
   - [zomato_cleaned_data.csv](zomato_cleaned_data.csv)
   - [dataset/Zomato-data.csv](dataset/Zomato-data.csv)
   - [dataset/zomato.csv](dataset/zomato.csv)

## Notes
- The repository `.gitignore` excludes the `.venv/`, the Jupyter checkpoint folder, and `documents/`. See [.gitignore](.gitignore).
- If a cell fails due to a missing package, install it into the active virtual environment with `pip install <package>` and re-run the cell.
- If you want reproducible environments, create and commit a `requirements.txt` after installing packages:
  ```
  pip freeze > requirements.txt
  ```

If anything in the environment behaves unexpectedly, open the relevant notebook:
- [Zomato_analysis.ipynb](Zomato_analysis.ipynb)
- [newAnalytics.ipynb](newAnalytics.ipynb)

