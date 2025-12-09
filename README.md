# TAMIZHAN-SKILLS-SALES-FORECASTING-WITH-LINEAR-REGRESSION

## RISE Internship – Data Science & Analytics

### Project Overview
Sales forecasting plays a crucial role in helping businesses plan their production, manage inventory, allocate budgets, and meet customer demand efficiently. Many companies struggle to predict future sales accurately due to seasonal variations, market fluctuations, and inconsistent buying behavior. This project aims to solve that problem using Linear Regression, a supervised machine learning algorithm that models the relationship between features and sales revenue.
In this project, we use historical chocolate sales data to train a predictive model, visualize performance, and generate future forecasts. The project demonstrates the end-to-end workflow of a real-world Data Science solution: data preprocessing, feature engineering, model building, evaluation, and forecasting.

### Objectives

- Build a regression model to predict future sales based on historical data.

- Clean and preprocess messy dataset fields.

- Apply Linear Regression and evaluate model accuracy.

- Plot Actual vs Predicted Sales for model validation.

- Forecast sales revenue for the upcoming 30 days.

### Dataset Requirements
The dataset used contains the following columns:

- Column Name  -  	Description

- Date	     -     Transaction date
- Product	   -    Chocolate product sold
- Boxes Shipped	-  Number of units shipped
- Amount	   -     Total revenue generated
- Quantity	 -     Cleaned version of Boxes Shipped
- Revenue	   -     Cleaned version of Amount column


The dataset may contain missing values and needs cleaning before modeling.


---

🧠 Technologies & Libraries Used

Category	Technologies

Programming	Python
Data Handling	Pandas, NumPy
Visualization	Matplotlib
Machine Learning	scikit-learn
Model Used	Linear Regression



---

🔧 Steps and Workflow

1. Load Dataset from CSV


2. Clean Column Names and format fields appropriately


3. Handle Missing Values


4. Convert Date into Year/Month/Day Features


5. Prepare Features and Target Variables


6. Train-Test Split (80–20 ratio)


7. Model Training using Linear Regression


8. Prediction on Test Set


9. Performance Metrics: MSE & R² Score


10. Visualization of Actual vs Predicted Graph


11. Future Sales Forecasting for 30 Days


12. Plot Forecast Trend




---

📊 Model Evaluation

The model measures accuracy using:

Mean Squared Error (MSE) – Shows prediction error difference.

R² Score – Measures how well the model explains variance.


A higher R² score means better prediction capability.


---

📅 Forecasting Output

The trained model predicts revenue for the next 30 days by assuming median quantity and using future calendar dates. A forecast graph is generated for trend analysis.


---

📦 Expected Output

Cleaned dataset

Regression model with performance metrics

Actual vs Predicted sales graph

Forecast graph for future sales

Tabular forecast results



---

🧾 Conclusion

This project demonstrates a complete machine learning pipeline for sales forecasting. By applying Linear Regression to historical data, we can estimate future revenue trends and support strategic business decisions. The model can be improved further using advanced algorithms like ARIMA, Random Forest, or LSTM networks based on time-series behavior.


---

🙌 Acknowledgement

This project was completed as part of the RISE Internship in Data Science & Analytics.


---

If you want, I can also: ✨ Convert this into a PDF
✨ Create a PowerPoint project PPT
✨ Upload sample output graphs

Would you like a project PPT (10-12 slides) also? 😊
