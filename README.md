PrésenciA - Medical Appointment No-Show Prediction System 
 Overview 
PréseniA is an Artificial Intelligence system designed to predict whether a patient is likely to miss a scheduled medical appointment. 
The project leverages machine learning, explainable AI (XAI), and predictive analytics to help healthcare providers identify high-risk patients and take proactive actions such as reminder calls or SMS notifications. 
The system was developed using the well-known Kaggle Medical Appointment No-Show Dataset and includes: 
•	Data preprocessing and feature engineering  
•	Exploratory Data Analysis (EDA)  
•	Handling class imbalance using SMOTE  
•	Training and evaluation of multiple machine learning models  
•	Explainable AI using SHAP  
•	Risk assessment engine  
•	Interactive web dashboard  
  
Objectives 
Healthcare institutions lose significant time and resources due to missed appointments. 
The goal of PréseniA is to: 
•	Predict patient absenteeism before appointments  
•	Improve healthcare scheduling efficiency  
•	Reduce operational costs  
•	Enable proactive patient engagement  
•	Provide interpretable AI predictions  
  
 Machine Learning Pipeline 
The project follows a complete end-to-end machine learning workflow: 
Dataset 
   │ 
   ▼ 
Data Cleaning 
   │ 
   ▼ 
Feature Engineering 
   │ 
   ▼ 
Class Imbalance Handling (SMOTE) 
   │ 
   ▼ 
Model Training 
   │ 
   ▼ 
Model Evaluation 
   │ 
   ▼ 
Explainability (SHAP) 
   │ 
   ▼ 
Model Deployment & Inference   
 Project Structure 
presentaia_projet/ 
│ 
├── backend/ 
│   ├── pipeline_entrainement.py │   └── moteur_inference.py 
│ 
├── data/ 
│   └── KaggleV2-May-2016.csv 
│ 
├── gui/ 
│   └── tableau_de_bord.html 
│ 
├── sorties/ 
│   ├── modeles/ 
│   └── graphiques/ 
│ 
└── README.md   
 
 Dataset 
The project uses the Medical Appointment No-Show Dataset available on Kaggle. 
Dataset Source: 
Kaggle Medical Appointment No-Show Dataset 
Dataset Characteristics 
•	More than 110,000 appointment records  
•	Demographic information  
•	Medical conditions  
•	Appointment scheduling information  
•	Attendance status  
Target Variable: 
Value 	Meaning 
0	Patient Attended 
1	Patient Missed Appointment 
  
 Technologies Used 
Programming Language 
	• 	Python 3.x  
Machine Learning 
•	Scikit-Learn  
•	XGBoost  
•	Imbalanced-Learn (SMOTE)  
Data Processing 
•	Pandas  
•	NumPy  
 
Visualization 
•	Matplotlib  
•	Seaborn  
Explainable AI 
•	SHAP  
Model Persistence 
•	Joblib  
Frontend Dashboard 
•	HTML5  
•	CSS3  
•	JavaScript  
  
 Implemented Models 
The system trains and evaluates multiple machine learning models: 
1. Logistic Regression 
•	Fast baseline model  
•	Highly interpretable  
•	Suitable for linear relationships  
2. Support Vector Machine (SVM) 
•	Effective for complex decision boundaries  
•	Strong classification performance  
3. Multi-Layer Perceptron (MLP) 
•	Neural network architecture  
•	Captures nonlinear relationships  
4. XGBoost 
•	Gradient boosting algorithm  
•	Handles complex patterns efficiently  
•	Usually delivers the best predictive performance  
  
 Handling Class Imbalance 
Medical no-show datasets are naturally imbalanced. 
Approximately: 
80%  Attended 20%  No-Show 
To address this challenge, the project utilizes: 
SMOTE 
(Synthetic Minority Oversampling Technique) Benefits: 
•	Generates synthetic minority samples  
•	Improves recall for no-show predictions  
•	Reduces bias toward majority class  
  
Evaluation Metrics 
The models are evaluated using: 
•	Precision  
•	Recall  
•	F1 Score  
•	ROC-AUC  
•	PR-AUC  
•	Confusion Matrix  
Primary Metric 
PR-AUC (Precision-Recall Area Under Curve) 
This metric is preferred because the dataset is imbalanced and PR-AUC better reflects performance on the minority class. 
  
**** Explainable AI (XAI) 
The project incorporates SHAP (SHapley Additive exPlanations) to interpret model decisions. 
SHAP helps answer questions such as: 
•	Why was a patient classified as high risk?  
•	Which features contributed most to the prediction?  • 	How does each feature influence absenteeism?  
Generated visualizations include: 
•	SHAP Summary Plot  
•	SHAP Feature Importance Plot  
•	Feature Contribution Analysis  
  
 Generated Outputs 
The pipeline automatically generates: 
Exploratory Data Analysis 
•	Class distribution  • 	Age distribution  
•	Correlation matrix  
•	Attendance by weekday  
•	SMS reminder impact  
Model Evaluation 
•	ROC Curves  
•	Precision-Recall Curves  
•	Confusion Matrices  
•	Model Comparison Charts  
 
Explainability 
•	SHAP Summary Plot  
•	SHAP Feature Importance Plot  
  
 Installation Clone Repository 
git clone https://github.com/yourusername/presentia.git 
 cd presentia 
Create Virtual Environment Windows 
python -m venv venv 
 venv\Scripts\activate Linux / macOS 
python -m venv venv 
 
source venv/bin/activate   
Install Dependencies 
pip install pandas numpy scikit-learn xgboost imbalanced-learn shap matplotlib seaborn joblib   
 Running the Project 
Step 1: Download Dataset 
Download: 
KaggleV2-May-2016.csv 
and place it inside: 
data/   
Step 2: Train Models 
python backend/pipeline_entrainement.py 
The training pipeline will: 
•	Load dataset  
•	Clean data  
•	Engineer features  
•	Balance classes  
•	Train models  
•	Evaluate performance  
•	Generate visualizations  
•	Save trained models  
  
Step 3: Run Inference Engine 
python backend/moteur_inference.py The inference engine: 
•	Loads trained models  
•	Predicts no-show probability  
•	Assigns risk level  
•	Generates recommendations  
  
Step 4: Launch Dashboard 
Open: gui/tableau_de_bord.html in your browser. 
  
** Risk Levels **
The system categorizes patients into: 
Risk Level Probability 
Low 	< 30% 
Moderate 30% – 55% 
High 	> 55% 
Recommended Actions 
Low Risk 
•	No intervention required  
Moderate Risk 
•	SMS reminder  
High Risk 
	• 	Phone call confirmation  
  
📸 Sample Outputs 
The project automatically generates: 
•	Confusion Matrices  
•	ROC Curves  
•	Precision-Recall Curves  
•	SHAP Explanations  
•	Model Comparison Graphs  
Located in: sorties/graphiques/   
 Key Features 
✅ End-to-End ML Pipeline 
✅ Medical Appointment No-Show Prediction 
✅ Multi-Model Comparison 
✅ Class Imbalance Handling 
✅ Explainable AI (SHAP) 
✅ Interactive Dashboard 
✅ Risk Classification Engine 
✅ Production-Ready Inference Module 
  
 Future Improvements 
•	Real-time API deployment  
•	Flask/FastAPI backend  
•	Cloud deployment  
•	SMS integration  
•	Automated appointment reminders  
•	Mobile application  
•	Deep learning enhancements  
  
 Author 
PrésenciA - Intelligent Healthcare Attendance Prediction System 
Developed as an AI-powered healthcare analytics and predictive modeling project focused on reducing patient absenteeism and improving healthcare resource utilization. 
