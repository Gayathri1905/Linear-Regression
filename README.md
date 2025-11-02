### Linear Regression model on insurance.csv data with sklearn package ###

## Overview
The objective of this project is to predict insurance charges using demographic features such as age, gender, smoker status, and BMI.  
A Linear Regression Model is implemented using the "sklearn" package.


## Dataset Information
The dataset taken is `insurance.csv` ,it contains the following columns:

Feature                     Description

 age            Age of the insured person 
 sex            Gender (male/female) 
 bmi            Body Mass Index (indicator of body fat) 
 children       Number of dependents covered 
 smoker         Smoker status (yes/no) 
 region         Residential area (northeast, northwest, southeast, southwest) 
 charges        Medical insurance cost 

## Installation
Install required packages before running the code:

pip install pandas numpy matplotlib seaborn scikit-learn

matplotlib seaborn are required for visualization.

## Code Explanation
- Data Loading:Imports and loads the dataset using pandas.
- Encoding:Converts categorical variables into numeric form using one-hot encoding.
- Model Training: Splits data into training (80%) and testing (20%) subsets, trains a linear regression model using sklearn.
- Evaluation:Calculates error metrics: MAE, MSE, RMSE, and R².
- Feature Importance: Displays regression coefficients to show feature influence on charges.
- Visualization: Uses a scatter plot to compare actual vs. predicted insurance charges for visual model assessment.

## Model Metrics
The model generates key metrics for evaluation:

Mean Absolute Error (MAE)
Mean Squared Error (MSE)
Root Mean Squared Error (RMSE)
R-squared (R²)

These indicate how well the model predicts real-world insurance costs.


## Visualization
A scatter plot(using Seaborn) is used to visualize model performance

Interpretation:
- Points close to the red line indicate accurate predictions.
- The spread indicates variance between predicted and real costs.

## Results and Insights
1. Smoker status has a major positive impact on predicted insurance charges.  
2. Other key factors include BMI and age.  
3. The model provides a good linear baseline, but further improvements could involve polynomial regression or              regularization.  
4. Visualization confirms a roughly linear pattern, with some deviation for high-cost outliers.

