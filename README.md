# Shopping Purchase Prediction

## Project Description

This project uses machine learning to predict whether an e-commerce website visitor will complete a purchase. It loads visitor session data from a CSV file, trains a K-Nearest Neighbors classifier, and evaluates how accurately the model identifies purchasing and non-purchasing sessions.

The dataset contains website activity and session attributes such as administrative page activity, product-related page activity, page durations, bounce and exit rates, month, visitor type, traffic type, and whether the visit occurred on a weekend. The `Revenue` column is the target label: `TRUE` means that the visitor completed a purchase, while `FALSE` means that no purchase was completed.

## Features

- Loads and processes shopping session data from a CSV file.
- Converts categorical values into numeric features.
- Uses 40% of the data for testing and 60% for training.
- Trains a K-Nearest Neighbors model with `k = 1`.
- Reports the number of correct and incorrect predictions.
- Reports sensitivity (true positive rate) and specificity (true negative rate).

## Project Structure

```text
shopping/
|-- shopping.py
|-- shopping.csv
`-- README.md
```

## Requirements

- Python 3
- `scikit-learn`

## Installation

From the project directory, create and activate a virtual environment, then install scikit-learn:

```bash
python -m venv .venv
.venv\Scripts\activate
pip install scikit-learn
```

## Usage

Run the program and provide the CSV dataset as a command-line argument:

```bash
python shopping.py shopping.csv
```

## Input Data

The CSV file must include the following columns:

- `Administrative`
- `Administrative_Duration`
- `Informational`
- `Informational_Duration`
- `ProductRelated`
- `ProductRelated_Duration`
- `BounceRates`
- `ExitRates`
- `PageValues`
- `SpecialDay`
- `Month`
- `OperatingSystems`
- `Browser`
- `Region`
- `TrafficType`
- `VisitorType`
- `Weekend`
- `Revenue`

## Model Evaluation

The program prints four evaluation results:

- **Correct:** Number of test predictions that match the actual labels.
- **Incorrect:** Number of test predictions that do not match the actual labels.
- **True Positive Rate:** Percentage of actual purchases predicted correctly.
- **True Negative Rate:** Percentage of non-purchases predicted correctly.
