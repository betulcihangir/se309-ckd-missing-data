# Missing Data in Chronic Kidney Disease

**Course:** SE309 AI and Data Science for Innovation in Health Science · Fall 2026–27
**Topic code:** SE309-04   ·   **Working as:** Group (2 members)

## Members

| Name | Student no. | GitHub username |
|---|---|---|
| Gülsüm Betül Cihangir | 220201067| @betulcihangir |
| Feyza Çap| 220201085 | @Feyzacap |

## What the project does

The UCI Chronic Kidney Disease dataset contains many missing values. This project describes how much data is missing in each column and compares three ways of handling it: deleting incomplete rows, simple imputation, and adding missing-value indicators. The same classification model is trained under each strategy and compared with a majority-class (ZeroR) baseline, using metrics beyond accuracy. The project is an educational study of data handling; it is not a diagnostic tool.

## How to install and run

1. Open the notebook in Google Colab: [**notebooks/project.ipynb in Colab**](https://colab.research.google.com/github/betulcihangir/se309-ckd-missing-data/blob/main/notebooks/project.ipynb)
   (or **File → Open notebook → GitHub** and paste this repository's URL).
2. **Runtime → Run all.** The notebook loads the data itself; no other step is needed.

## Example output

The same decision tree (`max_depth=3`) trained under each strategy, evaluated on the same 100 test patients (62 with CKD, 38 without):

| Model | Accuracy | Sensitivity (CKD found) | Specificity | Missed CKD | False alarms |
|---|---|---|---|---|---|
| ZeroR (baseline) | 0.62 | 1.00 | 0.00 | 0 | 38 |
| Tree – deletion | 0.81 | 0.69 | 1.00 | 19 | 0 |
| Tree – median imputation | 0.97 | 0.98 | 0.95 | 1 | 2 |
| Tree – imputation + indicators | 0.97 | 0.98 | 0.95 | 1 | 2 |

**Main finding:** deleting incomplete rows kept only 113 of 300 training patients (27% CKD instead of 63%), and the resulting model missed 19 of the 62 CKD patients. Median imputation kept everyone and missed only one. A tree that sees *only* which values are missing still classifies 80% of test patients correctly, so the missingness pattern itself carries information about the diagnosis (see notebook §7–§8).

## Data

| Dataset | Source (link) | Size | Licence / terms of use |
|---|---|---|---|
| Chronic Kidney Disease | [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/336/chronic+kidney+disease) | 400 rows × 25 columns | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · DOI [10.24432/C5G020](https://doi.org/10.24432/C5G020) |

> Only public or properly released data is used. No real patient records, and no identifiable health data uploaded to online tools.

A short **data note** (who, why, when/where, label, missingness, impossible values, timing, consent) is in the report and in Section 2 of the notebook.

## Folder structure

```
├── README.md
├── data/                 # dataset file(s) or notes on how they are loaded
├── notebooks/
│   └── project.ipynb     # main notebook (from the course template)
├── reports/
│   └── final_report.pdf
├── images/               # figures used in the README and report
└── video.md              # link to the presentation video
```

## Who did what

The work was divided into two halves of about equal size; each member committed their own part from their own GitHub account.

| Member | Responsibilities | Notebook sections / files | Share |
|---|---|---|---|
| Gülsüm Betül Cihangir (@betulcihangir) | repository setup, problem definition, data note, data loading and cleaning, exploration, impossible values, effect of deletion on the full data, limitations | README (structure), §1–§4, §5 (domain rules and deletion analysis), §8; report Sections 1–3 and 6 | 50% |
| Feyza Çap (@Feyzacap) | category encoding, train/test split, the three missing-data strategies, models, evaluation, subgroup analysis and interpretation of the results | §5 (from "Step 2" onwards), §6, §7, §10–§11, README (results); report Sections 4, 5 and 7 | 50% |

More detail is in Section 9 of the notebook and in the Contributions section of the report.

## External code, libraries and AI tools

| What | Used for | Where |
|---|---|---|
| `ucimlrepo` | downloading the dataset from UCI | notebook §3 |
| pandas, NumPy, Matplotlib | data handling and plots | notebook |
| scikit-learn | train/test split, imputation, models, evaluation | notebook §5–§7 |
| Claude (Anthropic), AI assistant – used by Feyza | suggested code and drafted explanatory text for the split, the three missing-data strategies, the models and the evaluation, and explained each step; all cells were run and checked, and the texts reviewed, by Feyza | notebook §5 (from "Step 2"), §6, §7 |

## Reports and video

- Final report: [`reports/final_report.pdf`](reports/final_report.pdf)
- Presentation video: <link — added at the final; every member appears>
