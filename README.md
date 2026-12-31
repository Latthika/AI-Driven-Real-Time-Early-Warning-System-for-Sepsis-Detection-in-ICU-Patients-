# Sepsis prediction from ICU data

Notebooks that try several models for predicting sepsis from hourly ICU measurements in the [PhysioNet 2019 Challenge](https://physionet.org/content/challenge-2019/1.0.0/) data. This is a learning project. It is not a clinical tool and has not been tested in a hospital.

> Corrected on 30 December 2026. The earlier README gave a ROC-AUC of 0.92 and an F1 of 0.89 for a "hybrid transformer" model. The notebooks do not support those numbers. See "What was wrong" below.

## Results

From `sepsiscode3_0.ipynb`, on 3,737 held-out rows (1,277 with sepsis):

| Model | Accuracy | F1 (sepsis) | ROC-AUC |
| --- | --- | --- | --- |
| Random forest + XGBoost, averaged | 0.80 | 0.70 | 0.861 |
| Random forest | 0.81 | 0.72 | not printed |
| XGBoost | 0.77 | 0.65 | not printed |

**Limits**

- The data was cut down to two rows without sepsis for each row with it. In the full data, about 1 row in 100 has sepsis, so real performance would be lower.
- Rows were split at random. Hours from the same patient can be in both training and test data, which makes scores look better than they are. A fair test would split by patient.
- Length of stay in the ICU is one of the inputs, and it may carry much of the signal.

## What was wrong

`Sepsishybridmodel.ipynb` prints a ROC-AUC of 1.00 and an F1 of 0.99. **Those scores are not valid.** Extra sepsis rows were generated with SMOTE before the data was split, so near-copies of training rows ended up in the test set.

The model called "transformer" in that notebook is an ordinary dense neural network.

## Files

- `sepsis_project_train.ipynb`: data cleaning
- `sepsiscode3_0.ipynb`: model comparison, with the results above
- `Sepsishybridmodel.ipynb`: kept for reference only. Do not use its scores
