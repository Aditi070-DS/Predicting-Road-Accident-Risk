# Predicting Road Accident Risk

## Objective
The goal of this project is to predict the accident risk score for roads using historical data on road conditions, traffic, and environmental factors. This helps authorities and drivers make data-driven decisions to improve road safety.

## Dataset
The dataset is sourced from the [Kaggle Competition: Predicting Road Accident Risk](https://www.kaggle.com/competitions/road-accident-risk).  
It contains features related to road type, weather, lighting, traffic, and historical accident data.

## Approach
- **Preprocessing:** Handled categorical features safely, aligned train and test sets, and filled missing values.  
- **Model:** CatBoost Regressor was used due to its ability to handle categorical data efficiently.  
- **Cross-Validation:** 5-Fold Cross-Validation was applied to reduce overfitting and improve prediction stability.  
- **Feature Engineering:** Basic preprocessing with categorical detection; further feature engineering can improve scores.

## Results
- **Validation RMSE:** 0.05626  
- **Test Submission RMSE:** 0.05564

## Files in this Repository
- `notebook.ipynb` – Jupyter notebook containing full workflow  
- `submission.csv` – Sample submission file  
- `README.md` – Project description and instructions  

## Notes
- Large datasets are not included due to GitHub size limits. Please download from the Kaggle competition link above.  
- Feel free to explore the notebook, replicate the results, or use it as a reference for similar projects.
