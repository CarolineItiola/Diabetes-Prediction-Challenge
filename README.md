Machine Learning Project | Python, scikit - learn

Overview This project builds a binary classification model to predict diabetes status (either diabetic or non diabetic) using the Pima Indians Diabetes Dataset. The focus was on building a reliable, reproducible pipeline from raw data to a deployable prediction tool.

Problem The dataset contain biological health indicators for female patients of Pima Indian heritage. Several columns such as glucose, BMI, Insulin, Bloodpressure, Skinthickness contianed zeros that were physiologically impossible, representing missing values disguised as zeros. Handling these correctly was critical to model reliability.

Methodology 1 Exploratory Data Analysis Examined class distribution of the target variable (outcome). Visulaised the relationship between BMI and Glucose. Generated a correlation heatmap to identify the strongest predictors. Glucose discovered to be the most influential predictor, followed by BMI 2 Data Preprocessing Identified invalid zeros across 5 biological columns. Replaced zeros with column median values to preserve data integrity. Selected 4 out of 8 features based on correlation analysis. These are Glucose, BMI, Insulin, Age. Applied StandardScaler to normlaise features before model training. 80/20 train-test split with random state=42 for reproducibility. 3 Model Selection Compared two classifiers before selecting the final model. Logistic regression as the baseline model and Support Vector Classifier as the the selected model. 4 Model Evaluation Metric Score Accuracy 75% Precision 67% Recall 62% F1 score 64%

Confusion Matrix Predicted Negative Predicted Positive Actual Negative 82 17 Actual Positive 21 34

Reproducibility The trained model and scaler are saved using joblib model/svm_model.pk1 model/scaler.pk1

Every result in the project is traceable and reproducible from the saved pipeline.

How to run Prerequisites pip install pandas numpy scikit-learn matplotlib seaborn joblib plotly

run prediction python predict.py

Enter Glucose, BMI, Insulin, Age when prompted. The model returns: Positive (diabetic) or Negative (non diabetic)

Foot Note Glucose is the strongest single predictor of diabetes risk in this dataset. Replacing invalid zeros with median values meaningfully improved model reliability. Feature scaling was essential for SVM performance The pipeline is packaged for reproducibility and ready for extension with additional features or models.
