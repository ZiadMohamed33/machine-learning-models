# Machine learning models

Two classification exercises with scikit-learn. Each one compares logistic regression, K-nearest neighbours and a support vector machine on the same data.

They began as coursework at the German University in Cairo (2022) and were cleaned up in 2026.

## Results

Accuracy on test data that the models never saw while training:

| Notebook | Question | Logistic regression | K-nearest neighbours | Support vector machine | Baseline |
|---|---|---|---|---|---|
| [`Gene-expression.ipynb`](Gene-expression.ipynb) | Does a patient have cancer, given two genes? | 84.9% | 93.0% | **93.2%** | about 50% |
| [`Income.ipynb`](Income.ipynb) | Does a person earn more than $50K? | 84.9% | 84.7% | **85.4%** | 75.2% |

The baseline always gives the most common answer, so it shows how much a model has really learned.

- **Gene expression:** the line between the two groups is curved. Logistic regression draws a straight line, so it falls behind.
- **Income:** all three models do about the same, and find only about 60% of the people who earn more than $50K.

## Run it

```
pip install -r requirements.txt
jupyter notebook
```

Add the data below first, then open a notebook and run all its cells. The income notebook takes about a minute.

## Data

The data isn't included. Put both files in a folder called `data`:

| File | Where to get it |
|---|---|
| `income.csv` | `train.csv` from [this Kaggle dataset](https://www.kaggle.com/datasets/mastmustu/income), renamed |
| `gene_expression.csv` | It came with the course. Any CSV with the columns `Gene One`, `Gene Two` and `Cancer Present` (0 or 1) works |

## Limits

- The gene data has only two genes and looks simulated, so it says nothing about real patients.
- The income data is old US census data and includes race and gender. It's fine for practice, but not for making decisions about people.
