# CNN Animal Image Classification — Labs 4 & 5

**Deep Learning | Convolutional Neural Networks | Model Evaluation**

**Course:** ENGI 9808 — Applied Machine Learning and Neural Networks  
**Institution:** Memorial University of Newfoundland, Canada  
**Project type:** Completed academic laboratory project (November 2026)

## Project Overview

I investigated three-class animal image classification using a **hybrid convolutional neural network (CNN) and dense neural network**. The task was to classify images of **cats, dogs, and snakes** and explore how architecture choices and training hyperparameters affect accuracy, generalization, and training time.

I trained and evaluated **117 distinct configurations** in Python using TensorFlow/Keras, including changes to convolution filters, dense layer widths, image resolution, learning rate, batch size, epochs, optimizer, activation functions, and regularization.

This repository documents **results from my original Lab 4 & 5 experiments**. It does not claim new experiments or independent replication of the reported scores.

## Final Report

[**Read the Complete Lab 4 & 5 Report (PDF)**](CNN_Animal_Classification_Labs_4_5_Public.pdf)

This public report has student-identifying information removed. The experiment results are from the original coursework; the accompanying video is not included in this repository.

## Dataset and Experimental Setup

| Item | Original experiment |
|---|---|
| Dataset | Course-provided animal images; not redistributed |
| Classes | Cats, dogs, snakes (1,000 images per class) |
| Total images | 3,000 RGB images |
| Training set | 1,800 images (60%) |
| Validation set | 600 images (20%) |
| Test set | 600 images (20%) |
| Input sizes explored | 256 × 256, 64 × 64, 96 × 96, 128 × 128 |
| Main architecture | Hybrid CNN + Dense |
| Software | Python 3.7.12; TensorFlow/Keras 2.11; Spyder 5.2.2 |
| Training hardware | Windows 11, Intel Core i5 CPU; no GPU detected |
| Recorded training time | 5.22 hours summed across runs (not total project elapsed time) |

The original workflow used a seeded class-wise split and normalized RGB inputs. Experiments shared the same dataset partition membership.

## Experiment Design

I started from a course-provided hybrid CNN + Dense implementation and explored 117 recorded configurations.

| Experiment IDs | Focus | Runs |
|---|---|---:|
| EXP_001–002 | Baseline and learning-rate change | 2 |
| EXP_003–101 | Filter sizes, dense widths, learning rate, batch size, epochs | 99 |
| EXP_102–105 | Dropout, batch normalization, augmentation and combinations | 4 |
| EXP_106–108 | Resolution, global average pooling and training schedule | 3 |
| EXP_109–114 | Activation, kernel size, optimizer and convolutional depth | 6 |
| EXP_115–117 | Double-convolution blocks, dropout and augmentation | 3 |
| **Total** | | **117** |

The original workflow recorded model configurations, learning histories, checkpoints, training times, test results and classification reports.

## Key Results

**Important distinction:** The validation-selected model and the highest *observed* test-scoring model are **not the same experiment**.

| Experiment | Best validation accuracy | Observed test accuracy | Recorded training time |
|---|---:|---:|---:|
| EXP_001 (baseline) | 54.00% | 53.17% | 353.78 s |
| EXP_002 | 62.67% | 61.00% | 324.02 s |
| EXP_014 | 74.83% | **71.83%** | 161.65 s |
| EXP_044 | 74.83% | **71.83%** | 150.52 s |
| **EXP_074 — validation-selected** | **77.33%** | **68.67%** | 209.10 s |
| EXP_079 | **77.33%** | 70.17% | 266.18 s |
| EXP_088 | **77.33%** | 68.67% | 217.78 s |

### EXP_074 — Validation-Selected Model

EXP_074 tied for the highest validation accuracy (**77.33%**) with EXP_079 and EXP_088. I selected EXP_074 using the shorter recorded training time as the tie-breaker.

- **Architecture:** 3 convolutional layers with 32, 64 and 128 filters; 3 × 3 kernels; three 2 × 2 max-pooling layers; Flatten; dense layers of 32 and 16 neurons; Softmax output
- **Input:** 64 × 64 × 3
- **Optimizer / learning rate:** Adam / 0.001
- **Training configuration:** 15 epochs, batch size 64
- **Parameters:** 356,003 trainable parameters
- **Best validation accuracy:** 77.33%
- **Observed test accuracy:** **68.67% (412 / 600)**
- **Test macro-F1:** 0.6843
- **Test loss:** 0.718867

The most frequent confusion was **dogs predicted as cats** (63 examples). Snakes had the strongest recall (85.50%).

### EXP_044 — Highest Observed Test Performance

EXP_044 and EXP_014 tied for the highest observed test accuracy (**71.83%**). I used EXP_044 as the representative test-ranked model because it had the smaller configured epoch budget.

- **Architecture:** 3 convolutional layers with 32, 64 and 128 filters; dense layers of 128 and 64 neurons
- **Input:** 64 × 64 × 3; 3 × 3 kernels; max pooling; Flatten; Softmax output
- **Optimizer / learning rate:** Adam / 0.0005
- **Training configuration:** 15 epochs, batch size 64
- **Parameters:** 1,150,403 trainable parameters
- **Observed test accuracy:** **71.83%**
- **Test macro-F1:** 0.7164

**EXP_044 was not the validation-selected model.** Selecting a model because its test score is highest would make that test set part of the selection process.

## What the Experiments Showed

- Validation-based model selection and test-score ranking can produce different winners.
- Some models showed signs of overfitting as training accuracy increased while validation performance weakened.
- Snakes were generally classified more reliably than cats and dogs; cat–dog confusion was a recurring challenge.
- Higher capacity and additional tuning did not automatically improve generalization.
- The original **80% accuracy target was not achieved**.

## Limitations

The same 600-image test partition was evaluated across many configurations. This repeated test comparison means that **71.83% is the highest observed score, not an unbiased estimate from a newly reserved independent test set**. Neither result should be treated as externally validated performance.

The project was completed using the course-provided dataset and a course-provided starter implementation. The original dataset and instructional materials are not redistributed here.

## Research and Technical Skills

**Python · TensorFlow/Keras · Convolutional Neural Networks · Dense Neural Networks · Hyperparameter Tuning · Validation-Based Model Selection · Classification Metrics · Learning Curves · Confusion Matrices · Experiment Tracking · Technical Reporting**

## Files and Reproducibility

- [Selected experiment summary](results/selected_experiments.csv) — key metrics transcribed from the final report
- [Final model metrics](results/final_model_metrics.csv) — accuracy, loss, macro scores, and model parameters for EXP_074 and EXP_044
- [EXP_074 confusion matrix](results/confusion_matrix_EXP_074.csv) and [classification report](results/classification_report_EXP_074.csv)
- [EXP_044 confusion matrix](results/confusion_matrix_EXP_044.csv) and [classification report](results/classification_report_EXP_044.csv)
- [Result interpretation and provenance](results/README.md) — model-selection and test-reuse considerations

The original final report documents 117 runs, saved checkpoints, graphs, and classification analyses. Additional source code and privacy-reviewed original result exports may be added later. The selected summary CSV is **report-derived**, not a newly generated training output.

## Author

**Fatema Tuj Johora**  
Master of Applied Science (MASc), Computer Engineering  
Memorial University of Newfoundland, Canada

[GitHub](https://github.com/FatemaTujJohora11) | [LinkedIn](https://www.linkedin.com/in/fatema-tuj-johora/)
