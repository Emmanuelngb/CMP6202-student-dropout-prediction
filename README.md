# How Early Can We Identify Students at Risk of Dropping Out?

CMP6202 Artificial Intelligence and Machine Learning coursework (student 23166382).

This project predicts whether a university student will drop out, stay enrolled or graduate, and compares three prediction points: at enrolment, after semester 1 and after semester 2. It also checks whether a simple, explainable model is good enough and whether the model treats groups of students fairly.

## Files

| File | What it is |
|---|---|
| `Student_Outcomes_Colab.ipynb` | The full analysis: data split, EDA, pre-processing, model tuning with cross-validation, test-set evaluation, feature importance and the fairness check. Headings match the report's section numbers. |
| `students_dropout_academic_success.csv` | The dataset: 4,424 students, 37 columns (Realinho et al., 2021, UCI Machine Learning Repository, CC BY 4.0). |
| `requirements.txt` | The Python libraries needed. |

## How to run

**Google Colab (easiest)**
1. Open `Student_Outcomes_Colab.ipynb` in Colab (File > Upload notebook, or open it from GitHub).
2. Choose Runtime > Run all.

The notebook reads `students_dropout_academic_success.csv` from the same folder if it is there; otherwise it downloads it from this repository. Nothing needs to be uploaded. A full run takes about 3 to 5 minutes.

**On your own computer**
```
pip install -r requirements.txt
jupyter notebook Student_Outcomes_Colab.ipynb
```
Keep the CSV in the same folder as the notebook.

## Reproducibility

Every random step uses `random_state=42`, and the data are split before any exploration. Logistic regression and decision tree results are identical across scikit-learn versions. Random forest and gradient boosting scores can differ slightly (third decimal place) between versions. The first code cell prints the library versions used.

## Data source and licence

Realinho, V., Vieira Martins, M., Machado, J. and Baptista, L. (2021) *Predict students' dropout and academic success* [dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5MC89. Licensed under CC BY 4.0.
