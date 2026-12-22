# Credit Card Fraud Detection

Which card transactions should be flagged for review? This project compares five classifiers on 120,000 transactions, of which **9.5% are fraud**, and looks at what catching more fraud costs in false alerts.

## Results (held-out test set, 24,000 transactions)

| Model | Average precision | Precision | Recall | F1 |
|---|---|---|---|---|
| Baseline (same score for everyone) | 0.095 | – | – | – |
| Naive Bayes | 0.624 | 0.000 | 0.000 | 0.000 |
| Logistic regression | 0.635 | 0.856 | 0.400 | 0.545 |
| k-nearest neighbours | 0.644 | 0.908 | 0.355 | 0.511 |
| Neural network, 1 hidden layer (32) | 0.672 | 0.832 | 0.470 | 0.601 |
| **Neural network, 2 hidden layers (64, 32)** | **0.674** | 0.842 | 0.460 | 0.595 |

Precision, recall and F1 are for the fraud class at the default 0.5 threshold. Naive Bayes ranks transactions reasonably well, but none of its scores reach 0.5, so it flags nothing there.

![Cross-validated scores and precision-recall curves](reports/figures/model_comparison.png)

## The trade-off that matters

A missed fraud and a false alert do not cost the same, so I also chose a lower threshold, using the training data only, that aims to catch 60% of fraud:

| Threshold | Frauds caught (of 2,277) | False alerts | Share of transactions flagged |
|---|---|---|---|
| 0.500 (default) | 1,048 | 197 | 5.2% |
| 0.227 (recall-oriented) | 1,350 | 703 | 8.6% |

That is 302 more frauds caught for 506 more false alerts, or about 1.7 extra alerts per extra fraud. Which point is right is a business decision about cost, not a modelling one.

## What this project shows

- **The right metric for rare events:** a model that always says "legitimate" is 90.5% accurate and catches nothing, so models are chosen on average precision.
- **No leakage:** the test set is split off first; variable selection, tuning and the threshold use training data only, and preprocessing is refitted inside every cross-validation fold.
- **Fewer inputs, same performance:** dropping 15 of the 27 variables did not lower the cross-validated score.
- **A bigger model was not better:** four times as many parameters added 0.004, which is within the noise between folds. The limit is the information in the data.
- **Where it fails:** more than half of the fraud is missed at the default threshold. The remaining cases have no PIN retries and no international or high-risk flag, so they look like ordinary transactions.

## Limitations

The dataset came with a course, and I have not confirmed how it was collected. Some variables hold placeholder values (two of the 30-day statistics in 55% of rows), so the scores should not be read as performance on real card data. The split is random rather than by time, and the 60% recall target is my assumption.

## Run it

```bash
pip install -r requirements.txt
# place the dataset in data/ (see data/README.md)
jupyter notebook notebooks/fraud_detection.ipynb
```

The notebook is saved with its outputs, so all results and charts can be viewed on GitHub without running it.

## Tech

Python · pandas · NumPy · scikit-learn · SciPy · matplotlib · Jupyter

---
*Coursework for MAI101 Machine Learning, Master of AI, Seneca Polytechnic (Fall 2026), by Qianmeng (Laura) Ma.*
