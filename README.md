# Machine Learning – SPC5003

This repository contains completed machine learning tutorial notebooks and four independent machine learning models developed using Python.

## Repository Contents

### Tutorial Notebooks
The `tutorials/` folder contains the completed tutorial notebooks covering different machine learning techniques and exercises.

### Individual Models

| Notebook | Description |
|---|---|
| `linear_regression.ipynb` | Predicts heating demand using floor area and insulation score. |
| `logistic_regression.ipynb` | Predicts whether students pass or fail using study hours and attendance. |
| `mlp.ipynb` | Uses a Multi-layer Perceptron to classify nonlinear synthetic data. |
| `cnn.ipynb` | Uses a Convolutional Neural Network to classify images containing horizontal or vertical lines. |

### Results
The `summary.md` file provides an overview of the four models, their test results and their performance.

## Requirements

The notebooks use Python and the following libraries:

- NumPy
- Matplotlib
- PyTorch
- Scikit-learn

Install the required libraries using:

```bash
pip install numpy matplotlib torch scikit-learn
```

## How to Run the Models

1. Download or clone this repository.
2. Open the repository folder in Jupyter Notebook or JupyterLab.
3. Open the notebook you want to run.
4. Run the notebook cells in order, starting from the first cell.
5. The notebooks generate synthetic datasets, train their respective models, plot training results and evaluate model performance.

Each model notebook can be run independently.

## Model Development Workflow

Each model follows a similar workflow:

1. Generate synthetic training data.
2. Set up the model and loss function.
3. Train the model using an optimisation method.
4. Plot training and validation loss curves.
5. Evaluate performance using validation and/or test data.

## Author

SPC5003 Machine Learning Coursework
