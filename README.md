# Red Wine Quality Analysis

## Project Description

This project was developed as part of the AI Programming Foundations module of the Master in Artificial Intelligence program. It implements a reproducible data workflow using Python, including data ingestion, cleaning, validation, exploratory data analysis, and visualization. The main objective is to investigate relationships between the chemical properties of red wine and its quality ratings.

## Dataset

The project uses the Red Wine Quality Dataset from the UCI Machine Learning Repository, containing 1,599 observations and 12 variables.

Dataset source: [UCI Wine Quality Dataset](https://archive.ics.uci.edu/dataset/186/wine+quality)

The CSV file is located at `wine_quality/winequality-red.csv`.

## How to Run

The project was developed using Python 3.14.10.

### 1. Create a virtual environment

```bash
python -m venv .venv
source .venv/bin/activate
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

The dependency file was generated using:

```bash
pip freeze > requirements.txt
```

### 3. Run the notebook

Start JupyterLab from the project directory:

```bash
jupyter lab
```

Open `data_workflow.ipynb`, select the Python kernel associated with the virtual environment, and run all cells from top to bottom.

Alternatively, the notebook can be opened and executed in VS Code using the Python and Jupyter extensions.

## Author

Florian Mitterbauer
