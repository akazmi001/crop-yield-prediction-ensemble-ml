# Crop Yield Prediction using Ensemble Machine Learning

An ensemble-based machine learning system for predicting crop yield using climate, pesticide, and regional agricultural data.  
This work has been accepted at **NCVPRIPG 2025**.

## 🔍 Problem Statement
Accurate crop yield prediction is crucial for agricultural planning and food security. This project predicts crop yield (hg/ha) using historical climate and agricultural data.

## 🔄 System Workflow
![Workflow](images/flowchart-cyp.png)

## 🛠 Tech Stack
- Python
- NumPy, Pandas
- Scikit-learn
- XGBoost
- CatBoost

## 📊 Dataset
Features used:
- Area
- Crop (Item)
- Year
- Average rainfall
- Pesticide usage
- Average temperature

Target:
- Crop yield (hg/ha)

## ⚙️ Methodology
- Data preprocessing using StandardScaler and One-Hot Encoding
- Model training using Random Forest, XGBoost, and CatBoost
- Ensemble learning using Stacking Regressor with Ridge Regression as meta-learner
- Model evaluation using RMSE, MAE, and R² score

## 📈 Results
| Model | RMSE | MAE | R² |
|------|------|-----|----|
| Random Forest | 9384 | 3463 | 0.9879 |
| XGBoost | 13213 | 7720 | 0.9759 |
| CatBoost | 19540 | 12324 | 0.9474 |
| Stacking Ensemble | **9309** | **3576** | **0.9881** |

### 🔍 Model Performance Comparison
![Model Comparison](images/model_comparison.PNG)

### 📉 Actual vs Predicted Yield
![Actual vs Predicted](images/Actual_vs_predicted_yield.PNG)

## 🚀 How to Run
```bash
pip install -r requirements.txt
python src/train_models.py
