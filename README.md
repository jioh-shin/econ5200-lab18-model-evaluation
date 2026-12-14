# Model Evaluation: A Metric That Chose Itself

## Objective
I examined how different evaluation metrics affect model rankings and whether observed differences in model performance are statistically supported.

## Methodology
- Evaluated logistic regression, random forest, and gradient boosting on the same test set of 3,000 observations using accuracy, ROC AUC, average precision, and minimum expected cost.
- Constructed bootstrap confidence intervals for each metric and examined how interval width changes with sample size.
- Conducted decision curve analysis using probability thresholds and their implied cost ratios.
- Applied a paired bootstrap to estimate confidence intervals for performance differences between models.
- Implemented a reusable Python module, `evaluation.py`, for model evaluation and paired performance comparisons.

## Key Findings
- Gradient boosting achieved the highest accuracy of 0.8923 and average precision of 0.7185.
- Random forest achieved the highest ROC AUC of 0.8980, with a 95% bootstrap confidence interval of [0.8837, 0.9120].
- Logistic regression achieved the lowest minimum expected cost of 0.4347.
- At the threshold of 1/11, logistic regression achieved a net benefit of 0.1339, compared with 0.0954 for treating everyone.
- Random forest outperformed gradient boosting in ROC AUC by 0.0078, with a paired 95% confidence interval of [0.0020, 0.0135].
- The advantages of gradient boosting in accuracy and average precision were not statistically supported against random forest.

I found that different evaluation metrics can produce different model rankings even when using the same test data. Although random forest showed a statistically supported ROC AUC advantage, the preferred model depends on the decision objective and the relative costs of classification errors. Evaluation metrics should therefore be selected before examining model performance.
