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

# Report

## 1. Question

Hospitals and archives hold many clinical texts, and sorting them by medical specialty by hand is slow.
**Can the medical specialty of a transcription be predicted from its text with bag-of-words / TF-IDF features, and which words are most informative for each specialty?**

## 2. Data

| Dataset | Source (link) | Size | Licence / terms of use |
|---|---|---|---|
| Medical Transcriptions (MTSamples) | [Kaggle – tboyle10/medicaltranscriptions](https://www.kaggle.com/datasets/tboyle10/medicaltranscriptions), originally [mtsamples.com](https://www.mtsamples.com) | 4,999 rows × 5 columns | CC0: Public Domain (as stated on Kaggle) |

> Only public data is used. No real patient records, and no identifiable health data uploaded to online tools.

### Data note

1. **Who is in the data?** Sample transcriptions published on mtsamples.com, not all patients of a hospital. Texts in other languages are not included.
2. **Why was it collected?** As examples of medical transcription reports, not for machine learning research.
3. **When and where?** Put on Kaggle in 2018, in English. The dates and hospitals of the texts are not given.
4. **What is the label?** The category used on the website (`medical_specialty`). It was not checked by doctors, and some categories are document types.
5. **What is missing?** 33 transcriptions (0.7%) and 1,068 keywords (21.4%). The reason is not known, so the mechanism (MCAR / MAR / MNAR) cannot be proven.
6. **Impossible values?** Empty texts cannot be used, and 62 other texts have fewer than 20 words.
7. **Leakage?** `keywords`, `description` and `sample_name` often contain the specialty or the diagnosis, so only `transcription` is used.
8. **Consent?** The dataset gives no information about it. The texts are public samples, and we do not try to identify anyone.

### What we found in the data

- There are 40 classes and they are very imbalanced, from Surgery (1,103 texts) to Hospice - Palliative Care (6 texts).
- 4,759 rows have a text that appears more than once, and 2,148 texts appear under more than one label. If copies were in both the training and the test set, the results would look too good (leakage).
- The texts have about 462 words on average (median 397).

![Transcriptions per medical specialty](images/class_distribution.png)

## 3. Methods

**Preparation**
1. Rows without a transcription are removed.
2. Document types (e.g. Surgery, Discharge Summary, Letters) and the very broad class General Medicine are removed, because they do not describe one specialty.
3. Repeated texts are removed completely, because 512 of them still have two or more different specialties.
4. Classes with fewer than 50 texts are removed. **1,184 texts and 9 specialties remain.**
5. The text is changed to lower case and only letters are kept.
6. The data is split into 75% training (888) and 25% test (296), stratified and with a fixed seed.

**Features:** TF-IDF weights of single words and word pairs, without English stop words (`min_df=2`). The vectorizer is fitted on training data only.

**Models:** ZeroR (baseline, always the largest class), Multinomial Naive Bayes, and Logistic Regression with balanced class weights.

**Evaluation:** 5-fold stratified cross-validation on the training set, then one final test. The main measure is macro-F1, because it counts small and large specialties equally.

## 4. Results

### Comparison of the models (cross-validation, mean ± SD)

| Model | Accuracy | Macro-F1 |
|---|---|---|
| ZeroR (baseline) | 0.229 ± 0.003 | 0.041 ± 0.000 |
| Multinomial Naive Bayes | 0.704 ± 0.011 | 0.572 ± 0.024 |
| **Logistic Regression** | **0.918 ± 0.015** | **0.901 ± 0.021** |

Removing stop words helped most (macro-F1 from about 0.82–0.84 to about 0.90). The other TF-IDF settings made little difference.

### Test set (296 texts)

Logistic Regression reaches an **accuracy of 0.93 and a macro-F1 of 0.92**; 20 texts are wrong.

| Specialty | Precision | Recall | F1 | Test texts |
|---|---|---|---|---|
| Cardiovascular / Pulmonary | 0.93 | 0.97 | 0.95 | 68 |
| ENT - Otolaryngology | 0.95 | 1.00 | 0.97 | 19 |
| Gastroenterology | 0.95 | 0.91 | 0.93 | 46 |
| Hematology - Oncology | 0.83 | 0.77 | 0.80 | 13 |
| Neurology | 0.76 | 0.89 | 0.82 | 18 |
| Obstetrics / Gynecology | 1.00 | 1.00 | 1.00 | 30 |
| Ophthalmology | 1.00 | 0.89 | 0.94 | 18 |
| Orthopedic | 0.94 | 0.92 | 0.93 | 52 |
| Urology | 0.94 | 0.91 | 0.92 | 32 |

![Confusion matrix on the test set](images/confusion_matrix.png)

The most frequent mistakes are Hematology - Oncology predicted as Cardiovascular / Pulmonary (3) and Orthopedic predicted as Neurology (3). These specialties share words, for example about the chest or about back and nerve pain.

### Most informative words per specialty

| Specialty | Top 10 words |
|---|---|
| Cardiovascular / Pulmonary | artery, chest, coronary, heart, pulmonary, coronary artery, atrial, catheter, cardiac, lobe |
| ENT - Otolaryngology | nasal, ear, tonsil, tonsillar, nose, tonsils, tonsillitis, tympanic, septum, adenoid |
| Gastroenterology | colon, stomach, esophagus, gallbladder, abdominal, scope, colonoscopy, cecum, duct, endoscopy |
| Hematology - Oncology | history, breast, cell, mg, lymphoma, node, lymph node, mass, carcinoma, lymph |
| Neurology | gait, mri, motor, reflexes, sensory, impairment, brain, unremarkable, temporal, exam |
| Obstetrics / Gynecology | uterus, cervix, vaginal, uterine, pregnancy, delivery, pelvic, baby, vagina, curettage |
| Ophthalmology | eye, right eye, lid, chamber, lens, anterior chamber, intraocular, eyelid, cataract, limbus |
| Orthopedic | knee, fracture, carpal, pain, joint, tendon, tourniquet, medial, carpal tunnel, hip |
| Urology | bladder, prostate, penis, vas, inguinal, urethra, scrotal, testis, circumcision, hernia |

Most words are body parts, diseases and procedures. General report words such as "history", "mg" and "exam" are less meaningful; they probably show the type of report.

### Why does the model fail?

- **Shared words:** a text about placing a catheter in a cancer patient was predicted as Cardiovascular / Pulmonary.
- **Shared diseases:** a neurology text about a numb hand and carpal tunnel was predicted as Orthopedic.
- **Too little text:** a urology text with only one sentence had no word about urology.

The mean confidence is 0.44 for correct and 0.23 for wrong predictions, so uncertain texts could be checked by a person.

## 5. Limitations

- Only 1,184 texts and 9 specialties remain, and unclear texts were removed, so real results would probably be worse.
- The texts are English samples from a website, and the labels were not checked by doctors.
- A bag-of-words model does not understand word order or negation ("no chest pain").
- Some classes have only 13 to 19 test texts, so their scores are uncertain.
- A wrong label could send a report to the wrong department. The model is **not** a diagnostic or clinical tool.

## 6. Conclusion

The specialty of a transcription can be predicted well from its words alone when the labels are clear. In cross-validation, Logistic Regression with TF-IDF reaches a macro-F1 of 0.90, compared with 0.57 for Naive Bayes and 0.04 for the ZeroR baseline. On the test set it reaches 0.92. The most informative words are mainly body parts, diseases and procedures, so the result is easy to understand. The result holds only for nine specialties and for cleaned sample texts. A next step would be to handle negation, to allow more than one specialty per text and to test on real notes.

---

# About this repository

## Folder structure

```
├── README.md
├── images/               # figures used in this README
└── notebooks/
    └── project.ipynb     # code, results and detailed comments (sections 1–11)
```

The data is not stored in the repository; the notebook downloads it.

## Who did what

| Member | Parts | Share |
|---|---|---|
| Hatice Demirci (@Haticedemirci) | Problem, data and data note, exploration, cleaning and preparation (notebook §1–§5); README | 50% |
| Ömer Aldallı (@omoo34) | Baseline, TF-IDF models, cross-validation, test evaluation, most informative words, error examples, limitations (notebook §6–§8) | 50% |
| Both | Contributions, AI statement, references (notebook §9–§11); presentation video | |

An AI assistant helped with the code and with the drafts of the text, see the next section.

## External code, libraries and AI tools

| What | Used for | Where |
|---|---|---|
| pandas, NumPy, Matplotlib | data handling and plots | notebook §3–§7 |
| scikit-learn | TF-IDF, models, cross-validation, metrics | notebook §5–§7 |
| kagglehub | downloading the dataset | notebook §3 |
| Claude (AI assistant) | help with code and text drafts | notebook, README |

## Video

- Presentation video: _TODO – link added at the final; every member appears_
