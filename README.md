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
7. Run `Notebooks/03_model_comparison.ipynb` to compare candidates on development-only Log Loss and ROC-AUC.
8. Run `Notebooks/04_final_validation.ipynb` to evaluate only gradient boosting on the final holdout using the challenge metrics; the development-only threshold is supplementary.
9. Run `Notebooks/05_interpretation_and_predictions.ipynb` to explain the selected model and create local Test predictions.

`Data/Processed` is reserved for generated data. Local environments, notebook checkpoints, secrets, and generated processed files are excluded by `.gitignore`.

## Final hand-in notebook

Run `Notebooks/Final_Project_Notebook.ipynb` for the complete project in one streamlined sequence. It includes the essential data checks, EDA charts, feature and model work, development-only optimisation, final-holdout evaluation, interpretation, and Test predictions. The five numbered notebooks remain as the team's stage-by-stage working record. Run either the final notebook or the numbered sequence; both lead to the same predictions.

## Result

The challenge evaluates predicted probabilities using Log Loss (60%) and ROC-AUC (40%). Gradient boosting had the lowest development-fold Log Loss (0.295) and highest ROC-AUC (0.871) among the models compared. On the reserved 8,000-row final holdout, it achieved 0.302 Log Loss and 0.862 ROC-AUC. The same model led on both metrics, so the missing details of the weighted-score transformation do not affect model selection here.

The final model writes `Data/Processed/test_predictions.csv` with ID and the predicted stress probability in `liquidity_stress_next_30d` for all 30,000 Test rows. The generated file is ignored by Git. The supplied challenge excerpt does not show an official submission template, so confirm its required columns before uploading.

## Interpretation and limits

Balance and deposit fields are useful predictive signals but do not establish causes of stress. An optional development-selected threshold helps describe false alerts and missed cases; it does not affect Log Loss, ROC-AUC, or the Test probability file. Repeated profile combinations are not confirmed customer IDs, and Test performance is unknown without labels.
