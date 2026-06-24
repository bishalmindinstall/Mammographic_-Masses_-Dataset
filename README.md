Mammographic Masses Classification Using Decision Tree
Project Overview

This project uses the Mammographic Masses Dataset to predict whether a breast mass is Benign or Malignant using a Decision Tree Classifier. The goal is to assist in early breast cancer diagnosis by analyzing mammographic characteristics.

Dataset Information

The dataset contains medical information collected from mammographic examinations.

Features
BI-RADS – Breast Imaging Reporting and Data System assessment
Age – Patient age
Shape – Shape of the mass
Margin – Margin characteristics of the mass
Density – Density of the mass
Target – Diagnosis
0 = Benign
1 = Malignant
Dataset Statistics
Total Records: 830
Input Features: 5
Target Classes: 2 (Benign, Malignant)
Technologies Used
Python
Pandas
NumPy
Scikit-learn
Matplotlib
Seaborn
Jupyter Notebook
Project Workflow
Load and explore the dataset
Perform data preprocessing
Split data into training and testing sets
Train a Decision Tree Classifier
Evaluate model performance
Visualize the Decision Tree
Analyze results and conclusions
Model Training

The Decision Tree model was trained using the Entropy criterion for information gain.

from sklearn.tree import DecisionTreeClassifier

model = DecisionTreeClassifier(
    criterion='entropy',
    random_state=42
)
model.fit(X_train, y_train)
Evaluation Metrics
Accuracy Score
Confusion Matrix
Classification Report
Precision
Recall
F1-Score
Results

The Decision Tree model successfully classified breast masses into benign and malignant categories using mammographic features. The model demonstrates the practical application of machine learning in healthcare diagnostics.

Project Structure
├── mammographic_masses_data_clean.csv
├── DTree_Project_Assignment.ipynb
├── README.md
Future Improvements
Random Forest Classifier
Hyperparameter Tuning
Cross Validation
Feature Importance Analysis
Model Comparison
Author

Mominul Islam Bishal

Data Analyst | Data Science Enthusiast | Machine Learning Learner

License

This project is for educational and research purposes.
