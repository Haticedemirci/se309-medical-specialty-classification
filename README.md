# Medical Specialty Classification from Transcriptions (MTSamples)

**Course:** SE309 ‚Äì Term Project  **Topic code:** SE309-14  **Working as:** Group (2 members)

## Members

| Name | Student no. | GitHub username |
|---|---|---|
| Hatice Demirci | 220201817 | [Haticedemirci](https://github.com/Haticedemirci) |
| √ñmer Aldallƒ± | 220201912 | _TODO_ |

## What the project does

We predict the **medical specialty** (e.g. Cardiovascular / Pulmonary, Orthopedic, Neurology) of a
medical transcription from its text. This is a multi-class text classification problem. We compare a
ZeroR baseline with several classical machine-learning models using TF-IDF features and evaluate them
with measures suitable for imbalanced classes (macro-F1, per-class precision/recall, confusion matrix).

> This is a course project. The model is **not** a diagnostic or clinical tool and must not be used as one.

## Data source

- **Dataset:** Medical Transcriptions (MTSamples), Kaggle: <https://www.kaggle.com/datasets/tboyle10/medicaltranscriptions>
- **Original source:** <https://www.mtsamples.com> (sample transcription reports)
- **Licence / terms:** _TODO ‚Äì check and write the licence shown on the Kaggle page_
- The data is publicly released sample text; it contains no identifiable patient data.

## How to run

1. Open the notebooks in Google Colab: **File ‚Üí Open notebook ‚Üí GitHub**, then search for this repository.
2. Run `notebooks/01_data_eda_preprocessing.ipynb` from top to bottom (**Runtime ‚Üí Run all**).
   It downloads the dataset automatically and saves the cleaned data.
3. Run `notebooks/02_models_evaluation.ipynb` from top to bottom.

## Folder structure

```
se309-medical-specialty-classification/
‚îú‚îÄ‚îÄ README.md
‚îú‚îÄ‚îÄ notebooks/
‚îÇ   ‚îú‚îÄ‚îÄ 01_data_eda_preprocessing.ipynb   # data, EDA, cleaning, class selection
‚îÇ   ‚îî‚îÄ‚îÄ 02_models_evaluation.ipynb        # ZeroR, models, evaluation
‚îî‚îÄ‚îÄ report/
    ‚îî‚îÄ‚îÄ SE309-14_final_report.pdf         # final report (added at the end)
```

## Who did what

| Member | Contribution |
|---|---|
| Hatice Demirci | _TODO_ (e.g. data source, EDA, preprocessing, report: data and methods) |
| √ñmer Aldallƒ± | _TODO_ (e.g. baseline and models, evaluation, report: results and limitations) |
| Both | README, conclusion, presentation video |

## Presentation video

_TODO ‚Äì add the link (make sure it is viewable by anyone with the link)._

## External code, libraries and AI tools

- **Libraries:** pandas, numpy, scikit-learn, matplotlib, seaborn, kagglehub.
- **AI tools:** _TODO ‚Äì e.g. "Claude was used to create the initial README and notebook skeletons and to explain GitHub usage."_
