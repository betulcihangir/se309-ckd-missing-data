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

1. Open `notebooks/project.ipynb` in Google Colab (**File → Open notebook → GitHub**, paste this repository's URL).
2. **Runtime → Run all.** The notebook loads the data itself; no other step is needed.

## Example output

<!-- Added when results are ready: main result table or images/result.png -->

## Data

| Dataset | Source (link) | Size | Licence / terms of use |
|---|---|---|---|
| Chronic Kidney Disease | [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/336/chronic+kidney+disease) | 400 rows × 25 columns | <to be checked on the UCI page> |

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

## External code, libraries and AI tools

| What | Used for | Where |
|---|---|---|
| pandas, NumPy, Matplotlib | data handling and plots | notebook |
| scikit-learn | imputation, models, evaluation | notebook §5–§7 |
| Claude (Anthropic), AI assistant | <to be filled honestly: e.g. drafting code, explaining methods, debugging> | <cells / files> |

## Reports and video

- Final report: [`reports/final_report.pdf`](reports/final_report.pdf)
- Presentation video: <link — added at the final; every member appears>
