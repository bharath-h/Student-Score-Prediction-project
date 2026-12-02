# Student Score Prediction using Simple Linear Regression

## Project Overview

This project implements a Machine Learning model to predict students' exam marks based on the number of hours they study.

The project uses Simple Linear Regression, a supervised machine learning algorithm, to understand the relationship between study hours and exam performance.

The main objective is to understand the mathematical concepts behind Linear Regression and implement the algorithm using Python and NumPy.

## Problem Statement

Students' exam performance can be influenced by the amount of time they spend studying.

In this project, we build a regression model that predicts exam marks based on study hours.

**Input:** Study Hours

**Output:** Predicted Exam Marks

## Dataset

A small sample dataset was created for this project.

| Study Hours | Exam Marks |
|---:|---:|
| 1 | 20 |
| 2 | 25 |
| 3 | 35 |
| 4 | 40 |
| 5 | 50 |
| 6 | 60 |
| 7 | 65 |
| 8 | 80 |
| 9 | 85 |
| 10 | 95 |

- Total Records: 10
- Input Features: 1
- Target Variable: Exam_Marks
- Problem Type: Supervised Learning – Regression

## Algorithm: Simple Linear Regression

Simple Linear Regression is a supervised machine learning algorithm used to predict a continuous numerical value using one independent variable.

### Mathematical Equation

\[
\hat{y}=b_0+b_1x
\]

Where:

- \(y\) = Predicted exam marks
- \(b_0\) = Intercept
- \(b_1\) = Regression coefficient (slope)
- \(x\) = Study hours

### Implementation from Scratch

The regression model was implemented using NumPy.

The following concepts were covered:

- Mean calculation
- Variance and covariance
- Slope calculation
- Intercept calculation
- Prediction
- Residual calculation
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)

The model learns the best-fit line by minimizing the sum of squared prediction errors.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

1. Data creation and collection
2. Data understanding
3. Exploratory Data Analysis (EDA)
4. Data visualization
5. Train-test splitting
6. Simple Linear Regression implementation using NumPy
7. Model prediction
8. Residual analysis
9. Model evaluation

## Model Evaluation

The model was evaluated using:

- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)

### NumPy Model Results

- Training MSE: 4.9838
- Training RMSE: 2.2325

These results represent the training-set prediction error. Testing metrics should be added after evaluating the model on the test dataset.

## Key Learnings

- Understanding Simple Linear Regression mathematically.
- Implementing a regression algorithm using NumPy.
- Understanding slope and intercept.
- Learning how a model finds the best-fit line.
- Understanding training and testing datasets.
- Making predictions using a trained regression model.
- Evaluating prediction errors using MSE and RMSE.
- Visualizing relationships between variables.

## Future Improvements

- Implement Simple Linear Regression using Scikit-learn.
- Evaluate the model using test data.
- Compare NumPy and Scikit-learn implementations.
- Experiment with larger real-world datasets.
- Build a student performance prediction application.

## How to Run the Project

1. Clone the repository:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

2. Navigate to the project directory:

```bash
cd Student-Score-Prediction
```

3. Create a virtual environment:

```bash
python3 -m venv .venv
```

4. Activate the environment:

```bash
source .venv/bin/activate
```

5. Install dependencies:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

6. Start Jupyter Notebook:

```bash
jupyter notebook
```

7. Open and run the project notebook.

## Author

Machine Learning project developed as part of hands-on learning and practical implementation of regression algorithms.
