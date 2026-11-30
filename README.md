# MOBILE MONEY LIQUIDITY STRESS PREDICTION
This is an end-to-end machine learning project that uses customer data and six months of mobile money activity to predict liquidity stress in the next 30 days.

## Getting started

1. Clone the private repository and open the project folder in VS Code.
2. Create a local environment with `python -m venv .venv`.
3. Install the shared packages:
   - Windows PowerShell: `.\.venv\Scripts\python.exe -m pip install -r requirements.txt`
   - macOS/Linux: `.venv/bin/python -m pip install -r requirements.txt`
4. In VS Code, select the Python interpreter in `.venv` as the notebook kernel.
5. Keep `Train.csv` and `Test.csv` in `Data/Raw`.
6. Run `Notebooks/01_data_exploration.ipynb` for EDA, then `Notebooks/02_validation_preprocessing.ipynb` for the development split and preprocessing setup.
7. Run `Notebooks/03_model_comparison.ipynb` to compare candidates using development data only.
8. Run `Notebooks/04_final_validation.ipynb` to select the threshold on development data and evaluate only gradient boosting on the final holdout.
9. Run `Notebooks/05_interpretation_and_predictions.ipynb` to explain the selected model and create local Test predictions.

`Data/Processed` is reserved for generated data. Local environments, notebook checkpoints, secrets, and generated processed files are excluded by `.gitignore`.

## Final hand-in notebook

Run `Notebooks/Final_Project_Notebook.ipynb` for the complete project in one streamlined sequence. It includes the essential data checks, EDA charts, feature and model work, development-only optimisation, final-holdout evaluation, interpretation, and Test predictions. The five numbered notebooks remain as the team's stage-by-stage working record. Run either the final notebook or the numbered sequence; both lead to the same predictions.

## Result

Gradient boosting was selected from development-only comparisons. At the fixed 0.239 threshold, the final 8,000-row holdout gave 0.590 average precision, 0.504 precision, and 0.606 recall. The final notebook explains the main input fields and records the segment differences and limitations.

The final model writes `Data/Processed/test_predictions.csv` with ID, predicted class, and stress probability for all 30,000 Test rows. The project brief does not prescribe a CSV layout. This generated file is ignored by Git; teammates can recreate it by running the final notebook or notebook 05.

## Recommendations and limits

The development-only F1 threshold choice is the optimisation step. We did not run a separate hyperparameter search or change model settings after the final holdout. Before any operational use, agree on the cost of missed stress cases versus false alerts and check performance on new labelled data. Monitor segment differences, especially MVC recall (0.544) and HVC precision (0.404). Repeated profile combinations are not confirmed customer IDs, and Test performance is unknown without labels.
