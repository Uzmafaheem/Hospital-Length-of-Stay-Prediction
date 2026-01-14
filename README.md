# Hospital-Length-of-Stay-Prediction

Neural Network (HealthTech Innovations)

## Overview
- This project focuses on predicting patient length of stay (LOS) at hospitals using a neural network implemented in TensorFlow/Keras. Accurate LOS predictions are critical for hospital administrators to optimize resource allocation, staff scheduling, and financial planning.
- The dataset contains patient demographics, admission details, diagnosis codes, insurance type, and various health indicators. By leveraging machine learning, this project aims to provide actionable insights to improve hospital efficiency and patient care.
  
###Project Workflow
#### Step 0: Libraries and Data Loading
- Imported essential libraries including pandas, numpy, matplotlib, seaborn, and tensorflow.keras.
- Set random seeds to ensure reproducibility.
- Loaded the patient LOS dataset for analysis.
  
#### Step 1: Explore the Dataset
- Examined dataset structure, data types, and missing values.
- Visualized the distribution of LOS and relationships with key features:
     - Age
     - Admission type
     - Department
     - Number of procedures
- Identified correlations between numeric features and LOS to guide feature selection.

#### Step 2: Prepare the Data for Training
- Separated features and target variable (length_of_stay).
- Split the dataset into training (80%) and testing (20%) sets.
- Applied a column transformer pipeline to:
- Scale numeric features using StandardScaler.
- Encode categorical features with OneHotEncoder.

#### Step 3: Build a Neural Network Model
- Designed a regression neural network with the following architecture:
- Input layer matching the number of preprocessed features.
- First hidden layer: 64 neurons, ReLU activation.
- Second hidden layer: 32 neurons, ReLU activation.
- Output layer: 1 neuron (linear activation) for LOS prediction.

#### Step 4: Configure the Training Process
- Compiled three versions of the model using different optimizers:
- SGD (Stochastic Gradient Descent)
- RMSprop
- Adam
- Used Mean Squared Error (MSE) as the loss function and Mean Absolute Error (MAE) as the evaluation metric.
- Set training parameters: 50 epochs, batch size of 32.

#### Step 5: Train the Models and Analyze Learning
- Trained all three models with validation_split=0.2.
- Compared training and validation loss and MAE to evaluate optimizer performance.
- Selected the best-performing model based on lowest validation loss.

#### Step 6: Evaluate Model Performance on Test Data
- Evaluated the best model on the test set.
- Generated predicted vs actual LOS plots and error distributions.
- Calculated key error metrics:
      - MAE, MSE, RMSE
      - Mean, median, and maximum prediction errors
- Analyzed errors across patient characteristics, such as age groups.

#### Step 7: Final Evaluation and Analysis
- Prediction Accuracy
     - Predictions within 1 day of actual: 37.7%
     - Predictions within 2 days of actual: 72.4%
     - Predictions within 3 days of actual: 89.5%
- Characteristics of Difficult-to-Predict Cases
     - Average age: 54.2 years
     - Average length of stay: 15.1 days
     - Average number of procedures: 2.0

### Key Insights for Hospital Administrators
 - The model predicts patient LOS with an average error of 1.68 days.
 - 72.4% of predictions are within 2 days of actual LOS.
 - Prediction errors are consistent across age groups, indicating no systemic age bias.
 - Cases with longer stays or more procedures tend to have higher errors, highlighting potential areas for additional clinical data integration.

### Technologies
- Python 3.9+
- TensorFlow / Keras
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
