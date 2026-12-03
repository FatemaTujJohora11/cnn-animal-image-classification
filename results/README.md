# Results Provenance and Interpretation

These selected experiment metrics were **transcribed from the author's submitted Lab 4 & 5 report**. They are not outputs from a new run of any script in this repository.

- **EXP_074:** Selected from the best-validation-accuracy tie (77.33%) by recorded training time; observed test accuracy 68.67% (412/600), macro-F1 0.6843.
- **EXP_044:** Representative highest observed test-scoring model (71.83%, macro-F1 0.7164), tied with EXP_014.
- **117** configurations were evaluated on the same train/validation/test partitions.
- The **80% accuracy target was not achieved**.
- Repeated use of the same test split limits the interpretation of the highest observed test score. A new independent test set would be needed for a more defensible final generalization estimate.

Original evidence was saved under experiment folders, including histories, checkpoints and final confusion matrices. The original course-provided images and starter code are not included here.

## Report-Derived Test Evidence

The files below have been transcribed from **pages 5 and 8** of the uploaded 20-page public report. They are summaries of the author's original recorded results, **not outputs of new training**:

| Evidence | Validation-selected EXP_074 | Observed test-ranked EXP_044 |
|---|---|---|
| Summary | [Metrics](final_model_metrics.csv) | [Metrics](final_model_metrics.csv) |
| Per-class precision, recall, F1 | [EXP_074](classification_report_EXP_074.csv) | [EXP_044](classification_report_EXP_044.csv) |
| Confusion matrix | [EXP_074](confusion_matrix_EXP_074.csv) | [EXP_044](confusion_matrix_EXP_044.csv) |

The source report also contains learning curves, additional experiments and an appendix listing all **117** hyperparameter configurations. Those original Python run artifacts were not included in the uploaded ZIP, which contained a PDF and a video; the video has been excluded at the user's request.
