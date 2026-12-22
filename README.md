# Student dropout prediction

How much does one semester of academic results improve our ability to identify students who will leave their programme?

[View the notebook](student_dropout_prediction.ipynb) · [Test results](results/test_metrics.csv) · [Cross-validation scores](results/cross_validation.csv)

## Run locally

Download and extract the whole project. Keep the notebook beside the `data` folder. In the project directory, use Python 3.12 in a fresh environment and run:

```bash
python -m pip install -r requirements.txt jupyterlab
python -m jupyterlab student_dropout_prediction.ipynb
```

Select **Run → Run All Cells**. The notebook reads both CSVs locally. Training involves multiple cross-validation runs and can take several minutes. The files in `results/` are reference outputs, so rerunning the notebook leaves them intact.

## Google Colab

[Open in Colab](https://colab.research.google.com/github/Eddinejou/student-dropout-prediction/blob/main/student_dropout_prediction.ipynb) works once this project is public under `Eddinejou/student-dropout-prediction` on the `main` branch. Choose **Runtime → Run all**. When the local data folder is absent, the notebook reads the two files from that repository. If you use another repository or branch, update both the link here and the data URL in the notebook. Colab package versions can differ from the reference environment.

## Study design

The two extracts describe the same 4,424 students in the same order. For the main comparison, we excluded 794 students still enrolled, leaving 3,630 recorded graduates and dropouts. We used the same stratified split in both scenarios, with 2,904 students for training and 726 for testing. A separate three-class analysis includes enrolled students.

| Extract | Columns including outcome | Predictors in the main comparison |
| --- | ---: | ---: |
| [Enrolment](data/enrolment.csv) | 25 | 18 |
| [First semester](data/first_semester.csv) | 31 | 24 |

Both extracts retain six financial and economic variables for additional checks. The main models exclude them. The second scenario adds six measures of academic progress. Each model family was tuned with five-fold cross-validation on the training set. We selected the model with the highest mean validation F1 for dropout before comparing test results.

## Results on the same 726 students

| Prediction time | Selected model | Dropout F1 | Dropouts identified out of 284 | False alarms |
| --- | --- | ---: | ---: | ---: |
| Enrolment | Random forest | 0.6284 | 186 | 122 |
| After semester one | Logistic regression | 0.8149 | 229 | 49 |

The later model identified 43 more dropouts and raised 73 fewer false alarms. Withdrawal dates are unavailable, so we cannot tell how many students could still have received support when grades became available.

## Data attribution

Realinho, V., Vieira Martins, M., Machado, J., & Baptista, L. (2021). [Predict Students’ Dropout and Academic Success](https://doi.org/10.24432/C5MC89). UCI Machine Learning Repository. The two adapted CSV extracts are shared under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). They use comma delimiters and standardised headers. Both omit second-semester measures, and the enrolment file also omits first-semester measures.
