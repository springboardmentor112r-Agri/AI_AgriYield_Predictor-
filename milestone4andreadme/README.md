Title: AgriYield Predictor: Forecasting Crop Yield Using Environmental and Soil Data
Introduction 
deployed link:  https://chichili-monika-fjdjs3pbgsqqn3tsqme9m5.streamlit.app and 
my git hub link is 
https://github.com/ChichiliMonika/Chichili-Monika  
AgriYield Prediction is a machine learning project developed as part of the Infosys Springboard Artificial Intelligence Internship.
The objective of the project is to build a system that predicts crop yield using historical agricultural data.
This helps farmers, agricultural officers, and researchers make better decisions regarding crop planning and resource allocation.
Project Goals :

Understand the end-to-end machine learning pipeline

Perform data cleaning, preprocessing, and feature analysis

Build and compare machine learning algorithms

Select the best model for yield prediction

Build a simple interactive application for real-time prediction

Complete and submit all 4 internship milestones
Dataset Description

The dataset contains multiple features that influence crop yield:

Feature	Description
State	State where the crop is cultivated
District	District information
Crop	Name of the crop
Area	Cultivated area (in hectares)
Production	Total production (in metric tons)
Rainfall	Annual rainfall received
Fertilizer	Fertilizer consumption
Pesticide	Pesticide usage
Yield	Target Variable indicating crop yield

The dataset was cleaned and prepared for training the model.
Folder Structure :
AGRI YIELD/
│
├── agriyield_dataset/
│   └── Crop_recommendation.csv
│
├── Chichili-Monika/
│   ├── milestone1/
│   │   ├── agriyield_dataset/
│   │   ├── notebooks/
│   │   ├── outputs/
│   │   └── README.md
│   │
│   ├── milestone2/
│   │   ├── results.png
│   │   ├── agri_yield_training.py
│   │   └── README.md
│   │
│   ├── Milestone3/
│   │   ├── agri_yield_ui.py
│   │   ├── README.md
│   │   └── requirements.txt
│   │
│   ├── milestone4andreadme/
│   │   └── README.md
│   │
│   └── README.md
│
├── LICENSE
│
├── feature_importance.png
├── metrics.txt
├── predict_yield.py
├── predicted_vs_actual.png
├── preprocessing_eda.py
├── processed_crop_data.csv
├── scaler.pkl
├── tempCodeRunnerFile.py
├── xgboost_feature_importance.png
└── yield_model.pkl
Workflow :
1️. Data Preprocessing

Removed or handled missing values

Encoded categorical variables (crop, state, district)

Normalized numerical values

Detected and treated outliers

Performed train-test split

2️. Exploratory Data Analysis (EDA)

Studied crop-wise distribution

Checked correlation between features

Analyzed rainfall vs production patterns

Visualized fertilizer and pesticide impact

3️. Feature Engineering

Created new meaningful features

Selected important features using correlation

Removed irrelevant or low-impact columns

4️. Model Building

Tested and compared:

Linear Regression

Random Forest Regressor

Decision Tree

XGBoost ( used)

Best Model:
 xgboost
Selected due to:

High accuracy

Ability to handle non-linear relations

Strong generalization

5️. Evaluation Metrics

Model performance was evaluated using:

MAE (Mean Absolute Error)

MSE (Mean Squared Error)

RMSE (Root Mean Squared Error)

R² Score

xgboost achieved the best R² score among all models.

6️. Application Development

Developed a simple prediction interface using:

Streamlit

Area

Rainfall

Fertilizer usage

Pesticide usage

Crop name
And the model predicts the expected crop yield.
Project Outcome :

Completed all 4 milestones of the Infosys internship

Built a complete ML pipeline from data collection to deployment

Achieved a strong prediction accuracy using Random Forest

Developed an interactive web application for real-time predictions

Gained hands-on experience in data processing, visualization, ML, and app development
Learnings :

Machine learning concepts

Exploratory data analysis

Feature engineering

Model training & hyperparameter tuning

Python scripting

Deployment using Streamlit/Flask

GitHub version control
Acknowledgement :

This project was successfully completed as part of the Infosys Springboard Internship Program under the Artificial Intelligence domain.
I thank Infosys for providing this learning opportunity.
