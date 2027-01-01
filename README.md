# Medical Specialty Classification from Transcriptions (MTSamples)

**Course:** SE309 AI and Data Science for Innovation in Health Science · Fall 2026–27
**Topic code:** SE309-14   ·   **Working as:** Group (2 members)
**Agreed extra feature(s):** – (not required for a group of 2)

## Members

| Name | Student no. | GitHub username |
|---|---|---|
| Hatice Demirci | 220201817 | [@Haticedemirci](https://github.com/Haticedemirci) |
| Ömer Aldallı | 220201912 | [@omoo34](https://github.com/omoo34) |

## What the project does

We predict the **medical specialty** of a clinical transcription (e.g. Cardiovascular / Pulmonary, Orthopedic, Neurology) from its text.
The texts are cleaned and turned into bag-of-words / TF-IDF features, and two classifiers (Multinomial Naive Bayes and Logistic Regression) are compared with a ZeroR baseline using measures suitable for imbalanced classes (macro-F1, per-class precision and recall, confusion matrix).
We also list the most informative words for each specialty.
Such a model could help sort or index documents; it is a course project and **not** a diagnostic or clinical tool.

## How to install and run

### Python / Colab
1. Open `notebooks/project.ipynb` in Google Colab (**File → Open notebook → GitHub**, paste this repository's URL).
2. **Runtime → Run all.** The notebook downloads the data itself from Kaggle (`kagglehub`); no other step is needed.

## Example output

Cross-validation on the training set (5 folds, mean ± SD):

| Model | Accuracy | Macro-F1 |
|---|---|---|
| ZeroR (baseline) | 0.229 ± 0.003 | 0.041 ± 0.000 |
| Multinomial Naive Bayes | 0.704 ± 0.011 | 0.572 ± 0.024 |
| Logistic Regression | 0.918 ± 0.015 | 0.901 ± 0.021 |

On the test set (296 texts, 9 specialties), Logistic Regression reaches an accuracy of 0.93 and a macro-F1 of 0.92.

## Data

| Dataset | Source (link) | Size | Licence / terms of use |
|---|---|---|---|
| Medical Transcriptions (MTSamples) | [Kaggle – tboyle10/medicaltranscriptions](https://www.kaggle.com/datasets/tboyle10/medicaltranscriptions), originally [mtsamples.com](https://www.mtsamples.com) | 4,999 rows × 5 columns | CC0: Public Domain (as stated on Kaggle) |

> Only public or properly released data is used. No real patient records, and no identifiable health data uploaded to online tools.

A short **data note** (who, why, when/where, label, missingness, impossible values, timing, consent) is in Section 2 of the notebook.

## Folder structure

```
├── README.md
└── notebooks/
    └── project.ipynb     # the report: text, code and results (sections 1–11)
```

The data is not stored in the repository; the notebook downloads it.

## Who did what

| Member | Main responsibilities | Main files / parts |
|---|---|---|
| @Haticedemirci | Problem, data and data note, exploration, cleaning and preparation; README | notebook §1–§5, README.md |
| @omoo34 | ZeroR baseline, TF-IDF models, cross-validation, test evaluation, most informative words, limitations | notebook §6–§8 |
| both | Contributions, references, video | notebook §9–§11 |

Every member commits their own work from their own GitHub account.

## External code, libraries and AI tools

| What | Used for | Where |
|---|---|---|
| pandas, NumPy, Matplotlib | data handling and plots | notebook §3–§7 |
| scikit-learn | TF-IDF, models, cross-validation, metrics | notebook §5–§7 |
| kagglehub | downloading the dataset | notebook §3 |
| Claude (AI assistant) | notebook and README structure, code skeleton, drafts of the text in §1–§5 and this README, explanations of GitHub | notebook, README |

## Video

- Presentation video: _TODO – link added at the final; every member appears_
