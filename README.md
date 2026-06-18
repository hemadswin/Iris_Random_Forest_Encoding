# Iris Classification using Random Forest

## Project Overview

This project explores the impact of different target encoding techniques on the performance of a Random Forest classifier using the Iris dataset.

## Objective

To compare Random Forest model performance when the target variable is encoded using:

* Label Encoding
* One-Hot Encoding

## Dataset

The Iris dataset contains measurements of iris flowers belonging to three species:

* Setosa
* Versicolor
* Virginica

Features:

* Sepal Length
* Sepal Width
* Petal Length
* Petal Width

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Jupyter Notebook

## Methodology

1. Load and explore the Iris dataset.
2. Apply Label Encoding to the target variable.
3. Train a Random Forest Classifier.
4. Evaluate accuracy and precision.
5. Apply One-Hot Encoding to the target variable.
6. Retrain the model and compare results.

## Results

The Random Forest model achieved similar accuracy and precision scores for both Label Encoding and One-Hot Encoding of the target variable.

### Conclusion

The choice of target encoding method did not significantly affect the classification performance of the Random Forest model on the Iris dataset.

## Project Structure

iris-random-forest-encoding/

├── data/

├── notebooks/

│ └── iris_random_forest.ipynb

├── images/

├── README.md

├── requirements.txt

└── .gitignore

## Key Findings

* Applied Label Encoding and One-Hot Encoding to the target variable.
* Trained a Random Forest Classifier on the Iris dataset.
* Evaluated model performance using accuracy and precision metrics.
* Observed that both encoding methods produced similar performance results.

## Skills Demonstrated

* Data Preprocessing
* Label Encoding
* One-Hot Encoding
* Random Forest Classification
* Model Evaluation
* Python
* Scikit-learn
* Jupyter Notebook

## Learning Outcome

This project helped in understanding how different target encoding techniques affect (or do not affect) the performance of a Random Forest classifier in a multiclass classification problem.


## Author

Data Science Portfolio Project
