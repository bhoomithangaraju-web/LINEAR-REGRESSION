 Laptop Price Prediction Using Linear Regression

Project Overview
This project uses Simple Linear Regression to predict laptop prices based on RAM size. The model is trained using the Laptop Price Dataset from Kaggle.

The main objective is to predict the estimated price of a laptop with **16GB RAM**.

 Dataset
- Source: [Laptop Price Dataset – Kaggle](https://www.kaggle.com/datasets/muhammetvarl/laptop-price)
- Dataset size: 1,303 rows and 13 columns.
- Input Feature: RAM (GB)
- Target Feature: Price (Euros)

 Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

 Project Workflow
1. Import required Python libraries.
2. Load the laptop price dataset.
3. Check dataset information and missing values.
4. Select RAM and Price columns.
5. Clean and preprocess RAM values.
6. Visualize the relationship between RAM and price.
7. Split the dataset into training and testing sets.
8. Train the Linear Regression model.
9. Predict laptop price for 16GB RAM.
10. Evaluate model performance.

Machine Learning Algorithm
Simple Linear Regression

The model uses the following equation:

Price = m × RAM + c

Where:
- m = Coefficient
- RAM = Input feature
- c = Intercept
- Price = Predicted output

 Model Evaluation
The model is evaluated using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

 Prediction
The trained model predicts the estimated laptop price for a laptop with **16GB RAM**.

Limitations
Using only RAM may not provide highly accurate predictions because laptop prices also depend on:
- Processor
- Graphics card
- Storage capacity
- Display quality
- Laptop brand

Including these additional features may improve prediction accuracy.

 Conclusion
This project demonstrates how Simple Linear Regression can be used for laptop price prediction. It provides practical experience in data preprocessing, data visualization, model training, prediction and evaluation.

## Author
Bhoomika T

## License
This project is created for educational purposes.
