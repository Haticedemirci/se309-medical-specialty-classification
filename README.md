# Medical Specialty Classification from Transcriptions (MTSamples)

**Course:** SE309 – Term Project  **Topic code:** SE309-14  **Working as:** Group (2 members)

## Members

| Name | Student no. | GitHub username |
|---|---|---|
| Hatice Demirci | 220201817 | [Haticedemirci](https://github.com/Haticedemirci) |
| Ömer Aldallı | 220201912 | omoo34 |

## What the project does

We predict the **medical specialty** (e.g. Cardiovascular / Pulmonary, Orthopedic, Neurology) of a
medical transcription from its text. This is a multi-class text classification problem. We compare a
ZeroR baseline with several classical machine-learning models using TF-IDF features and evaluate them
with measures suitable for imbalanced classes (macro-F1, per-class precision/recall, confusion matrix).

> This is a course project. The model is **not** a diagnostic or clinical tool and must not be used as one.

## Data source

- **Dataset:** Medical Transcriptions (MTSamples), Kaggle: <https://www.kaggle.com/datasets/tboyle10/medicaltranscriptions>
- **Original source:** <https://www.mtsamples.com> (sample transcription reports)
- **Licence / terms:** _TODO – check and write the licence shown on the Kaggle page_
- The data is publicly released sample text; it contains no identifiable patient data.

## How to run

1. Open the notebooks in Google Colab: **File → Open notebook → GitHub**, then search for this repository.
2. Run `notebooks/01_data_eda_preprocessing.ipynb` from top to bottom (**Runtime → Run all**).
   It downloads the dataset automatically and saves the cleaned data.
3. Run `notebooks/02_models_evaluation.ipynb` from top to bottom.

## Folder structure

```
se309-medical-specialty-classification/
├── README.md
├── notebooks/
│   ├── 01_data_eda_preprocessing.ipynb   # data, EDA, cleaning, class selection
│   └── 02_models_evaluation.ipynb        # ZeroR, models, evaluation
└── report/
    └── SE309-14_final_report.pdf         # final report (added at the end)
```

## Who did what

| Member | Contribution |
|---|---|
| Hatice Demirci | _TODO_ (e.g. data source, EDA, preprocessing, report: data and methods) |
| Ömer Aldallı | _TODO_ (e.g. baseline and models, evaluation, report: results and limitations) |
| Both | README, conclusion, presentation video |

## Presentation video

_TODO – add the link (make sure it is viewable by anyone with the link)._

## External code, libraries and AI tools

- **Libraries:** pandas, numpy, scikit-learn, matplotlib, seaborn, kagglehub.
- **AI tools:** _TODO – e.g. "Claude was used to create the initial README and notebook skeletons and to explain GitHub usage."_
