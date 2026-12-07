# Mobile Money Liquidity Stress Prediction

## Overview

Mobile money activity may show changes before a customer experiences financial hardship. This project uses customer profile data and six months of transaction history to estimate the probability of the dataset's **liquidity stress** label in the next 30 days.

**[Final_Project_Notebook.ipynb](Notebooks/Final_Project_Notebook.ipynb) is the final project submission.** It contains the complete analysis, model development, evaluation, interpretation, conclusions, and Test predictions in one notebook. The five numbered notebooks are the team's working notebooks for individual stages.

## Objective and evaluation

The objective is to predict the probability of `liquidity_stress_next_30d = 1` for each unlabelled Test row. In the supplied data dictionary, class 1 means liquidity stress and class 0 means no liquidity stress. The precise rule used to assign the label was not provided.

The challenge evaluates **predicted probabilities**, using:

| Metric | Weight | Better result |
| --- | ---: | --- |
| Log Loss | 60% | Lower |
| ROC-AUC | 40% | Higher |

The supplied challenge excerpt does not explain how the two metrics are transformed into one leaderboard score. The selected model led on both metrics during development, so this omission does not affect our model choice.

## Data

| File | Rows | Columns | Purpose |
| --- | ---: | ---: | --- |
| `Data/Raw/Train.csv` | 40,000 | 184 | Labelled data for exploration, model development, and evaluation |
| `Data/Raw/Test.csv` | 30,000 | 183 | Unlabelled data for final probability predictions |
| `Data/Raw/data_dictionary.csv` | — | — | Reference for field and target meanings |

Train and Test have the same input columns; only Train has the target. `ID` identifies a row for output matching and is excluded from model inputs. The features cover customer profile and activity information, seven transaction types across months M6 to M1, and monthly average balances. M6 is the oldest observed month; M1 is the most recent. The data dictionary is a reference document and is not loaded into the modelling pipeline.

## Approach

1. **Inspect and explore the data.** Check shapes, column alignment, class balance, missing values, IDs, repeated profiles, and a focused set of visual patterns.
2. **Reserve the final holdout.** Use a stratified 80/20 split of Train: 32,000 development rows and 8,000 untouched holdout rows.
3. **Prepare inputs inside each validation fold.** Add six features summarising balance and transaction levels and changes. Impute and scale numeric fields, and impute and one-hot encode categorical fields within the model pipeline.
4. **Compare models on development data.** Evaluate a majority-class baseline, logistic regression, random forest, and gradient boosting with the same five stratified folds, using Log Loss and ROC-AUC.
5. **Check the selected model.** Run a separate development-fold check that holds out repeated profile combinations. These combinations are proxy groups, not confirmed customer IDs.
6. **Evaluate once on the final holdout.** Apply only the selected model. A development-chosen classification threshold, precision/recall, and a confusion matrix are supplementary explanations; they do not determine the challenge score or Test output.
7. **Interpret and predict.** Examine which inputs affect predicted probabilities, refit the selected pipeline on all labelled Train rows, and generate one probability for every Test row.

Candidate models were not evaluated on the final holdout or used to predict Test.

## Results

Fifteen percent of Train rows have the stress label. In the visual exploration, median balance fell from about 4,553 in M6 to 3,366 in M1 among stress-labelled rows, while it rose from about 5,113 to 5,413 among no-stress rows. Observed stress rates also differed by customer segment. These are associations, not evidence of cause.

| Model | Mean development Log Loss | Mean development ROC-AUC |
| --- | ---: | ---: |
| Majority-class baseline | 0.423 | 0.500 |
| Logistic regression | 0.375 | 0.752 |
| Random forest | 0.347 | 0.814 |
| **Gradient boosting** | **0.295** | **0.871** |

Gradient boosting led on both challenge metrics. Its profile-held-out development check was similar: **0.294 Log Loss** and **0.873 ROC-AUC**. On the reserved 8,000-row final holdout, it achieved **0.302 Log Loss** and **0.862 ROC-AUC**. No model or threshold was changed after the holdout evaluation.

Balance and deposit fields were prominent in the selected model's permutation-importance check. This identifies useful predictive inputs, not causes of stress.

## Final output

Running the final notebook writes `Data/Processed/test_predictions.csv`. It contains **30,000 rows in Test ID order** and two columns:

| Column | Content |
| --- | --- |
| `ID` | Original Test row ID |
| `liquidity_stress_next_30d` | Predicted probability of class 1, between 0 and 1 |

The output contains probabilities rather than thresholded class labels because the challenge scores probabilities. The generated CSV is excluded from Git by `.gitignore`. The supplied challenge excerpt did not include an official submission template, so confirm the required upload layout before submitting the CSV.

## Run the project

1. Clone the repository and open its root folder in VS Code.
2. Create a virtual environment: `python -m venv .venv`.
3. Install the packages listed in `requirements.txt`:
   - Windows PowerShell: `.\.venv\Scripts\python.exe -m pip install -r requirements.txt`
   - macOS/Linux: `.venv/bin/python -m pip install -r requirements.txt`
4. Open **[Notebooks/Final_Project_Notebook.ipynb](Notebooks/Final_Project_Notebook.ipynb)** and select the Python environment as its Jupyter kernel.
5. Run all cells from top to bottom. The notebook finds `Data/Raw/Train.csv` from either the repository root or the `Notebooks` folder and creates the output CSV in `Data/Processed`.

The numbered notebooks can be read in order for the team's work by stage: `01_data_exploration`, `02_validation_preprocessing`, `03_model_comparison`, `04_final_validation`, and `05_interpretation_and_predictions`. Use the **final notebook** for the complete submission.

## Limitations

- The rule behind the supplied stress label is unknown, so the results describe that label rather than a verified definition of financial hardship.
- Repeated profile combinations are not confirmed customer identities. The grouped check does not establish performance on entirely new customers.
- Test has no labels, so its true Log Loss, ROC-AUC, and stress rate are unknown.
- The optional threshold makes classification errors visible, but individual predictions remain uncertain and should not be treated as definitive customer assessments.
