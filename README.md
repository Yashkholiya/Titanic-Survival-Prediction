# Titanic Survival Prediction using Machine Learning

## Project Overview
This project predicts whether a passenger survived the Titanic disaster using Machine Learning techniques. It includes feature engineering, preprocessing, model training, and model explainability.

## Dataset
The dataset contains passenger information such as:
- Passenger Class
- Name
- Sex
- Age
- Fare
- Cabin
- Embarked
- Family Information

## Feature Engineering
- Extracted passenger titles (Mr, Mrs, Miss, etc.)
- Created FamilySize feature
- Created IsAlone feature
- Created HasCabin feature

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Machine Learning Models
- Logistic Regression
- Random Forest Classifier

## Model Evaluation
- Accuracy Score
- Confusion Matrix
- Classification Report
- Feature Importance

## Files Included
- Titanic_Survival_Prediction.ipynb
- bestmodel.pkl
- requirements.txt

## Inference Example

```python
import pickle

model = pickle.load(open("bestmodel.pkl","rb"))

prediction = model.predict(sample_data)
print(prediction)