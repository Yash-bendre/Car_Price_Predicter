# Car Price Prediction using Machine Learning

This project uses machine learning to predict the **selling price of a used car** based on several features. The notebook involves data preprocessing, exploratory data analysis (EDA), model building, evaluation, and selection of the best regressor model.

---

## Dataset

The dataset contains various features about used cars, such as:

- Car_Name
- Year
- Selling_Price
- Present_Price
- Kms_Driven
- Fuel_Type
- Seller_Type
- Transmission
- Owner

---

## Machine Learning Models Used

Multiple regression algorithms were applied to predict car selling price:

- Linear Regression
- Decision Tree Regressor
- K-Nearest Neighbors Regressor
- Gradient Boosting Regressor
- Random Forest Regressor (Best Performer)

**Best Model Identified: `RandomForestRegressor`**

---

## Evaluation Metrics

The models were evaluated using:

- R² Score
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)

### Final Model Performance

Random Forest Regressor gave the best performance:

- **R² Score: 0.88**
- Highest accuracy in predicting prices
- Lowest error metrics among all models

---

## Visualizations

The notebook includes the following visualizations:

- Distribution plots for numerical features
- Count plots for categorical features
- Heatmap for feature correlation
- Actual vs Predicted Price comparison plot
- Feature importance graph

---

## Conclusion
This project demonstrates the effective use of regression models to predict car prices using machine learning. 
Through data preprocessing, exploration, and modeling, we concluded that the Random Forest Regressor was the most accurate and reliable model, achieving an R² Score of 0.88. 
The insights derived can be used to help customers and dealers estimate car prices based on relevant features, improving pricing strategies and market transparency.
